# TraceTriage Technical Specification (`SPEC.md`)

## Executive Summary: What This System Does in 60 Seconds

**TraceTriage** is a lightweight Linux Intrusion Detection System (IDS) split into two physically separated tiers so it can monitor a small production server (like a 1 GiB Debian VPS) without ever running an AI model or exposing raw host data on that server.

* **Tier 1 — On-Host Sensor & Local Detector (C + eBPF + Python):** Runs directly on the monitored Linux server with minimal CPU and memory overhead. Using Linux kernel eBPF tracepoints, it watches three events: processes starting (`exec`), outbound network connections (`connect`), and reads of a decoy "canary" file (`openat`). It fires immediate, deterministic local alerts for high-confidence threats (`unexpected_exec` and `canary`) and for noisy network bursts (`fanout` — a process contacting 8+ distinct IP:port destinations within 10 seconds). For each `fanout` burst, it packages the surrounding context into a **pseudonymized JSON case** (replacing real binary names and IP addresses with one-way session hashes) so no raw server topology leaves the host.
* **Tier 2 — Off-Host Analyst & Triage (Node.js + LLM Agent):** Runs on a separate analyst machine with zero shell, network, or SSH access to the monitored server. Its job is to answer a noisy operational question: *"Was this network fan-out burst expected maintenance, or suspicious lateral movement?"* It supports two complementary evaluation modes:
  1. **Structured Triage:** Uses machine-readable service profiles (`profile.check`) to guide bounded evidence reads (`profile`, `ancestry`, `destinations`).
  2. **Semantic Routing:** Replaces machine-readable `profile.check` rules with human-written operational prose (change bulletins and on-call handoffs), routing alerts to bound policy verifiers and benchmarking the LLM against a deterministic TF-IDF statistical baseline.

  Across both modes, the LLM is treated as an **untrusted router, never an authority**—it can only request bounded pieces of evidence or select which verifier(s) to consult, while deterministic host code independently verifies every verdict and fails closed (holding the alert for human review) on any missing data, capture drop, or protocol violation.

---

## 1. Overview & System Boundaries

> **Mental Model:** Before diving into kernel hooks and agent protocols, it helps to draw a hard line around what TraceTriage is built to do—and what it deliberately refuses to do. TraceTriage is a passive observer and decision-support pipeline, not a firewall or an autonomous remediation bot.

* **Core Problem Solved:** High-noise host anomalies (specifically network fan-out bursts) often require contextual evidence to separate benign operational bursts from malicious scanning or lateral movement, yet running LLM runtimes or exposing raw host telemetry/SSH access on a minimal production host is operationally unsafe and resource-prohibitive.
* **Applicable Scenarios:** Scoped cgroup v2 or host-wide monitoring of Linux servers with kernel BTF (`/sys/kernel/btf/vmlinux`) and `libbpf`, coupled with offline or off-host replay evaluation of structured-profile and prose-handoff triage policies.
* **In Scope:**
  * Kernel-space observation of process execution (`sched_process_exec`), IPv4/IPv6 outbound connection attempts (`sys_enter_connect`), and exact absolute canary file opens (`sys_enter_openat`).
  * Deterministic local alerting (`unexpected_exec`, `fanout`, `canary`).
  * Keyed pseudonymization of fan-out evidence.
  * Host-verified, read-only off-host triage using bounded evidence reads.
  * Deterministic receipt verification for prose-based single- and multi-verifier routing.
* **Out of Scope:**
  * Active intrusion prevention (blocking or killing processes).
  * Connection outcome tracking (SYN-ACK or TLS handshake success).
  * File content inspection.
  * Relative-path or alternate-syscall (`open`, `openat2`) canary coverage.
  * Cryptographic binary identity verification (relies on dentry basename matching).
  * Live infrastructure API integrations (the semantic verifiers are controlled analyst-side receipt fixtures).
  * Granting the AI agent shell, network, or SSH access.

---

## 2. Glossary

> **Mental Model:** TraceTriage bridges two worlds—Linux kernel engineering and LLM agent evaluation. Use this glossary as a translation table: every entry explains what the concept is in plain English and why this specific architecture depends on it.

### 2.1 Cross-Domain Foundations

| Term | Code / Identifier | What It Is (Plain English) | Why TraceTriage Needs It |
|---|---|---|---|
| **eBPF** | `probes.bpf.c`, `libbpf` | Extended Berkeley Packet Filter—a sandboxed bytecode engine inside the Linux kernel that safely runs small programs on kernel events without loading risky kernel modules. | Lets TraceTriage observe syscalls and process executions directly in the kernel with near-zero overhead and strict safety guarantees verified at load time. |
| **BTF** | `/sys/kernel/btf/vmlinux` | BPF Type Format—compact kernel metadata describing the exact layout of internal kernel C structs. | Powers CO-RE relocation so the compiled sensor can read fields like `start_boottime` and `exe_file` safely across different Linux kernel builds. |
| **CO-RE** | `BPF_CORE_READ` | "Compile Once – Run Everywhere"—an eBPF feature that uses kernel BTF metadata to adjust struct field offsets automatically at load time. | Allows a single compiled sensor binary to run across different Linux kernel versions without needing a C compiler or kernel headers on the production VPS. |
| **Dentry** | `f_path.dentry->d_name.name` | Directory Entry—the kernel object that maps a filename (basename) to a file on disk. | Provides a fast, bounded way for the kernel probe to read an executable's basename (e.g., `systemd`) without walking full filesystem paths. |
| **TOCTOU** | `trace_connect` re-check | Time-of-Check to Time-of-Use—a race condition where user-space memory changes between the moment the kernel checks a value and the moment it copies the full struct. | Mitigated in `trace_connect` by re-validating `sockaddr.sa_family` after copying the full IPv4/IPv6 struct from user space. |
| **LRU Cache** | `OrderedDict`, `MAX_PROCESSES = 4096` | Least Recently Used—an eviction policy that drops the oldest inactive entries when a fixed-size table reaches capacity. | Keeps `detector.py` memory strictly bounded on a 1 GiB VPS while ensuring any evicted active window fails closed (`complete = false`). |
| **NDJSON** | `capture.jsonl` | Newline-Delimited JSON—a streaming text format where every line is an independent, self-contained JSON object. | Serves as the clean, streamable, air-gapped handoff contract between the Python on-host collector and the Node.js off-host analyst. |

### 2.2 TraceTriage-Specific Concepts

