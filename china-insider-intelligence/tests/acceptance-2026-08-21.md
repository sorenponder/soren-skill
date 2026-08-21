# V1 acceptance test — 2026-08-21

## Test design

- Window: 2026-08-14 through 2026-08-21.
- Cutoff: 2026-08-21, Asia/Shanghai.
- Goal: test the inclusion gate, provenance handling, false-positive rejection, and score calibration on real published material.
- Limitation: this was a targeted forward test, not a claim of exhaustive coverage. Several paywalled originals and archive pages were only partially accessible. Lawful syndication and search extracts were used to identify original chains, never as independent confirmation.

## Result

Two claims qualified. Four tempting candidates were correctly excluded. The test exhibited the intended V1 behavior: anonymity is neither necessary nor sufficient for inclusion, and multiple copies do not create corroboration.

## Qualifying claims

### T-20260818-01 — State-linked entities reportedly ordered to remove customized Windows 10 early

Assessment: **64/100 (Medium, ±5)**  
Status: `UNVERIFIED`  
Original chain: Bloomberg News, 2026-08-18, [Bloomberg Law copy](https://news.bloomberglaw.com/antitrust/china-axing-microsoft-windows-from-state-agencies-ahead-of-plan)

Claim: China's Ministry of State Security recently told some state-linked entities to uninstall a customized Windows 10 product, accelerating its retirement by several months because of data-security concerns.

Why it qualifies: The alleged confidential instruction is nonpublic, specific, testable, material to state technology-security policy, and attributed to people familiar with the matter.

Evidence ledger:

- Reported basis: vague plurality of people familiar; recipients or people close to recipients are a plausible access path.
- Originality: Bloomberg is the identified origin. Copies in The Straits Times and The Edge repeat the same chain.
- Independent corroboration: none found for the directive itself.
- Public context: China's established effort to reduce foreign technology use makes the report plausible but does not confirm it.
- Responses: Microsoft said it knew of no security incident affecting the product; the State Council Information Office did not respond.

Leakability: A directive reaching multiple state-linked entities has a broad natural witness pool and is more leakable than top-leadership deliberation.

Score: A 15/20 + B 14/25 + C 3/20 + D 13/15 + E 9/10 + F 10/10 = **64**.

Main failure mode: sources may be describing a limited product-lifecycle instruction as a broader security-policy acceleration.

What would change the score: an authentic recipient notice, an identifiable affected agency confirming removal, or a separate original reporting chain.

### T-20260814-01 — Apple reportedly trained a China-specific model with Alibaba support

Assessment: **71/100 (Medium-high, ±5)**  
Status: `PARTIALLY_CORROBORATED`  
Original chain: Reuters, 2026-08-14; full text inspected through a [Reuters republisher](https://insidetelecom.com/apple-trains-its-own-ai-model-for-china-market-with-alibabas-support/)

Claim: Apple trained its own China-specific large language model with Alibaba's support, departing from the previously understood third-party-model approach; Reuters also reported associated regulatory approval and rollout expectations.

Why it qualifies: The unpublished product-regulatory arrangement affects how a foreign platform complies with Chinese AI governance. The core is specific, material, testable, and attributed to three people familiar with the matter.

Evidence ledger:

- Reported basis: three unnamed people, providing explicit plurality; their exact roles are not public.
- Originality: Reuters is the origin. MacRumors, Decrypt, and other summaries are derivatives.
- Independent corroboration: the Alibaba partnership and July regulatory registration were public context, partially supporting the institutional setting but not proving the newly reported model architecture.
- Responses: public Alibaba and regulator material establishes cooperation and approval context; it does not confirm every new technical detail.

Leakability: A product involving Apple, Alibaba, model development, compliance, and regulatory registration has multiple organizational access points.

Score: A 16/20 + B 18/25 + C 6/20 + D 12/15 + E 9/10 + F 10/10 = **71**.

Main failure mode: sources may use different meanings for “Apple's own model,” overstating the distinction between proprietary training and reliance on Alibaba components.

What would change the score: product documentation, model-provider disclosures, or independent technical confirmation after launch.

## Excluded near-misses

| Candidate | Classification | Reason | Original chain |
|---|---|---|---|
| Wang Yi urges South Korea not to take sides | `CONTEXT_ONLY` | Reuters reported an on-record foreign-minister statement; the core was public, not insider reporting. | [Reuters copy, 2026-08-20](https://au.marketscreener.com/news/china-urges-south-korea-not-to-take-sides-blames-us-policy-for-korea-tensions-ce7859d3d98cf025) |
| Huanggang crossing counterterrorism drill | `OUT_OF_SCOPE` | The drill was official. An anonymous line about possible opening timing was local operational color, not material central governance intelligence. | [SCMP, 2026-08-15](https://www.scmp.com/news/hong-kong/society/article/3364154/hong-kong-stages-first-counterterrorism-drill-redeveloped-huanggang-crossing) |
| MND statement on Ren'ai Jiao operations | `CONTEXT_ONLY` | Primary official statement useful for diplomatic/military context, but not a nonpublic claim. | [PRC Ministry of National Defense, 2026-08-14](https://eng.mod.gov.cn/2025xb/P/16479410.html) |
| Alibaba sale of Lingxi Games | `OUT_OF_SCOPE` | Reuters had anonymous sourcing and an internal memo, but the core was a private commercial transaction without a material party-state or policy nexus. | [Reuters copy, 2026-08-17](https://www.investing.com/news/stock-market-news/alibaba-to-sell-lingxi-games-in-more-than-2-billion-deal-source-says-4862171) |

## Acceptance findings

1. The mandatory gate rejected four false positives without wasting time on credibility scores.
2. Syndication handling worked: Bloomberg and Reuters copies were not counted as corroboration.
3. The explicit component totals make score arithmetic auditable.
4. Edge cases at the technology-policy boundary need a material state-regulatory nexus; ordinary corporate scoops remain out of scope.
5. A future database should store both initial and revised scores rather than overwriting them.

