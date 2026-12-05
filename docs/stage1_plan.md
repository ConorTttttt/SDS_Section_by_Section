# Stage 1 implementation plan (for approval; not started)

Scope: classification-driven recommendations for SDS Sections 4, 5, 6, 7 and 10; EU and GB; substances and mixtures.
Design: `docs/recommender_design.md` (version 2). Repository and licensing review: `docs/repository_review_2026-12-05.md`.

## 1. What already exists

| Area | Exists | Where | Verified |
|---|---|---|---|
| Review of existing SDSs (EU/GB/US), Sections 4–7 and 10 | yes | `tools/check_s4.py`, `check_s567.py`, `check_s10.py`, `sds_text.py`, `report.py` | 19 regression cases, 8 frozen blind cases, CI |
| Text interpretation (negation, no-data, cross-references, synonyms) | yes | `tools/textinterp.py` | unit tests |
| Reference-data gating (bands, physical form) | yes | `tools/refgate.py`, `config/reference_gating.json` | unit tests; review mode only |
| Not-run lists | yes | `tools/coverage.py`, `checklist/coverage.csv` (Sheet master) | CI sync check |
| Bundled CLP tables (Annex IV Part 1, Annex I P lists, class/category → H, Annex VI codes) | yes | `data/legal/`, `tools/legal_tables.py` | `tests/test_legal_tables.py` |
| Independent check of the calculator's Article 28 | yes | `tools/verify_p_calculator.py`, `tools/pcalc_harness.js` | `docs/calculator_verification.md` |
| Full Annex IV candidates with decisions and conditions | yes (draft) | Classification#46 | CI; Annex I cross-check (105 checks) |
| Classification export | yes (draft, schema 1) | Classification#47 | CI; browser check |
| Requirement inventory for REACH Annex II (247 candidate entries) | yes (unreviewed) | SDS-Phrases `integration/offline-eu-gemini` | marked "pending legal and extraction review" |
| Recommendation engine, product file, source registry, HTML report | **no** | — | — |

## 2. Reuse