| Term | Code / Identifier | What It Is (Plain English) | Why TraceTriage Needs It |
|---|---|---|---|
| **Process Lifetime Key** | `(tgid, start_ns)` / `(pid, start)` | A composite ID pairing a process's thread-group ID (`tgid`) with its exact kernel boot-time start timestamp (`group_leader->start_boottime`). | Linux rapidly recycles PIDs for short-lived processes; pairing PID with start time guarantees two different processes are never merged into the same state or ancestry chain. |
| **Cgroup Scope** | `scope_cgroup` | An optional read-only eBPF `.rodata` variable holding a cgroup v2 directory inode ID. | When non-zero, restricts telemetry strictly to processes inside that exact cgroup (excluding descendants), enabling isolated testing, benchmarking, or service-scoped monitoring. |
| **Canary** | `CANARY_PATH` (`/run/tracetriage-canary`) | A decoy file path monitored via `sys_enter_openat`; any exact open attempt triggers an immediate `canary` alert. | Acts as a zero-noise tripwire for unauthorized host reconnaissance; because it is high-confidence, it stays local-only and never enters AI triage. |
| **Fan-out** | `fanout`, `THRESHOLD = 8`, `WINDOW_NS = 10s` | A local detection rule that fires when one process lifetime attempts `connect` calls to at least 8 distinct `(ip_family, address, port)` endpoints within a 10-second sliding window. | Captures network scanning and lateral movement bursts—the exact noisy alert class that benefits from off-host contextual triage. |
| **Unexpected Exec** | `unexpected_exec` | A local-only rule firing when a profiled service executable is launched by a direct parent basename not listed in `profile.parents`. | Catches suspicious process spawning (e.g., a web server spawning a shell or service binary) deterministically on-host without needing AI review. |
| **Wire Frame** | `struct event` / `WIRE` | A fixed 120-byte binary record streamed over `stdout` from the C reader (`build/reader`) to the Python detector (`ids/detector.py`). | Keeps the kernel-to-detector handoff fast, allocation-free, and strictly typed across the C/Python boundary. |
| **Capture Watermark** | `CAPTURE_STATS` (`kind = 0`) | A control frame emitted by `reader.c` on poll timeouts (carrying monotonic `time_ns`) or ring-buffer drops (carrying cumulative `drops` in `start_ns`). | Flushes expired 10-second fan-out windows even when the server is idle, and explicitly signals telemetry loss so downstream triage fails closed. |
| **Pseudonymization Token** | `img_<24hex>`, `dst_<24hex>` | A keyed BLAKE2s-96 (`digest_size=12`) digest generated per detector session using a 32-byte random salt and domain tag (`img` or `dst`). | Hides raw binary names, hostnames, and IP:port tuples from the off-host analyst and LLM while preserving exact equality checks (e.g., "does destination X appear in the profile?"). |
| **Sealed Case** | `kind: "case"` | A pseudonymized JSON record emitted when a fan-out window closes, bundling the alert envelope, a `complete` integrity flag, and up to three evidence objects (`profile`, `ancestry`, `destinations`). | Serves as the immutable, self-contained unit of work handed to the off-host triage pipeline. |
| **Pi Agent** | `@earendil-works/pi-agent-core` | The off-host, read-only LLM agent runtime used in `triage.mjs` and `semantic-selector.mjs`. | Executes bounded tool calls (`inspect`, `submit_verdict`, `choose_source`, `choose_sources`) strictly inside host-enforced protocol guards. |
| **Receipt Binding** | `packet.binding` / `record.binding` | A deterministic authorization token linking a semantic verifier's conformance receipt to a specific alert/incident. | Prevents an unrelated or mismatched verifier receipt from clearing an alert during prose-based semantic routing. |
| **Fail-Closed Abstention** | `insufficient_evidence` / `needs_review` / `hold` | A safe fallback verdict that keeps an alert open for human review. | Guarantees that capture drops, missing evidence, protocol violations, invalid verdicts, or LLM timeouts can never silently dismiss a real intrusion. |

---

## 3. Foundational Knowledge & Core Logic

> **Mental Model:** You don't need to be both a Linux kernel hacker and an LLM researcher to work on TraceTriage. This section explains the *why* behind five core engineering decisions that govern the entire codebase.

### 3.1 Why Key Mechanisms Work the Way They Do

1. **Non-Blocking Kernel Telemetry & Observable Drops (Linux eBPF Ring Buffer):**
   The on-host sensor attaches three CO-RE tracepoints (`sched/sched_process_exec`, `syscalls/sys_enter_connect`, `syscalls/sys_enter_openat`) that write fixed-size records into a single 1 MiB `BPF_MAP_TYPE_RINGBUF`. In kernel space, you can never pause or block a production application just because your security monitor is falling behind. Instead, if the ring buffer is full, the probe drops the event and atomically increments a 1-slot `BPF_MAP_TYPE_PERCPU_ARRAY` counter (`dropped`). This keeps production workloads fast while making any telemetry gap strictly observable downstream so the analyst knows to fail closed.

2. **Defeating PID Reuse & Reconstructing Process Ancestry:**
   Linux recycles Process IDs (PIDs) quickly, so keying a map by `pid` alone would mix up unrelated short-lived processes. TraceTriage therefore keys all process state by `(tgid, start_boottime)`. On `sched_process_exec`, the kernel extracts both the current task's and `real_parent->group_leader`'s executable basename from `mm->exe_file->f_path.dentry->d_name.name`. User-space (`detector.py`) chains ancestors up to depth 6 by linking `(ppid, parent_start)` only when the cached parent's image matches the kernel-reported `direct_parent`.

3. **Bounded Memory for a 1 GiB VPS:**
   Unbounded hash tables in a security daemon will eventually OOM-kill a small server. User-space state in `detector.py` is strictly capped: `MAX_PROCESSES = 4096` (managed via an `OrderedDict` LRU) and `MAX_ENDPOINTS = 64` per active fan-out window. If an active window overflows or gets evicted, it is flushed immediately with `complete = false` so the off-host analyst never trusts partial data.

4. **Treating the LLM as an Untrusted Router (Separation of Duties):**
   LLMs can hallucinate, misread JSON, or be steered by prompt injection inside operational text. TraceTriage therefore never lets the LLM decide an alert's fate directly:
   * *Structured Triage (`triage.mjs`):* The agent is capped at 2 evidence reads and 1 tool call per turn. When it calls `submit_verdict`, deterministic host code re-executes `classify()` over *only* the cited records the agent actually received; any mismatch rejects the verdict.
   * *Semantic Routing (`semantic-selector.mjs`, `semantic-data.mjs`, `semantic-multi-data.mjs`):* When machine-readable `profile.check` policies are replaced by human-written prose change bulletins and operator handoffs, the LLM only selects which verifier name(s) apply. Deterministic host code (`verifyReceipt` / `verifyMultiReceipt`) checks the cryptographic/token `binding` and `conformance` to compute the final verdict.

