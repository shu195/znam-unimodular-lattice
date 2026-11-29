# Odd Solutions to Improper & Negative Znám's Problem via Even Unimodular Lattices

**Authors:** Shubham Barmase & Gemini 4 Neon  
**Status:** Verified — Lean 4 (`v4.36.0`, `0 errors, 0 warnings, 0 sorry`, `LEAN_EXIT_CODE=0`)

## Main Theorem
> **Theorem:** Let $x_1, \dots, x_k > 1$ be odd integers (not necessarily prime), and let $G(x) = \operatorname{diag}(x_1, \dots, x_k) - \mathbf{1}\mathbf{1}^T$.
> 1. **Improper Znám ($\sum_{i=1}^k \frac{1}{x_i} + \frac{1}{\prod x_i} = 1$):** $G(x)$ is an **even positive-definite unimodular lattice** ($\det = +1$), forcing
>    $$k \equiv 0 \pmod 8 \qquad \text{and} \qquad k \ge 16$$
>    unconditionally ($G(x) \cong E_8 \oplus E_8$ or $D_{16}^+$ and $3 \mid \prod x_i$ at $k = 16$), and **$k \ge 32$** whenever $3 \nmid \prod x_i$.
> 2. **Negative Znám ($\sum_{i=1}^k \frac{1}{x_i} - \frac{1}{\prod x_i} = 1$):** $G(x)$ is an **even unimodular Lorentzian lattice** ($\det = -1$, signature $(k - 1, 1)$), forcing $k \equiv 2 \pmod 8$, $G(x) \cong E_8^{\oplus (k-2)/8} \oplus U$, and **$k \ge 10$**.

## Repository Contents
- `znam_unimodular_lattice.pdf` / `.tex` — 3-page manuscript.
- `ZnamUnimodularLattice.lean` — Zero-dependency Lean 4 (`v4.36.0`) formalization (7 theorems).
- `LICENSE` — MIT License.

## Reproduction
```bash
lean ZnamUnimodularLattice.lean
```
