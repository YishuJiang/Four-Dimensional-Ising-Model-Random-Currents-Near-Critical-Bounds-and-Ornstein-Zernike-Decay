# Four-Dimensional-Ising-Model-Random-Currents-Near-Critical-Bounds-and-Ornstein-Zernike-Decay

> **Status & Disclaimer:** This repository contains work-in-progress research manuscripts and notes. The overall research direction, structure, and progression are designed by the author, while technical derivations and manuscript drafting were carried out with assistance from **GPT 6.3 astra** and **Gemini 4 neon**. **The arguments have not yet undergone complete line-by-line independent verification, nor have they been formally verified in Lean 4.** All results should currently be treated as preliminary drafts; corrections, counterexamples, and independent checks are welcome.

---

## 1. Project Objective

This project explores a non-perturbative approach to near-critical two-point asymptotics for the zero-field nearest-neighbor ferromagnetic Ising model, based on the random-current representation and reflection positivity rather than the lace expansion.

The long-term program has two connected aims:
1. **High dimensions ($d \ge 5$) without the lace expansion:** Develop a random-current route to uniform Ornstein–Zernike (OZ) decay estimates for the two-point function $G_\beta(x)$ in $d \ge 5$, bypassing lace-expansion hypotheses.
2. **Extension to the upper critical dimension ($d = 4$):** Push these methods down to $d = 4$, with the aim of clarifying why logarithmic corrections arise in the bare temperature scaling $t = \beta_c - \beta \downarrow 0$ while the leading two-point OZ asymptotics, when expressed in terms of the physical mass $m_\beta = \xi_\beta^{-1}$ and directional inverse correlation length $h_\beta(n)$, are expected to share the same functional form as in $d \ge 5$.

---

## 2. Roadmap (Milestones M1–M5)

The four-dimensional part of the program is organized into five milestones:

| Milestone | Scope | Current Status |
|---|---|---|
| **M1** | **Unconditional 4D foundation:** Finite-source random-current non-intersection bounds, strict departure from mean-field susceptibility and correlation-length amplitudes ($t\chi_\beta \to \infty$, $\sqrt{t}\,\xi_\beta \to \infty$), sub-bubble specific heat, critical double-current IIC connectivity, improved bubble and two-point lower bounds, quantitative complex-angle positive spectral approximation, logarithmic growth window, and uniform near-circularity of the mass surface $h_\beta(n)/m_\beta \to 1$ without assuming $Z_* > 0$. | **Preliminary manuscript drafted** (unverified) |
| **M2** | **Critical amplitude positivity:** Establish $Z_* = \lim_{|x|\to\infty} 4\pi^2 |x|^2 G_{\beta_c}(x) > 0$ and the sharp bubble scaling $B_\beta \asymp \log \chi_\beta$. | **Open** |
| **M3** | **Mass-susceptibility matching and window OZ:** Prove $\chi_\beta M_\beta \to Z_*$ and uniform single-mass asymptotics $G_\beta(x) = Z_* \Gamma_4(|x|; m_\beta)(1 + o(1))$ on fixed and logarithmically growing windows. | **Open** (partial conditional reductions only) |
| **M4** | **Full-distance directional OZ decay:** Extend uniform OZ decay to arbitrary distances $m_\beta |x| \to \infty$ across all directions $n \in \mathbb{S}^3$ (requiring lowest-atom saturation, uniform curvature control of $\partial\Omega_\beta$, and a coarse-grained renewal framework at scale $\xi_\beta$, parallel to the lace-expansion-free $d \ge 5$ goal). | **Open** |
| **M5** | **Sharp bare-temperature logarithmic corrections:** Establish the conjectured scaling $\chi_\beta \sim A_\chi t^{-1}(\log t^{-1})^{1/3}$ and $\xi_\beta \sim A_\xi t^{-1/2}(\log t^{-1})^{1/6}$. | **Open** |

---

## 3. Current Progress and Remaining Bottlenecks

At present, **only the first manuscript covering Milestone M1** has been completed as a preliminary draft (*Beyond Mean-Field Susceptibility and Asymptotic Isotropy in the Four-Dimensional Ising Model*). The $d \ge 5$ lace-expansion-free OZ component and Milestones M2–M5 remain open.

Advancing from M1 to **M2 + M3** is currently blocked by two main technical obstacles:
1. **Four-point coupling decay on four-dimensional boxes:** Establishing an upper bound of the form $g_\beta \le C B_\beta^{-\theta}$ with $\theta > 1/2$ (or $g_\beta \le C / B_\beta$) for the zero-momentum renormalized four-point coupling $g_\beta = -\chi_\beta^{-4} \sum_{x, z, t} U_4(0, x, z, t)$.
2. **Non-perturbative two-loop / spectral-weight control:** Bounding the orthogonal spectral weight (or equivalently, the zero-tilt second-moment temperature derivative and real-frequency spectral deficit) at the two-loop order $O(g_\beta^2)$ without relying on a small bare coupling parameter or assuming a spectral gap.

---

## 4. Workflow, Attribution, and Verification

* **Conception and direction:** Problem formulation, overall mathematical strategy, milestone decomposition, and research progression are guided by the repository author.
* **Technical drafting and assistance:** Detailed intermediate derivations, auxiliary calculations, and LaTeX/manuscript writing were produced in collaboration with **GPT 6.3 astra** and **Gemini 4 neon**.
* **Verification status:** The M1 manuscript has **not** yet been verified end-to-end by independent human readers and has **not** been formalized in **Lean 4**. Any gaps, edge-case issues, or errors reported via issues or pull requests will be documented and addressed transparently.

---

## 5. License

* **Manuscripts and mathematical notes (`manuscript/`, `.pdf`, `.tex`, `.md`):** All rights reserved by the author. These files are shared publicly for scholarly reading, discussion, and independent verification prior to journal submission. Please do not redistribute modified versions or use them for commercial purposes without permission.
* **Code and scripts (`code/`, `.py`, `.lean`):** Released under the Apache License 2.0 (see `code/LICENSE`).
