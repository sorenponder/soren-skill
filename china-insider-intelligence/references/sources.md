# Source collection and provenance

## Purpose

Use the roster to find candidates, not to award credibility automatically. Outlet reputation is context; claim-level evidence controls the assessment.

## Initial collection roster

### Original-reporting targets

- Reuters
- Bloomberg
- The Wall Street Journal
- Financial Times
- Nikkei Asia
- South China Morning Post

Search English and Chinese versions, author pages, topic pages, newsletters, and lawful syndication where useful. A syndicator can restore access to a wire story but remains the same reporting chain.

### Specialist analysis and lead discovery

- Jamestown Foundation's China Brief
- Mercator Institute for China Studies (MERICS)

These sources often synthesize public evidence or cite another outlet. Include them as an original insider chain only when they make a material nonpublic claim based on their own sourcing. Otherwise use them for context, leads, or later analysis.

### Chinese primary sources

Use official material chiefly for baselines, responses, and verification:

- Xinhua, `gov.cn`, State Council and ministry sites;
- CPC, CCDI/NSC, Organization Department, Central Committee and plenum releases;
- NPC and CPPCC records;
- PBOC, CSRC, NFRA, SAFE, CAC, SAMR and other relevant regulators;
- MFA, MND, PLA Daily and theater-command releases;
- official personnel rosters, corporate filings, procurement notices, court records, and policy documents.

Official silence is weak evidence. Removal of a page, unexplained absence, or changed roster is an indicator to document, not proof by itself.

## Discovery expansion

Expand beyond the roster only to locate an original, test independence, or fill a material gap. Record why the source was added. Do not silently broaden into exile-media rumors, social-media claims, or unattributed newsletters.

## Provenance record

For every candidate capture:

```yaml
candidate_id: stable local identifier
title: article title
outlet: publishing outlet
authors: named bylines
published_at: timestamp with timezone if available
updated_at: timestamp or null
canonical_url: original article URL when known
accessible_url: lawful copy actually inspected, if different
language: source language
source_wording: exact attribution category, minimally quoted
claimed_source_count: explicit number, plurality, singular, or unknown
document_basis: reviewed memo, filing, recording, data, or none disclosed
response_sought: parties contacted and their responses
attribution_to_other_outlet: yes/no and named origin
access_status: full / partial / search-extract / inaccessible
```

Never reconstruct missing article details from an aggregator without labeling the limitation.

## Originality and chain rules

1. Prefer the earliest timestamped report containing the core nonpublic claim.
2. Treat a wire story republished by many outlets as one chain.
3. Treat translations, summaries, newsletters, and stories that say “as reported by” as derivatives unless they add independently sourced facts.
4. Later articles by the same newsroom may or may not be independent. Look for new bylines, explicit new sources, new documents, and materially different details; newsroom separation alone is insufficient.
5. Similar wording, identical unusual details, and matching source descriptions suggest common dependence.
6. When independence is unclear, mark `independence: uncertain` and award no full corroboration credit.

## Search coverage log

Every scan should state:

- search window and cutoff;
- outlets and official domains checked;
- languages and query themes;
- full-text, paywall, robot, or connector limitations;
- sources searched with no candidate found.

Coverage disclosure prevents “not observed” from being mistaken for “did not happen.”

