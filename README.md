# 1D Fermi-Hubbard Quantum Simulation

Classical simulation pipeline for the 1D Fermi-Hubbard model
using QuSpin, OpenFermion, and Qiskit.

## Central Finding
- 2nd-order (Strang) Trotter has a smaller error than 1st-order at every U/t tested: over 10× smaller for U/t ≤ 2, about 1.5-2× for U/t ≥ 8 (L=4, δt=0.1, t=2).
- The 2nd-order error grows steadily with U/t (0.5-16).
- A two-site test gives error-scaling slopes of 1.15 (1st order) and 2.04 (2nd order), close to the expected 1 and 2.

## Pipeline
QuSpin (exact) → OpenFermion (JW mapping) → Qiskit + SciPy (Trotter simulation)

## Requirements
pip install quspin openfermion qiskit scipy matplotlib

## References

Motivated by:

- Chowdhury et al., *Applied Physics Reviews* (2026), DOI: 10.1063/5.0306069  
  Quantum simulation of the 1D Fermi-Hubbard model on IBM superconducting hardware, 
  1st and 2nd order Trotterization with constant circuit depth, Néel observable dynamics.

- Alam et al., arXiv:2510.26845 (2025)  
  Programmable digital quantum simulation of 2D Fermi-Hubbard dynamics using 72 superconducting qubits (Google Willow), 
  magnetic polarons, stripe order, and thermalisation beyond exact classical simulation.
