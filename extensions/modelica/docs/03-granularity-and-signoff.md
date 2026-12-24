# Granularity of a library's records, the rules of the evidence layer, and the sign-off

*Decided for the RotorDynamics library 2026-09-05, generalised; the third role and evidence on
function packages added 2026-12-21. Part of the Modelica extension.*

## One MTMD per component family, plus a thin library record

An MTMD is the record of one Credible Modeling Process run: one modeling task with one set of
requirements, one design, one quality verdict and one decision, signed off as a unit and re-opened
as a unit. For a library that unit is neither the whole library (one signature over a hundred
claims is a rubber stamp, and a change to one bearing would re-open the gear meshes' verdict) nor
the single class (a shaft segment has two claims and no requirements of its own). It is the
**component family**: the classes that were planned, built and verified together, and that a user
asks about together ("is the bearing model credible for my case").

- `families.yaml` in the library's repository partitions every class outside its example, test
  and documentation packages into exactly one family, with a `role` (`physics`,
  `mathematical-algorithmic` or `structural`) and the `level` its evidence supports (`docs/01`;
  nominal for a structural family). A function package may be listed as one member that stands for
  its functions (below). `csp modelica families --lint` refuses a class in no family, in two, a family
  naming a class that does not exist, and a class with claims inside a structural family.
- A family with claims (`physics` or `mathematical-algorithmic`) may map classes to reasons under `explained`: the classes no
  claim covers, and why. From CL2 on every class that can carry a claim has one or stands there
  (LEVEL-005, `docs/01`); a partial class, a class structural by its keyword and one marked
  `__CMP_Structural` need no entry. The reasons are written into the family record's assumptions. A
  function that a listed package leaves uncovered is explained in the package's record, not here.
  `families --lint` refuses an entry for a class outside the family, for one that carries a record,
  or without a reason.

  ```yaml
  signals:
    role: mathematical-algorithmic
    level: CL2
    classes: [SmoothStep, SmoothThooth]
    explained:
      SmoothThooth: "old name of SmoothTooth, kept for existing models; it only extends it"
  ```
- Each family gets one MTMD (`record.role = component-family` or `structural`; a
  `mathematical-algorithmic` family's record also states `family.role`), generated from the
  library's `__CMP_*` annotations (`docs/02`), its classes' documentation and the credibility
  report's sections that the family's claims cite. Sections no claim cites are assigned in
  `step-map.yaml`, or belong to the library. **The Modelica source is the authority:** a model
  requirement is an effect (`__CMP_Effect`: what the class shall provide over its validity domain,
  with the effect's id), a test-case requirement is a claim's tolerance, the analysis is the
  classes' documentation, and a document is cited through the class whose documentation links it.
  Planning documents are not record content.
- The **library record** (`record.role = library`) is the release: it holds the library-wide
  resources (domain of applicability, environment, calculation verification, the release gate) and
  names every family record in its `DerivationChain`. Its decision means *the release*.

## Rules of the evidence layer

1. **Structure carries no claims.** A connector, record, enumeration, package or partial class is
   structural by its keyword; a model that is structure by intent (a guard, the world) says
   so with `__CMP_Structural(reason = ...)`. The validator refuses a `__CMP_Evidence` or
   `__CMP_Establishes` on any of them; their physics is claimed where it is used, on the concrete
   models. A structural family's record has no test cases (`modelica-structural.sch`). Functions are
   different: a function computes something and can be checked, see "Evidence on function packages".
2. **The one exception: a connector carries one claim** -- that it transfers every quantity the
   library's components need, each potential with its power-conjugate flow. Written as
   `__CMP_Connector(carries, conjugate, statement)`, it has no test model: the validator checks the
   record against the connector's own declarations (`extends` followed), the conjugacy of its pairs
   (m with N, rad with N.m, same shape), and that some class uses it; every class that connects it is
   the implicit test. The generator turns each into a design specification and an implementation
   output, and the report shows them as a "Connectors: the cut set each carries" table.
3. **Generated steps carry no life-cycle entries.** Only a person's entries exist, and they are
   always signed (`STC-INT-100`). `Verify*`, `Assure*`, `Derive*` and `Decide*` are a person's.
4. **The Output of an `Assure*` step is gathered evidence, never a verdict.** The verdict is the
   `Derive*` step, a person's.
5. **A signed record is re-versioned, never frozen.** Regenerating a record with signed steps mints
   a new GUID and a `DerivationChain` entry naming the previous version (author, file version, date:
   `STC-INT-101`); the previous file is archived verbatim and stays verifiable; signed steps whose
   content did not change are carried forward byte for byte (an XAdES signature covers its step
   element only), the others are re-signed.
6. **A claim id is issued once and never reused.** A claim may replace another (merged evidence,
   or new evidence superseding a check): the new claim takes a new id and names the old one in
   `supersedes` (`docs/02`), and its establishing tests name the new id. The old id is retired: the
   library record lists every retired id (`retired-claim-ids`), carried forward from one generation
   to the next. The validator fails on a claim whose id is retired or still named in a
   `supersedes`, on a `supersedes` naming an id the library never issued, and on an establishing
   test naming an unknown id. A retired id that a signed step cites makes that record a candidate
   for re-issue.

## Evidence on function packages

Property formulations (the Modelica Standard Library's IF97 water and steam), recurrence formulas,
edge detection and gates are written as functions. One record per function is too fine, and no
record at all leaves the mathematics unclaimed. So the record sits on the **package** that holds the
functions: a `__CMP_Evidence` in the `package.mo`'s annotation (schema 0.3), whose effects name the
functions they cover.

```modelica
__CMP_Evidence(
  schema = "0.3", updated = "2026-12-21T00:00:00Z", semanticHash = "...",
  effects = {
    __CMP_Effect(id = "recurrence.first-order", covers = {"f1Pole", "f1p1z"}, provides = {"y"},
      domain = "alfa in [0,1]; Ts > 0",
      claims = {__CMP_Claim(id = "recurrence.first-order/closed-form", ...)})},
  explained = {__CMP_Explained(name = "fInit", reason = "start values only; no result uses it")})
```

1. **Complete or explained.** Every public, non-partial function directly in a package that carries
   such a record is named in an effect's `covers`, or listed in `explained` with a reason, or carries
   a record of its own. (`FUNCTION_NOT_COVERED`, `FUNCTION_COVERED_AND_EXPLAINED`; a name that is no function of
   the package is `UNKNOWN_FUNCTION`; an effect that covers nothing is `EFFECT_WITHOUT_COVERS`.)
2. **One place only.** A function is covered by its package's record or by its own, never both
   (`FUNCTION_IN_TWO_RECORDS`). Its own record is the exception, for a large standalone function.
3. **Changes are noticed.** The record's `semanticHash` covers the `package.mo` and the source of every
   covered function, so an edit to one of them makes the record stale. A function listed in
   `explained` is not in the hash: a helper whose result a claim rests on should be covered.
4. **Function and block are separate claims.** The function's claim covers the mathematics. A block
   that calls it needs only a short test that it passes its inputs on correctly; its claim has its
   own id and its own effect. `covers` names functions of the package only, and is refused in any
   other record (`COVERS_OUTSIDE_FUNCTION_PACKAGE`), so a block's record cannot claim the function's
   mathematics, and the function's record cannot claim the block.
5. **Partial functions stay structural.** They are interfaces: no record, and not in `covers`
   (`PARTIAL_FUNCTION_COVERED`).

A sub-package is a package of its own, with its own record. The mechanism is the same for a
`physics` and a `mathematical-algorithmic` family. A test model establishes the claims as for any
other class.

In `families.yaml` the package is one member and stands for all its functions; every class still sits
in exactly one family. A function that carries its own record is listed by itself, and a partial
function may be (in a structural family); any other function listed beside its package is a finding
(`TWO_FAMILIES`).

## The sign-off

`csp modelica emit reports` renders one Markdown page per record with an "Open decisions" table:
one row per human step the record's level still needs, with an *output* and a *rationale* cell.
The owner fills the cells and runs `csp modelica decisions reports/<record>.md`, which writes the
Output and Rationale resources, the life-cycle entry (`Verify*`/`Assure*` to `Validated`,
`Derive*`/`Decide*` to `Approved`) and the XAdES signature into the record, then regenerates the
reports so the row leaves the table. `csp modelica unmet` lists what a level still needs, per
record; `csp modelica signatures` verifies every signature against the certificates kept beside
the records.

## Requests and deliveries: the hand-off between a task and the library

A simulation task can ask for what the library cannot yet give. When its gap report finds a QOI
that selects a quantity no instantiated class offers under an effect (*not producible*) or needs an
effect no class offers (*not established*), `csp modelica request` writes one request per such QOI
under `tasks/<Task>/requests/`: which STMD asks (its GUID), which QOI and requirement ids, which
instance, class and variable, which effect, over which operating domain and at which accuracy -- the
last two are what hand the modeling side its validity-domain axes. The task's STMD carries the
request as a `request` resource of `ImplementModel`; the family record of the class named consumes
it as the Input of its analysis and derives a model and a test-case requirement from it.

`csp modelica deliver` closes the loop once the class offers every requested effect with claims a
test model establishes: `<id>.delivery.json` names the claim ids, the establishing test models and
the family record's GUID; the STMD takes it as an `ImplementModel` Input (`delivery`) and its
DerivationChain gains the family record's GUID. `csp modelica requests` is the acceptance: every
request complete and bound to its STMD, every delivery's claims resolving, and the gap report
backing the QOI -- or reporting it *outside domain*, which is a legitimate outcome, never hidden.
