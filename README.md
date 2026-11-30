<img width="308" height="293" alt="tree of life 2026-11-19 - Plasma Physics" src="https://github.com/user-attachments/assets/4dddc076-d5b4-4d74-9988-5f4499826407" /> <img width="373" height="321" alt="aether3D toroid 2026-11-17 03_48_33" src="https://github.com/user-attachments/assets/d3b8c670-db5f-4420-977d-09a3d1fff2b1" /> <img width="288" height="290" alt="image(1)" src="https://github.com/user-attachments/assets/8a4da3de-79f0-4481-bc1d-47b93e9a9be2" />


# vortex-automata
real-time 3D wave vortex automata integer D3Q19 with complex Klein-Gordon soliton  - toroidal vortex rings, Q-balls, phase-locked covalent vortex molecules, and bit-exact RGBA32I time reversal.

https://garacybe.github.io/vortex-automata/


# AETHER-QBALL // D3Q19 Complex Scalar Soliton & Vortex-Ring Lab

**100% Standalone Single-File WebGL2 Application · Zero Dependencies · Bit-Exact Time Reversal**

## Abstract

**AETHER-QBALL** is a real-time 3D nonlinear relativistic wave and topological soliton simulator written in pure vanilla WebGL2 inside a single self-contained `.html` file. Rather than bolting artificial force laws, particle systems, or multi-field gauge solvers onto a grid, all emergent phenomena—**3D toroidal vortex rings, Q-ball bubbles, knotted Hopfion braids, magnetic vorticity filaments, Pauli-like repulsion, and wave-mechanical covalent bonding**—arise from a single complex scalar field ψ(x, t) = Re(ψ) + i·Im(ψ) evolving under a saturating nonlinear Klein-Gordon equation on an isotropic 19-point (**D3Q19**) cubic lattice:


∂t²ψ = c²·∇²_D3Q19(ψ) − m² · [ 1 − 1.618·ε·|ψ|²·(2 − |ψ|²) / (1 + |ψ|⁴) ] · ψ
(where c² = 6/32 = 0.1875)


### Key Physics & Engine Contributions

1. **Full-3D Stable Toroidal Q-Balls & Poloidal Twist (m, n):**
   While classical literature typically restricts spinning Q-balls to static 2D axisymmetric (r, z) cross-sections due to 3D azimuthal pinch instabilities, combining the high-isotropy D3Q19 stencil (directional dispersion spread < 0.000033) with a rational saturating binding potential (ε) yields long-lived 3D toroidal vortex rings and (m, n)-twisted flux tubes that self-heal under sub-threshold perturbations and dissociate above critical impact energy.

2. **Emergent Wave-Mechanical Covalent Bonding & Soliton Chemistry:**
   - **In-Phase & Phase-Locked Bonding (Δφ in 0..180°):** Neighboring vortex ring bubbles share evanescent amplitude skirts and reconnect their 1D nodal vortex filaments, locking into stable multi-lobe "soliton molecules" (such as triatomic phase-locked states) held in equilibrium by competing nonlinear binding (ε) and phase-gradient pressure.
   - **Anti-Phase Pauli Bounce (Δφ = 180°):** Destructive interference carves a zero-density nodal wall between colliding solitons, producing elastic repulsion without collision logic.
   - **Matter / Antimatter Conjugation (+Q / −Q):** Complex conjugation (ψ ↔ ψ*) reverses Noether charge density ρ = Im(ψ*·∂tψ) and phase chirality.

3. **Topological Field Observables From a Pure Scalar Field:**
   - **Membranes & 1D Vortex Filaments:** Real-time extraction of zero-crossing nodal sheets (Re(ψ) = 0 and Im(ψ) = 0) and their 1D topological intersection filaments.
   - **Emergent Magnetic Vorticity (|B|):** B = ∇ × J = 2·(∇ψ_r × ∇ψ_i).
   - **Noether Momentum Current (|J|) & Braid Chirality (J · B):** Direct visualization of wave momentum J = Im(ψ*·∇ψ) and left/right-handed kinetic helicity.

4. **Bit-Exact Symplectic Time Reversal (RGBA32I Fixed-Point Verlet):**
   Both current ψ(t) and previous ψ(t−1) complex states are quantized into 23-bit fixed-point signed integers (S = 2²³ = 8,388,608) packed into a single `RGBA32I` texture. Because integer Leapfrog/Verlet integration is strictly time-symmetric, swapping `.rg` and `.ba` (`⏪ REV`) reverses the entire 3D universe backward in time with zero floating-point drift.

5. **Rectangular Slice Containers & 16³ Sparse-Brick GPU Acceleration:**
   - **2D-Packed 3D Texture Atlas:** Supports arbitrary (Mx × My × Mz) brick dimensions—from classic `128³` and `256³` cubes to wide panoramic 3D **Slice Containers** (`256×256×32`, `384×192×32`, `512×256×32`) and collision tunnels (`384×96×96`) that quadruple lateral interaction space at constant VRAM cost.
   - **16³ Sparse-Brick Culling & Async PBO Readback:** Optional GPU brick reduction and 3D dilation mask skip 60–90% of empty vacuum bricks during PDE stepping and volumetric raymarching.

## Quick Start

No imports, build step, bundler, or server required. Download `index.html` and open it directly in any WebGL2-capable browser, or launch via GitHub Pages.

<img width="308" height="293" alt="tree of life 2026-11-19 - Plasma Physics" src="https://github.com/user-attachments/assets/4dddc076-d5b4-4d74-9988-5f4499826407" /> <img width="373" height="321" alt="aether3D toroid 2026-11-17 03_48_33" src="https://github.com/user-attachments/assets/d3b8c670-db5f-4420-977d-09a3d1fff2b1" /> <img width="288" height="290" alt="image(1)" src="https://github.com/user-attachments/assets/8a4da3de-79f0-4481-bc1d-47b93e9a9be2" />
<img width="414" height="367" alt="image(4)" src="https://github.com/user-attachments/assets/2cfd8cd7-0696-483f-a4f3-db4661506b23" /> 
<img width="412" height="362" alt="image(3)" src="https://github.com/user-attachments/assets/cd048cff-c517-427c-b88f-15fc98937986" /> <img width="345" height="352" alt="image(2)" src="https://github.com/user-attachments/assets/d0b80d50-baaa-4bfe-86c1-233b9c13668b" /> <img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/22002f02-641c-4fc6-a15c-4fb2de1f12ec" />

