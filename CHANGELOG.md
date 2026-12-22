# Changelog

## Unreleased — 2026-12-22 (Modelica extension: replaced claims)

- `docs/02` regenerated: `supersedes` on `__CMP_Claim`, and an id is issued once and never reused.
- `docs/03` rule 6: a claim may replace another with a link to the id it replaces; the old id is retired
  and listed in the library record (`retired-claim-ids`). Replaces "claim ids are forever".

## Unreleased — 2026-12-21 (Modelica extension: the mathematical-or-algorithmic role, evidence on functions)

Core documents, matrices, profiles and fixtures are unchanged. In `extensions/modelica`:

- `docs/01`: a third family role, `mathematical-algorithmic`, for classes that are right when they compute
  their definition, and what each level asks of it. Verification alone reaches CL3; CL2 and higher need a
  signed decision; CL4 needs comparison with a real product. A missing validation referent does not by
  itself cap a family at CL1, for either role.
- `docs/03`: the roles, and one evidence record per function package with its five rules. Functions are no
  longer structural by keyword; partial functions are.
- `docs/02` regenerated (annotation schema 0.3: `covers`, `explained`, `__CMP_Explained`). It also gains
  the connector field `signals`, which the tools had and this document lacked.
- Vocabulary: optional `family.role` on component-family records (absent means physics), rules
  MODELICA-VOC-009a and -010a.
- Overlay: MODELICA-OVL-DecideModelingObjectiveFulfillment-signed, for families of the new role at CL2 or
  higher. Existing records are not affected.
- Library record: optional `library.family-roles` (rules MODELICA-VOC-011a and -012a; absent means physics
  only) and MODELICA-LIB-DecideModelingObjectiveFulfillment-signed, a signed decision when the library
  is at CL2 or higher and contains a family of the new role. Physics-only libraries are not affected.
- LEVEL-005 (`docs/01`, `docs/03`): in a family of either role with claims (`physics`,
  `mathematical-algorithmic`) every class that can carry a claim has one, or a reason in the family's
  `explained` map; a failure from CL2 on, information at CL1.
- Fixtures: two VALID and six INVALID.

## Unreleased — 2026-12-10 (SSP-LS-Traceability 1.1-alpha sync, no rule change)

- `schemas/upstream/MTMD.xsd`: re-vendored from `feat/CMP` commit `52fd5f8` (upstream PR #83, planned
  for release as 1.1-alpha; was `1a5908e`). Five documentation strings changed, including the
  STMD copy-paste leftovers previously listed as known defects; no element, attribute, type or
  namespace changed. STC, STMD, DTMD and SRMD are identical in v1.0 and the pull request.
- Matrices, profiles, fixtures, templates and the worked example are unaffected.
- `docs/06`: when a separate MTMD is useful, and where the records go in an SSP package.
  `NOTICE.md`, `docs/01`, `docs/10`: MTMD release status.
- To do when 1.1-alpha is tagged: re-pin `MTMD.xsd` to the tag (`NOTICE.md`, header) and re-check the
  MTMD package path in `docs/06`.

## Unreleased — 2026-10-23 (documentation only, no rule change)

- `extensions/modelica/docs/03`: a family record is generated from the Modelica source, not from
  planning documents; a model requirement is an effect, a test-case requirement a claim's
  tolerance. Matches credible-process-tools' requirements-from-effects change.

## Unreleased — 2026-09-22 (industry-neutral clean-up, no rule change)

- `schemas/upstream/`: provenance headers rewritten without references to the originating project's
  internal plans and task ids; facts (source, commit, date, deviations, known defects) unchanged.
  `NOTICE.md`: MTMD commit corrected to `1a5908e` (the commit the file was vendored at).
- `fixtures/`: neutral `organization`/`name` strings (no rule depends on them).
- `examples/ev-range/`: neutral wording in `generationTool` and three resource descriptions;
  `DecisionTask.dtmd`'s `DefineResultQuality` sign-off re-signed with the example's development
  certificate (`csp verify` 2/2 PASS).

