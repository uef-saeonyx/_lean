# UEF Lean standalone development

This repository contains a standalone Lean 4 development of the Unified Existence Framework, along with a companion monograph PDF and a checked-in build log. It is a separate repository from [`uef_lean`](https://github.com/uef-saeonyx/uef_lean), which is the Lake/Mathlib package.

## Files

- `UEFLean.lean1` is the main source file. It imports Lean core directly and contains the standalone development.
- `UEFLean-lean1-Monograph 2.pdf` is the accompanying monograph.
- `build_log` is a saved build log.

## Running the source

The repository's main Lean workflow uses Lean `4.24.0`. With [elan](https://github.com/leanprover/elan) installed, run the source from the repository root with:

```sh
elan toolchain install leanprover/lean4:v4.24.0
elan run leanprover/lean4:v4.24.0 lean UEFLean.lean1
```

The repository does not currently include a Lake project or Mathlib dependency manifest; this source is run directly by Lean as in the workflow.
