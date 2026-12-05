# SDS authoring and compliance system: design (for review, not yet built)

Status: version 2, 5 Dec 2026. It records the user's decisions of 5 Dec 2026 and replaces version 1 (27–28 Nov). No
recommender code has been written. The Stage 1 implementation plan is in `docs/stage1_plan.md`. The repository,
pull-request and licensing review of 5 Dec 2026 is in `docs/repository_review_2026-12-05.md`. Stage 1 starts only after
the user approves the plan.

Every output carries the banner **"DRAFT – for review by a competent person"**. No finding is never a pass.

## 1. Goal, modes and scope

The goal is an evidence-based SDS authoring and compliance system across three repositories. The same regulatory and
scientific rules are used both to review existing SDSs and to recommend information for new ones.

| Mode | Input | Output |
|---|---|---|
| Review | an existing SDS (PDF/DOCX/text) | missing, incorrect or inconsistent information, with references and suggested corrective actions (today's checker) |
| Authoring | classification export, product data, physical properties, evidence | recommended information per SDS subsection, draft wording where supported, unresolved information requirements |
| Improvement | an existing SDS plus classification export and evidence | suggested revisions: review findings joined to authoring recommendations for the same rules |

The stages build on each other:

| Stage | Content | Status |
|---|---|---|
| 1 | Classification-driven recommendations for Sections 4, 5, 6, 7 and 10; EU and GB; substances and mixtures | planned (`docs/stage1_plan.md`) |
| 2 | Ingredient-driven evidence (reference data via `refgate`, decomposition and combustion products, incompatibilities); Section 2.2 label elements display | designed, later |
| 3 | Section 8 (OELs, PPE) | designed, later; Section 8 checks coded first |

Out of scope for now:
- classifying the product (the Classification repository does that);
- US SDS authoring (the checker keeps its US rules and uses OSHA Appendix C wording where it can be verified);
- full automated SDS generation;
- translations;
- any claim that a draft is compliant.

## 2. Responsibilities and architecture

### 2.1 Repository responsibilities (user decision, 5 Dec 2026)

| Repository | Owns | Does not own |
|---|---|---|
| **Classification** | mixture classification; hazard class/category; H/EUH; signal word; pictograms; P-statement candidates and selection decisions (Art. 26–28); calculation evidence; regulatory version identification; the classification export schema | SDS section content |
| **SDS_Section_by_Section** | importing and validating the classification export; SDS information requirements per jurisdiction; section rules (review and authoring); evidence retrieval and evaluation; missing-information detection; structured recommendations; review of existing SDSs; cross-section consistency | classification logic; phrase wording |
| **SDS-Phrases** | original or licensed phrases: identifiers, approved wording, applicability conditions, jurisdiction and language variants, versioning; mapping a recommendation to wording | requirements or classification logic |

**One copy of each piece of regulatory logic.**
- The Annex IV Part 1 table is extracted once (`tools/legal_tables.py`) into `data/legal/`. Classification#46 embeds the
  same files, so the two are not independent copies. A drift test is proposed in the Stage 1 plan.
- SDS_Section_by_Section never recalculates a classification or re-runs Article 28. It reads the decisions from the
  export.

**Conflict with the current state of SDS-Phrases (needs a decision).** SDS-Phrases' unmerged branch
`integration/offline-eu-gemini` already contains:
- a 247-entry REACH Annex II requirement registry (`regulatory/canonical/requirements.json`, all "candidate pending
  independent legal and extraction review", "manual_review_only");
- a CLP source-record file;
- SDS assessment (a REF-11 worksheet);
- evidence-led authoring with phrase approval;
- a Section 9 module.

That registry is requirement logic, which belongs to SDS_Section_by_Section under the split above. Its main-branch engine
is also built around the eSDScom catalogue, which the user has no licence for. See section 12, challenge C1, and the
open question in the plan.

### 2.2 Architecture

```
Classification (JS)                      SDS_Section_by_Section (Python, stdlib)                 SDS-Phrases
──────────────────                       ───────────────────────────────────────                 ───────────
calculator ─► Export for SDS ─► sds-classification JSON ─► interface/validate ──┐
                                                                                │
product file (sds-product JSON: identity, properties + evidence, uses, facts) ─┤
                                                                                ▼
data/legal (Annex II, III, IV, VI; GB) ─► rules (one table per section) ─► applicability ─► recommendations ─► phrase map ◄─ phrase library
data/sources.json (registry, status)  ─►        ▲          │                     │                              (ids, wording,
local/reference (restricted, local only)        │          ▼                     ▼                               conditions)
                                     review: text matching (existing checkers)   reports (JSON, HTML)
                                                │                                ▲
                                                └──── closed loop: checker on the draft ──┘
```

- **The engine is independent of the interface.** A Python package exposes `review()`, `recommend()` and `improve()`,
  each returning plain data (a report object, serialisable to JSON). The CLI and the HTML renderer are thin layers over
  it, so a desktop or browser front end can be added later without touching the rules (user decision on Q12).
- **Applicability is separated from text matching.** Each rule says when it applies and what information is required.
  - Review mode adds a *validator*: today's text-matching logic in `check_s4/s567/s10`, using `textinterp.py`.
  - Authoring mode adds a *recommender*: requirements and wording references.
  - Both read the same applicability and requirement fields (section 6).

### 2.3 Regulatory versions (verified 5 Dec 2026)

Every rule and bundle carries the version it was extracted from and the dates it applies from and until. Current law,
future law and non-binding guidance are kept apart.

| Item | Status on 5 Dec 2026 | Evidence |
|---|---|---|
| EU CLP, consolidated 01.07.2026 | current | local copy of CELEX 02008R1272-20260701 |
| EU CLP, consolidated 01.01.2027 | **future** (27 days): includes Regulation (EU) 2025/2439. Under it, Annex IV of Regulation 2024/2865 and certain points apply from 1 Jan 2027, and others from 1 Jan 2028. | Regulation (EU) 2025/2439, Art. 1 |
| CLP Annex IV Part 1 | identical in both consolidations | `tools/legal_tables.py` comparison, 28 Nov 2026 |
| Delegated Regulation (EU) 2025/1222 (Annex VI, Part 3 entries) | **future**: applies from 1 Feb 2027; in neither consolidation | its final article |
| REACH Annex II (Reg. 2020/878) | current | as verified for the checker |
| GB CLP / GB REACH Annex II | current text read from legislation.gov.uk (Nov 2026); GB MCL not yet retrieved | `docs/` and the plan |
| ECHA guidance (SDS compilation, CLP criteria) | non-binding; not machine-readable here (bot protection) | cited as guidance only |

The bundled tables in `data/legal/` were extracted from the 01.01.2027 consolidation. For the Annex IV table this makes
no difference today. Before a rule cites any other table from it, the rule is checked against the 01.07.2026
consolidation, and the difference is recorded as "applies from 1 Jan 2027".

## 3. Offline operation, data and licences

### 3.1 Run time

The finished tool runs on the user's computer with no internet and no Claude: deterministic Python code plus bundled
data. Run-time requirements:

| Need | Why | Install |
|---|---|---|
| Python 3.10+ (standard library only) | checker, recommender, reports, SQLite reference DB | python.org installer |
| `pdftotext` (poppler) | reading PDF SDSs (checker) | Windows: poppler binaries in the release zip; macOS: Homebrew; Linux: package manager |
| Node.js 18+ | optional: only to run the user's classification engine headless | nodejs.org; not needed if the calculator's results file is used (section 4) |

`pandoc` (used today for synthetic `.docx` fixtures) and `beautifulsoup4` (used today by `lookup.py`) are only needed
by maintenance scripts that run online; the run-time path replaces them (`.docx` read with `zipfile` + XML from the
standard library).

The core must run without an AI API, a cloud account or the internet when the reference data it needs is local. An
explicit `--offline` flag makes any network attempt an error. Optional `refresh` commands update local data when online.

### 3.2 Data bundles

Every bundle has a manifest entry: source URL, version/consolidation date, date retrieved, licence finding, SHA-256.
Every finding and every recommended phrase prints the date of the bundle it came from.

| Bundle (planned path) | Content | Source and version (as already verified in this project) | Bundle in repo? |
|---|---|---|---|
| `data/legal/clp_annex_iii_eu_2027-01-01.json` | H/EUH codes and wording | EU CLP consolidated 1 Jan 2027 (Cellar) | yes (EUR-Lex reuse) |
| `data/legal/clp_annex_iv_eu_2027-01-01.json` | P codes, wording, class, category, conditions | same | **built** (`tools/legal_tables.py`) |
| `data/legal/clp_annex_i_label_p_eu_2027-01-01.json`, `clp_category_h_eu_…`, `clp_annex_vi_codes_eu_…` | Annex I label-table P lists and class/category → H map; Annex VI class/category codes | same | **built** |
| `data/legal/gb_mcl.json` | GB mandatory classification and labelling list (GB MCL), per CAS | HSE (to retrieve) | yes (OGL), once retrieved |
| `data/legal/clp_annex_iii_iv_gb.json` | GB equivalents | legislation.gov.uk (GB CLP) | yes (OGL) |
| `data/legal/reach_annex_ii_{eu,gb}.json` | subsection titles and duties | EU 2020/878; GB REACH Annex II | yes |
| `data/legal/osha_app_c.json`, `osha_app_d.json` | US P-statement wording and conditions; SDS sections | eCFR 29 CFR 1910.1200 | yes (US federal law); checker only while US drafts are out of scope |
| `data/legal/eh40_2005_4th_2020.json` | GB WELs | HSE EH40/2005, 4th ed. 2020 | yes (OGL) |
| `data/legal/eu_oels_*.json` | BOELV/IOELV tables | 2004/37 consol. 2024-04-08; IOELV directives; 2026/2450 | yes, see 3.3 |
| `data/legal/osha_z_tables.json` | US PELs | eCFR 1910.1000 | yes (US federal law) |
| `data/legal/hsg53_filters.json` | filter types | HSE HSG53 4th ed. 2013, Table 7 | yes (OGL) |
| `data/reference.sqlite` | ICSC/CAMEO/NIOSH/PubChem records by CAS, with snapshot dates | built by `tools/refresh_reference.py` on the user's computer | **no**: local only (see 3.3) |
| `data/reference_open.json` | NIOSH Pocket Guide records; PubChem identifiers and computed fields only (CID, molecular formula) | CDC/NIOSH (public domain); PubChem (NCBI) | yes |
| `checklist/checklist.csv` | full checklist (all columns A-G) | Sheet Checklist tab, synced when online | yes |

`tools/refresh_reference.py` (run when online) re-queries the sources for a CAS list, writes new dated snapshots into
`reference.sqlite`, and prints what changed since the previous snapshot. The checker and recommender only ever read the
local database. The Sheet stays the editing copy: the existing sync (now reading all columns) writes
`checklist/checklist.csv`, which the tool reads offline.

Additional bundles proposed by this version:

| Bundle (planned path) | Content | Source | Bundle in repo? |
|---|---|---|---|
| `data/legal/versions.json` | regulatory version registry: id, consolidation date, applies from/until, CELEX or URL, SHA-256 of the source text | EUR-Lex, legislation.gov.uk | yes |
| `data/legal/clp_annex_vi_part3_eu_….json` | harmonised classifications (index no., CAS, codes, notes, SCLs, M-factors) | CLP Annex VI (EUR-Lex) | yes (EUR-Lex reuse); Stage 2 |
| `data/sources.json` | source registry: id, licence class (3.5), version, retrieval date, status rules | — | yes |
| `config/peroxide_formers.json` | structure classes and listed substances with page citations | Prudent Practices table (user to upload) | the list of facts and citations only; the table itself stays in `local/` (3.5) |

### 3.3 Licence findings (sources' own statements)

Read from the sources' own pages on 27 Nov 2026 where reachable. "Not verified" means the terms page could not be read
from this environment; nothing below is from memory.

| Source | What its page says | Verified? | Proposed handling |
|---|---|---|---|
| legislation.gov.uk (GB CLP, GB REACH) | "All content is available under the Open Government Licence v3.0 except where otherwise stated"; EUR-Lex-derived content "reused under the terms of the Commission Decision 2011/833/EU" | yes | bundle with OGL attribution |
| HSE (EH40, HSG53) | Crown material may be re-used "free of charge in any format or medium, under the terms of the Open Government Licence"; preferred acknowledgement "Contains public sector information published by the Health and Safety Executive and licensed under the Open Government Licence"; some images may not be Crown-owned | yes | bundle extracted tables with that acknowledgement |
| CDC / NIOSH Pocket Guide | "Most of the information on the CDC and ATSDR websites is not subject to copyright, is in the public domain … There are, however, a few exceptions" (contractor/grantee or third-party material) | yes (CDC-wide policy; no NPG-specific exception found) | eligible to bundle; keep the source and date per record |
| ICSC (ILO/WHO) | ILO pages: "© 1996-2018 International Labour Organization (ILO) \| Copyright and permissions"; WHO INCHEM: "© World Health Organization All rights reserved" | user decision 28 Nov 2026 | **local only**: the refresh script builds a copy on the user's computer; never in the repository |
| CAMEO Chemicals (NOAA) | datasheets include the NFPA diamond (third-party content) | user decision 28 Nov 2026 | **do not bundle**: local-only cache, or a manual lookup in NOAA's official offline CAMEO Chemicals app; no NFPA ratings stored |
| PubChem (NCBI) | verified by the user | user, 28 Nov 2026 | bundle **only NCBI identifiers and computed fields** (CID, molecular formula); no depositor-contributed text |
| EUR-Lex / Publications Office | Commission reuse policy, verified by the user: credit the source and mark changes | user, 28 Nov 2026 | **bundle**; each table carries the source, CELEX, date and "changes: extracted and restructured; wording unchanged" |
| eCFR / OSHA | US federal law, verified by the user | user, 28 Nov 2026 | **bundle** |
| GESTIS (IFA/DGUV) | site is a script application; terms not readable | no | stays a manual link |
| ECHA (CHEM, C&L) | refuses automated access | n/a | stays manual |
| ACGIH TLVs | licensed | n/a | stays manual (agreed) |
| eSDScom phrase catalogue | no licence (user, 28 Nov 2026) | n/a | **not used**: own phrase library (section 7) |

**Correction (5 Dec 2026).** Version 1 said this repository "is now private". On 5 Dec 2026 the GitHub API still
reports SDS_Section_by_Section, Classification and SDS-Phrases as **public**. The ICSC/CAMEO snapshots are out of the
working branch but **still in the `main` branch tree** until PR #2 is merged, and in history either way. See
`docs/repository_review_2026-12-05.md`.

### 3.4 Packaging

Command-line tool plus HTML report, as agreed. Under the 2.2 split, the CLI is one client of the engine package:

```
sds review    path/to/sds.pdf --jurisdiction GB --type mixture                   → report.json + report.html
sds recommend --classification x.sds-classification.json --product x.sds-product.json --jurisdiction GB  → recommendations.json + .html
sds improve   path/to/sds.pdf --classification … --product …                     → revisions.json + .html
sds refresh   --cas-from x.sds-product.json        (online only; never in --offline)
```

### 3.5 Licence classes

Every source in `data/sources.json` belongs to exactly one class. The class decides what may be stored where.

| Class | Meaning | Sources (finding) |
|---|---|---|
| **R – redistributable** | may be bundled in the repository, with attribution and change notes | EUR-Lex (Commission reuse policy, user-verified); legislation.gov.uk and HSE (OGL v3, page-verified; third-party images excluded); eCFR/OSHA (US federal law, user-verified); NIOSH Pocket Guide (CDC policy, with stated exceptions); PubChem NCBI identifiers and computed fields only (user decision); own wording |
| **L – reference and local use** | cite and link; a cached copy may be kept on the user's computer in `local/`, never committed; quotations in committed files limited to the minimum and preferably paraphrased | ICSC (ILO/WHO "All rights reserved"); CAMEO Chemicals (local cache or NOAA's offline app); PubChem depositor data; ECHA CHEM and C&L Inventory, ECHA guidance (terms not readable here: treat as L until verified); GESTIS; supplier SDSs and TDSs (third-party copyright; evidence, not content); reachlex.eu; Prudent Practices (National Academies; facts and citations only) |
| **C – licence required** | not used unless the user holds a licence that covers the use; never committed | eSDScom phrase catalogue (no licence, user 28 Nov); ACGIH TLVs/BEIs; EN/ISO standards; NFPA standards; Bretherick's; commercial SDS platforms |
| **U – unverified** | terms not yet read; treated as L until classified | NITE Japan-GHS, NIST Chemistry WebBook (NIST Standard Reference Data may be covered by a statutory copyright exception, so public domain is not assumed), OECD QSAR Toolbox, IUCLID data, EPA datasets (US Government works, but per-dataset terms to be read) |

## 4. Classification interface

### 4.1 What the calculator provides (Classification `be42ceb`, with #46 and #47)

- EU CLP Annex I mixture rules (consolidated 01.07.2026) with a calculation trail, and Articles 26, 27 and 28.
- Physical hazards other than flammable liquids are manual entries. Bridging principles and tested-mixture data are not
  modelled (the calculator's own README).
- **#46** (draft, CI green) replaces the 21-code P catalogue with the full Annex IV Part 1 table keyed by hazard class and
  category, with conditions.
- **#47** (draft, CI green) adds "Export for SDS" (`sds-classification/1`).
- #46 and #47 merge cleanly with each other, with `main` (unchanged since 16 Nov) and with the newer #48/#49 (Mexico and
  Korea GHS engines, separate files).

### 4.2 The interface is a formal, versioned contract

`sds-classification` is owned by Classification and versioned there. The JSON Schema file lives in Classification and a
pinned copy lives in SDS_Section_by_Section. The SDS side validates every file before use:

- **Unknown `schema` value:** error "unsupported classification schema X (supported: …)"; nothing is evaluated.
- **Unknown `decision` value, unknown `conditionKind`, unknown `basis`:** error, naming the field and the value.
  Not ignored.
- **Unknown or missing regulatory version:** error, or "not checked" for the rules that depend on it. Never assumed
  current.
- **Missing optional field:** the rules that need it report "not checked: classification export lacks X".

**Field-by-field review of #47 against the required interface (5 Dec 2026):**

| Required | In #47 (`sds-classification/1`) | Gap → proposed change in Classification (schema 1.1, before #47 is merged) |
|---|---|---|
| Schema version | `schema` | — |
| Engine version | `engine.name/module/repo`; `commit: null` in the browser | **gap**: a build-time `ENGINE_VERSION` (tag or commit) stamped into `engine.js` and the page, with a test |
| Regulatory version | free text `engine.basis` | **gap**: structured `regulatory_versions` — Annex I mixture rules consolidation; Annex IV table CELEX and consolidation (#46); Annex VI if used |
| Jurisdiction | `"EU"` constant | adequate (EU-only engine). GB is handled on the SDS side (4.5) |
| Product identification | `mixture.name` | **gap**: product code/UFI/supplier fields (optional) |
| Substance or mixture | — | **gap**: `sds_type` |
| Ingredient identities and concentrations | `name, cas, pct` | partial: add EC/index number and range (min/max) where entered |
| Ingredient classifications | `h` only | **gap**: per-ingredient categories, SCLs, M-factors, ATEs and `valueSource` (already stored in the calculator) |
| Finished-product classification | `classification[]` with `class, category, qualifier, label, h, signal_word, pictograms, basis` | — |
| H, EUH, signal word, pictograms | `label.*` | — |
| Selected P and all candidates with decisions and reasons | `p_statements_selected`, `p_statements_candidates[].decision/reason/basis/triggeredBy` | — |
| Assignment conditions | `condition`, `conditionKind` (with #46 only) | add `catalogue: "annex-iv-full" \| "partial-21"` so a consumer can tell "not eligible" from "not in a partial catalogue" |
| Outstanding uncertainties | `warnings, notes, incomplete, nodata, p_review`, trail status | partial: add a structured `uncertainties[]` (code, hazard, text) for "not modelled" items (bridging principles, untested physical hazards, provisional M-factors) |
| Manual entries and evidence | `manual_classifications[{label, h}]` | **gap (Q4)**: `evidence_type` (measured / calculated / supplier-provided / manually assigned), method or test standard, report reference, date, assessor; the calculator UI needs these fields |
| Physical and chemical properties | state, flash point, IBP, viscosity at 40 °C, pH | adequate for what the calculator uses. Other properties belong in the product file (section 5); duplicating Section 9 data in the calculator is avoided |

**Candidate decision vocabulary as implemented (#46):**

| Decision | Meaning | Recommender treatment |
|---|---|---|
| `proposed` | on the draft label | label set; an SDS input like any eligible statement |
| `not selected` | eligible, outside the six | SDS input (Q5); listed as "eligible, not on label" |
| `redundant` | Annex IV "omit where…" or Article 28(1) | SDS input only if the requirement is not already covered by the stronger statement |
| `excluded` | manually excluded with a reason | carried with the user's reason; not used unless a rule independently requires the information |
| `condition pending` | Annex IV condition not confirmed | conditional recommendation; condition text shown; resolved by product evidence |
| `class to confirm` | H-code fits several classes | "class to confirm" item; the statement is not used until the class is known |

"Not eligible" is not a decision: ineligible statements are never in the candidate list. On `main` (before #46) the list
is a partial 21-code catalogue. The adapter therefore refuses to treat a missing statement as "not eligible" unless
`catalogue == "annex-iv-full"`. Otherwise every Annex IV statement for the class is reported as "not checked:
partial catalogue".

### 4.3 Label selection versus SDS recommendations (Q5, user decision)

- The label set (Section 2.2) is the engine's `proposed` decisions. The SDS recommender never changes it.
- Sections 4–7 and 10 consider **every** candidate, including those not selected or omitted as redundant. Being
  eligible is not enough to include a statement. Each recommendation is assessed on:
  1. hazard class and category;
  2. the Annex IV assignment condition;
  3. product characteristics (physical state, form, volatility, packaging);
  4. intended use and audience;
  5. jurisdiction;
  6. the REACH Annex II subsection requirement the information serves;
  7. product-specific evidence.
- Recommendations are driven by **Annex II information requirements for the classified hazards**. P-statements are one
  input to them, not the definition. Many required items have no P-statement, for example unsuitable extinguishing
  media (5.1) and hazardous decomposition products (10.6). Conversely, some P-statements, such as P101–P103, have no SDS
  section consequence.

### 4.4 Physical hazards (Q4, user decision)

Manual physical-hazard classifications are entered in the calculator with Annex VI codes and carry evidence:

| Field | Values |
|---|---|
| `evidence_type` | measured \| calculated \| supplier-provided \| manually assigned |
| method | e.g. the UN Manual of Tests and Criteria test, or the Annex I provision used for a calculated result |
| reference | test report or supplier document reference |
| date | — |
| assessor | — |

- Physical hazards are **never inferred from ingredient classifications**. Where a hazard needs product-specific test
  data and none is recorded, the export carries an uncertainty and the recommender reports "missing product test data".
- "Calculated" is allowed only where Annex I Part 2 provides for a non-test route. The provision is cited.
  Clause-by-clause verification is a pending item.

### 4.5 Jurisdictions

- **EU:** the export is used as it stands.
- **GB:** the EU classification is used with a mandatory warning. EU-only hazard classes (EUH380–EUH451; absent from
  GB CLP Annex III as read on 27 Nov 2026) are flagged and kept off GB recommendations.
  - The per-ingredient GB MCL comparison is classification logic. **Challenge C4:** it belongs in Classification (a future
    GB mode), not in the SDS repository.
  - In Stage 1 the SDS side only reports "GB MCL comparison: not checked".
- **US:** checker only, with OSHA Appendix C wording where verified. No US recommendations.

## 5. Product file (`sds-product/1`)

Product data that the classification export does not hold. Every property carries its evidence; a missing value is
`null` with a reason, never a default.

```json
{
  "schema": "sds-product/1",
  "product": {"name": "Example Degreaser", "sds_type": "mixture", "jurisdictions": ["GB"],
              "audience": ["professional"], "identified_uses": ["Industrial degreasing"], "packaging": ["20 L steel drum"]},
  "classification_file": "example.sds-classification.json",
  "properties": {
    "physical_state": {"value": "liquid", "evidence": {"type": "measured", "ref": "QC-2026-114", "date": "2026-10-02"}},
    "flash_point_c":  {"value": 45, "evidence": {"type": "measured", "method": "EN ISO 2719", "ref": "LAB-77"}},
    "vapour_pressure_kpa_20c": {"value": null, "reason": "not measured"},
    "ph": {"value": 7.5, "evidence": {"type": "supplier-provided", "ref": "TDS rev 3"}}
  },
  "facts": {
    "stabiliser": {"value": null, "reason": "not known"},
    "control_temperature_c": {"value": null, "reason": "not applicable"},
    "antidote": {"value": null, "reason": "none established"}
  },
  "evidence": [{"id": "LAB-77", "type": "experimental", "title": "Flash point test", "date": "2026-10-02", "location": "local/evidence/LAB-77.pdf"}]
}
```

Evidence documents stay in `local/`; the product file holds references. Supplier SDSs are evidence of class
"supplier-provided"; their wording is never copied into recommendations.

## 6. Rules (one model for review and authoring)

### 6.1 Rule record

Rules are data (`rules/<section>.json`), with code only for validators. Each rule has the following fields:

| Field | Content |
|---|---|
| `id` | the existing checklist ID where one exists (e.g. `7-B3`), so the Sheet, coverage and regression stay aligned |
| `section`, `subsection` | SDS location |
| `jurisdictions`, `regulatory_versions` | e.g. `["EU","GB"]`; version ids from `data/legal/versions.json`, with applies-from/until |
| `sds_types` | substance, mixture |
| `triggers` | hazard class/category keys (`flammable_liquids|1`), H/EUH codes as fallback, candidate decisions (e.g. P411 not `class to confirm`), properties and facts |
| `conditions` | additional applicability (physical form, audience, use, property thresholds with their source) |
| `requires` | information that must be present: concept keys shared with `textinterp.SYNONYMS` (e.g. `store:temp`) |
| `recommends` | recommended (not mandatory) information, with its basis |
| `evidence_required` | product facts or evidence needed before the information can be stated (e.g. `facts.control_temperature_c`) |
| `validator` | review mode: name of the text-matching function (existing checker logic) |
| `phrase_refs` | SDS-Phrases ids (empty until the library exists); official H/P wording from `data/legal` |
| `source` | legal text and clause, with version; or guidance (marked non-binding) |
| `basis`, `severity` | 6.2; fail/warning/info semantics as today |
| `limitations` | known gaps, e.g. "H-code fallback cannot tell organic peroxide from self-reactive" |

The existing checklist rows map onto this record:
- **B rows** (classification-driven) → `triggers` and `requires`.
- **A rows** (structure and content) → `requires` with `triggers: always`.
- **C rows** (consistency) → cross-section validators.
- **D rows** (reference data) → Stage 2.

The 6.4–6.6 tables (carried over from version 1) list each row's stage.

### 6.2 Recommendation categories: two separate axes (challenge C2)

The nine categories in the 5 Dec instruction mix two questions: *why* the information is needed, and *what supports
it*. One recommendation can be a mandatory requirement and also conditional on evidence. Each recommendation therefore
carries:

| Axis | Values |
|---|---|
| `basis` (why) | `mandatory` (binding legal requirement) \| `classification-derived` (follows from the classification via Annex II/IV) \| `good-practice` (recognised non-binding guidance) |
| `evidence` (what supports it; list) | `regulatory-text` \| `scientific` \| `supplier` \| `experimental` \| `calculated-or-predicted` \| `none` |
| `applicability` | `confirmed` \| `conditional` (an Annex IV or product condition is open) \| `potential-ingredient-concern` (7.3) |
| `verification_status` | `verified` \| `requires-manual-review` \| `unverified` |

These axes reproduce all nine requested categories:

| Requested category | Encoding |
|---|---|
| mandatory | `basis=mandatory` |
| classification-derived | `basis=classification-derived` |
| scientific evidence | `evidence ∋ scientific` |
| good practice | `basis=good-practice` |
| supplier information | `evidence ∋ supplier` |
| experimental evidence | `evidence ∋ experimental` |
| calculated or predicted | `evidence ∋ calculated-or-predicted` |
| conditional | `applicability=conditional` |
| unverified | `verification_status=unverified` |

There are no confidence scores.

### 6.3 Recommendation record and statuses

Each recommendation has the following fields:
- `rule_id`, `subsection`;
- `information` (what must be conveyed), `reason` (trigger trace), `evidence[]`, `sources[]` (id, URL or reference,
  version, retrieval date);
- `jurisdiction`, `applies_to` (finished product / ingredient X);
- `open_conditions[]`, `verification_status`;
- `wording` (official H/P wording, or a phrase id, or `null` with "information requirement only").

Every evaluated rule ends in one status: **passed** (review mode only, with what was matched), **failed**, **warning**,
**not applicable** (with the reason), **not checked** (with the reason, e.g. missing export field, source unavailable,
Stage 2), or **condition pending**. The report lists rules by status. The counts must add up to the rule count, so no
rule disappears silently.

### 6.4–6.6 Checklist rows by stage (from version 1)

#### 6.4 Rows that invert directly (stage 1)

| Section | Rows | Generated item | Source cited in the output |
|---|---|---|---|
| 2.2 | — | signal word, pictograms, H/EUH, P (engine) with official wording | Annex III/IV bundle, engine commit |
| 4.1 | 4-A6, 4-A7, 4-B1-B6 | route-by-route first aid: P301/P330/P331, P302/P352, P303+P361+P353, P305+P351+P338, P304+P340, P308+P313, P335/P334, P306+P360, P336+P315; "do not induce vomiting" (H304/H314); first-aider protection; clothing removal | CLP Annex IV conditions; Annex II 4.1.2 |
| 4.1/4.3 | 4-A8, 4-B5 | urgency wording for P310 classes; medical advice for CMR/STOT | CLP Annex IV P310, P308+P313 |
| 4.2 | 4-C2, 4-A10 | symptoms keyed to each classified health hazard, using the H-statement wording (e.g. H319 "Causes serious eye irritation") plus library symptom phrases marked "verify" | Annex III; phrase library |
| 5.1 | 5-A4, 5-B1, 5-B5, 5-C3 | suitable/unsuitable media from form, flammability and water reactivity; P370+P378 media; water jet unsuitable for flammable liquids | Annex IV P370+P378 conditions; phrase library |
| 5.2 | 5-A5, 5-B4 | burst/explosion hazard (H280/H229), flammable vapour (H224-H226) | H-statement wording |
| 5.3 | 5-A6, 5-B2, 5-B3, 5-B4 | SCBA and protective clothing; explosion-risk and leaking-gas-fire statements (P370+P372+P380+P373, P377, P381, P370+P376) | Annex IV |
| 6.1-6.4 | 6-A6, 6-A7, 6-B1-B5 | ignition sources (P381), non-sparking tools, keep out of drains (P273), collect spillage (P391), absorb (P390), water-reactive spills, dust control, respiratory protection reference, cross-references to 8 and 13 | Annex IV; Annex II 6.1.1-6.4 |
| 7.1-7.2 | 7-A4, 7-A5, 7-A6, 7-B1-B14 | P210, P233, P240-P243, P403(+P235), P220, P420, P244, P411, P234, P410(+P412), P231+P232, P402+P404, P222, P407, P413, P401, P250, P406, P261/P271, P272, P273, P282; hygiene and incompatibility handling; storage basics | Annex IV; Annex II 7.1.1-7.2 |
| 10.1-10.4 | 10-A7, 10-A9, 10-B1-B17 | reactivity/stability statements consistent with the classification (never "no hazardous reactions" for a reactivity class); heat/ignition/static; aerosol/gas burst and 50 °C; unstable gas; explosive (shock, friction, static); self-reactive/organic peroxide temperature; pyrophoric air; self-heating; water-reactive (water in 10.5, moisture in 10.4, gas named); oxidiser vs combustibles; H290 metals; EUH019/044/031/032/206/018/209/207 | H/EUH wording; Annex IV conditions; Annex II 10.x |
| all | 4-A1-A5, 5-A1-A3, 6-A1-A4, 7-A1-A3, 10-A1-A6 | headings, numbered subsections (EU/GB) or App D elements (US), "no data" statements with a reason slot | Annex II Part B; App D |

#### 6.5 Rows that belong to later stages

| Rows | Why | Stage |
|---|---|---|
| 10-A8, 10-A13, 10-C4, 10-C5, 10-D1, 10-D4-D6, 5-C1, 5-C2, 6-C1, 7-C1, 4-D1-D3, 5-D1, 6-D1, 7-D1 | need ingredient identities, concentrations and reference data | 2 |
| Section 8 rows (draft) | need OEL lists and the Section 8 checks | 3 |

#### 6.6 Rows that cannot be inverted (the draft carries a placeholder and a "needs data" flag)

| Rows | Missing fact | Handling |
|---|---|---|
| 4-B7 | antidote / specific treatment (P320/P321 classes) | placeholder unless `facts.antidote` given |
| 4-A9 | none (a "don't" rule) | generator never writes clinical steps into 4.1 |
| 6-A5 | suitable fabric for responders' clothing | placeholder; filled in stage 3 from Section 8 glove/clothing data if available |
| 7-A7 | specific end uses / exposure scenario | from `product.identified_uses`; otherwise placeholder |
| 7-B3, 10-B7 | storage/control temperature for self-reactives and organic peroxides | from `facts.control_temperature_c` / label P411; else "needs data" (never guessed) |
| 10-A10, 10-A11 | stabiliser name and conditions; polymerisation conditions | from `facts.stabiliser`; else "needs data" |
| 10-A15 | test method for SADT/decomposition values | from `facts.test_methods` |
| 10-B6 | desensitised explosive: shelf life, verification method | from `facts`; else "needs data" |
| 10-A16 | which nanoform each statement covers | from `facts` |
| 10-C3, 10-C7, 7-C2 | consistency with Section 9 / NFPA ratings | checked in the closed loop when the user supplies those values |
| 10-J1, 2-L1, 2-L2, X-R1 | checks on an existing document (jurisdiction, label text, duplicates) | not generators; run in the closed loop |
| info / good-practice rows (e.g. 4-C3, 7-C4, 7-B12) | not legal duties | offered as optional phrases, marked "good practice" |

## 7. Mixture safeguards

- **No automatic transfer of substance-level information to the mixture.** An ingredient's hazard or reference record
  becomes a mixture recommendation only through the mixture classification (from the export), or through a mixture
  property or test.
- **Four levels**, each labelled in the output:
  1. confirmed mixture-level information (classification, measured property);
  2. supported by the mixture classification;
  3. ingredient-derived potential concern, needing mixture-specific evidence (`applicability=potential-ingredient-concern`);
  4. not applicable to the finished product (with the reason, e.g. "ingredient hazard below the classification limit;
     mixture not classified for it").
- **The factors considered are recorded per recommendation:** concentration (from the export), mixture classification,
  physical state, pH, flash point, viscosity, solubility, interactions, stability, product tests, intended use, exposure
  potential, supplier information. A factor that is unknown is reported as unknown.
- **Never invented:** product properties, test results, storage or control temperatures, glove breakthrough times,
  extinguishing media, antidotes, exposure limits. Without evidence the output is an information requirement.
- The existing concentration bands in `config/reference_gating.json` (> 10 %, 1–10 %, < 1 %) are **screening heuristics
  for prioritising reference data in review mode**, agreed by the user. They are not scientific thresholds, and the
  output says so where they are applied (challenge C3).

### 7.1 Peroxide-forming substances (Q11, user decision: pending)

No fixed concentration threshold is adopted. When the evidence is reviewed, the assessment will record:
- structure class;
- concentration and mixture composition;
- potential for accumulation, including evaporation and concentration during use or storage;
- stabilisers and inhibitors, and whether they need oxygen;
- storage conditions (time, light, air, temperature);
- product-specific test evidence.

Until the Prudent Practices table (to be uploaded) and other evidence have been reviewed:
- the strong-former list stays empty;
- any peroxide finding is a **conditional recommendation requiring competent-person verification**, never definitive
  safety wording.

Version 1's recommendation to align the below-1 % rule with the 1–10 % rule is withdrawn.

## 8. Sources and lookup status

`data/sources.json` lists every source with its licence class (3.5), version and retrieval date. Each lookup records
one status:

| Status | Meaning |
|---|---|
| `retrieved` | fetched now, content parsed and validated |
| `available-locally` | valid local record, with its snapshot date |
| `not-found` | source answered; no record |
| `unreachable` | network or bot protection |
| `restricted` | licence class C or not permitted |
| `outdated` | older than the source's freshness rule |
| `not-applicable` | — |
| `requires-manual-review` | e.g. GESTIS, ECHA |

A file existing on disk is not evidence: `available-locally` requires a parsed record with a matching key and checksum.
An unavailable source never supports a recommendation; its rules report "not checked". The existing `lookup.py`
status values are mapped onto this list in Stage 2.

## 9. Phrases

- **Official wording** comes from `data/legal`: H/EUH from Annex III, P from Annex IV (EUR-Lex text), GB from
  legislation.gov.uk.
- **Other wording** comes from SDS-Phrases' own library (original wording, licence class R) by phrase id. Each phrase
  has applicability conditions, jurisdiction and language variants, a version and an approval status.
- Until that library exists, Stage 1 outputs information requirements, with `wording: null`, rather than free text.
- eSDScom is not used (class C). Its hashes and structure codes in SDS-Phrases are a licence question for the user
  (review document).

## 10. Closed loop and independence

- The authoring output is converted to the checker's in-memory SDS model and reviewed. Every failure must correspond to
  an information requirement the recommender already reported as missing. Any other failure is a recommender or checker
  bug.
- **Limitation:** checker and recommender share the rule table, so agreement between them is not independent
  evidence. Acceptance therefore also needs independent expected results (`docs/stage1_plan.md`, section 6):
  - expected recommendations derived by hand from Annex I/II/IV for golden cases, reviewed by the user;
  - Annex I label tables as a second legal source;
  - real supplier SDSs as comparison documents, not as truth.

## 11. Later stages and additional resources

### 11.1 Stages 2 and 3

- **Stage 2** (ingredient evidence) uses the local reference database through `refgate` and the element rule from
  version 1:
  - 10.5 families and named reagents with record and snapshot date;
  - 10.6 and 5.2 products by element;
  - 7.2 segregation mirroring 10.5.

  It adds the safeguards of section 7: every ingredient-derived item is a potential concern until mixture evidence
  supports it. Annex VI Part 3 is bundled here for harmonised-entry checks (licence class R).
- **Stage 3** (Section 8) starts after the Section 8 checks are coded:
  - OELs come only from bundled lists with list, edition and date;
  - PPE is matched to hazards via the P280/P284/P283/P282 conditions and HSG53;
  - glove material and breakthrough time remain "needs data".

### 11.2 Additional authoring resources (review of the 5 Dec list against "SDS Resources by Section")

Compared with the Resources tab snapshot of 27 Nov 2026 (65 resources). "Duplicate" means the tab already covers it;
"addition" means it is new. Licence classes are from 3.5, and none of the 3.5 findings for new items are verified yet
(class U). None of these is integrated in Stage 1.

| Resource | Duplicate or addition | SDS sections | Authoring use | Reliability | Regulatory standing | API / download | Offline | Licence | Integration effort | Suggested stage |
|---|---|---|---|---|---|---|---|---|---|---|
| eSDScom phrase catalogue | duplicate ("Cefic ESCom / SDScom XML") | all | high (standard phrases) | curated industry | none (industry standard) | licensed download | yes | **C** (no licence) | low if licensed | not planned |
| EPA CompTox Dashboard | **addition** | 9, 11, 12 (some 2, 8) | medium: experimental and predicted data, identifiers | mixed; predictions marked | none in EU/GB | APIs (key needed) and bulk downloads | yes (bulk) | U (US Government work; per-dataset terms) | medium | 2+ (9, 11, 12) |
| PubChem PUG-View | duplicate (PubChem) | 4–10 | access method for annotations | depositor-dependent | none | REST | cache | depositor content excluded (user decision) | low, but mostly excluded | identifiers only |
| NITE Japan-GHS classifications and rationale | **addition** | 2, 9–12 (supports 4–10) | medium: independent classification rationale per substance | government expert review | Japan only; evidence, not EU/GB law | per-substance downloads | yes | U | medium | 2 (evidence for review) |
| OECD QSAR Toolbox | **addition** | 9, 11, 12 | low for 4–7/10; read-across support | depends on use; predictions | accepted with justification under REACH | desktop; API not verified | yes | U (free registration) | high | later |
| NIST Chemistry WebBook | **addition** | 9 (supports 5, 10) | medium: phase data, vapour pressure, thermochemistry | high (evaluated data) | none | web; no bulk API verified | cache | U (see 3.5) | medium | 2 (Section 9 support) |
| EPA ECOTOX | **addition** | 12 | high for Section 12 | curated literature | none | bulk ASCII download | yes | U | medium | Section 12 stage |
| EPA EPI Suite, ECOSAR, OPERA | **addition** | 9, 12 | predictions where no data | model-dependent; `calculated-or-predicted` only | screening only | desktop / downloadable | yes | U | medium–high | later |
| OECD Harmonised Templates | **addition** | 9, 11, 12 | evidence data model, not content | n/a | standard formats for REACH/IUCLID | XSD downloads | yes | U (OECD) | low (schema reference) | design reference now |
| IUCLID | **addition** | 1–3, 8, 9, 11, 12 | high when the user holds dossiers | own data | REACH dossier format | desktop/server; i6z export | yes | own data / U for software | high | later (own dossiers) |
| ECHA Use Maps | **addition** | 1.2, 7, 8 | medium: standard use descriptors | sector-curated | non-binding | downloads | yes | U (ECHA terms unverified) | medium | Section 8 stage |
| SUMI and LCID methodologies | **addition** | 7, 8 (mixtures) | high for mixture exposure information | industry methodology | non-binding guidance | documents | yes | U | medium | Section 8 stage |
| GB Mandatory Classification List | duplicate (GB MCL) | 2 (drives 4–10) | high | statutory | binding in GB | downloadable list (to verify) | yes | likely R (OGL) — verify | low | Classification GB mode (C4) |
| EU CLP Annex VI | **addition** (tab lists C&L Inventory, not Annex VI itself) | 2, 3 (drives 4–10) | high | statutory | binding in EU | EUR-Lex | yes | R | low (extend `legal_tables.py`) | 2 |
| ECHA mixture classification guidance | duplicate ("ECHA Guidance on CLP criteria") | 2 | reference for Classification | authoritative guidance | non-binding | PDF (bot-protected here) | manual | L | manual | reference only |
| Supplier SDSs and TDSs | **addition** (as a formal evidence type) | all | high as product evidence | variable; not assumed correct | evidence only | user files | yes (`local/`) | L | low | 1 (evidence references only) |
| Internal laboratory and product test data | **addition** | 9, 10, 2 (physical hazards) | highest for product-specific facts | method-dependent | supports classification | user files | yes (`local/`) | own data | low | 1 (product file) |

## 12. Decisions and challenges

### 12.1 Decisions (5 Dec 2026 supersedes 28 Nov where they differ)

| # | Question | Decision |
|---|---|---|
| 1 | Engine repository | **user:** ConorTttttt/Classification |
| 2 | Adapter route | **user:** Export for SDS (#47), treated as a formal versioned interface (4.2); schema 1.1 gaps to close before merge |
| 3 | GB and US | **user:** GB uses the EU classification with a warning and EU-only class flags; US is checker-only (Appendix C wording where verified) |
| 4 | Physical hazards | **user (5 Dec):** manual entries with Annex VI codes **plus evidence type and reference**; never inferred from ingredients; missing tests flagged (4.4) |
| 5 | Label vs Sections 4–7, 10 | **user (5 Dec):** label = `proposed`; SDS considers all candidates, but eligibility ≠ inclusion; seven factors assessed; basis kept separate (4.3, 6.2) |
| 6 | Labelling-packaging assistant | **user (5 Dec):** kept separate from the recommender, no duplicated functionality |
| 7 | Phrase library | **user:** own wording in SDS-Phrases; no eSDScom |
| 8 | Restricted excerpts | moved off the working branch; still in `main` until PR #2 merges, and in history (review document) |
| 9 | EUR-Lex and eCFR | **user:** may be bundled with attribution |
| 10 | US wording | **user (5 Dec):** OSHA Appendix C for US checking where verifiable; US authoring out of scope |
| 11 | Peroxide formers | **user (5 Dec):** no fixed threshold without justification; factors in 7.1; pending the Prudent Practices table and other evidence |
| 12 | Packaging | **user (5 Dec):** CLI + HTML; engine independent of the interface |
| 13 | Visibility | **open:** all three repositories are public on 5 Dec; the user's decision to make SDS_Section_by_Section private has not taken effect |

### 12.2 Challenges to the 5 Dec instructions (for the user's decision)

- **C1 – SDS-Phrases already holds requirement logic.** Its integration branch has a REACH Annex II requirement
  registry and an SDS assessment engine. Building Stage 1's rule table separately would create the duplication the
  instructions forbid.
  - Recommendation: the requirement registry moves to (or is consumed by) SDS_Section_by_Section as the *requirements*
    layer, linked by `requirement_ids` from each rule.
  - SDS-Phrases keeps phrases only. Its open PRs #4–#11 (all contained in `integration/offline-eu-gemini`) are not merged
    until this is decided.
- **C2 – the nine evidence categories are two axes** (6.2). Encoding them as one list would force a false choice, for
  example between "mandatory" and "conditional".
- **C3 – existing fixed thresholds.** The review-mode concentration bands are heuristics, not science. They stay, but
  are labelled. The same scrutiny the user asked for on peroxide formers applies to them.
- **C4 – the GB MCL check is classification logic** and belongs in Classification.
- **C5 – P-statements are not SDS requirements.** Annex II requirements for the classified hazards drive the
  recommendations; P candidates inform them (4.3).
- **C6 – circularity.** Shared rules make the closed loop self-confirming. Independent expected results are required for
  acceptance (10).
- **C7 – the H-code fallback is weak.** Stage 1 should require class/category from the export (#46/#47). H-code-only
  input yields "class to confirm" items, not guesses.
- **C8 – the default branch.** SDS_Section_by_Section's GitHub default branch is the working branch
  `claude/optimistic-archimedes-8f7gws`, not `main`. Recommend setting it back to `main` (a settings change for the user).