5. **The Role of the TF-IDF Baseline (`semantic-policy.mjs`):**
   Whenever you introduce an LLM to a routing problem, you need to prove it actually outperforms a cheap, deterministic statistical model. `semantic-policy.mjs` provides that non-LLM control baseline using stemmed unigrams, bigrams (weight `0.7`), optional character 3-grams (weight `0.3`), TF-IDF cosine similarity against verifier prototypes and training neighbors, clause-level scoring with a 3-token negation window, and a regex-based ambiguity detector (`REVIEW`), tuned via leave-one-family-out cross-validation on the `dev` split.

### 3.2 Core Design Philosophy & Invariants

Every component in TraceTriage must uphold five non-negotiable invariants:

* **Invariant 1 — Local Alert Immutability:** Off-host triage never suppresses or mutates local alerts; `unexpected_exec` and `canary` never enter the LLM pipeline, and `fanout` alerts are emitted immediately upon crossing the threshold before the case window closes.
* **Invariant 2 — Fail-Closed Integrity:** An alert can only be cleared as `expected` if `case.complete === true`, zero capture drops/uncorrelated events occurred in the session, and all required policy comparisons or bound verifier obligations explicitly pass. Any loss, eviction, clock regression, overflow, missing record, timeout, or protocol violation forces `insufficient_evidence` / `needs_review`.
* **Invariant 3 — Zero Raw-Identifier Leakage (On-Host to Off-Host):** To prevent exposing host and service topology across the off-host analyst boundary, raw binary basenames and IP:port tuples are never written into `case` records; only session-salted BLAKE2s tokens (`img_*`, `dst_*`) are emitted.
* **Invariant 4 — Strict Read Budget & Single-Call Turn Discipline:** In structured triage, the agent may execute at most 2 `inspect` calls (no duplicate reads) and 1 tool call per turn across at most 3 turns. In semantic routing, the agent gets exactly 1 turn and 1 tool call (`choose_source` or `choose_sources`).
* **Invariant 5 — Deterministic Host Verification:** No model verdict is trusted at face value. Structured verdicts must pass `verifyVerdict` against `classify()`; semantic verdicts are computed exclusively by `verifyReceipt` / `verifyMultiReceipt`.

### 3.3 Core Execution Logic

```mermaid
flowchart TD
    subgraph Host["On-Host Sensor & Local Detector (Debian VPS)"]
        K1["eBPF Tracepoints<br/>(exec / connect / openat)"] --> RB["1 MiB Ring Buffer<br/>+ Per-CPU Drop Counter"]
        RB --> R["libbpf Reader (C)<br/>120B binary frames + 100ms watermarks"]
        R --> D["Local Detector (Python)<br/>LRU(4096) & 10s Fan-out Window"]
        D -->|"unapproved parent"| A1["Alert: unexpected_exec<br/>(Local-only)"]
        D -->|"openat == CANARY_PATH"| A2["Alert: canary<br/>(Local-only)"]
        D -->|"≥8 distinct endpoints / 10s"| A3["Alert: fanout<br/>(Immediate)"]
        D -->|"window closes / watermark"| C["Sealed Pseudonymized Case<br/>(NDJSON capture.jsonl)"]
    end

    subgraph OffHost["Off-Host Analyst & Triage (Node.js)"]
        C --> P["parseCapture & sanitizeCase<br/>(Session loss check)"]
        P -->|"Structured Mode"| T["Pi Agent (triage.mjs)<br/>≤2 inspect calls, 1 submit_verdict"]
        T --> V1["Host verifyVerdict()<br/>re-runs classify()"]
        P -->|"Semantic Mode<br/>(+ Prose Bulletin/Handoff)"| S["Selector: Pi Agent or<br/>Calibrated TF-IDF Router"]
        S --> V2["Host verifyReceipt() /<br/>verifyMultiReceipt()"]
        V1 --> OUT["Final Verdict:<br/>expected | suspicious |<br/>insufficient_evidence / needs_review"]
        V2 --> OUT
    end
```

*How to read this diagram: Follow the data from top to bottom. The top box runs on the monitored Linux VPS (emitting local alerts immediately and writing sealed pseudonymized cases to `capture.jsonl`), while the bottom box runs off-host in Node.js, routing each case through either Structured Mode or Semantic Mode before deterministic host verification produces the final verdict.*

### 3.4 Threat Model & Trust Boundaries

* **Trusted Computing Base (TCB):** The Linux kernel (eBPF verifier/tracepoints), on-host privileged sensor (`reader.c`), local detector (`detector.py`), and off-host deterministic host verifiers (`sanitizeCase`, `classify`, `verifyVerdict`, `verifyReceipt`, `verifyMultiReceipt`). Kernel compromise or root-level tampering with the sensor itself is outside the threat model.
* **Untrusted Inputs & Actors:**
  * *Monitored user-space processes:* Assumed potentially compromised; may attempt PID reuse, `sockaddr` TOCTOU races, or high-rate event flooding (handled via `(tgid, start_ns)` keying, post-copy family re-validation, and non-blocking ring-buffer drop accounting).
  * *Off-host LLM / Pi Agent:* Treated as an untrusted proposer/router susceptible to hallucination, prompt injection via prose bulletins/handoffs, or protocol drift. It has zero shell/network/SSH access and cannot directly clear alerts.
* **Security Boundary:** Only pseudonymized `case` records cross from the host to the off-host analyst; off-host triage cannot suppress or alter local alerts (`unexpected_exec`, `canary`, or the initial `fanout` alert).

---

## 4. Concrete Walkthroughs

> **Mental Model:** Specifications click faster when you see real JSON moving through the pipes. Walkthrough A shows a complete **Structured Triage** run from kernel syscall to verified verdict; Walkthrough B shows how **Semantic Routing** replaces rigid `profile.check` rules with prose bulletins, operator handoffs, and bound verifier receipts.

### 4.1 Walkthrough A: End-to-End Structured Triage (`fanout` Incident)

*(Illustrative mock data conforming to the exact wire and JSON schemas in Section 6.)*

**Step 1 — Kernel Sensor Captures 8 Outbound Connections (`probes.bpf.c` → `reader.c`)**
A monitored service binary (`tt-destinations`, TGID `4120`, `start_ns = 900100000000`) was launched earlier by `systemd` (`EXEC` frame recorded). Within 3 seconds, it calls `connect()` to 8 distinct IPv4 endpoints (`127.0.0.1:39100` through `127.0.0.1:39107`). For each call, `trace_connect` writes a 120-byte `struct event` (`kind = 2`, `family = 2`, `port = 39100..39107`) into the ring buffer, and `reader.c` streams those binary frames to `detector.py`.

