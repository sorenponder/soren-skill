---
name: china-insider-intelligence
description: Collect, deduplicate, assess, and later verify nonpublic or anonymously sourced reporting about Chinese elite politics, central policy, regulation, military affairs, personnel, and diplomacy. Use for scans or investigations of China insider reporting; do not use for ordinary China news summaries or unsupported rumor aggregation.
---

# China Insider Intelligence

Produce an evidence ledger, not a rumor digest. The unit of analysis is a material, testable nonpublic claim, not an article.

## Invariants

- Stay platform-independent. Use the host's available search, browsing, document, or connector capabilities; never require a tool by product name.
- Separate reported facts, source descriptions, contextual evidence, inference, and final assessment.
- Apply the inclusion gate before scoring. Do not turn ordinary news into “intelligence” merely because it contains an anonymous quotation.
- Recover the original report, byline, publication time, and update history whenever possible. Treat syndication, translation, aggregation, and attributed rewrites as one reporting chain.
- Count corroboration only when the reporting chains are plausibly independent. State uncertainty when independence cannot be established.
- Score each consequential claim separately. A precise score communicates calibration, not certainty; include the confidence band and main failure mode.
- Do not identify anonymous people, infer protected identities, or seek unlawfully obtained material. Analyze published reporting and lawfully accessible public evidence only.

## Workflow

1. Define the time window, cutoff time, topics, languages, and requested output depth.
2. Collect candidate reports from the source roster and record the search coverage. Read [references/sources.md](references/sources.md).
3. Apply the scope and nonpublic-claim gate. Read [references/inclusion-rules.md](references/inclusion-rules.md).
4. Build one event record per claim cluster. Preserve canonical originals and list all derivative copies without counting them as confirmation.
5. Analyze source proximity, plurality, incentives, specificity, access plausibility, and the claim's information-distribution path. Score only included claims using [references/scoring.md](references/scoring.md).
6. Seek independent reporting, primary documents, official responses, observable implementation, and material contradictions. For later follow-up or retrospective checks, read [references/verification-rules.md](references/verification-rules.md).
7. Present included claims, excluded near-misses, coverage gaps, and verification priorities using [references/report-template.md](references/report-template.md).

## Output discipline

- Lead with the assessment and its date cutoff.
- Link the canonical original. If only a lawful syndicated copy or search extract is accessible, say so and do not imply that the copy is independent.
- Quote sparingly. Paraphrase claims and preserve important attribution language such as “three people familiar with the discussions.”
- Distinguish `not found`, `not accessible`, and `searched with no qualifying result`.
- Never fill an empty period with weaker rumors. “No qualifying insider reports found” is a valid result.
- Flag fast-changing claims for recheck rather than silently replacing the earlier assessment.
