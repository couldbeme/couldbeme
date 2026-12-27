## Alexandra Zhuravlyova

AI evaluation and measurement. PhD work on belief updating.

I care about claims that can be checked rather than believed. Most of what I publish
comes with something a stranger can run: a proof a kernel accepts, a registry entry,
a dataset and the script that made it.

### Machine-checked mathematics

Two results of mine are formalized in Lean 4 and registered in the
[Palomar registry](https://palomar-registry.org), which re-runs the proof under
independent kernels before it will list anything.

| | |
|---|---|
| [**teapot-theorem-lean**](https://github.com/couldbeme/teapot-theorem-lean) [![Palomar](https://data.palomar-registry.org/badges/PALOMAR-2026-12-21-000123.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-21-000123) | A square-root bound for Thurston's Master Teapot. For unimodal maps with growth rate λ in [q₀, 2), every point of the slice outside the unit disk — except the real point z = λ — has modulus below √λ. The threshold q₀ = 1.5311157006560145 is pinned to sixteen digits. [doi:10.5281/zenodo.25428458](https://doi.org/10.5281/zenodo.25428458) |
| [**mann-mandelbrot-lean**](https://github.com/couldbeme/mann-mandelbrot-lean) [![Palomar](https://data.palomar-registry.org/badges/PALOMAR-2026-12-21-000064.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-21-000064) | A sign-switched Mann–Mandelbrot family: the Mandelbrot iteration run with two step sizes η₊, η₋ instead of one. [doi:10.5281/zenodo.24477797](https://doi.org/10.5281/zenodo.24477797) |

Both build against Lean 4.35.0 and Mathlib v4.35.0. The proofs carry no `sorry` and no
`native_decide`, and use only the three axioms of ordinary mathematics — `propext`,
`Quot.sound`, `Classical.choice`. Each entry's page names the kernels that accepted it.

### Writing

[sashazhu.com](https://sashazhu.com) — research explainers, built to be played with
rather than only read.

### Contact

[alexa.zhuravl@gmail.com](mailto:alexa.zhuravl@gmail.com)

### Interests

One-dimensional dynamics and the arithmetic of its growth rates · formal verification
as an evaluation method · how beliefs update when the evidence is about yourself.
