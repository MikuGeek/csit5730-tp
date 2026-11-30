# TraceTriage Technical Specification

Condensed logic reference for the eBPF sensor, local detector, structured triage, semantic evidence selectors, and verification gates.

---

## 1. Kernel Sensor & Ring Reader

**Files:** [`ids/event.h`](file:///Users/miku/agentbase/csit5730/csit5730-tp/ids/event.h), [`ids/probes.bpf.c`](file:///Users/miku/agentbase/csit5730/csit5730-tp/ids/probes.bpf.c), [`ids/reader.c`](file:///Users/miku/agentbase/csit5730/csit5730-tp/ids/reader.c)

### Wire & Map Layout
- Fixed 120-byte `struct event`: `time_ns`, `start_ns`, `parent_start_ns` (u64), `kind`, `tgid`, `parent_tgid` (u32), `family`, `port` (u16), `address[16]`, `image[32]`, `parent_image[32]`.
- `events`: 1 MiB `BPF_MAP_TYPE_RINGBUF` (`RING_BYTES = 1 << 20`).
- `dropped`: 1-entry `BPF_MAP_TYPE_PERCPU_ARRAY` (`u64`) counting failed ring reservations.
- `scope_cgroup`: read-only volatile `u64` injected before load; `in_scope()` passes when `scope_cgroup == 0` or `bpf_get_current_cgroup_id() == scope_cgroup`.

### Probe Logic
1. `tp/sched/sched_process_exec` (`trace_exec`): resolves `real_parent->group_leader`, reads executable basenames (`mm->exe_file->f_path.dentry->d_name.name`, max 31 bytes; clears `name[0]` on empty or truncated read), emits `EXEC`.
2. `tp/syscalls/sys_enter_connect` (`trace_connect`): reads `sockaddr` from userspace `args[1]`/`args[2]`. Filters to `AF_INET` (2) and `AF_INET6` (10), converts port via `bpf_ntohs`, emits `CONNECT`.
3. `tp/syscalls/sys_enter_openat` (`trace_openat`): reads userspace path string `args[1]`, performs exact byte comparison against `/run/tracetriage-canary` (`CANARY_PATH`), emits `CANARY`.

### Reader Loop
- Loads CO-RE skeleton, writes `READY` to stderr, polls `events` every 100 ms (`ring_buffer__poll`).
- `--drain`: reads and counts ring events without writing binary frames to stdout (benchmark control).
- Idle polls (`polled == 0`) or drop-count increases emit a `CAPTURE_STATS` frame carrying cumulative per-CPU drops (`start_ns`) and monotonic timestamp watermark (`time_ns`) so idle windows can expire.
- On `SIGINT`/`SIGTERM`: detaches probes, drains remaining ring entries (`ring_buffer__consume`), flushes final drop stats, and prints JSON resource usage (`reader_cpu_ms`, `reader_peak_rss_kib`, counts, `drops`, `bpf_map_payload_bytes`) to stderr.

---

## 2. Local Detector & Pseudonymization

**Files:** [`ids/detector.py`](file:///Users/miku/agentbase/csit5730/csit5730-tp/ids/detector.py), [`ids/collect.py`](file:///Users/miku/agentbase/csit5730/csit5730-tp/ids/collect.py)

`collect.py` emits `{"kind":"session","version":1}`, streams 120-byte `WIRE` records into `Detector.feed()`, and calls `Detector.finish(clean)` on exit to emit the final `summary` NDJSON record.

### State & Limits
- `WINDOW_NS = 10_000_000_000` (10 s), `THRESHOLD = 8` distinct endpoints, `MAX_PROCESSES = 4096`, `MAX_ENDPOINTS = 64`.
- Processes are keyed by `(tgid, start_ns)` in an LRU `OrderedDict`. Capacity overflow evicts the least-recently-used entry and flushes any pending window with `complete = False`.

### Event Transitions
- `CAPTURE_STATS`: updates `drops`; emits `capture_gap` on increase; calls `advance(watermark)` to publish any active window whose `deadline <= watermark`.
- `CANARY`: increments counter and emits `alert` (`rule: "canary"`) immediately. Never exported as a triage case.
- `EXEC`:
  - Closes any pending fan-out window on the process with `complete = False` and clears `recent`.
  - Resolves ancestry chain (up to 6 basenames: direct parent plus up to 5 cached ancestors if `(ppid, parent_start)` exists in cache with matching `image`).
  - If a profile exists for `image` and `direct_parent` is non-empty and absent from `profile.parents`, emits `alert` (`rule: "unexpected_exec"`).
- `CONNECT`:
  - Encodes `endpoint = version_byte + packed_ip + be_port`.
  - If a fan-out `Window` is already open: inserts up to 64 endpoints; any distinct endpoint beyond 64 sets `window.complete = False`.
  - Otherwise: evicts `recent` entries with `ts <= now - WINDOW_NS`, records `(endpoint, now)`. When `len(recent) >= 8`, emits `alert` (`rule: "fanout"`, `distinct: 8`), opens `Window` with `deadline = oldest_ts + WINDOW_NS`, and clears `recent`.

### Pseudonymization & Completeness
- `token(prefix, value)` computes keyed `blake2s` (32-byte per-session random salt, 12-byte digest) returning `img_<24hex>` or `dst_<24hex>`. Raw names and IPs never leave the host.
- `case.complete` is `True` only when: zero ring drops occurred, timestamps were monotonic for that process, distinct endpoints stayed `<= 64`, no eviction or `EXEC` interrupted the window, and the reader exited cleanly before `finish()`.

---

## 3. Method 1: Structured-Profile Triage

**Files:** [`analyst/evidence.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/evidence.mjs), [`analyst/triage.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/triage.mjs), [`analyst/replay.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/replay.mjs)

### Capture Validation
- `parseCapture()` enforces: `session` v1 header, `summary` footer, line size `<= 24,000` bytes, unique `case-N` alert IDs, exact alert-to-summary count match, and 1:1 `fanout` alert-to-case parity.
- Any `capture_gap`, `drops != 0`, `uncorrelated != 0`, or `clean !== true` forces `complete = false` on all parsed cases.
- `sanitizeCase()` validates field types and regexes (`case-N`, `img_<24hex>`, `dst_<24hex>`, chain length 1–6, endpoints length 8–64).

### Classification & Verification Gate
- `requiredSources(profile)` maps `profile.check`: `"ancestry" -> ["ancestry"]`, `"destinations" -> ["destinations"]`, `"both" -> ["ancestry", "destinations"]`.
- `classify(records)`:
  - `ancestry`: passes iff `profile.parents.includes(ancestry.chain[0])`.
  - `destinations`: passes iff every endpoint in `destinations.endpoints` is in `profile.endpoints`.
  - Any failing required source -> `suspicious`; all required sources present and passing -> `expected`; otherwise -> `insufficient_evidence`.
- `verifyVerdict()` rejects citations exceeding 2 items, duplicate or unread IDs, or any non-abstaining verdict that disagrees with `classify(cited_records)`.

### Replay Arms
| Arm | Evidence Selection | Termination |
| --- | --- | --- |
| `rules` | None (0 reads) | Immediate `suspicious` |
| `fixed-ancestry` | Mandatory `profile` then `ancestry` | `classify()` after 2 reads |
| `fixed-destinations` | Mandatory `profile` then `destinations` | `classify()` after 2 reads |
| `policy-router` | Deterministic `["profile", ...requiredSources].slice(0, 2)` | `classify()` |
| `adaptive` | Pi agent (`inspect` + `submit_verdict`), max 2 reads, max 3 turns, 30 s timeout | Verified verdict or `insufficient_evidence` |

Incomplete captures, timeouts, provider errors, protocol violations (e.g., >1 tool call per turn or duplicate `inspect`), and invalid verdicts all resolve to `insufficient_evidence` (human review).

---

## 4. Method 2a: Calibrated Semantic Policy

**Files:** [`analyst/semantic-policy.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/semantic-policy.mjs)

Routes prose `(bulletin, handoff)` pairs to one of 8 verifiers or `hold` without an LLM:
1. **Tokenization & TF-IDF:** lowercases alpha tokens, drops stopwords, strips `(ing|ed|es|s)$`, builds unit-normalized TF-IDF vectors over unigrams (`1.0`), bigrams (`0.7`), and optional 3-char padded grams (`0.3`). Prototypes concatenate `CATALOG[source]` and domain `VOCABULARY[source]`.
2. **Negation & Clause Scoring:** filters handoff words preceded within 3 tokens by a `NEGATION` word (`no`, `not`, `never`, `without`, `cancel`, `reject`, `abandon`, `withdraw`, `discard`, etc.) to form `affirmative`. Splits bulletin on punctuation and conditional keywords (`if|when|instead|otherwise`).
   - `lexical = 0.35 * sim(affirmative, proto) + 0.15 * sim(bulletin, proto) + 0.5 * max_clause(sim(clause, proto) * (0.2 + 0.8 * sim(clause, affirmative)))`.
   - `nearest` = mean of top-2 dev-family similarities (`0.25 * sim(bulletin, row.bulletin) + 0.75 * sim(handoff, row.handoff)`).
   - `hybrid = 0.7 * lexical + 0.3 * nearest`.
3. **Abstention & Calibration:** optional `REVIEW` regex forces `hold`; otherwise returns top source iff `best - second >= margin`. Leave-one-family-out cross-validation over 8 dev families selects `{char, method, reviewPattern, margin}`.

---

## 5. Method 2b: Pi Semantic Selectors & Receipt Verification

**Files:** [`analyst/semantic-selector.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/semantic-selector.mjs), [`analyst/semantic-data.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/semantic-data.mjs), [`analyst/semantic-multi-data.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/semantic-multi-data.mjs)

### Verifier Catalog
Eight independent sources: `lineage` (parent execs), `network` (peer ownership), `rollout` (deployment revision), `identity` (credential/principal), `backup` (recovery snapshot), `scheduler` (queue reservation), `calendar` (effective window), `approval` (delegated sign-off).

### Single-Verifier Mode (`chooseWithPi`)
- **Agent contract:** 1 turn, 1 `choose_source` tool call returning `source in SOURCES ∪ {"hold"}`. Input validated (`rule === "fanout"`, `distinct === 8`, texts `1–1500` chars). Timeout (30 s), provider failure, or invalid call returns `hold` (`FAILED` reason; not credited as a correct `hold` decision).
- **Receipt gate (`verifyReceipt`):** checks `selection in SOURCES`, `receipt.binding === packet.binding`, and boolean `receipt.conformance`:
  - Bound + `conformance === true` -> `expected`.
  - Bound + `conformance === false` -> `suspicious`.
  - `hold`, missing, or unbound receipt -> `insufficient_evidence`.

### Multi-Verifier Mode (`chooseSourcesWithPi`)
- **Agent contract:** 1 turn, 1 `choose_sources` tool call returning a unique array of `SOURCES` (`[]` requests review). Control baseline (`all_sources`) selects all 8 sources.
- **Receipt gate (`verifyMultiReceipt`):** evaluates selected sources against `incident.obligations` and `incident.binding`:
  - Zero obligations -> `needs_review`.
  - Any selected source with valid `binding` and matching `obligation` having `conformance === false` -> `suspicious`.
  - All required obligations satisfied by bound conforming receipts -> `expected`.
  - Any required obligation unsatisfied -> `needs_review`.
- Selecting unnecessary extra sources increases read count without bypassing binding or conformance checks.

---

## 6. Security & Scope Invariants

- **Unidirectional export:** VPS captures and pseudonymizes cases locally; no SSH key, node runtime, or model API exists on the VPS.
- **Local-only alerts:** `unexpected_exec` and `canary` never enter Pi; local alerts persist regardless of analyst availability.
- **Blind spots:** Kernel probes observe successful `exec` and `connect`/`openat` syscall entries within `scope_cgroup` only; connection outcomes, file contents, relative paths, and processes outside the cgroup are out of scope. Basename matching is a heuristic, not binary signature verification.