**Step 2 — Local Detector Alerts Immediately, Then Seals a Pseudonymized Case (`detector.py`)**
On the 8th distinct endpoint, `detector.py` immediately emits the local alert:
```json
{"kind":"alert","id":"case-1","rule":"fanout","distinct":8}
```
It opens a 10-second `Window` expiring at `oldest_ts + 10s`. When a `CAPTURE_STATS` watermark passes that deadline with zero ring-buffer drops and no overflow, `detector.py` hashes all raw binary names (`img_*`) and endpoints (`dst_*`) with the session's random 32-byte BLAKE2s-96 salt and writes the sealed `case` to `capture.jsonl`:

```json
{
  "kind": "case",
  "id": "case-1",
  "rule": "fanout",
  "distinct": 8,
  "complete": true,
  "service": "img_4a9f0c11b2e3d4f506172839",
  "evidence": {
    "profile": {
      "id": "profile",
      "check": "destinations",
      "parents": ["img_91b2c3d4e5f60718293a4b5c"],
      "endpoints": [
        "dst_01a2b3c4d5e6f708192a3b4c", "dst_02a2b3c4d5e6f708192a3b4c",
        "dst_03a2b3c4d5e6f708192a3b4c", "dst_04a2b3c4d5e6f708192a3b4c",
        "dst_05a2b3c4d5e6f708192a3b4c", "dst_06a2b3c4d5e6f708192a3b4c",
        "dst_07a2b3c4d5e6f708192a3b4c", "dst_08a2b3c4d5e6f708192a3b4c"
      ]
    },
    "ancestry": {
      "id": "ancestry",
      "chain": ["img_91b2c3d4e5f60718293a4b5c"]
    },
    "destinations": {
      "id": "destinations",
      "endpoints": [
        "dst_01a2b3c4d5e6f708192a3b4c", "dst_02a2b3c4d5e6f708192a3b4c",
        "dst_03a2b3c4d5e6f708192a3b4c", "dst_04a2b3c4d5e6f708192a3b4c",
        "dst_05a2b3c4d5e6f708192a3b4c", "dst_06a2b3c4d5e6f708192a3b4c",
        "dst_07a2b3c4d5e6f708192a3b4c", "dst_ff99887766554433221100aa"
      ]
    }
  }
}
```
Notice that the 8th destination (`dst_ff99...`) is **not** in `profile.endpoints`, and notice that the off-host analyst never sees `tt-destinations`, `systemd`, or `127.0.0.1`.

**Step 3 — Off-Host Agent Inspects Evidence Under Protocol Guards (`triage.mjs`, `adaptive` mode)**
`parseCapture()` verifies `summary.clean === true` and `drops === 0`, then `triage()` starts a bounded 3-turn loop (max 2 `inspect` calls, 1 tool call per turn):
1. **Turn 1:** Pi Agent calls `inspect({ source: "profile" })`. Host returns `evidence.profile`, revealing `check: "destinations"`.
2. **Turn 2:** Pi Agent adapts to the profile and calls `inspect({ source: "destinations" })` (saving its read budget instead of reading `ancestry`). Host returns `evidence.destinations`.
3. **Turn 3:** Pi Agent spots `dst_ff99...` missing from `profile.endpoints` and calls:
   ```json
   submit_verdict({ "verdict": "suspicious", "citations": ["profile", "destinations"] })
   ```

**Step 4 — Deterministic Host Verification (`verifyVerdict()` → `classify()`)**
Before accepting the verdict, host code checks that `citations` has `<= 2` unique entries and that both `"profile"` and `"destinations"` were actually received. It then independently runs `classify({ profile, destinations })`:
* `profile.check` is `"destinations"`, so host checks `destinations.endpoints.every(ep => profile.endpoints.includes(ep))`.
* That check returns `false` → `classify()` computes `verdict = "suspicious"`, `citations = ["profile", "destinations"]`.
* Because the model's proposal matches `classify()`, `verifyVerdict()` accepts it and outputs `{ verdict: "suspicious", citations: ["profile", "destinations"], reason: "model_verdict" }`. (If the model had hallucinated `"expected"`, `verifyVerdict()` would have rejected it and forced `insufficient_evidence`.)

---

### 4.2 Walkthrough B: Semantic Routing (Prose Bulletins, Handoffs & Bound Receipts)

*(Illustrative mock data showing how Semantic Routing differs from Structured Triage.)*

In **Structured Triage**, `profile.check` explicitly tells the system whether to check `ancestry`, `destinations`, or `both`. In **Semantic Routing**, there is **no machine-readable `profile.check` field**. Instead, the analyst receives human-written operational prose (`bulletin` and `handoff`) and must pick the right verifier(s) from the 8-verifier catalog (`lineage`, `network`, `rollout`, `identity`, `backup`, `scheduler`, `calendar`, `approval`)—or choose `hold` if the prose is ambiguous.

**1. What the Selector Sees (Prose View Only):**
```json
{
  "rule": "fanout",
  "distinct": 8,
  "bulletin": "Nightly shard snapshot jobs will fan out across storage nodes tonight; verify active snapshot jobs before clearing fan-out alerts.",
  "handoff": "On-call note: ignore rollout rumors from earlier—this burst matches the nightly archive sweep, not a canary deploy."
}
```

**2. Selector Decision (1 Turn, 1 Tool Call):**
* The Pi Agent (or calibrated TF-IDF baseline) reads the prose and selects `choose_source({ source: "backup" })` (rather than `rollout`, which was negated in the handoff).
* Crucially, the selector **never sees the verifier receipts** and **never outputs `expected` or `suspicious`**.

**3. Deterministic Host Verification (`verifyReceipt`):**
Host code looks up the analyst-side receipt fixture for the chosen verifier (`backup`) and checks its cryptographic/token `binding` against `packet.binding`:
```json
{
  "packet_binding": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "receipts": {
    "backup":  { "binding": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08", "conformance": true },
    "rollout": { "binding": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855", "conformance": true }
  }
}
```
* **If the selector chose `"backup"`:** `record.binding === packet.binding` matches and `conformance === true` → host returns **`expected`**.
* **If the selector mistakenly chose `"rollout"`:** even though `rollout.conformance` is `true`, its `binding` does **not** match `packet.binding` → host rejects it and fails closed with **`insufficient_evidence`**.
* **Multi-Verifier Extension (`verifyMultiReceipt`):** When a handoff implies multiple checks (e.g., `incident.obligations = ["backup", "approval"]`), the selector calls `choose_sources` with a list of verifiers. Host code ignores any unbound or non-obligation receipts, returns `suspicious` if *any* bound obligation fails, returns `expected` **only if every required obligation passes**, and otherwise fails closed with `needs_review`.

---

## 5. System Architecture

