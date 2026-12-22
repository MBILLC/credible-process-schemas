# Credibility levels for a Modelica library

*Owner decisions of the RotorDynamics library, 2026-09-05/06, generalised; the
mathematical-or-algorithmic role added 2026-12-21 (first user: IndustrialControlSystems). Part of the
Modelica extension; the core's definition of the levels is `docs/02-credibility-levels.md`.*

## A model in a library has no level of use

The core assigns the credibility level to a *decision* (CDP, `DefineResultQuality`) and lets the
simulation and modeling tasks it spawns inherit it. A component library is used in decisions it
knows nothing about: the same bearing model serves a trend study at CL1 and a design evaluation at
CL3. So a library's record cannot carry "the level of use". What it can carry is **the level its
evidence supports**: the `credibility.level` on a `component-family` record means *this family's
claims, checked as documented, meet the obligations of that level, assuming the claims' validity
domains and the declared limitations hold*. The assumptions are named by
`credibility.assumptions-ref` (vocabulary), a resource in the record that lists every claim's
domain and every limitation. A task that uses the family outside those domains is not covered,
whatever the level says.

The families that carry claims (roles `physics` and `mathematical-algorithmic`, below) are checked
against the core's `mtmd-cl<n>.sch` at the level they state, exactly like any MTMD, plus
`modelica-cmp-overlay.sch`.

## Three roles, and what a level asks of each

Every family of a library has one role (`families.yaml`, `docs/03`):

| role | for classes that | right when | level |
| --- | --- | --- | --- |
| `physics` | model something in nature | they match it, within a stated domain | the core's levels, unchanged |
| `mathematical-algorithmic` ("mathematical or algorithmic") | compute a definition: control laws, logic, arithmetic, signals, property formulations | they compute that definition | the table below |
| `structural` | carry no claims: connectors, partial classes, types | -- | nominal, constrains nothing |

A family has one role. Classes of both kinds that were planned together are two families.

**A claim or a reason, for both roles with claims.** From CL2 on, every class of a `physics` or
`mathematical-algorithmic` family that can carry a claim has one, or is listed in `families.yaml` under
the family's `explained`, with the reason (`docs/03`). LEVEL-005 below checks that no class is
forgotten: a failure from CL2 on, information at CL1. Whether a reason is good enough is the signer's
judgement.

### `physics`

Apart from that check, nothing is added to what the core asks (`docs/02-credibility-levels.md`, the profiles): at CL1 the
spine of the record; at CL2 the model and test-case requirements, the implemented model and test
cases, and populated inputs and procedures; at CL3 every requirement, design and implementation step
with rationale and signed life-cycle entries, for a level whose purpose includes validation against
reference data; at CL4 everything, with traceability links. **A family without a validation referent
is not limited to CL1 by any rule of the core or of this extension.** What it lacks is stated as a
gap; whether the evidence carries the level is the signer's decision.

### `mathematical-algorithmic`

There is no measurement to compare a definition with. The class is right or wrong against the
definition, so verification alone reaches CL3, and only the comparison with a real product, which is
a different question ("does the product compute the same?"), takes it further.

| level | evidence | signature |
| --- | --- | --- |
| CL1 | the main behaviour is checked against an independent reference; gaps are listed | as the core asks |
| CL2 | every class (and every public function) has a claim against an independent referent, with a stated bound and domain, or is listed with a reason | required |
| CL3 | in addition: every documented option and mode is covered; parameters and sampling times are swept across their practical range; numerical error (discretisation, sampling, fixed point) is quantified. The most that verification alone can reach | required |
| CL4 | in addition: compared with the real product, per product and version | required |

- **An internal twin is not an independent referent.** A second implementation in the same library by
  the same author can repeat the same error. A closed form, a published formula or table, or an
  implementation from another source is independent.
- **Signature.** From CL2 on, `DecideModelingObjectiveFulfillment` carries a signed `Approved` entry
  (`modelica-cmp-overlay.sch`, MODELICA-OVL-DecideModelingObjectiveFulfillment-signed). The core asks for
  signed life-cycle entries on a modeling record from CL3 on; this role asks one level earlier.
  Without the signature the record has an open sign-off item, and `csp modelica check --strict` fails.
- **The library record** needs the signed decision too when its own level is CL2 or higher and one of
  its families has this role (`library.family-roles` in the vocabulary;
  `modelica-library.sch`, MODELICA-LIB-DecideModelingObjectiveFulfillment-signed). A library of
  physics families alone keeps the core's rule.