## 0.2.0 — 2026-09-21 (Modelica extension; credibility-level adequacy; library context of use)

### extensions/modelica (2026-09-06)
- A downstream profile for Modelica component libraries (docs/09 applied): vocabulary
  `org.credible-process.modelica` (`record.role`, `family.id`, `credibility.assumptions-ref`,
  `task.external-evidence`, ...), overlays MODELICA-VOC/OVL/STR/LIB, fixtures, and three documents:
  the level a family record supports and the task-to-family level rule, the generated annotation
  schema, granularity and sign-off. Core profiles, matrices and fixtures unchanged.

### core (2026-09-21) — MINOR: new optional keyword, new vocabulary, new fixtures; no existing obligation changed

- `org.credible-process.core`: new optional keyword `credibility.adequacy-override` (`<task level>><model level>`,
  on the citing step, with a signed Approved/Validated entry) — CP-CORE-006 in `credible-process-core.sch`.
  `credibility.level` on an MTMD documented as the model's *ceiling*; mandatory to self-state on an MTMD
  referenced by more than one task lineage (fan-in rule, checked by `csp adequacy`).
- New vocabulary `org.credible-process.library-cou` / `-index` (`vocabulary/Library_COU_Vocabulary.md`):
  one context-of-use declaration SRMD per exported library model (intended use, validity domain, excluded
  uses, credibility ceiling, evidence, declarer) plus a per-library index; rules in the hand-authored
  `profiles/library-cou.sch` (CP-LCOU). Folder conventions: `<Library>/Resources/credible-process/` (Modelica),
  `extra/org.credible-process.library-cou/<Library>/` (FMU/SSP).
- Fixtures: `fixtures/adequacy/<case>/` (11 package cases with expected verdict counts, generated by
  credible-process-tools/examples/make_adequacy_fixtures.py) and single-document `library-cou-*`,
  `stmd-cl3-adequacy-override-*` VALID/INVALID pairs.
- Docs: `docs/11-library-context-of-use.md`; cross-links in 01, 02, 05, 07, 08, 09, glossary, README.
- Profiles regenerated only for the version stamp; no matrix cell changed.
- 2026-09-21, after merging with the Modelica extension: `docs/11` §4a relates `csp adequacy` to LEVEL-001..004
  (external evidence accepted only when signed off; structural/library records INFO); the declarations are
  what `csp modelica emit cou` generates from a library's evidence; four Modelica-idiom adequacy fixtures
  (15 cases); `extensions/modelica/docs/01` cross-references the core check.
- `cou.evidence-note` (Recommended, repeatable): a claim's human-readable "where to look", kept apart from
  `cou.evidence-ref`, which stays a resolvable reference.

## 0.1.0 — 2026-09-05 (initial extraction)

Obligation matrices confirmed 2026-09-05: cell values as extracted; justifications rewritten to
rest on the prostep CL definitions only (no NASA-STD-7009B reconciliation in this layer).

Extracted from the LOTAR 2026 work project as an industry-neutral layer. Contents: vendored
SSP-LS-Traceability process schemas (STMD/DTMD/MTMD/STC/SRMD), SIC Core and MIC Core; the
`org.credible-process.core` vocabulary (`credibility.level` CL1–CL4 and companions); obligation
matrices and the generated CL1–CL4 conformance profiles for STMD, DTMD, MTMD and SIC Core;
`stc-integrity.sch`; fixtures; the EV-range worked example; documentation.

### Documentation (unreleased)
- docs/08 matrices & fixtures reference, docs/09 building on this layer (overlay recipe, own vocabulary, API, CI pin), docs/10 corpus, glossary.
- templates/: twelve minimal conformant STMD/DTMD/MTMD templates per level, generated with credible-process-tools/examples/make_templates.py.
- README rewritten with quick starts and a documentation index.