> **Mental Model:** TraceTriage is organized into two clean directories: `ids/` (C and Python code that runs on the monitored Linux host) and `analyst/` (Node.js ESM code that runs off-host). The only contract crossing between them is the NDJSON `capture.jsonl` file.

```mermaid
graph TD
    subgraph Kernel["Kernel Space (eBPF CO-RE)"]
        PROBES["ids/probes.bpf.c"]
        EVH["ids/event.h"]
        PROBES --> EVH
    end

    subgraph OnHostUser["On-Host User Space (C & Python)"]
        READER["ids/reader.c"]
        DET["ids/detector.py"]
        COLL["ids/collect.py"]
        EXP["ids/experiment.py"]
        CORP["ids/corpus_capture.py"]
        WORK["ids/workload.c"]
        PRE["ids/preflight.py"]

        READER --> PROBES
        READER --> EVH
        COLL --> READER
        COLL --> DET
        EXP --> COLL
        EXP --> WORK
        EXP --> DET
        CORP --> EXP
        CORP --> COLL
    end

    subgraph OffHostAnalyst["Off-Host Analyst (Node.js ESM)"]
        EVID["analyst/evidence.mjs"]
        BACK["analyst/backends.mjs"]
        TRI["analyst/triage.mjs"]
        REP["analyst/replay.mjs"]

        SEMDATA["analyst/semantic-data.mjs"]
        SEMPOL["analyst/semantic-policy.mjs"]
        SEMSEL["analyst/semantic-selector.mjs"]
        SEMREP["analyst/semantic-replay.mjs"]
        MULTIDATA["analyst/semantic-multi-data.mjs"]
        MULTIREP["analyst/semantic-multi-replay.mjs"]

        TRI --> EVID
        BACK --> EVID
        REP --> TRI
        REP --> BACK
        REP --> EVID

        SEMPOL --> SEMDATA
        SEMSEL --> SEMDATA
        SEMREP --> REP
        SEMREP --> SEMDATA
        SEMREP --> SEMPOL
        SEMREP --> SEMSEL
        SEMREP --> BACK

        MULTIDATA --> SEMDATA
        MULTIREP --> MULTIDATA
        MULTIREP --> SEMSEL
        MULTIREP --> BACK
    end

    COLL -. "capture.jsonl (NDJSON)" .-> REP
    CORP -. "capture.jsonl (NDJSON)" .-> SEMREP
```

*How to read this diagram: Solid arrows show module dependencies inside each tier (`Kernel Space`, `On-Host User Space`, and `Off-Host Analyst`), while dashed arrows at the bottom show the air-gapped handoff via `capture.jsonl`.*

### Core Module Responsibilities

* **Kernel Telemetry (`ids/event.h`, `ids/probes.bpf.c`):** Defines the 120-byte ABI contract and attaches the three CO-RE tracepoints with optional exact cgroup v2 filtering, IPv4/IPv6 `sockaddr` extraction, and exact canary path matching.
* **Ring-Buffer Reader (`ids/reader.c`):** Loads/attaches the generated libbpf skeleton, polls the ring buffer every 100 ms, streams raw binary `struct event` frames to `stdout`, injects `CAPTURE_STATS` watermark/drop frames, and prints `READY` plus final `rusage` JSON telemetry to `stderr`.
* **Stateful Detector & Collector (`ids/detector.py`, `ids/collect.py`):** Manages the `reader` subprocess, maintains bounded per-process state and ancestry chains, evaluates all three IDS rules, pseudonymizes fan-out evidence, and outputs version-1 NDJSON captures.
* **Validation & Benchmarking Harnesses (`ids/preflight.py`, `ids/workload.c`, `ids/experiment.py`, `ids/corpus_capture.py`):** Verifies kernel/libbpf/cgroup prerequisites, generates deterministic loopback/canary/launcher workloads inside temporary isolated cgroups, trains and freezes service profiles, and benchmarks overhead across `off`, `probes_only`, and `full` modes.
* **Structured Triage & Replay (`analyst/evidence.mjs`, `analyst/triage.mjs`, `analyst/backends.mjs`, `analyst/replay.mjs`):** Parses and validates NDJSON captures, enforces strict schema sanitization, runs deterministic (`rules`, `policy-router`) and agentic (`fixed-ancestry`, `fixed-destinations`, `adaptive`) triage arms via scripted or OpenAI-compatible live backends, and computes recall/false-alert metrics.
* **Semantic & Multi-Verifier Routing (`analyst/semantic-*.mjs`):** Evaluates routing under prose bulletins/handoffs without a machine-readable `check` field, comparing Pi against a calibrated TF-IDF/lexical router (single-verifier, 16 disjoint held-out families) and an all-eight control (multi-verifier, 32 handoffs) using deterministic bound receipt verification.

---

## 6. Data Models & State Machines

> **Mental Model:** Every trust boundary in TraceTriage is backed by a strict schema or state machine. Below are the exact byte layouts, JSON contracts, and lifecycle transitions that keep the C, Python, and Node.js tiers in lockstep.

### 6.1 Core Data Structures & Field Constraints

#### A. Binary Wire Frame (`ids/event.h` / `ids/detector.py`)
Exact size: **120 bytes** (`_Static_assert(sizeof(struct event) == 120)`), unpacked in Python via `struct.Struct("=QQQIIIHH16s32s32s")`:

| Field | C Type | Size | Constraints & Semantics |
|---|---|---|---|
| `time_ns` | `__u64` | 8 B | Kernel `bpf_ktime_get_ns()`, or `CLOCK_MONOTONIC` watermark when `kind == CAPTURE_STATS`. |
| `start_ns` | `__u64` | 8 B | `task->group_leader->start_boottime`; overloaded as cumulative `drops` count when `kind == CAPTURE_STATS`. |
| `parent_start_ns` | `__u64` | 8 B | `real_parent->group_leader->start_boottime` (populated on `EXEC` only). |
| `kind` | `__u32` | 4 B | Enum: `0` (`CAPTURE_STATS`), `1` (`EXEC`), `2` (`CONNECT`), `3` (`CANARY`). |
| `tgid` | `__u32` | 4 B | Process TGID (`bpf_get_current_pid_tgid() >> 32`). Must be non-zero for `EXEC`/`CONNECT` correlation. |
| `parent_tgid` | `__u32` | 4 B | Direct parent TGID (populated on `EXEC` only). |
| `family` | `__u16` | 2 B | `2` (`AF_INET`) or `10` (`AF_INET6`) on `CONNECT`; `0` otherwise. |
| `port` | `__u16` | 2 B | Destination port in host byte order (`bpf_ntohs`) on `CONNECT`. |
| `address` | `__u8[16]` | 16 B | Raw IPv4 bytes in `[0..3]` (zero-padded) or raw IPv6 bytes in `[0..15]`. |
| `image` | `char[32]` | 32 B | NUL-terminated dentry basename of `exe_file`; set to `""` if the NUL-inclusive kernel string read length is `<= 1` (empty/error) or `>= 32` (potentially truncated), yielding 1–30 non-NUL bytes (`1 <= byte_len < 31`). |
| `parent_image` | `char[32]` | 32 B | NUL-terminated dentry basename of `real_parent`'s `exe_file` (on `EXEC`), using the same 1–30 non-NUL byte rule as `image`. |

