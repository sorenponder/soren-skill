# Credibility scoring

## What the score means

The score estimates how much confidence the currently available reporting justifies for a specific claim. It is not a probability, truth label, or ranking of outlets. Report a five-point confidence band unless the evidence is unusually well bounded.

Score only claims that pass the inclusion gate.

## Six dimensions

### A. Original evidence basis — 0 to 20

- `0–4`: opaque assertion or only a derivative summary
- `5–9`: original report, but evidence path is vague
- `10–14`: clear anonymous attribution or one described document
- `15–17`: multiple source types, a reviewed artifact, or direct observation
- `18–20`: strong documentary basis plus well-described firsthand sourcing

### B. Source proximity and plurality — 0 to 25

Evaluate knowledge mechanism, not prestige. Direct participants, decision recipients, investigators, or document custodians outrank people merely briefed later. Explicitly separated sources outrank vague plurals.

- `0–5`: remote, singular, or unclear proximity
- `6–12`: one plausibly direct source or vague plurality
- `13–19`: multiple plausibly direct sources with useful role description
- `20–25`: several sources across relevant roles with strong direct access

### C. Independent corroboration — 0 to 20

- `0`: no separate reporting chain
- `1–5`: contextual consistency or derivative repetition only
- `6–10`: partial overlap from a plausibly separate chain
- `11–15`: independent confirmation of most core elements
- `16–20`: multiple independent chains or public evidence confirming the core

Do not count the same wire copy, attributed rewrite, translation, or circular citation.

### D. Leakability and access plausibility — 0 to 15

Map how the information would travel. A directive sent to many banks or agencies is more leakable than an undocumented exchange among a few leaders.

- `0–3`: claimed access is unexplained or institutionally improbable
- `4–8`: possible but tightly held, indirect, or weakly described
- `9–12`: plausible distribution to identifiable participants or recipients
- `13–15`: broad implementation footprint, inspectable artifact, or many natural witnesses

High leakability supports access plausibility; it does not make the claim true.

### E. Specificity and falsifiability — 0 to 10

- `0–2`: elastic or interpretive claim
- `3–5`: identifiable subject and direction, but no useful markers
- `6–8`: concrete action, institution, and approximate timing
- `9–10`: precise, checkable details without suspicious overprecision

### F. Responses and contextual consistency — 0 to 10

Evaluate meaningful responses, known procedures, timelines, and contradictions.

- `0–2`: strong unresolved contradiction or no basic checks
- `3–5`: no response and limited context
- `6–8`: parties were contacted; claim fits known institutional context
- `9–10`: substantive response or public facts materially support the core

An official denial is evidence to analyze, not an automatic veto. Official silence earns little.

## Interpretation

| Score | Label | Reporting language |
|---:|---|---|
| 80–100 | High | strongly supported but still distinguish from confirmed fact |
| 65–79 | Medium-high | credible reporting with material unresolved gaps |
| 50–64 | Medium | plausible and worth tracking; do not state as established |
| 35–49 | Low | weak support or serious access/contradiction problems |
| 0–34 | Very low | minimal justified confidence; retain only if analytically necessary |

## Calibration constraints

- A derivative-only item is not scored separately.
- A single anonymous source without an artifact cannot exceed `64`.
- A vague anonymous plurality with no independent corroboration cannot exceed `74`.
- No anonymous-source claim should exceed `89` without later public or documentary confirmation.
- For top-leadership, coup, espionage, nuclear, or imminent-conflict claims, explain any score above `64` dimension by dimension.
- Missing full text reduces A and may require `INSUFFICIENT_ACCESS` rather than a score.

These are ceilings, not defaults.

## Source-quality note

For each scored claim state:

- claimed source count and whether it is explicit;
- likely proximity and how the sources could know;
- whether sources may share the same institutional origin;
- incentives or strategic-leak possibilities;
- the strongest alternative explanation;
- the single evidence item most likely to change the score.

## Revisions

Preserve the old score with its timestamp. Add a new score and a short delta explanation when evidence changes. Do not rewrite history as though the later evidence was available at first publication.

