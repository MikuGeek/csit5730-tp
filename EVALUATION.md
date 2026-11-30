# VPS Detection, Structured Triage & Overhead

Evaluates the local eBPF sensor, Method 1 structured-profile triage, and VPS runtime cost. For prose-based evidence routing, see [SEMANTIC-EVALUATION.md](./SEMANTIC-EVALUATION.md).

---

## 1. Testbed & Experiment Protocol

- **Target:** Debian 13.7, x86-64, Linux `6.12.101+deb13-amd64`, 967 MiB visible RAM.
- **Isolation:** Off-host Debian container build; temporary cgroup v2 scopes only [`workload`](file:///Users/miku/agentbase/csit5730/csit5730-tp/ids/workload.c) binaries (`tt-approved`, `tt-alternate`, `tt-ancestry`, `tt-destinations`) using loopback sockets.
- **Calibration ([`ids/experiment.py`](file:///Users/miku/agentbase/csit5730/csit5730-tp/ids/experiment.py)):** 2 routine runs per service (`8` execs, `32` connects, `0` drops) freeze read-only `profiles.json` (`ancestry` for `tt-ancestry`, `destinations` for `tt-destinations`).
- **Functional schedule:** 8 shuffled fan-out trials (4 routine, 4 anomalous across launcher/endpoint variants) + 1 canary trial + 1 repeated 2-endpoint negative control, followed by a `10.45 s` window drain. Ground-truth labels come from the trial schedule.
- **Model backend:** Off-host Pi running `bean/auto/deepseek-v4.1-flash-1017` over an OpenAI-compatible gateway (concurrency 4).

---

## 2. Detection Coverage

| Signal | Captured | Local Alerts | Notes |
| --- | ---: | ---: | --- |
| Successful exec | 19 | 2 `unexpected_exec` | Alternate launcher caught; approved stayed quiet |
| Connect attempts | 72 (36 IPv4, 36 IPv6) | 8 `fanout` | Repeated 2-endpoint control stayed quiet |
| Exact canary `openat` | 1 | 1 `canary` | Also verified standalone with analyst offline |

Zero ring drops, zero uncorrelated events, and 8/8 complete exported cases.

---

## 3. Method 1: Structured-Profile Replay

Compares five arms over the 8 fan-out cases (4 routine, 4 anomalous). Retained-alert recall (`suspicious` + `insufficient_evidence` over true anomalies) was **4/4** across every arm. The 3 non-fan-out alerts (`2` `unexpected_exec`, `1` `canary`) stayed local-only.

| Arm | Routine Retained | Explicit Suspicious | Abstentions | Reads/Case | P95 Triage |
| --- | ---: | ---: | ---: | ---: | ---: |
| `rules` (local only) | 4/4 | 4/4 | 0 | 0 | <1 ms |
| Pi, `fixed-ancestry` | 2/4 | 2/4 | 4 | 1.75 | 9.88 s |
| Pi, `fixed-destinations` | 2/4 | 2/4 | 4 | 2 | 8.95 s |
| `policy-router` (deterministic) | 0/4 | 4/4 | 0 | 2 | <1 ms |
| Pi, `adaptive` | 0/4 | 4/4 | 0 | 2 | 8.82 s |

**Logic takeaways:**
- Fixed lookup fails whenever the case's active policy requires the uninspected source (4/8 cases abstain).
- Adaptive Pi inspected `profile` first in 8/8 cases, then selected `ancestry` 4 times and `destinations` 4 times.
- Deterministic `policy-router` matched adaptive Pi on accuracy (`0/4` routine retained, `4/4` explicit suspicious) at `<1 ms` vs `8.82 s` P95. When `profile.check` explicitly names the required evidence, an LLM adds latency without accuracy gain.
- A free-text pilot selected the right evidence 8/8 times but produced only 1 validated verdict, motivating the structured `submit_verdict` tool + host verification gate.

---

## 4. VPS Runtime Overhead

Five rotating rounds over 3 modes, 120 identical `tt-destinations` routine invocations per trial (medians reported).

| Mode | Trial Wall | Invocation P95 | Workload CPU | Sensor CPU | Reader / Detector RSS | Map Payload | Drops |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `off` | 1.118 s | 18.90 ms | 540 ms | 0 ms | — | 0 B | — |
| `probes_only` (drain) | 1.168 s | 19.43 ms | 564 ms | 52 ms | 20.8 / — MiB | 1,048,592 B | 0 |
| `full` | 1.435 s | 23.04 ms | 589 ms | 228 ms | 19.4 / 20.8 MiB | 1,048,592 B | 0 |

- Full local detection added **+22%** (`+4.14 ms`) to invocation P95 latency on this short process-spawning workload.
- RSS values are per-process peaks (`getrusage`); map payload counts configured ring + per-CPU array storage, excluding kernel metadata. Benchmark trials stop the sensor immediately after invocations finish, so open windows flush as incomplete at shutdown.

---

## 5. Reproduce

Run capture and replay per [ENVIRONMENT.md](./ENVIRONMENT.md#3-target-checklist-and-vps-execution) and [ENVIRONMENT.md](./ENVIRONMENT.md#4-analyst-replay-and-live-inference):
- `ids.experiment` emits `training-summary.json`, `functional.json`, `capture.jsonl`, `labels.json`, and `benchmark.json`.
- `npm run replay` defaults to the deterministic `scripted` test double; pass `--backend live` for model evaluation.
