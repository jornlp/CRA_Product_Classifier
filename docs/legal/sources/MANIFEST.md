# Legal source manifest

Automated fetching of EUR-Lex failed on 2026-10-12 (empty response bodies on the ELI,
CELEX HTML and CELEX PDF routes). These documents must be obtained manually, or via the
EUR-Lex SPARQL/REST API or the Publications Office bulk data service.

Until a document is here with a recorded hash, any rule citing it stays disabled (AC-01).

## How to record each one

Save the **OJ PDF** (authentic version) into this directory, then:

```sh
shasum -a 256 <file> >> CHECKSUMS.txt
```

Fill in the table: file name, retrieval date, OJ reference, and whether it is the
original or a consolidated version. For B1 and the referenced instruments, **check for a
consolidated version first** — CELEX ids beginning `0` are consolidated (e.g. `02024R2847`).
A rule must cite the version actually used.

## P0 — OBTAINED 2026-10-12. Hashes in CHECKSUMS.txt.

**Currency resolved.** `B1c_reg-2024-2847_CRA_consolidated-000.003_20241120.pdf` is the
EUR-Lex consolidated text incorporating all three corrigenda (5.12.2024, 2.7.2025,
17.10.2025). A mechanical diff of the ten extracted articles against the original OJ text
found **no substantive differences** — the corrigenda touch the title, Art. 64(10) and
Art. 67, none of which we rely on. `wp1-provisions.json` is now extracted from the
consolidated text.

Still pending, not yet in any consolidation: **Regulation (EU) 2025/327 (EHDS) Art. 104**,
reported to insert CRA Art. 32(5a) and extend Art. 13(4) and 31(3). The EHDS Regulation
applies from 26.3.2027, so this is pending rather than in force. Re-check before any
assessment dated on or after that date.

