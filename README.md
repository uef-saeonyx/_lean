# UEF Lean (standalone Lean 4)

This repository contains a standalone Lean 4 development of the Unified Existence Framework (UEF). It uses Lean core directly and does not depend on Mathlib or Lake.

There are two distinct UEF Lean repositories:

- **This repository** is the standalone development.
- [`uef_lean`](https://github.com/uef-saeonyx/uef_lean) is the separate Lake package built on Mathlib.

Choose this repository if you want to run the Lean-core-only source. Choose `uef_lean` if you want the Mathlib-backed library and its modules.

## Source materials

The PDFs and Z3 SMT-verification materials formalized in this development are archived at [Zenodo](https://doi.org/10.5281/zenodo.24210761). This DOI points to those source materials, not to a release of this repository's Lean source.

## Repository contents

- [`UEFLean.lean`](UEFLean.lean) is the main source file.
- [`UEFLean-Monograph.pdf`](UEFLean-Monograph.pdf) is the accompanying monograph.
- `build_log` is a saved build log; current workflow output is available as a GitHub Actions artifact.

## Running the source

The repository's main Lean workflow uses Lean `4.24.0`. With [elan](https://github.com/leanprover/elan) installed, run the source from the repository root with:

```sh
elan toolchain install leanprover/lean4:v4.24.0
elan run leanprover/lean4:v4.24.0 lean UEFLean.lean
```

GitHub Actions runs the same Lean check on pushes to `main` and can be run manually from the Actions tab. This repository intentionally does not include a Lake project or Mathlib dependency manifest; the source is run directly by Lean.

## Citation

Please use [`CITATION.cff`](CITATION.cff) when citing or referencing this standalone development. It includes the author's ORCID.

## License

The BSD-3-Clause license in [`LICENSE`](LICENSE) applies only to Lean source code authored in this repository. It does not cover the monograph PDF, other PDFs, build logs, or third-party materials.