- **Calibration does not apply:** a definition has no parameter to fit. An autotuner computes
  parameters as its function; its claim is that it computes them as defined.
- **Validation does not apply to the mathematics.** Whether a product behaves like the library is the
  CL4 comparison; whether the linear design model holds for a real plant, and which noise levels
  occur, belongs to the project that uses the library, except in example cases that carry real data.
- **Property formulations** such as IAPWS-IF97 have two separate claims: the implementation against
  the published verification values, and the formulation's fit to nature, cited with its stated
  uncertainty.

The rest of the table's content (is the sweep wide enough, is the referent independent, is a reason
acceptable) is judged by the person who signs; the tools check that every class has a claim or a
reason, and the profiles check the signature and the record's structure.

## Structural records state a level of their own, and it constrains nothing

Connectors, partial models, enumerations and the world are structure: they carry no claims, except
a connector's single claim that it transfers the complete cut set (see `docs/03`). Their family
record (`record.role = structural`) states its own level, usually low, and is checked at it
(`modelica-structural.sch`). But **a structural record's level never bounds a simulation task**:
a partial model is never simulated by itself, a connector is tested implicitly by every model that
connects it, and the physics those classes participate in is claimed on the concrete models. The
simulation model's level overrides theirs (LEVEL-003 below).

## The rule between a task and the families it uses

A simulation task (an STMD with `record.role = task`) at level CLn draws its credibility from the
library's evidence. Two cases, decided by `task.external-evidence` on the task's `GeneralInformation`:

- **`none`** (the default) -- the task adds no evidence against measured data of its own. Then every
  `component-family` record the task references must support at least CLn: **LEVEL-001**, enforced
  by `csp modelica levels`. A task cannot be more credible than the models it is made of.
- **`calibration` or `validation`** -- the task brings its own evidence (a model calibrated or
  validated against real measurement data, with its own separate evidence, named by
  `task.external-evidence-ref`). Then the task's level may exceed the levels of the library models
  it uses: the additional data allows it. LEVEL-001 is reported as information, naming the evidence,
  not as a failure.

The rule is cross-document, so it is the tooling's, not Schematron's (`docs/09` §4):

| id | rule | severity |
| --- | --- | --- |
| LEVEL-001 | every `component-family` record a task references supports at least the task's level, unless the task declares external evidence | FAIL / INFO |
| LEVEL-002 | every family with claims (`physics` or `mathematical-algorithmic`) whose effects a task's QOIs need is referenced from the task's `ImplementModel/Input` | FAIL |
| LEVEL-003 | a `structural` record reached from a task (referenced, or through a family's classes) is reported whatever its level; it is excluded from LEVEL-001 and from the library record's level | INFO |
| LEVEL-004 | the `library` record's `DerivationChain` names every family record's current GUID, and its level is the minimum over the `physics` and `mathematical-algorithmic` families | FAIL |
| LEVEL-005 | in a `physics` or `mathematical-algorithmic` family, every class that can carry a claim has one, or a reason under `explained` | FAIL from CL2 on, INFO at CL1 |

The core's `csp adequacy` (core `docs/11`) applies LEVEL-001 and LEVEL-003 to any package without
this extension's configuration, with one difference: the external-evidence exception is accepted
only when the step holding `task.external-evidence-ref` carries a signed Approved/Validated entry —
an attested exception, not a declared one.

## What a level costs a family record

The core's obligations apply unchanged: at CL1 the record needs `GeneralInformation`, the analysis
and a populated `DecideModelingObjectiveFulfillment` (signed whenever it carries a life-cycle entry,
and at CL2 and above for the `mathematical-algorithmic` role and for a library record with such a family); at CL2 also `VerifyAnalysis`, the model and
test-case requirements, the implemented model and test cases, `IntegrateSimulation`, with Input and
Procedure populated on every mandatory step; at CL3 all requirement, design and implementation
steps with rationale and signed life-cycle entries. The generator (`csp modelica emit records`)
populates everything that is gathered evidence; the `Verify*`, `Derive*` and `Decide*` steps are
a person's and are signed (`csp modelica signoff`). Generated steps carry no life-cycle entries at
all: the integrity layer (`STC-INT-100`) demands a signature on every entry, and an unsigned
"Drafted" by a generator is an attribution to nobody.