| Code | Document | Need from it | Link |
|---|---|---|---|
| B1 | Regulation (EU) 2024/2847 (CRA) | Art. 2–3 (scope, definitions, exclusions), 7–8 (important/critical), 13, 17–22 (operators), 32 (conformity assessment), 69 (transition), 71 (application dates); **Annex III and IV verbatim** | [ELI](https://eur-lex.europa.eu/eli/reg/2024/2847/oj/eng) · CELEX `32024R2847`, consolidated `02024R2847` |
| B2 | Commission Implementing Regulation (EU) 2025/2392 | **The 24 technical descriptions we have not retrieved**, all recitals (2 and 4 confirmed, rest unread), Art. 3 entry into force | [OJ PDF](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ:L_202502392) · CELEX `32025R2392` |

Both questions below are now **answered** — see `docs/research/out/wp1-findings-02-verified.md`:

1. **No.** B2 gives no technical description for the second limb of Annex IV cat. 2. The
   whole description concerns smart meter gateways. The WATER case is now a legal-
   interpretation question, not a retrieval gap.
2. **26**, verified by counting the official Annex I and II tables (19 + 4 + 3).

## P0 — referenced instruments that decide our live cases

These are named inside the Annex categories, so their definitions are part of the test.

| Document | Why it matters | Link |
|---|---|---|
| Directive (EU) 2019/944, **Art. 2(23)** | Defines "smart metering system" for Annex IV-2. Decides `WTR-01/02/03`, `A4-01/02/04` | CELEX `32019L0944`, consolidated `02019L0944` |
| Regulation (EU) 2017/745 (MDR) | Named in III-I-19; medical exclusion. Decides `EXC-01/02/03` | CELEX `32017R0745` |
| Regulation (EU) 2017/746 (IVDR) | Same | CELEX `32017R0746` |
| Directive 2009/48/EC (toy safety) | Named in III-I-18. **Check whether a newer Toy Safety Regulation has replaced it** | CELEX `32009L0048` |

## VERIFIED — an Art. 2(5) delegated act exists

Flagged in review round 2, contradicting our own record ("no evidence found of a delegated act
under Art. 2(5)"), and now **confirmed against the authentic OJ text**.

**Commission Delegated Regulation (EU) 2025/1535** of 29 July 2025 (OJ L, 2025/1535, 29.10.2025),
adopted under CRA **Art. 2(5), second subparagraph**. Article 1, verbatim:

> The application of Regulation (EU) 2024/2847 shall be excluded for products with digital
> elements falling within the scope of Regulation (EU) No 168/2013.
>
> However, that exclusion shall not apply to L1e category vehicles designed to pedal referred to
> in Article 3, point (94)(b), of Regulation (EU) No 168/2013.

Held as `B14_del-reg-2025-1535_art2-5-exclusion_168-2013.pdf`, hashed.

**Two consequences.**

1. Two- and three-wheel vehicles and quadricycles are **excluded** from the CRA — but
   **pedal-designed L1e vehicles are carved back in**. That is a live distinction for a large
   product population, and it is a carve-out from a carve-out, which is exactly the shape that
   gets implemented wrongly.
2. The engine's Art. 2(5) rule changes: check whether an **applicable** delegated act covers this
   product, never whether any delegated act exists. Our `EXC-08` was built on the second question.

**Method note.** Our "no evidence found" came from secondary web sources. The correction came
from an LLM review flagging a specific instrument, which we then verified against the official
text. That is precisely the division of labour DR-04 and `PROVENANCE.md` set out, and it worked.

**Still to check:** any further delegated acts under Art. 2(5), and any under Art. 7(3), 8(1) or
8(2).

## Also held

- `B15_dir-2014-53_RED.pdf` — Radio Equipment Directive 2014/53/EU, the parent instrument.
  **Note:** this is not the delegated act. The cybersecurity requirements come from **Commission
  Delegated Regulation (EU) 2022/30**, CELEX `32022R0030`, which is still to obtain.

## P1 — exclusions under CRA Art. 2

Do **not** work from a remembered list. Read Art. 2 and write down which instruments it
actually names, then fetch those. Our `EXC-04/05` cases assume automotive and
national-security exclusions exist; that assumption needs checking against the text.

Likely candidates to verify: Regulation (EU) 2019/2144 (vehicle type-approval, CELEX
`32019R2144`), Regulation (EU) 2018/1139 (civil aviation, `32018R1139`), Directive
2014/90/EU (marine equipment, `32014L0090`), plus the CRA's own provisions on products for
national security, military use and classified information.

## P1 — official non-binding guidance (level 2)

Usable for interpretation and "why do we ask this?" text, never as a rule's authority.
Record the access date — these are living documents.

| Code | Document | Link |
|---|---|---|
| B3 | **OBTAINED** — C(2026) 5252 final, 27.7.2026, 84pp, via ORC WG. Formal status still to confirm: it is the annex to an act approving a *draft* Communication | [digital-strategy](https://digital-strategy.ec.europa.eu/en/news/commission-publishes-new-guidance-support-businesses-implementation-cyber-resilience-act) |
| B4 | CRA implementation timeline | [factpage](https://digital-strategy.ec.europa.eu/en/factpages/cyber-resilience-act-implementation) |
| B5 | CRA conformity assessment | [policy page](https://digital-strategy.ec.europa.eu/en/policies/cra-conformity-assessment) |
| — | Official Commission CRA FAQ (living source, v3 §2) | via ORC WG below |

## Also obtained

- B7 — official CRA FAQ, 66pp (`B7_orcwg-official-CRA-FAQ_captured-2026-10-12.pdf`)
- ORC WG structured data in `docs/research/out/orcwg/`: FAQ v12 and v14 Markdown, `official-guidance.json` (366 KB), `craReferences.json`, `eu-reg.json`. Mirror copies — useful as WP1/WP2 input, never as citation authority.

## P1b — OBTAINED 2026-10-12 (second batch). Hashes in CHECKSUMS.txt.

| Code | Document | Finding |
|---|---|---|
| B11c | AI Act, consolidated 001.001 (27.7.2026), amended by **Reg. (EU) 2026/1744** | Supersedes B11 for any rule. Three changes reach the CRA: (1) Art. 113(c) — high-risk obligations apply from **2.12.2027** (Art. 6(2)/Annex III) and **2.8.2028** (Art. 6(1)/Annex I); (2) Machinery Reg. 2023/1230 moved to **Annex I Section B**, so under new Art. 2(2) only Art. 6(1), 60a and 102–112 apply to such AI systems — Art. 43 does not; (3) new Art. 42(3): high-risk AI within the CRA meeting CRA Art. 12(1) conditions is deemed compliant with AI Act Art. 15. Cases `AI-05`, `AI-06` |
| B17c | Machinery Reg., consolidated 002.001 (27.7.2026), amended by 2024/2748 and 2026/1744 | New Art. 8 power: delegated acts adding AI requirements to Annex III, applying by 2.8.2028. Adjacent regime only |
| B18 | EHDS Reg. (EU) 2025/327, OJ text | Verified the CRA amendment verbatim: Art. 13(4) and 31(3) replaced, **Art. 32(5a) inserted** — EHR systems demonstrate conformity with CRA Annex I via EHDS Chapter III. Applies 26.3.2027, before CRA conformity obligations apply, so always operative for them. Case `EHR-01` |
| B19c | Reg. (EU) No 168/2013, consolidated 2.8.2026 (M1–M5) | L-category scope (Art. 2, 4) and L1e-A "powered cycle … cycles designed to pedal" intact; 2025/1535 carve-back still meaningful. Does not yet include CRA Annex II amendment (from 11.12.2027) or 2026/1738 |
| B20 | SWD(2026) 590 — subsidiarity grid for the Public Procurement Act proposal | **Not the proposal itself.** Confirms COM(2026) 590 amends Reg. 2024/2847 among many acts; which CRA provisions is not stated here. Likely procurement-related, but unverified — `52026PC0590` still needed |

| B21 | COM(2026) 590 — Public Procurement Act proposal, fetched from Cellar (`.xhtml`, DOC_1) | Its Art. 147(11) **deletes CRA Art. 5** (procurement), and references to it are to be read as references to the new Art. 68, which carries the same content. No scope, class or route effect. The proposal is internally inconsistent: its correlation table says Art. 67. Proposal only, application deferred two years after adoption |

Corrigendum **R(08)** (9.10.2026) exists, found via Cellar SPARQL, not shown on the page
the same day. It covers the Slovenian text only, so it has no effect on the English text. English-relevant corrigenda remain R(01) 5.12.2024,
R(02) 2.7.2025 and R(04) 17.10.2025, all in B1c.

Duplicates of B1c and B14 were downloaded again; hashes matched, so they were removed.

## P2 — discovery routes and prior art

Not authority. Reinstated from v3 per DR-01.

- ORC WG CRA Hub — [official FAQ](https://cra.orcwg.org/faq/official/) and [official guidance](https://cra.orcwg.org/official-guidance/)
- Regulation (EU) 2023/1162 — technical specs for smart metering, supports the 2019/944 definition (CELEX `32023R1162`)
- Rules-as-Code prior art for WP7: Catala, LegalRuleML, OpenFisca, OECD Law as Code

## P2 — amendment check, repeat every release

**Automated:** `python3 docs/research/tools/eurlex_watch.py check` queries the Publications Office
Cellar SPARQL endpoint (no registration) for every act in `docs/research/tools/eurlex-watchlist.json`
and diffs against `docs/research/out/eurlex-baseline.json`. It ranks each new link: HIGH if it amends,
completes or is adopted under a provision our rules use (article-level, from Cellar's location
annotations), MEDIUM for proposals, case law and newer consolidations than we hold, LOW and INFO
otherwise; it names the cases to recheck and exits 1 on any HIGH or MEDIUM. It does not judge
meaning: read and verify the text, record the outcome here, then run `eurlex_watch.py accept`.
`fetch CELEX --out DIR` downloads a document for review. When a rule starts depending on a
new act or article, add it to the watchlist. Baseline taken 2026-10-12, after the review recorded above.

- Any **delegated act under Art. 7(3)/8** further specifying Annex III/IV categories since
  2025-12-21. Both reports warn the Annexes can be amended; AC-09 depends on catching this.
- Whether B1 has acquired a consolidated version with amendments.

**Run 2026-10-12** — EUR-Lex "Relationship between documents" on `32024R2847`:

| Relation | Act | Effect on the tool |
|---|---|---|
| Corrected by | R(01) EN, R(02), R(04) all languages; R(03) FR/HU, R(05) SK, R(06) FR, R(07) DE | EN-relevant three are in B1c. Others are other language versions only |
| Modified by | 2025/327 (EHDS): Art. 13(4), 31(3) replaced; 32(5a) added; from 26.3.2027 | Already recorded above. Pending |
| Completed by | 2025/1535, from 18.11.2025 | B14, verified. Art. 2(5) exclusion |
| Completed by | 2026/881, from 10.5.2026 | Notification-dissemination deferral (Art. 16 area). No scope or class effect |
| Amendment proposed by | COM(2026) 590 (`52026PC0590`) | Read (B21): deletes CRA Art. 5 only. No scope, class or route effect |
| Cited | 2024/482 (EUCC scheme) | Supports the Common Criteria certification proxies. P2 |

No delegated act under Art. 7(3), 8(1) or 8(2) is listed. The 2025/2392 implementing act is
not listed under "Completed by"; EUR-Lex shows implementing acts via the separate
"implementing acts based on this document" search, which should be run as well.

**Run 2026-11-09** (issue #1), reviewed 2026-11-11. Titles from the Cellar SPARQL endpoint.

| Severity | Finding | What it is | Effect on the tool |
|---|---|---|---|
| HIGH | Data Act `32023R2854` based on it `32026H2394` | Commission Recommendation (EU) 2026/2394 of 29 October 2026 on non-binding model contractual terms on data access and use and non-binding standard contractual clauses for cloud computing contracts | None. A non-binding recommendation, not a delegated or implementing act. The Data Act is a pointer only (OVL-03); no scope, class, route or date effect |
| MEDIUM | MDR `32017R0745` consolidated as `02017R0745-20261109` | Consolidation including Delegated Regulations (EU) 2026/1359 (class IIb implantable devices exempted from per-device technical documentation assessment) and 2026/1451 (implantable and class III devices exempted from clinical investigations), both of 20 March 2026 | None. They change MDR conformity procedures, not the MDR's scope or the device definition on which the CRA Art. 2(2)(a) exclusion turns. EXC-01 to EXC-03 and CAT-19N unchanged |
| INFO | Corrigenda `32019R2144R(06)`, `32023R1230R(04)`, `32023R2854R(07)` | Corrigenda without an English version | None on the English text |

| (new after the run) | AI Act `32024R1689` based on it `32026R2487` (2026-11-10) | Commission Implementing Regulation (EU) 2026/2487 on the establishment, development, implementation, operation and supervision of AI regulatory sandboxes (AI Act Art. 58) | None. Sandboxes for testing AI systems; no effect on high-risk classification or on the conformity route under CRA Art. 12, and the tool treats the AI Act as a pointer only |

No rule changed. Baseline accepted 2026-11-11 (`eurlex_watch.py accept`), after checking every new link in it.

## Not documents — WP4 benchmark targets

Run against the catalogue cases, record screens and outcomes:
[cyberresilienceact.eu fast-check](https://www.cyberresilienceact.eu/fast-check.html) ·
[classification finder](https://www.cyberresilienceact.eu/nl/classification.html) ·
[Asphalia](https://cra.asphaliaconsulting.be/)
