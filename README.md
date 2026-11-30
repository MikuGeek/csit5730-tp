# TraceTriage

**Overview.** TraceTriage is an eBPF-based host intrusion detection and alert-triage system built for a 1 GiB Linux server. A lightweight sensor runs on the server to watch system activity and raise immediate local warnings; an optional off-host analyst stage decides which ambiguous alerts are authorized maintenance and which are suspicious.

---

## 1. Two-Host Boundary

```text
[ Debian VPS (1 GiB) ] ──(one-way pseudonymized alerts)──▶ [ Analyst Machine ]
  • Kernel monitoring                                        • Policy routing
  • Immediate local warnings                                 • Receipt verification
  • Zero LLM / network dependency                            • Human review fallback
```

- **Server (VPS):** Captures kernel events, emits immediate warnings, and works even when the analyst machine is offline.
- **Analyst Machine:** Receives anonymized incident snapshots for ambiguous alerts, checks authorization records, and leaves unclear cases for human review.

---

## 2. Three Monitored Anomalies

| Anomaly | Trigger | Handling |
| --- | --- | --- |
| **Unexpected process** | A known service starts from an unapproved parent program | Immediate local alert |
| **Canary access** | Any process attempts to open a reserved decoy file | Immediate local alert |
| **Network fan-out** | One process contacts 8+ distinct addresses within 10 seconds | Local alert + off-host triage |

Unexpected process launches and canary touches are high-confidence signals reported directly without triage. Network fan-out is ambiguous on its own because approved jobs (deployments, backups, migrations) can match the exact same connection count as unauthorized scanning.

---

## 3. Alert Triage Logic Chain

When a fan-out alert enters triage, the right decision method depends on how the authorization policy is stored:

```text
Fan-out Alert
  │
  ├──▶ Policy is structured (machine-readable rule field)
  │      └─ Method 1: Deterministic check against allow-lists (< 1 ms)
  │
  └──▶ Policy is prose (change bulletin + operator handoff)
         ├─ Method 2a: Keyword / similarity matching ──▶ Fails on negation & canceled plans
         └─ Method 2b: Pi agent (LLM) selects required verifier(s)
                ├─ 2b.1 Pick one verifier (or hold)
                └─ 2b.2 Pick all required verifiers (0–3 checks)
                       │
                       ▼
                Deterministic host code verifies bound receipts
                  ├─ All required checks pass  ──▶ Expected
                  ├─ Any required check fails  ──▶ Suspicious
                  └─ Missing / unbound / unclear ──▶ Human review
```

1. **Structured Policy (Method 1):** When a service profile names the deciding check (parent process or allowed destinations), plain rules match an LLM's accuracy at a fraction of the latency. An LLM adds cost with no gain.
2. **Prose Policy (Method 2):** Real change bulletins often branch on conditions ("normal release vs. emergency override"), and operator handoffs contain negations, superseded plans, or unconfirmed outcomes.
   - **Keyword matching (2a)** scores word overlap and gets misled by negated phrases (e.g., *"the override was not used"*).
   - **Pi agent (2b)** reads the bulletin and handoff, chooses which verification record(s) apply (or holds when facts are missing), and hands the choice back to host code.
3. **Code Keeps the Final Say:** The model never clears an alert on its own. Deterministic host code checks that each returned receipt binds to the current incident and conforms to policy; invalid choices, missing proofs, or model timeouts always route to human review.

---

## 4. Measured Summary

| Stage | Setup | Key Outcome |
| --- | --- | --- |
| **Host IDS** | 1 GiB Debian VPS, loopback workload | 3/3 anomaly classes caught · 0 dropped events · +22% workload P95 latency |
| **Method 1 (Structured)** | 8 real VPS fan-out alerts (4 routine, 4 anomalous) | Deterministic rules & Pi both: 4/4 caught, 0 false alarms (<1 ms vs 8.8 s) |
| **Method 2a (Similarity)** | 80 unseen handoffs across 16 scenario families | 57.5% (46/80) correct source selection · 31/64 routine alerts left open |
| **Method 2b.1 (Pi, pick 1)** | Same 80 unseen handoffs (144 bound incidents) | 85.0% (DeepSeek V4.1 Flash) · 100% (GPT-6.2 Sol) · 0 missed anomalies |
| **Method 2b.2 (Pi, pick N)** | 32 handoffs needing 0–3 checks (56 incidents) | 0/32 required checks missed · 1.91 vs 8 checks/case · 56/56 valid verdicts |

*Scope note:* On-host checks used controlled loopback traffic; prose bulletins, handoffs, and verifier receipts are synthetic fixtures designed to test conditional grounding.

---

## 5. Technical Documentation (Layer 2)

- **Architecture & Logic:** [TECH.md](./TECH.md) — kernel probes, detector state machine, triage constraints, semantic routing, and receipt verification.
- **Environment & Operations:** [ENVIRONMENT.md](./ENVIRONMENT.md) — toolchain setup, Debian bundle build, VPS deployment, and replay commands.
- **VPS & Method 1 Evaluation:** [EVALUATION.md](./EVALUATION.md) — detection coverage, structured-profile replay, and host overhead benchmarks.
- **Semantic Routing Evaluation:** [SEMANTIC-EVALUATION.md](./SEMANTIC-EVALUATION.md) — single-verifier and multi-verifier protocols and held-out metrics.
- **Project Outline & Assignment:** [OUTLINE.md](./OUTLINE.md) · [PROJECT.md](./PROJECT.md).
- **Presentation:** [Pre-Alpha PDF](./slides/exports/tracetriage-pre-alpha.pdf) · [Touying source](./slides/main.typ) · [Speaker guide](./slides/talk.md).