| Reused as is | For |
|---|---|
| `textinterp.py` | review-mode validators and the closed loop |
| `data/legal/*`, `legal_tables.py` | Annex IV conditions, official P wording, class/category keys |
| `coverage.py` / `coverage.csv` | rule IDs and implementation status (extended, not replaced) |
| checker functions | review mode, and the closed loop on drafts |
| `run_regression.py` | extended with authoring cases (same runner, new case type) |
| `verify_p_calculator.py` fixtures | interface tests (real exports from #46/#47 engines) |
| `dedupe.py` | merging recommendations that several rules produce |

Possibly reused, depending on decision C1:
- the SDS-Phrases Annex II registry, as the requirement layer that rules link to by `requirement_ids`;
- its supplier-intake code, for future review-mode input formats.

## 3. Refactoring needed

1. **Extract applicability from the checkers.**
   - **What moves:** the B-row triggers in `check_s4/s567/s10` (H-code sets, physical-form conditions, Annex IV
     condition handling) move into `rules/s04.json`, `s05.json`, `s06.json`, `s07.json` and `s10.json`, using the rule
     record of design 6.1.
   - **What stays:** checkers keep their text-matching code as named validators.
   - **Safety:** behaviour-preserving. Every regression and blind expectation must be byte-identical before and after.
2. **Class/category triggers.** Checkers trigger on H-codes parsed from Section 2. Rules gain class/category keys, with
   an H-code fallback that reports "class to confirm" for H240–H242, H250 and H261 instead of guessing. In review mode
   the H-code path stays, so existing results do not change.
3. **Status model.** Checkers emit fail/warning/info, with Not-run lists. The engine adds per-rule statuses (passed,
   failed, warning, not applicable, not checked, condition pending) without changing the existing finding output that
   the regression compares.
4. **Lookup status.** `lookup.py` statuses map onto design 8 (Stage 2; only the interface is defined in Stage 1).

## 4. Proposed file structure

```
sdsengine/                       # Python package, stdlib only; no UI code
  __init__.py                    # review(), recommend(), improve() → report objects
  interface/
    classification.py            # load + validate sds-classification (schema registry, decision vocabulary)
    product.py                   # load + validate sds-product/1
    schemas/sds-classification-1.json, sds-classification-1.1.json (pinned copies), sds-product-1.json
  legal/
    tables.py                    # data/legal loaders, versions.json, Annex IV conditions
  rules/
    model.py                     # rule record, loader, schema validation, ID ↔ coverage.csv check
    applicability.py             # triggers/conditions over classification + product → applies / not / pending / not checked
  recommend/
    engine.py                    # authoring mode
    candidates.py                # P-candidate decisions → inputs (design 4.2 table)
    mixture.py                   # safeguards (design 7): levels, factors, "never invent" guards
  review/
    adapter.py                   # wraps existing checkers; maps findings to rule statuses
  evidence/
    sources.py                   # data/sources.json, licence classes, lookup statuses
  report/
    model.py                     # report object, status counts, deterministic ordering
    json_out.py, html_out.py     # deterministic (sorted keys, fixed timestamp from --date)
  cli.py                         # sds review | recommend | improve | validate
rules/                           # s04.json s05.json s06.json s07.json s10.json (+ schema.json)
data/legal/versions.json         # regulatory version registry
data/sources.json                # source registry
schemas/recommendation-1.json, report-1.json
tools/                           # existing scripts stay; checkers read rules/ after refactor 3.1
tests/                           # unit tests (below)
regression/authoring/            # golden cases: classification + product inputs, independent expected results
```

`sdsengine` is imported by `tools/*` (not the reverse). That keeps the engine independent of the CLI and of any future
interface.

## 5. Implementation sequence

Each step ends with all existing tests and regressions unchanged.

| # | Step | Depends on | Output |
|---|---|---|---|
| 0 | User decisions (section 8) | — | approvals |
| 1 | Interface: JSON Schema for `sds-classification` 1.1 in Classification (extend #47, if approved); pinned copy and validator in `sdsengine/interface` | 0 | validator; fixtures from real exports (main, #46, #46+#47); explicit errors for unknown schema, decision or version |
| 2 | Regulatory version registry (`versions.json`); verify each Stage 1 source clause against the 01.07.2026 consolidation and REACH Annex II as currently consolidated | — | registry; "applies from" notes |
| 3 | Rule model + extraction refactor (3.1), section by section: 10, 4, 5–7 | 2 | `rules/*.json`; checkers read them; byte-identical regression |
| 4 | Applicability engine and product file (`sds-product/1`), with evidence types | 1, 3 | per-rule statuses for a classification + product input |
| 5 | Authoring: recommendations from rules + candidate decisions + Annex IV conditions; mixture safeguards; "never invent" guards | 4 | recommendation records (design 6.3) |
| 6 | GB handling: warning, EU-only class flags, "GB MCL: not checked" | 5 | — |
| 7 | Reports: JSON (schema-validated) and HTML; status counts; rules not evaluated with reasons | 5 | deterministic output |
| 8 | Closed loop: recommendations → checker model → review | 5 | mapping of every checker failure to a reported missing item |
| 9 | Improvement mode (review findings joined to recommendations by rule ID) | 7, 8 | revisions report |
| 10 | Golden cases and acceptance run (section 6) | 1–9 | acceptance report for the user |

Step 9 can move to Stage 1b if time is short. It reuses steps 3–8 and adds no new rules.

## 6. Testing plan

**Unit tests**
- interface validation: unknown schema, decision, `conditionKind`, version, missing field;
- rule schema and the ID ↔ `coverage.csv` match;
- applicability truth tables;
- mixture safeguards;
- deterministic output (two runs byte-identical);
- offline (the socket layer patched to raise; every rule still ends in a status).

**Golden authoring cases** (`regression/authoring/`). Inputs are classification exports produced by the real calculator
(#46+#47) plus product files. Each needs **independent expected results**:
- hand-derived from Annex II/IV (clause cited per item);
- cross-checked with the Annex I label tables;
- reviewed by the user before freezing (challenge C6).

| Case | Covers |
|---|---|
| G1 substance: Flam. Liq. 2, Eye Irrit. 2, STOT SE 3 (narcotic) | pure substance; conditional P233/P240–P243 (condition pending) |
| G2 mixture: Skin Corr. 1B, Acute Tox. 4 (oral), Aquatic Chronic 2 | several classes at once; redundancy (P331 beside P301+P330+P331, if H304 is added) |
| G3 not classified | no classification-derived recommendations; A-row structure only; "no finding ≠ pass" |
| G4 = G2 for GB, plus an ED HH 1 outcome | EU vs GB; EU-only class flagged and kept off |
| G5 manual "H242" without a class code | ambiguous H-code → class to confirm |
| G6 manual entry with H-codes only and no category | missing class/category → not checked |
| G7 mixture with 0.5 % Skin Sens. 1 ingredient, not classified for sensitisation | ingredient hazard not applying to the mixture; EUH208 handling |
| G8 Org. Perox. CD without control-temperature evidence | missing product property → information requirement; nothing invented |
| G9 flash point: supplier 45 °C vs measured 21 °C | conflicting evidence reported, not resolved |
| G10 Water-react. 2 solid | Sections 5 and 10 water requirements; physical-hazard evidence types |
| G11 aerosol (Aerosol 1) | gases, pressure, 50 °C |
| G12 export from `main` (partial catalogue) | "not checked: partial catalogue" |
| G13 unknown schema version; unknown decision; regulatory version "2031" | explicit validation errors |
| G14 offline, with a rule needing a Stage 2 source | not checked (source unavailable) |

**False positives and negatives.** Each golden expected file lists items that must *not* appear (false-positive
guards) as well as items that must. Duplicates are checked by (rule, subsection, information) key.

**Review mode.**
- All 19 regression cases and the 8 frozen blind cases stay unchanged.
- The 5 holdout SDSs, when supplied, are run before any tuning.
- Real supplier SDSs are comparison documents only: an item the supplier lacks is a finding, and an item the draft lacks
  is reviewed to decide whether it is our gap or a supplier extra.

**Closed loop.** For every golden case: draft → checker. Each checker failure must map to an item the recommender
reported as missing information.

**Classification side.** `test_ui_structure.js` (verbatim engine) and `build_annex_iv.js --check` (#46) already prevent
the page and engine diverging. A drift test in SDS_Section_by_Section compares `data/legal` with the Classification
copy by SHA-256 when both repositories are present.

## 7. Acceptance criteria (objective)

1. All existing tests pass: unit tests, CI sync and coverage checks, 19 regression cases and 8 blind cases, with
   **identical** expected files.
2. Interface: 100 % of the invalid-input fixtures (G12, G13 and the unit fixtures) produce an explicit error or
   "not checked"; none is silently accepted.
3. Rule accounting: for every golden case, the counts of passed, failed, warning, not applicable, not checked and
   condition pending add up to the number of rules in scope. No rule is missing from the report.
4. Golden cases (user-reviewed expected results):
   - **100 %** of expected *mandatory* and *classification-derived* items present, in the expected subsection;
   - **0** items listed as must-not-appear;
   - **0** duplicates.
5. Mixture safeguards: across all cases, **0** recommendations at levels 1–2 (design 7) whose only support is an
   ingredient record. **0** values for the never-invent fields (storage/control temperature, test results, glove times,
   extinguishing media, antidotes, exposure limits) without evidence of type measured, supplier or experimental.
6. Provenance: every recommendation has a rule ID, a source with version, a retrieval or extraction date, a
   jurisdiction, a verification status and a basis/evidence classification. A lint test enforces this.
7. Closed loop: for every golden case, every checker failure on the draft corresponds to a reported missing-information
   item. Any other failure is a defect and blocks acceptance.
8. Determinism: two runs give byte-identical JSON and HTML. Offline: the full golden suite passes with network access
   disabled.
9. GB: EU-only classes are flagged and excluded in 100 % of GB cases; every GB report carries the EU-classification
   warning and "GB MCL: not checked".
10. A test checks that the report contains each of these sections:
    - product identification;
    - jurisdiction and regulatory version;
    - classification summary;
    - recommendations by subsection, each with its reason, evidence and draft wording where supported;
    - conditional recommendations;
    - missing product information;
    - conflicting evidence;
    - manual verification items;
    - rules not evaluated, with reasons;
    - limitations.

## 8. Decisions needed before implementation

1. **C1:** where the requirement registry lives (move SDS-Phrases' Annex II registry into SDS_Section_by_Section, or
   keep Stage 1 rules standalone and reconcile later). Recommended: move it; Stage 1 rules link to registry IDs.
2. Extend #47 to schema 1.1 (design 4.2 gaps), including calculator UI fields for manual-entry evidence (Q4), before
   merging.
3. Merge #46, and close #6.
4. Merge SDS_Section_by_Section #2; set the default branch to `main`; repository visibility.
5. Whether Stage 1 includes improvement mode (step 9) or moves it to 1b.
6. Who reviews the golden expected results, and in what form. A table per case is proposed, with clause citations.
7. Accept the two-axis evidence model (design 6.2) in place of a single nine-value category.

## 9. Unresolved questions

| Kind | Question |
|---|---|
| Regulatory | Which Annex I Part 2 provisions allow non-test (calculated) physical-hazard classification for mixtures; clause-by-clause verification is needed before "calculated" is accepted for each class |
| Regulatory | GB CLP Annex IV Part 1: identical to the EU table for all 129 statements? Only the H-codes have been compared so far. Needed before GB uses `data/legal` P wording |
| Regulatory | GB MCL: source file, format and licence (HSE; likely OGL) |
| Regulatory | REACH Annex II: confirm the consolidated text in force on 5 Dec 2026 and any adopted amendment not yet applicable |
| Regulatory | OSHA Appendix C: eCFR page verification for each code (checker only) |
| Scientific | Peroxide formers (design 7.1): pending the Prudent Practices table and other evidence |
| Scientific | Which factors can be determined from data the user holds (volatility from vapour pressure? stabiliser presence?), and which always need product tests |
| Licensing | ECHA legal notice (guidance and databases): not readable here |
| Licensing | NITE, NIST SRD, EPA datasets, OECD tools: terms to read before any use |
| Licensing | eSDScom hashes and structure codes in SDS-Phrases: remove or keep |
| Licensing | Prudent Practices: storing facts and citations only is assumed acceptable; to confirm |
| Technical | Engine version stamping in a single-file offline page (build step vs manual constant) |
| Technical | Whether SDS-Phrases' supplier-intake (PDF/OCR/DOCX) should replace `sds_text.py` for review input |

## 10. Risks

| Risk | Effect | Mitigation |
|---|---|---|
| Refactoring the checkers changes review results | regression drift, lost trust | behaviour-preserving extraction, section by section; byte-identical expectations; no rule changes in the same commit |
| Self-confirming tests (shared rules) | false confidence | independent golden expectations, Annex I cross-source, user review (C6) |
| Interface churn between Classification and SDS repo | silent misreads | versioned schema, strict validation, fixtures from real engine builds, drift test |
| Partial catalogue exports (`main`) used by mistake | missing recommendations read as "not needed" | `catalogue` flag; "not checked" when partial |
| Ingredient data leaking into mixture recommendations | wrong safety advice | design 7 levels; acceptance criterion 5 |
| Unreviewed SDS-Phrases registry adopted as if verified | wrong legal basis | carry its `verification_status`; Stage 1 cites `data/legal` clauses directly |
| Public repositories with restricted material | licence breach | review document actions 1–6 |
| Future-dated legislation applied today (01.01.2027 consolidation) | premature requirements | `versions.json` applies-from dates; rules carry versions |
| Scope creep (Stage 2 sources, Section 8) | delay | Stage 1 reports such rules as "not checked (Stage 2)" |