#### B. Service Profile Schema (`profiles.json`)
Validated by `load_profiles()` in `ids/detector.py`:
```json
{
  "services": {
    "<service_basename>": {
      "check": "ancestry | destinations | both",
      "parents": ["<parent_basename>"],
      "destinations": [["<ip_string>", 39100]]
    }
  }
}
```
* **Constraints:** `services` count `<= 4096`; all image names must be UTF-8 basenames with `1 <= byte_len < 31` (1–30 non-NUL bytes, matching the kernel `char[32]` NUL-terminated buffer constraint) containing no `/` or `\0`; `parents` length `1..64`; `destinations` length `0..64` (must be `>= 1` if `check != "ancestry"`).

#### C. Capture NDJSON Stream & Sealed Case (`capture.jsonl`)
Every line must be `<= 24,000` characters. Record sequence:
1. **Header (line 1):** `{"kind":"session","version":1}`
2. **Body:**
   * `{"kind":"alert","id":"case-<N>","rule":"unexpected_exec"|"fanout"|"canary","distinct"?:8}`
   * `{"kind":"capture_gap","drops":<N>}` (emitted whenever `drops` increases)
   * `{"kind":"case", ...}` (strictly validated by `sanitizeCase()` in `analyst/evidence.mjs`):
     * `id`: `/^case-[1-9][0-9]{0,11}$/` (must match an earlier `fanout` alert ID; no duplicates)
     * `rule`: `"fanout"`, `distinct`: `8` (fixed literal; the window triggers on the exact `CONNECT` event that reaches `THRESHOLD = 8`), `complete`: `boolean`
     * `service`: `null` or `/^img_[0-9a-f]{24}$/`
     * `evidence.profile`: `null` or `{ id: "profile", check: "ancestry"|"destinations"|"both", parents: img[1..64], endpoints: dst[0..64 or 1..64] }`
     * `evidence.ancestry`: `null` or `{ id: "ancestry", chain: img[1..6] }` (`chain[0]` is direct parent)
     * `evidence.destinations`: `{ id: "destinations", endpoints: dst[8..64] }`
3. **Trailer (last line):** `{"kind":"summary","clean":bool,"events":{...},"families":{...},"alerts":{...},"drops":int,"evictions":int,"uncorrelated":int}`

#### D. Semantic Routing & Multi-Verifier Structures (`analyst/semantic-*.mjs`)
* **Catalog (`CATALOG` / `SOURCES`):** 8 fixed verifiers: `lineage`, `network`, `rollout`, `identity`, `backup`, `scheduler`, `calendar`, `approval`, plus sentinel `HOLD = "hold"`.
* **Selector View:** `{ rule: "fanout", distinct: 8, bulletin: string(1..1500), handoff: string(1..1500) }`.
* **Single-Verifier Receipt:** `Map<source, { binding: sha256_hex, conformance: boolean }>`.
* **Multi-Verifier Incident:** `{ binding: string, obligations: string[], receipts: Map<source, { obligation: string|undefined, binding: string, conformance: boolean }>, expectedVerdict: "expected"|"suspicious"|"needs_review" }`.

### 6.2 Key State Machines & Lifecycles

#### A. Per-Process Fan-out Window Lifecycle (`ids/detector.py`)

```mermaid
stateDiagram-v2
    [*] --> Idle: First EXEC or CONNECT for (tgid, start_ns)
    Idle --> Idle: CONNECT (< 8 distinct in 10s sliding window)<br/>[evict entries <= now - 10s]
    Idle --> ActiveWindow: CONNECT reaches 8 distinct endpoints<br/>[emit alert("fanout"); deadline = oldest_ts + 10s;<br/>complete = !late; clear recent]
    ActiveWindow --> ActiveWindow: CONNECT (now < deadline)<br/>[if len < 64: add endpoint;<br/>else if new endpoint: complete = false]<br/>[if late: complete = false]
    ActiveWindow --> PublishedComplete: now >= deadline OR<br/>CAPTURE_STATS watermark >= deadline<br/>[emit case(complete = window.complete && !drops)]
    ActiveWindow --> PublishedIncomplete: EXEC on same (pid, start) OR<br/>LRU eviction (>4096 procs) OR<br/>Detector.finish()<br/>[emit case(complete = false)]
    PublishedComplete --> Idle: process.pending = None
    PublishedIncomplete --> Idle: process.pending = None (or evicted)
```

*How to read this diagram: Each `(tgid, start_ns)` process starts in `Idle`, moves to `ActiveWindow` the moment it hits 8 distinct endpoints within 10 seconds, and publishes a `case` when the 10-second deadline passes—marking it `complete = false` if interrupted by an `EXEC`, LRU eviction, overflow, late timestamp, or capture drop.*

#### B. Structured Triage Agent Protocol State Machine (`analyst/triage.mjs`)

```mermaid
stateDiagram-v2
    [*] --> GateCheck: sanitizeCase(input)
    GateCheck --> Abstained: !incident.complete<br/>(reason: incomplete_capture)
    GateCheck --> TurnLoop: incident.complete == true<br/>(turns=0, requests=[], received={})

    TurnLoop --> Abstained: timeoutMs (30s) exceeded<br/>(reason: timeout)
    TurnLoop --> Abstained: provider/stream error<br/>(reason: provider_failure)
    TurnLoop --> ProtocolCheck: Model emits toolCall(s)

    ProtocolCheck --> Abstained: toolCalls != 1 OR<br/>inspect && (requests>=2 || duplicate || fixed order mismatch) OR<br/>submit && fixed && requests!=2<br/>(block+terminate; reason: protocol_violation)

    ProtocolCheck --> TurnLoop: Valid inspect(source)<br/>[record result; turns < 3]
    ProtocolCheck --> Abstained: Valid inspect but turns >= 3<br/>(reason: protocol_violation / invalid_verdict)

    ProtocolCheck --> VerifyVerdict: Valid submit_verdict(verdict, citations)<br/>[finishTurn -> end]
    VerifyVerdict --> Accepted: citations<=2, unique, all received,<br/>& (insufficient_evidence || classify(cited)==verdict)<br/>(reason: model_verdict)
    VerifyVerdict --> Abstained: Verification failed<br/>(reason: invalid_verdict)

    Accepted --> [*]
    Abstained --> [*]: Verdict = insufficient_evidence, citations = []
```

