# China Insider Intelligence

A cross-platform Agent Skill for collecting and evaluating published insider reporting about Chinese elite politics, central policy, regulation, military affairs, personnel, and diplomacy.

The Skill uses the open folder convention: `SKILL.md` is the entrypoint and `references/` contains task-specific methods. Its instructions describe outcomes and evidence standards rather than naming a platform's search or browsing tool. The optional `agents/openai.yaml` adds interface metadata for compatible OpenAI hosts; other hosts can ignore it.

## What V1 does

- separates ordinary news, analysis, and rumor from material nonpublic reporting;
- identifies original reporting and collapses syndication or attributed rewrites;
- evaluates anonymous-source quality and whether the claimed information could plausibly leak;
- distinguishes repeated reporting from independent corroboration;
- scores claim-level credibility and records the main failure mode;
- defines later confirmation, contradiction, and unresolved outcomes.

V1 intentionally has no scripts, database, scheduler, or automation. A future version may add Scan, Verify, and Investigate modes plus an `events.jsonl` history without changing the core evidence model.

## Folder layout

```text
china-insider-intelligence/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── sources.md
│   ├── inclusion-rules.md
│   ├── scoring.md
│   ├── verification-rules.md
│   └── report-template.md
└── tests/
    └── acceptance-2026-08-21.md
```

## Use

Copy the folder into a host's skill directory or attach it as a project resource. Invoke it with a request that specifies a period and focus, for example:

> Scan the past seven days for qualifying China insider reports about elite personnel, financial regulation, and the PLA. Deduplicate the reporting chains, score included claims, and show excluded near-misses.

Hosts without automatic skill discovery should load `SKILL.md` first and then only the references it routes to. Search access and paywall access affect coverage; the report must disclose those gaps.

## V1 acceptance result

The first forward test used material published from 2026-08-14 through 2026-08-21. It admitted two claim clusters and rejected four tempting false positives. See [tests/acceptance-2026-08-21.md](tests/acceptance-2026-08-21.md).

