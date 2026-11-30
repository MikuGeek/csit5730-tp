# Environment, Build & Target Operations

## 1. Local Toolchain (devenv)

**Host:** x86-64 Linux with Nix and `devenv` 2.4.0. `devenv.lock` pins Node.js 22, Python 3.13, GCC, Clang (BPF target), kernel headers, `libbpf`, `bpftool`, Podman, and Typst packages. `package-lock.json` pins analyst dependencies (`--ignore-scripts`).

```sh
devenv test                # Build native tools (build/native/) and run deterministic tests
devenv shell               # Enter pinned shell
tt-setup                   # Symlink Nix-managed node_modules (move unmanaged node_modules first)
tt-build                   # Compile C/eBPF binaries to build/native/ (host-only; do not copy to VPS)
tt-test                    # Run Python unittest + Node test suite (no VPS or model API)
tt-semantic --split dev    # Run deterministic semantic baseline on dev split
```

### Build Slides
```sh
devenv shell -- tt-slides  # Compiles slides/main.typ -> build/slides/tracetriage.pdf
```
Uses locked IBM Plex Serif and pinned Touying/Fletcher/CeTZ/Lilaq packages (`--ignore-system-fonts`). Leaves the checked-in `slides/exports/tracetriage-pre-alpha.pdf` snapshot unchanged.

### Manual Build (Without devenv)
Requires Debian matching target architecture (`clang`, `bpftool`, `gcc`, `libc6-dev`, `libbpf-dev`, `linux-libc-dev`, `make`), Python 3.10+, and Node.js 22.19+:
```sh
make all
npm ci --ignore-scripts
make test
```

---

## 2. Reproducible Debian Bundle

```sh
devenv shell -- tt-bundle [output.tar.gz]
```
- Uses [`Containerfile`](file:///Users/miku/agentbase/csit5730/csit5730-tp/Containerfile) (pinned Debian base digest + `20261123T000000Z` APT snapshot) via rootless Podman.
- Compiles project C/eBPF sources in a `--network none` container step.
- Verifies `reader` links `/lib64/ld-linux-x86-64.so.2` and `libbpf.so.1`, then packs `build/reader`, `build/workload`, and `ids/*.py` deterministically into `build/tracetriage-debian-amd64.tar.gz`. Refuses to overwrite an existing file.
- Excludes Nix paths, Node.js, private keys, and test results.

---

## 3. Target Checklist and VPS Execution

**Target requirements:** Debian 13 x86-64, Python 3.10+, `libbpf1`, readable `/sys/kernel/btf/vmlinux`, tracepoints (`sched/sched_process_exec`, `syscalls/sys_enter_connect`, `syscalls/sys_enter_openat`), writable cgroup v2 (`/sys/fs/cgroup`), root with BPF attach rights, and working IPv4/IPv6 loopback.

Extract the bundle into an empty directory as `root` and run:
```sh
tar -xzf tracetriage-debian-amd64.tar.gz
python3 -m ids.preflight
python3 -m ids.experiment --output results/vps --rounds 5 --iterations 120
python3 -m ids.corpus_capture --cases 144 --output results/semantic-vps
```
- `ids.preflight`: verifies prerequisites without loading BPF.
- `ids.experiment`: creates a temporary cgroup, calibrates profiles, runs functional checks, and benchmarks workload overhead (`--functional-only` skips benchmarking). Refuses to run if `/run/tracetriage-canary` exists. Output directory must not exist.
- `ids.corpus_capture`: captures `N` (default 144) isolated loopback fan-out alerts without profiles.
- Manual capture: `python3 -m ids.collect --cgroup /sys/fs/cgroup/GROUP [--profiles profiles.json] > capture.jsonl` (stop via `Ctrl-C`). Cgroup matching is exact (excludes child cgroups); omitting `--profiles` disables `unexpected_exec` while keeping `fanout` and `canary` active.

---

## 4. Analyst Replay and Live Inference

Copy `capture.jsonl` and `labels.json` off-host (`results/` is gitignored).

```sh
# Method 1 (structured-profile replay)
npm run replay -- --capture results/vps/capture.jsonl --labels results/vps/labels.json
npm run replay -- --capture results/vps/capture.jsonl --labels results/vps/labels.json --backend live

# Method 2a / 2b.1 (single-verifier semantic routing)
node analyst/semantic-replay.mjs --capture results/semantic-vps/capture.jsonl > baseline.json
node analyst/semantic-replay.mjs --capture results/semantic-vps/capture.jsonl --live --concurrency 8 > heldout-live.json

# Method 2b.2 (multi-verifier handoff)
npm run --silent semantic:multi > multi-baseline.json
npm run --silent semantic:multi -- --live > multi-live.json
```

**Live endpoint variables** ([`analyst/backends.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/backends.mjs)):
- `TRIAGE_BASE_URL`: OpenAI-compatible base URL (`https://`, or `http://` restricted to `localhost`/`127.0.0.1`/`[::1]`; embedded URL credentials rejected).
- `TRIAGE_MODEL`: target model identifier.
- `TRIAGE_API_KEY`: required for non-loopback endpoints; keep outside the repository.
