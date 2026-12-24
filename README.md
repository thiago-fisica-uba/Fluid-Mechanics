# Fluid Mechanics

Coursework in fluid dynamics from *Estructura de la Materia 1* (Structure of Matter 1), Facultad de Ciencias
Exactas y Naturales, Universidad de Buenos Aires (FCEN–UBA), second semester of 2025, taught by Prof. Dimitruk.

The repository contains two homework assignments, each with one report and one notebook, and nine class notebooks written to
practise the numerical methods of the course: time integration, finite differences, eigenvalue problems, Fourier
spectral methods and physics-informed neural networks (PINNs). All notebooks are in Python and are saved with their
outputs. Results are checked against exact solutions, conserved quantities or convergence tests.

## Homework

Authors: Thiago Corte and Lautaro Mansi. These are revised English versions of the submitted work; the first page of
each report states what was corrected.

| Homework | Problem | Main results | Files |
|---|---|---|---|
| 1 | Streamlines, pathlines and streaklines of four unsteady flows; structure of a self-gravitating polytropic star (Lane–Emden equation) | For a source with a decaying vortex, the distance of a particle from the source does not depend on the circulation. A polytrope has a finite radius only for *n* < 5 | [report](Homework-1/report.pdf) · [notebook](Homework-1/flow_lines_and_lane_emden.ipynb) |
| 2 | Linear stability of a shear layer and of a jet between walls; gravity waves in layered fluids | The jet *U*₀ sech²(*z*/*L*) between walls at *z* = ±*a* becomes unstable at *a*/*L* = arctanh(1/√3) ≈ 0.658; far from the walls the largest growth rate is 0.161 *U*₀/*L* | [report](Homework-2/report.pdf) · [notebook](Homework-2/hydrodynamic_stability_and_gravity_waves.ipynb) |

## Class work

Author: Thiago Corte, based on course material (see [Credits](#credits)).

| Notebook | Contents |
|---|---|
| [01 ODE integration](Class-Work/01_ode_integration.ipynb) | Euler, Heun, midpoint and RK4 schemes with measured convergence orders; pathlines of a cellular flow; the SIR epidemic model |
| [02 Pathlines and streaklines](Class-Work/02_pathlines_and_streaklines.ipynb) | A flow of rotating direction and a moving point vortex, with the exact criterion for the fluid trapped by the vortex |
| [03 Problem set 1: flow lines and stars](Class-Work/03_guide_1_flow_lines_and_stars.ipynb) | Comparison of integration schemes on four flows; polytropic stars for continuous index *n* |
| [04 Gravity waves and instabilities](Class-Work/04_gravity_waves_and_instabilities.ipynb) | Matrix methods for the Rayleigh equation and for interfacial waves; convergence, conditioning and spurious eigenvalues |
| [05 Introduction to PINNs](Class-Work/05_introduction_to_pinns.ipynb) | Neural networks from a single neuron to a PINN; inferring an unknown parameter of a flow |
| [06 Problem set 1: PINNs](Class-Work/06_guide_1_pinns.ipynb) | Effect of data, physics points, loss weight and architecture on a PINN; fitting a Burgers vortex to a measured trajectory |
| [07 Fourier spectral method](Class-Work/07_fourier_spectral_method.ipynb) | Convergence of Fourier series, Gibbs phenomenon, spectral derivatives, aliasing and the 2/3 rule |
| [08 Problem set 5: nonlinear PDEs](Class-Work/08_guide_5_nonlinear_pdes.ipynb) | Pseudospectral solution of the Ginzburg–Landau, Burgers and Korteweg–de Vries equations; shocks and solitons |
| [09 Kelvin–Helmholtz instability](Class-Work/09_kelvin_helmholtz.ipynb) | Two-dimensional Navier–Stokes simulation of a shear layer: mean profiles, spectra and structure functions |

## Running the code

The notebooks were executed with the versions listed in [requirements.txt](requirements.txt) and Python 3.13.

```
pip install -r requirements.txt
```

Run each notebook from its own folder, because notebook 06 reads its data by relative path. PyTorch is needed only
for notebooks 05 and 06, which run on a CPU.

## Credits

The exercise statements, the starter code of the class notebooks and the data file
`Class-Work/data/ball_positions.txt` are course material by the teaching staff. The notes on the Fourier spectral
method are based on a course notebook by Mauro Fontana, adapted by Facundo Pugliese. The reports and notebooks list
the literature they cite.
