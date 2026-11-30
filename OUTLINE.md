# Project Outline & Deliverables

- **Course topic:** [Suggestion 2: eBPF-based Intrusion Detection System](./PROJECT.md#suggestion-2-ebpf-based-intrusion-detection-system).
- **Research question:** When two processes trigger the same IDS rule, can an agent choose the evidence that separates authorized activity from an anomaly at matched recall against fixed rules?

---

## 1. Planned Scope

1. **Detection (3 rules):**
   - `unexpected_exec`: `sched_process_exec` parent–child pair absent from service baseline.
   - `fanout`: 8+ distinct IPv4/IPv6 destination `(addr, port)` pairs per process within 10 s on `sys_enter_connect`.
   - `canary`: exact absolute decoy path open on `sys_enter_openat`; local-only alert, never suppressed by triage.
2. **Host Separation:**
   - **Debian VPS (1 GiB):** CO-RE probes + C ring reader + Python detector emit local alerts and bounded pseudonymized incident windows. Zero Node.js or model dependencies on-host.
   - **Analyst machine:** Replays exported windows through deterministic policies and bounded Pi state machines (`candidate -> evidence request -> observation -> verdict` / receipt gate).
3. **Evaluation Criteria:**
   - **Course metrics:** event types captured, anomaly classes detected (`3/3`), workload overhead (`off` vs `probes_only` vs `full`: CPU, peak RSS, BPF map memory, P95 latency, ring drops).
   - **Triage metrics:** false-alert retention at matched recall, explicit anomaly flags, abstentions, reads per case, and decision latency.

---

## 2. Milestones

- **M1:** Load eBPF probes and demonstrate a local `canary` alert with the analyst machine disconnected.
- **M2:** Add process-lifetime correlation, 10 s fan-out counters, and labeled fixtures; establish rules-only baseline.
- **M3:** Implement bounded Pi triage and semantic routing; compare fixed rules, calibrated lexical routing, and adaptive Pi selection.
- **Submission:** Probe + reader + detector sources, analyst triage & semantic evaluation harness, reproducible Nix/Podman build, and course presentation ([slides/main.typ](./slides/main.typ)).
