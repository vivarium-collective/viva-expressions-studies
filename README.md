# viva-expressions-studies

[![workspace-ci](https://github.com/vivarium-collective/viva-expressions-studies/actions/workflows/workspace-ci.yml/badge.svg)](https://github.com/vivarium-collective/viva-expressions-studies/actions/workflows/workspace-ci.yml)

The **studies and investigations** for [viva-expressions](https://github.com/vivarium-collective/viva-expressions) —
expression-defined process-bigraph ODE models assembled from expected outputs and
behavior — as a vivarium-workbench workspace.

The **simulator** lives in [`viva-expressions`](https://github.com/vivarium-collective/viva-expressions)
(the `viva_expressions` package). This repo holds only the investigation content
under `workspace/` (`studies/`, `investigations/`, `references/`, `datasets/`,
`reports/`, ...) plus `workspace.yaml`. Each `study.yaml` pins the simulator it ran
against — `simulator: {package: viva-expressions, ref, registry: git}` — so every
result is reproducible against an exact simulator version.

## Investigations & studies

- **simulator-benchmarking** — does the expression-defined `OdeProcess` reproduce
  closed-form solutions and conserved quantities within numeric error bands across
  solver methods, tolerances, and stiff regimes?
  - **expression-kinetics-analytic** — exercises the `viva_expressions.composites.*`
    analytic baselines (logistic, Michaelis–Menten, Lotka–Volterra, quadratic
    blow-up) across solver methods and tolerances.

## Run / browse

```bash
uv sync                 # installs the pinned simulator (viva-expressions) + workbench
# browse the studies and results in the vivarium-workbench, or run a study's
# composite directly via the viva_expressions experiment runner.
```

## Relationship to viva-expressions

- `viva-expressions` — the simulator package (`viva_expressions`): processes
  (`OdeProcess`, `MathExpressionStep`), composites, the expression graph, SBML
  import/export, and the `synthesize` model-building toolkit.
- `viva-expressions-studies` (this repo) — the investigation workspace that pins
  `viva-expressions` per study and renders a read-only dashboard.

The split follows RFC-0008 (workspace/simulator decoupling): the simulator is a
lean, framework-free compute package; the studies carry the framework
(vivarium-workbench + discovery-engine) and pin the simulator for reproducibility.
