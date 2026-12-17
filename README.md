# UEF Lean standalone development

This repository contains a standalone Lean 4 development of the Unified Existence Framework, along with a companion monograph PDF and a checked-in build log. It is a separate repository from [`uef_lean`](https://github.com/uef-saeonyx/uef_lean), which is the Lake/Mathlib package.

## Source materials

The PDFs and Z3 SMT-verification materials formalized in this development are archived at [Zenodo](https://doi.org/10.5281/zenodo.24210761). This DOI points to those source materials, not to a release of this repository's Lean source.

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

## Citation

Please use [`CITATION.cff`](CITATION.cff) when citing or referencing this standalone development. It includes the author's ORCID.

## License

The BSD-3-Clause license in [`LICENSE`](LICENSE) applies only to Lean source code authored in this repository. It does not cover the monograph PDF, other PDFs, build logs, or third-party materials.