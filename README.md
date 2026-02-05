1\. 2D Ising Model — Monte Carlo Simulation



This project implements a Monte Carlo simulation of the \*\*two-dimensional Ising model\*\*

using the \*\*Metropolis algorithm\*\* to study the finite-temperature phase transition.



2\. Model

Spins s = ±1 are placed on a 2D square lattice with nearest-neighbor interactions.



Hamiltonian:

H = -J Σ⟨i,j⟩ s\_i s\_j



Periodic boundary conditions are used.



3\. Method

\- Metropolis Monte Carlo updates

\- Random single-spin flips

\- Thermalization followed by measurement sweeps

\- Absolute magnetization used to avoid symmetry cancellation



4\. Results

\- High magnetization at low temperature (ordered phase)

\- Rapid decrease in magnetization near the critical temperature

\- Disordered phase at high temperature

\- Transition is smooth due to finite lattice size (finite-size effects)



Theoretical critical temperature:

Tc ≈ 2.269



Numerical results show the magnetization drop clustered around this value.

5\. Tools

Python, NumPy, Matplotlib (Jupyter / VS Code)



