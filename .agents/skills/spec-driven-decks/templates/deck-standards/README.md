# Shared deck standards

Copy the six capability folders into `openspec/changes/establish-deck-standards/specs/`. Resolve their dotted placeholders from `deck-series.yaml` using the [content-pack guide](../content-pack/README.md). Keep the requirement wording and IDs; the profile supplies audience and theme choices.

These are OpenSpec-style delta specs. An existing project can reconcile them with its accepted capabilities rather than create competing standards. DD, CA, CP, VE, RT and DR identify design, accuracy, preservation, visual evidence, runtime and review. IDs belong to this package; they are not aliases for another project's numbered requirements. Keep scenario names stable and map each scenario to its concrete scopes in `verification-map.csv`.

Every SHALL is mandatory where applicable. An absent required slide, image, lab or report is missing evidence, not a reason to mark a requirement inapplicable. Optional material needs a recorded applicability rule. Template limitations become implementation gaps in the theme contract; they do not weaken a SHALL.

The design rules adapt [MIT Communication Lab](https://mitcommlab.mit.edu/eecs/commkit/slideshow/) guidance. Contrast thresholds come from WCAG; the specified title/kicker format, closing pair, reuse/provenance boundary and cultural-anchor rule are originating author decisions. Evidence identity, independent judges and bounded runs are local workflow conventions. A series author approves the resolved policy before production.
