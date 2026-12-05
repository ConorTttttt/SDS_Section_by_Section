# Repository, pull-request and licensing review (5 Dec 2026)

Read-only review. Nothing was merged, deleted, rewritten, force-pushed or changed in visibility.

Sources: the GitHub REST API (visibility, PRs, check runs) for SDS_Section_by_Section and Classification; anonymous git
refs for SDS-Phrases (its API is not attached to this session, so PR states were inferred from `refs/pull/*`).

## 1. Visibility

| Repository | Visibility (5 Dec) | Default branch | Note |
|---|---|---|---|
| ConorTttttt/SDS_Section_by_Section | **public** | `claude/optimistic-archimedes-8f7gws` | the 28 Nov decision to make it private has not taken effect; the default branch should be `main` |
| ConorTttttt/Classification | **public** | `main` | — |
| ConorTttttt/SDS-Phrases | **public** (anonymous clone succeeds) | `main` | — |

## 2. Copyright and licensing concerns

### 2.1 SDS_Section_by_Section

| Item | Where | Class (design 3.5) | Exposure | Remedy (each needs the user's approval) |
|---|---|---|---|---|
| ICSC and CAMEO lookup snapshots (6 files) | **`main` branch tree** (`regression/lookups/`), commits 5e35127 and b40ad32, merge 21be6b7, PR #1 and #2 refs | L | public now | (1) merge PR #2, which removes them from the tree; (2) before any further public use, publish a fresh repository from the cleaned tree, or make this one private. A history rewrite alone does not remove GitHub's PR refs and caches. |
| Short quotations attributed to ICSC/CAMEO (2–5 words each, 5 lines) | `docs/blind_test/blind_test_batch2.md` lines 23, 24, 27, 33, 42 | L | minimal | paraphrase in a new commit |
| Short quotations of supplier SDS wording | `docs/blind_test/*.md`, `docs/blind_test/fixes_round1.md` | L (supplier copyright) | minimal, but against the "no supplier quotations" rule | paraphrase in a new commit |
| Supplier product names and SDS file names | `regression/cases.json`, blind-test docs | — (facts) | low | keep, or replace with neutral case IDs if the repository stays public |
| EUR-Lex tables | `data/legal/` | R | none: attribution and change note in every file and `data/legal/SOURCES.md` | — |
| Field names for ICSC/CAMEO parsing | `tools/lookup.py`, README | code, no content | none | — |

### 2.2 Classification

| Item | Class | Concern | Remedy |
|---|---|---|---|
| GHS pictogram EPS files (`pictograms/`) | R (UNECE GHS pictograms), provenance unrecorded | the "Copyright Adobe" line is an Illustrator file header, not a claim on the symbol; the source is not documented | add a provenance note (where downloaded, date) |
| Links to reachlex.eu in docs | L (links only) | none | — |
| `docs/classification_export_phrase_library.md` | own draft wording | none found; no catalogue identifiers | — |
| `data/legal/` (PR #46) | R | none | — |

### 2.3 SDS-Phrases

| Item | Where | Class | Concern | Remedy |
|---|---|---|---|---|
| 7 verbatim eSDScom phrases (`expected_english`) | `rules/pilot-eu-gb-v1.json` on all 14 branches; history since 0130f66 (8 Nov) | C | catalogue text in a public repository without a licence | remove in a new commit (replace with hashes or own wording); then fresh repository or private visibility; history persists otherwise |
| 105 + 23 SHA-256 hashes of eSDScom phrases | `rules/section_phrase_candidates_v0.1.json`, `rules/eu_chemical_family_phrase_cues_v01.json` (integration branches) | C-derived | hashes reveal no text but exist only to match a catalogue the user does not license; usefulness without a licence is nil | user decision: remove, or keep pending a licence |
| eSDScom importer and README instructions to import the catalogue | `src/import_catalogue.py`, README | C (use) | the code itself is fine; using it needs a licence | README note: requires a licence |
| ECHA guidance "playbooks" | `regulatory/author/references/ECHA_SECTION_PLAYBOOK.md` and others (integration branch) | L (ECHA terms unverified) | no long verbatim passages found by an automated scan; close paraphrase not ruled out | manual check before any release |
| REACH/CLP text in the requirement registry | `regulatory/canonical/*.json` | R (EUR-Lex) | needs attribution and a change note like `data/legal` | add attribution |

## 3. Pull requests

### 3.1 Classification

| PR | State | Head | CI | Mergeable with main | Notes |
|---|---|---|---|---|---|
| #46 Annex IV table (Claude) | draft | 5109d45 | success | yes | No conflicts with #47, #48, #49 or other open branches, except PR #6, which it replaces. Still valid. Open limitations: H-code fallback ambiguity (by design); priorities are judgement; "not eligible" is implicit. |
| #47 Export for SDS (Claude) | draft | a43d3ac | success | yes | Valid as a first version, but does not yet carry every field the formal interface needs (design 4.2: engine version, regulatory versions, `sds_type`, ingredient classification detail and `valueSource`, manual-entry evidence, structured uncertainties, catalogue completeness, a JSON Schema file). **Recommendation: extend #47 to schema 1.1 before merge, so a short-lived v1 never ships.** |
| #48 Mexico GHS (Conor_Tanner, 29 Nov) | draft | 6d2d6d1 | success | yes | new, separate files; outside SDS scope; review on its own merits |
| #49 Korea GHS (Conor_Tanner, 29 Nov) | draft | 0b8d912 | success | yes | as #48 |
| #6 complete Annex IV (31 Oct) | draft | e5f63cc | no runs | **conflicts** | superseded by #46; close if #46 is accepted |

The earlier recommendations for the other 30 branches still hold: `main` has not moved since 16 Nov, and no other
branch changed.
- **Delete** (fully contained or squash-merged): 13 + 5 branches. Close PRs #8 and #9.
- **Review and merge:** #42–#45.
- **Rebase, review and merge:** #25, #26, #28.
- **Keep and rebase:** #19, #20, #22, #23, #24.
- **Keep, open PRs:** ccr-1d226cb6 (split it), ccr-d6a51f22, claude/adoring-franklin.
- **Merge order:** #47 conflicts with ccr-1d226cb6, #43 and #44 in `verification/engine.js` and the calculator page
  (not yet inspected line by line), so merge those first and rebase #47.

**Engine and page sync.** Only `clp_mixture_calculator.html` embeds its engine verbatim. `main` already checks this
(`test_ui_structure.js`: "HTML embeds precisely the verified engine"), and #46 adds `build_annex_iv.js --check`. The WHMIS,
Mexico and Korea pages load their engines with `<script src>`, so they cannot diverge.

### 3.2 SDS_Section_by_Section

| PR | State | CI | Mergeable | Recommendation |
|---|---|---|---|---|
| #2 (`claude/optimistic-archimedes-8f7gws` → `main`, 10 commits) | open | success (b787639) | clean | **merge soon**: it removes the ICSC/CAMEO snapshots from the public `main` tree. History remains (2.1). |

### 3.3 SDS-Phrases (inferred from git refs)

| Branch | vs main | PR | Note |
|---|---|---|---|
| `feature/rule-based-phrase-engine-v1`, `feature/phase1-catalogue-quality-browser` | merged | #1, #3 | the eSDScom v0.1 engine |
| 8 feature branches (`phase2-*`, `phase3-*`, `phrase-finder`, `profile-driven`, `chemical-family`) | +n | #4–#11 open | every PR head is contained in `integration/offline-eu-gemini` |
| `integration/offline-eu-gemini` | +49, 0 behind | none | requirement registry (247 Annex II entries), assessment, authoring, Gemini packaging |
| `ccr-7ac5cb83-nnm5au` (Claude, 27 Nov) | +51 | none | the integration branch plus an "executable evaluator registry" pilot |

**Recommendation:** do not merge #4–#11 one by one. First decide the architecture question (design challenge C1: where
the requirement registry lives, and how the repository stops depending on eSDScom). Then open one integration PR, or
split it by responsibility.

## 4. Actions that need the user's approval

1. Make SDS_Section_by_Section (and, if wanted, SDS-Phrases) private, or decide on fresh public repositories.
2. Set SDS_Section_by_Section's default branch to `main`.
3. Merge SDS_Section_by_Section PR #2.
4. Remove the 7 eSDScom phrases from SDS-Phrases, and decide on the hashes.
5. Accept #46 and close #6; extend #47 to schema 1.1.
6. Paraphrase the short quotations in `docs/blind_test/`.
7. The branch deletions listed in 3.1.