*How to read this diagram: Every case enters `GateCheck` first—incomplete captures immediately abstain. Complete cases enter a guarded turn loop where any timeout, provider error, tool-budget violation, or failed `classify()` re-check routes straight to `Abstained` (`insufficient_evidence`).*

---

## 7. Functional & Interface Specifications

> **Mental Model:** Use this section as your day-to-day CLI and implementation reference. Every flag, processing rule, timeout, and fail-closed edge case is documented per subsystem.

### 7.1 On-Host eBPF Sensor & Reader (`ids/probes.bpf.c`, `ids/reader.c`)

* **CLI Interface:**
  `build/reader [--drain] [--cgroup ID]`
  * `--drain`: Consumes ring-buffer events and counts telemetry without writing binary frames to `stdout` (used for `probes_only` overhead benchmarking).
  * `--cgroup ID`: Positive base-10 integer cgroup v2 inode ID written to `probes->rodata->scope_cgroup` prior to `probes_bpf__load()`.
* **Core Processing Rules:**
  * `trace_exec`: Filters by `in_scope()`, reserves `EXEC` frame, reads `real_parent->group_leader` TGID/start_boottime and both `image` and `parent_image` basenames.
  * `trace_connect`: Filters by `in_scope()`, reads user `sockaddr` family (`AF_INET=2` or `AF_INET6=10`), re-validates `family` after the full struct read (mitigating user-space TOCTOU between the initial family check and full `sockaddr` copy), converts `port` via `bpf_ntohs()`, submits `CONNECT` frame. Non-IPv4/IPv6 families are silently ignored.
  * `trace_openat`: Filters by `in_scope()`, reads user path string of length `sizeof(CANARY_PATH) + 1`, requires exact byte-for-byte match against `"/run/tracetriage-canary"` (unrolled loop), submits `CANARY` frame.
  * Poll loop: Calls `ring_buffer__poll(ring, 100)`. On idle timeout (`polled == 0`), emits `CAPTURE_STATS` with `CLOCK_MONOTONIC` timestamp as watermark; on any increase in summed per-CPU `dropped`, emits `CAPTURE_STATS` with total `drops`. On `SIGINT`/`SIGTERM`, detaches probes, drains remaining ring-buffer items (`ring_buffer__consume`), reports final loss, and logs JSON `rusage` stats to `stderr`.
* **Edge Cases & Exception Handling:**
  * Invalid CLI flags or non-positive/non-numeric `--cgroup` exit with status `2`.
  * `SIGPIPE` is ignored (`SIG_IGN`); `fwrite`/`fflush` failures return `-EIO` and exit with status `1`.
  * Kernel ring-buffer exhaustion drops the event without blocking and increments `dropped[cpu]` atomically.

### 7.2 Local Detector & Collector (`ids/detector.py`, `ids/collect.py`)

* **CLI Interface:**
  `python3 -m ids.collect [--reader PATH] [--profiles PATH] [--cgroup PATH]`
  * Resolves `--cgroup` directory inode via `stat().st_ino`. Omitting `--profiles` disables `unexpected_exec` while keeping `fanout` and `canary` active.
* **Core Processing Rules (`Detector.feed(frame)`):**
  1. `CAPTURE_STATS`: If `start > self.drops`, updates `self.drops` and emits `capture_gap`; calls `advance(now)` to flush any active windows whose `deadline <= now`.
  2. `CANARY`: Immediately emits `alert("canary")`.
  3. `EXEC`: Flushes any active fan-out window on `(pid, start)` with `complete=False`; clears `recent`; updates `image` and up to 6-level `chain`; if `image` is profiled and `direct_parent` is non-empty and not in `profile.parents`, emits `alert("unexpected_exec")`.
  4. `CONNECT`: Encodes binary endpoint key (`\x04`+4B+2B or `\x06`+16B+2B). If a `pending` window exists, appends up to 64 endpoints (marking `complete=False` on overflow). Otherwise updates 10-second sliding `recent` window; upon reaching `THRESHOLD` (`8`) distinct endpoints (incremented one `CONNECT` at a time, so `len(recent) == 8` at trigger time), emits `alert("fanout", distinct=len(recent))` and opens a `Window` closing at `oldest_ts + 10s`.
* **Edge Cases & Exception Handling:**
  * Events with `pid == 0` or `start == 0` increment `uncorrelated` and are discarded.
  * Unknown `kind` or `family not in {2, 10}` raises `ValueError`.
  * Out-of-order timestamps (`now < process.latest`) clamp `now = process.latest` and mark any active/newly-opened window `complete = False`.
  * On `SIGINT`/`SIGTERM`, forwards `SIGTERM` to `reader` (escalating to `SIGKILL` after 2s timeout), flushes all active windows with `complete=False`, emits `summary`, and exits `0` iff `reader` exited `0`.

### 7.3 Structured Triage & Replay (`analyst/triage.mjs`, `analyst/evidence.mjs`, `analyst/replay.mjs`)

* **CLI & Function Signatures:**
  * CLI: `npm run replay -- --capture FILE [--labels FILE] [--backend scripted|live] [--concurrency 1..8]`
  * `triage(input, mode, backend, { timeoutMs = 30_000 })` where `mode` is in `{"fixed-ancestry", "fixed-destinations", "adaptive"}`.
  * `replay(capture, labels, backend, concurrency = 1)` evaluates all 5 arms (`rules`, `fixed-ancestry`, `fixed-destinations`, `policy-router`, `adaptive`).
* **Core Processing Rules:**
  * `parseCapture()` invalidates (`complete = false`) every case in the capture if `summary.clean !== true`, `summary.drops !== 0`, `summary.uncorrelated !== 0`, or any `capture_gap` record exists.
  * `classify(records)` evaluates required sources derived from `profile.check`:
    * `ancestry`: `profile.parents.includes(ancestry.chain[0])`
    * `destinations`: `destinations.endpoints.every(ep => profile.endpoints.includes(ep))`
    * Any failing required check → `suspicious` (`["profile", failingSource]`); all required checks present and passing → `expected` (`["profile", ...required]`); otherwise → `insufficient_evidence` (`[]`).
  * `liveBackend(env)` requires `TRIAGE_MODEL` and `TRIAGE_BASE_URL` (HTTPS, or HTTP only on `localhost`/`127.0.0.1`/`[::1]`, with no embedded URL credentials; `TRIAGE_API_KEY` required for non-loopback) and invokes OpenAI-compatible completions with `temperature: 0, maxTokens: 768`.
