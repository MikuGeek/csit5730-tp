# Semantic Evidence Selection Evaluation

Evaluates Method 2 (prose-driven evidence selection) when no structured `profile.check` field exists. A standing change bulletin and operator handoff determine which verifier(s) from an 8-source catalog must be checked.

---

## 1. Task & Verifier Catalog

Eight independent verification sources ([`analyst/semantic-data.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/semantic-data.mjs)):
`lineage` (parent exec), `network` (peer ownership), `rollout` (deployed revision), `identity` (service credential), `backup` (recovery snapshot), `scheduler` (queue reservation), `calendar` (effective window), `approval` (delegated sign-off).

Selectors choose which verifier(s) to query—or hold for review—rather than guessing `"expected"` or `"suspicious"` from prose. Host receipt code performs all final verdict checks.

---

## 2. Single-Verifier Experiment (Method 2a vs 2b.1)

### Protocol ([`analyst/semantic-replay.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/semantic-replay.mjs))
- **Splits:** 8 development families (40 unique views) for calibration; 16 disjoint held-out families (80 unique views; holdout fingerprint `54056c73bcf77690a306d082a56db0698b1b27a600c894bac9f98bcb4be22362`).
- **Incidents:** 64 unambiguous views pair each view with two receipts under identical text (one conforming -> `expected`, one non-conforming -> `suspicious`); 16 ambiguous views carry no bound receipt (`needs_review`). Total: **144 incidents**, each bound to one of 144 real VPS fan-out captures (`288` execs, `1,152` connects: `576` IPv4 / `576` IPv6, `0` drops).
- **Budget & gate:** 1 read spent on handoff + at most 1 verifier read. Unbound/missing receipts, `hold`, or provider failures leave the alert under review (failures do not earn `hold` credit).
- **Baselines:** raw IDS rules (`rules`), most-frequent dev source (`fixed`), calibrated TF-IDF/clause/negation router (`lexical-policy`), and ground-truth `oracle`.
- **Statistical test:** paired comparison on the 80 unique views with 10,000-draw family-level bootstrap (resampling families, not individual paraphrases).

### Held-Out Results (80 Views / 144 Incidents)

| Router | Correct Selection | Routine Retained | Explicit Anomalies | Ambiguous Held (`no read`) | Selection P95 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `rules` (IDS only) | — | 64/64 | 64/64 | — | — |
| `fixed` source | 8/80 | 56/64 | 8/64 | 0/16 | <1 ms |
| `lexical-policy` (2a) | 46/80 (57.5%) | 31/64 | 33/64 | 13/16 | 0.69 ms |
| Pi + DeepSeek V4.1 Flash (2b.1) | 68/80 (85.0%) | 8/64 | 56/64 | 12/16 | 3.43 s |
| Pi + GPT-6.2 Sol (rerun) | 80/80 (100%) | 0/64 | 64/64 | 16/16 | 4.70 s |
| `oracle` | 80/80 | 0/64 | 64/64 | 16/16 | — |

- **DeepSeek V4.1 Flash vs `lexical-policy`:** **+27.5 percentage points** (`27` model-only wins, `5` policy-only wins; 95% family bootstrap `+16.25` to `+37.5` pp). Routine alerts requiring human review dropped 74% (`31 -> 8`), while explicit anomaly flags rose (`33 -> 56`). Queried a verifier unnecessarily on 4/16 ambiguous views vs 3/16 for `lexical-policy`; receipt checks kept all 16 under review. Zero provider or timeout errors (concurrency 8).
- **GPT-6.2 Sol rerun (same 80 held-out views):** **+42.5 percentage points** over `lexical-policy` (95% family bootstrap `+37.5` to `+47.5` pp), `80/80` exact selection, `16/16` ambiguous held without a read, zero failures. Reflects a second model on the identical fixture set, not independent external data.

---

## 3. Multi-Verifier Handoff Experiment (Method 2b.2)

### Protocol ([`analyst/semantic-multi-data.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/semantic-multi-data.mjs), [`analyst/semantic-multi-replay.mjs`](file:///Users/miku/agentbase/csit5730/csit5730-tp/analyst/semantic-multi-replay.mjs))
- **Corpus:** 32 authored handoffs on the analyst machine: 12 single-check, 12 compound (2–3 required checks), and 8 insufficient-information (`0` established checks). Each resolvable handoff spawns `expected` and `suspicious` receipt variants under identical prompt text; total **56 incidents**.
- **Comparison:** `all_sources` control (queries all 8 verifiers per handoff) vs Pi (`choose_sources` returning a subset of `SOURCES` or `[]`).
- **Verification (`verifyMultiReceipt`):** every required obligation must receive a bound, conforming receipt for `expected`; any bound failing receipt yields `suspicious`; missing obligations or unestablished requirements route to `needs_review`.

### Results (DeepSeek V4 Pro, thinking disabled)

| Arm | Exact Set Matches | Missing Checks | Extra Checks | Mean Checks/Handoff | Verdict Accuracy | Explicit Suspicious |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `all_sources` | 0/32 | 0 | 216 | 8.00 | 56/56 | 24/24 |
| Pi (`deepseek-v4-pro`) | 17/32 | 0 | 21 (across 15 handoffs) | 1.91 | 56/56 | 24/24 |

- Pi exact matches by slice: `5/12` single-check, `8/12` compound, `4/8` insufficient-info.
- Pi never missed a required check (`0/32`). Over-selection (`21` extra checks) increased read count without compromising safety: receipt binding sent all `8/8` insufficient-info cases to review even when Pi emitted tool selections on 4 of them.

---

## 4. Scope & Reproduce

- **Synthetic fixtures:** VPS fan-out captures are real kernel telemetry; bulletins, handoffs, receipt bindings, and ground-truth labels are controlled analyst-side fixtures testing conditional language grounding.
- **Boundary:** Does not establish production incident distributions, prompt-injection resistance, or real external API integrations. When policy can be structured upfront, deterministic routing eliminates natural-language ambiguity.
- **Commands:** See [ENVIRONMENT.md](./ENVIRONMENT.md#4-analyst-replay-and-live-inference). Use `--split dev` for prompt/integration checks without touching the held-out set.
