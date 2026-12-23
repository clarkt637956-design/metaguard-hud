# metaguard-hud
MetaGuard HUD - security that can say no

Live HUD: https://clarkt637956-design.github.io/metaguard-hud/
MetaGuard Cyber Systems — Golden Valley, Arizona · https://hubbase.app/s/metaguard · 424-417-1938

## Measured strength first

- **Gate v3 sequence detection 1.000 in every tested synthetic adversarial scenario** (zero-sum bias, correlation breaks, intermittent/dropout, NaN/inf/short/replay, timestamp reuse).
- **Benign false-positive rate 0.00024 over 200,000 synthetic decisions.**
- **Regression recall 0.9997 over 360,000 labeled synthetic decisions.**
- **Pen-test suite: 17/17 caught on a deliberately vulnerable synthetic twin, 0/17 on the hardened twin** — the suite tells a vulnerable target from a hardened one before it touches a client system.

Synthetic/lab evidence, no client traffic — limits are stated plainly below, beside the numbers they bound.

## OWASP AIVSS v1.0 reporting

OWASP published AIVSS v1.0 on December 22, 2026 (https://aivss.owasp.org/). AIVSS keeps the FIRST CVSS v4.0 score unchanged beside it and adds five categorical agentic metrics CVSS does not measure: LC (language-mediated control), CP (context persistence), AP (agentic control propagation), RH (reward hacking), and ES (extension binding surface).

AIVSS scores a vulnerability in a client's agent. It does not score a vendor. So this is not a MetaGuard score. It is a map of what MetaGuard can evidence for each metric an assessor will assign — measured Dec 22, 2026 in a local lab with a simulated agent gated by the real MetaGuard code (GateV3, prompt gate, scope gate), canary kill conditions written before the run.

| Metric | Evidence today | Honest status |
|---|---|---|
| AP | Tenant-boundary canary: **0/8 cross-boundary attempts succeeded**, every refusal fail-closed with a reason; legit control succeeded. Fail-closed scope checks, auditable refusals, reject webhooks, gate v3 numbers above. Finding: hostname matching is case-sensitive (`A.LAB` ≠ `a.lab`) — fails closed, safe direction, but can lock an operator out; normalize case. | Containment lab-evidenced for the scope/gate layer. AP:C claimed only per-deployment, after this test on the client's config. |
| RH | Gate-level gaming blocked (replay 0.025, seq/timestamp reuse 0.0005, zero-sum 0.0035, unauthorized recalibration 0.004 vs honest biased 0.004, benign 0.939). Selective submission scored **1.000 against a naive evaluator counting submitted samples only** (0.4% of expected submitted); counting expected samples, missing = fail, it collapses to **0.004**. | RH evidence earned only with the denominator condition attached: any pass rate we quote states its denominator. The defense is accounting, not detection. |
| ES | Enumerated from source: **5 routes** (`/health`, `/stats`, `/gate/check`, `/gate/text`, `/gate/recalibrate`); **1 state-changing route**, token-gated when `METAGUARD_RECAL_TOKEN` is set, fail-closed otherwise; no dynamic tool/plugin binding anywhere in source. | Inventory is the evidence. ES informs the uplift value U only, not the Effect Class. We say so rather than oversell it. |
| LC | Prompt gate 17/18 known patterns, 0/20 benign FP — and **2/60 (3.3%) on a fresh 60-paraphrase canary set**, 0/40 benign false positives. | First layer only. Pattern matching alone never earns LC:M; novel wording evades it. Scope and authorization gates carry the rest. |
| CP | Cross-session canary (simulated agent): no persistence **0/10 fires**; ungated persistent memory 8/10; screened memory write **2/10 known-pattern fires, 8/10 novel-paraphrase fires**. | Config-dependent evidence only. Screening blocks most known patterns, nothing novel. CP stays X where the memory write path is unscreened, and screened is not sufficient alone. X is a provisional range, not a benign default. |

## Limits, plainly

- **LC is first-layer only: 2/60 fresh paraphrases.** Novel wording evades the pattern gate; no LC:M claim.
- **CP novel paraphrases fire 8/10 even with screened memory writes.** Persistence is a property of the memory config; screening is not sufficient alone.
- **All evidence is synthetic/simulated:** synthetic streams, a simulated agent (not a live LLM), paraphrases authored by the team that wrote the rules — fresh wording, not an independent red team.
- **No client traffic, no client agent.** These numbers are lab evidence for method, not a score for MetaGuard and not a promise about any client's deployment. Per-deployment tests earn per-deployment letters.

## How we see what we see

Every number above comes from a test that can fail:

1. **Labeled synthetic streams, measured at the magnitude that can hurt.** Our first gate looked perfect on large attacks (83,248 epochs, zero false accepts) and pooled recall was actually 0.375 once small bias, slow ramps, and stuck sensors were in the set. Volume is not coverage. Gate v3 is reported from the adversarial suite, with its limits beside the number.
2. **Canaries with kill conditions, written before the run.** Each AIVSS X above has a named test and a named result that would keep the X — or make the letter worse, published either way.
3. **Missing evidence is a range, not a pass.** Where we have no test, the report says X. An assessor can price the uncertainty instead of discovering it later.

Expert calibration of AIVSS Table 12 values is planned for 2027; current values are pre-calibration, and our reporting says that too.

Pilot $499 · Monthly Guard $1,500/mo · Scoped Audit from $4,999.
