<div align="center">

# Turing Patterns: Reaction-Diffusion Simulations

**Activator-inhibitor pattern formation in 1D and 2D, from the Schnakenberg model to leopard-style spots**

![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![NumPy](https://img.shields.io/badge/NumPy-numerical-013243)
![License](https://img.shields.io/badge/license-MIT-green)

<img src="assets/leopard_pattern.gif" alt="Leopard-style Turing pattern emerging from a near-uniform state" width="480">

*A spotted pattern emerging spontaneously from a near-homogeneous initial state.*

</div>

---

## Overview

In his 1952 paper *The Chemical Basis of Morphogenesis*, Alan Turing showed that two interacting chemicals, one that activates itself and one that inhibits it and diffuses faster, can spontaneously break spatial symmetry and form stable patterns from an almost uniform state.

This project simulates that mechanism numerically. It:

- solves a two-species reaction-diffusion system starting near a homogeneous steady state,
- identifies the parameter regime where a Turing instability occurs,
- measures how the pattern wavelength changes with the diffusivities,
- extends the 1D model to 2D to generate animal-coat patterns such as leopard spots.

## The Model

The **Schnakenberg** system is used, with u as the activator and v as the inhibitor:

```
du/dt = Du * d2u/dx2 + gamma * (a - u + u^2 * v)
dv/dt = Dv * d2v/dx2 + gamma * (b - u^2 * v)
```

where Dv = d * Du, and d is the diffusivity ratio. A Turing instability requires d to be large enough that the inhibitor outruns the activator.

The homogeneous steady state is

```
u0 = a + b        v0 = b / (a + b)^2
```

Linearising about this state gives the Jacobian, and the conditions for diffusion-driven instability follow from the dispersion relation. The band of unstable wavenumbers sets the selected pattern wavelength.

### Default parameters (1D)

| Parameter | Value | Meaning |
|-----------|-------|---------|
| a | 0.1 | Activator production |
| b | 0.9 | Inhibitor production |
| gamma | 1 | Reaction rate scale |
| Du | 1 | Activator diffusivity |
| d | 40 | Diffusivity ratio, Dv = d * Du |
| L | 50 | Domain length |
| N | 200 | Number of grid points |

## Numerical Method

The reaction and diffusion terms are stiff in different ways, so they are treated separately (operator splitting):

- **Space:** second-order central finite differences on a uniform grid
- **Reaction terms:** explicit 4th-order Runge-Kutta (RK4)
- **Diffusion terms:** implicit Crank-Nicolson, which is unconditionally stable and second-order accurate in time

This lets the time step be set by accuracy of the reaction dynamics rather than by the diffusive stability limit.

## Results

### 1. Pattern formation in 1D

> *Insert figure: space-time plot of u(x, t) showing the pattern emerging from small perturbations.*
>
> `![1D pattern](assets/pattern_1d.png)`

### 2. Wavelength versus diffusivity

> *Insert figure: pattern wavelength as a function of d (or Du, Dv).*
>
> `![Wavelength vs diffusivity](assets/wavelength_vs_d.png)`

Key finding: [one sentence on the trend you observed, e.g. how wavelength scales with the diffusivity ratio, and how it compares with the linear-stability prediction].

## Leopard Patterns

Extending the model to two dimensions, the same mechanism produces spotted patterns resembling a leopard's coat. Spots form where the activator concentration locally peaks, surrounded by inhibitor-rich regions that prevent neighbouring spots from merging.

<div align="center">
<img src="assets/leopard_pattern.gif" alt="Leopard pattern formation" width="480">
</div>

### Setup

| Setting | Value |
|---------|-------|
| Model | [Schnakenberg / other] |
| Grid | [e.g. 256 x 256] |
| Parameters | a = [ ], b = [ ], gamma = [ ], d = [ ] |
| Boundary conditions | [periodic / no-flux] |
| Initial condition | Homogeneous state plus small random noise |
| Total simulation time | [ ] |

### Observations

- **Spots vs stripes:** [which regime gave spots, which gave stripes or labyrinths, and what parameter controlled the switch]
- **Spot spacing:** set by the fastest-growing wavelength from the linear analysis, so it shifts with d
- **Robustness:** [do different random seeds give the same spot density and spacing?]
- **Rosettes:** [comment on whether true leopard rosettes were reproduced, or only simple spots]

## Repository Structure

```
.
├── assets/                # Figures and GIFs used in this README
├── turing_1d.ipynb        # 1D Schnakenberg simulation and wavelength analysis
├── turing_2d.ipynb        # 2D simulation and leopard patterns
├── requirements.txt
└── README.md
```

*Adjust the file names above to match your repository.*

## Getting Started

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
jupyter notebook
```

Dependencies: `numpy`, `scipy`, `matplotlib`.

## References

1. A. M. Turing, "The Chemical Basis of Morphogenesis", *Phil. Trans. R. Soc. Lond. B* 237, 37-72 (1952).
2. J. Schnakenberg, "Simple chemical reaction systems with limit cycle behaviour", *J. Theor. Biol.* 81, 389-400 (1979).
3. J. D. Murray, *Mathematical Biology II: Spatial Models and Biomedical Applications*, Springer.
4. arXiv:2106.10263, Schnakenberg pattern selection under normal and anomalous diffusion.

## Author

**Soumit Rao**
B.Sc. (Hons.) Physics, Ashoka University

## License

Released under the MIT License. Change this if your repository uses a different one.