* **Edge Cases & Exception Handling:**
  * Malformed capture records, line lengths `> 24,000`, unlinked/duplicate cases, alert count mismatches, or partial label files throw synchronously before replay begins.
  * Agent timeouts, provider errors, schema/protocol violations, or failed `verifyVerdict` checks never throw out of `triage()`; all resolve to `{ verdict: "insufficient_evidence", citations: [], reason: <failure_code> }`.

### 7.4 Semantic & Multi-Verifier Routing (`analyst/semantic-replay.mjs`, `analyst/semantic-multi-replay.mjs`)

* **CLI Interfaces:**
  * Single-verifier: `node analyst/semantic-replay.mjs [--split dev|test] [--capture FILE] [--live] [--concurrency 1..8]`
  * Multi-verifier: `npm run semantic:multi -- [--live]`
* **Core Processing Rules:**
  * **Single-Verifier (`runSemantic`):** Calibrates `calibratePolicy(dev)` via leave-one-family-out CV across 48 hyperparameter combinations (`char` in `{true, false}`, `method` in `{hybrid, nearest, lexical}`, `reviewPattern` in `{true, false}`, `margin` in `{0, 0.005, 0.015, 0.035}`). Runs `rules`, `fixed`, `lexical-policy`, optional `pi-semantic`, and `oracle` over deduplicated `(bulletin, handoff)` views. Verifies each packet via `verifyReceipt(packet, selection)`: returns `expected`/`suspicious` only if `record.binding === packet.binding`, else `insufficient_evidence`. Computes paired family-cluster bootstrap 95% CI (10,000 draws, deterministic LCG seed `5730`) comparing `pi-semantic` vs `lexical-policy`.
  * **Multi-Verifier (`runMultiSemantic`):** Runs `all_sources` (all 8 verifiers) and optional `pi` (`chooseSourcesWithPi`) over 32 authored handoffs (24 resolvable with 2 receipt variants each + 8 insufficient-info = 56 incidents). `verifyMultiReceipt(incident, sources)` ignores unbound or non-obligation receipts, returns `suspicious` on any bound failing obligation, returns `expected` iff every obligation in `incident.obligations` passes, and otherwise returns `needs_review`.
* **Edge Cases & Exception Handling:**
  * Live `test` (holdout) runs in `semantic-replay.mjs` refuse to execute without `--capture`; attached captures must be complete and contain exactly `families.length * 9` complete fan-out cases (e.g., 144 for the 16-family holdout).
  * `chooseWithPi` / `chooseSourcesWithPi` reject views with missing/empty/overlong (`> 1,500` chars) `bulletin` or `handoff` (`reason: "invalid_context"`), block multi-tool or multi-turn calls, and fall back to `HOLD` (single) or `[]` (multi) on timeout/error.

### 7.5 Verification, Calibration & Benchmarking (`ids/preflight.py`, `ids/experiment.py`, `ids/corpus_capture.py`)

* **CLI Interfaces:**
  * `python3 -m ids.preflight [--build PATH]`
  * `python3 -m ids.experiment --output DIR [--build PATH] [--cgroup-root PATH] [--rounds 1..30] [--iterations 1..1000] [--functional-only]`
  * `python3 -m ids.corpus_capture --output DIR [--build PATH] [--cgroup-root PATH] [--cases 1..512]`
* **Core Processing Rules:**
  * `experiment.py` creates a fresh temporary cgroup v2 directory, calibrates `profiles.json` from 2 routine runs per service (`tt-ancestry`, `tt-destinations`), freezes `profiles.json` (`chmod 0o400`), runs 10 shuffled/fixed functional trials (verifying exact alert sequence, 8 complete fan-out cases, IPv4/IPv6 counts, and zero drops), and benchmarks `off`, `probes_only`, and `full` in rotated round order.
* **Edge Cases & Exception Handling:**
  * `experiment.py` refuses to run if `/run/tracetriage-canary` already exists (`os.path.lexists`), or if `--output` already exists (`exist_ok=False`).
  * Sensor startup enforces an 8-second `READY` handshake timeout; any non-zero exit, drop, or telemetry count mismatch aborts with `RuntimeError`.

---

## 8. Runtime Prerequisites & Build Toolchain

> **Mental Model:** Because the two tiers run on different machines, their dependencies are intentionally decoupled. You only need Linux eBPF tools on the monitored host, and you only need Node.js + Pi packages on the off-host analyst machine.

### 8.1 On-Host Environment (Sensor & Detector)

* **OS & Kernel:** Linux with `BPF_MAP_TYPE_RINGBUF` support (Linux >= 5.8), readable kernel BTF (`/sys/kernel/btf/vmlinux`), readable tracefs (`/sys/kernel/tracing` or `/sys/kernel/debug/tracing`) exposing `events/{sched/sched_process_exec,syscalls/sys_enter_connect,syscalls/sys_enter_openat}/id`, and a writable cgroup v2 mount at `/sys/fs/cgroup` (verified via `cgroup.controllers` and non-`ST_RDONLY` mount flags).
* **Privileges:** Root (`euid == 0`) is required by `ids/preflight.py` for scoped capture and cgroup v2 setup (standalone `build/reader` execution requires equivalent BPF/perfmon capabilities, plus `CAP_SYS_RESOURCE` on kernels < 5.11).
* **Build Toolchain (`Makefile`):** `clang` (`-target bpf`), `bpftool` (`gen skeleton` to generate `build/probes.skel.h`), a C compiler (`cc`), multiarch system headers (`/usr/include/$(MULTIARCH)`), and `libbpf` development headers/link library (`-lbpf`). Running `make` compiles `build/reader` and `build/workload` with `-O2 -g -Wall -Wextra -Werror`.
* **Runtime:** Python >= 3.10 (standard library only), loadable shared library `libbpf.so.1`, and executable `build/reader` (plus `build/workload` for validation/benchmarking).

### 8.2 Off-Host Environment (Analyst & Triage)

* **Runtime:** Node.js >= 22.19.0 with ESM (`"type": "module"`).
* **Pinned Dependencies (`package.json`):** `@earendil-works/pi-agent-core@1.6.0`, `@earendil-works/pi-ai@1.6.0`, and `@earendil-works/pi-schema@1.6.0`.
* **Live Backend Configuration:** Requires `TRIAGE_MODEL`, `TRIAGE_BASE_URL` (HTTPS, or HTTP restricted to loopback), and `TRIAGE_API_KEY` (mandatory for non-loopback endpoints).
* **Verification & Test Suite:** `make test` runs both `python3 -m unittest discover -s tests -v` and `npm test` (`node --test tests/*.test.mjs`).