# Follow-up verification

## Objective

Determine what happened to a previously recorded claim without rewarding repetition, hindsight, or ambiguous official language.

## Status model

- `UNVERIFIED`: no later evidence materially changes the initial assessment.
- `PARTIALLY_CORROBORATED`: later independent evidence supports some, but not all, core elements.
- `CONFIRMED`: public, documentary, observational, or genuinely independent evidence establishes the core claim.
- `CONTRADICTED`: reliable later evidence establishes that the core claim was materially wrong.
- `INCONCLUSIVE`: the natural verification window passed without decisive evidence.
- `SUPERSEDED`: events changed after a plausible report, so the original decision may have been real but was not implemented.

Do not use `SUPERSEDED` merely to rescue a failed prediction. It requires evidence that the underlying plan or decision existed and later changed.

## Verification hierarchy

Strong evidence includes:

1. a dated primary document, official roster, filing, court record, or signed directive;
2. an observable implementation event matching the claim;
3. an on-record acknowledgment by a responsible institution or direct participant;
4. an independent reporting chain with distinguishable sourcing;
5. consistent indirect indicators that jointly exclude reasonable alternatives.

Weak evidence includes official silence, repeated derivatives, vague “confirmation” by commentators, absence from one event, and circular references to the original report.

## Claim matching

Compare actor, action, object, timing, and scope. A later event verifies only the elements it actually matches. For example, an official's eventual removal does not automatically verify the originally reported reason, detention date, or internal allegation.

## Natural windows

Set a review date based on the claim:

- appointments, trips, meetings, launches: expected date plus 7 days;
- draft regulations and confidential guidance: 30, 90, and 180 days;
- investigations and discipline cases: 30, 90, 180, and 365 days;
- leadership or military restructuring: next authoritative roster, major meeting, and 180 days;
- negotiating positions: after the relevant round, joint statement, or leaked record.

If no natural deadline exists, explain the chosen interval.

## Verification procedure

1. Restate the original claim exactly enough to test it and preserve its initial timestamp and score.
2. Search later original reporting and primary sources; trace every alleged confirmation to its own origin.
3. Classify each new item as independent, derivative, contextual, or contradictory.
4. Match evidence to individual subclaims.
5. Assign status, revised score, and score delta.
6. State unresolved elements and the next meaningful verification trigger.

## Contradictions and denials

Assess a denial's speaker, specificity, authority, timing, and falsifiability. A categorical, accountable denial by the responsible body carries more weight than a spokesperson saying they are “not aware.” Likewise, later confirmation of one element should not erase a well-supported contradiction of another.

## Verification record

```yaml
event_id: stable identifier
reviewed_at: timestamp
original_claim: concise statement
original_score: integer
new_evidence:
  - date: YYYY-MM-DD
    type: primary / independent-report / derivative / observation / contradiction
    supports: claim elements
    source: canonical URL or citation
status: UNVERIFIED / PARTIALLY_CORROBORATED / CONFIRMED / CONTRADICTED / INCONCLUSIVE / SUPERSEDED
revised_score: integer
delta_reason: concise explanation
next_trigger: event or date
```

