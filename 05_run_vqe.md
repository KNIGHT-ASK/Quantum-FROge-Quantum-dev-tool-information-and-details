# run_vqe

## What It Does

Generates a complete Variational Quantum Eigensolver (VQE) execution script. VQE is the workhorse algorithm for near-term quantum chemistry — it finds molecular ground state energies by variationally optimizing a parameterized circuit.

This tool produces a full pipeline: Hamiltonian setup, ansatz construction, optimizer configuration, the VQE loop itself, convergence visualization, and result reporting. It supports both local simulation and IBM Quantum Runtime with built-in error mitigation.

## Why It Matters

A production-grade VQE script is typically 200-300 lines of Python once you include proper Hamiltonian parsing, noise modeling, convergence tracking, and error handling. Writing one from scratch is a full afternoon's work. This tool generates it in seconds, and it gets the subtle details right — like using MP2 initial points for UCCSD or handling the EstimatorV2 API correctly.

## When to Use It

- After building a Hamiltonian with `hamiltonian_builder`
- When benchmarking different ansatze (RealAmplitudes vs EfficientSU2 vs UCCSD)
- When testing noise-aware simulation with device noise models
- When preparing to run on real IBM Quantum hardware through Runtime

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hamiltonian` | string/object | No | Pauli list, SparsePauliOp, or JSON. Falls back to a 2-qubit Ising model if omitted. |
| `ansatz` | string | No | `UCCSD`, `RealAmplitudes`, `EfficientSU2`, `TwoLocal`. Default: `RealAmplitudes` |
| `optimizer` | string | No | `SPSA`, `COBYLA`, `L_BFGS_B`, `SLSQP`. Default: `SPSA` |
| `entanglement` | string | No | `linear`, `full`, `circular`, `sca`. Default: `linear` |
| `shots` | number | No | Measurement shots per evaluation. Default: 4096 |
| `backend` | string | No | Target backend or simulator. Default: `aer_simulator` |
| `use_runtime` | boolean | No | Use Qiskit Runtime EstimatorV2. Default: false |
| `resilience_level` | number | No | Error mitigation level (0-2). Only for Runtime. Default: 1 |
| `noise_model_device` | string | No | Backend name to mimic noise from (e.g., `ibm_brisbane`) |
| `chemistry_context` | object | No | Molecule details for UCCSD: atoms, basis set, charge, multiplicity, active space |

## Example

**Input:**
```
hamiltonian: [["ZZ", 1], ["XX", 0.5]]
ansatz: "RealAmplitudes"
optimizer: "COBYLA"
```

**Output** (key sections):
```python
# Hamiltonian: SparsePauliOp from input
HAMILTONIAN = SparsePauliOp.from_list([("ZZ", 1.0), ("XX", 0.5)])

# Ansatz: RealAmplitudes with linear entanglement
ansatz = RealAmplitudes(HAMILTONIAN.num_qubits, entanglement="linear", reps=2)

# Optimizer
optimizer = COBYLA(maxiter=100)

# VQE Execution with convergence callback
vqe = VQE(estimator, ansatz, optimizer, callback=callback)
result = vqe.compute_minimum_eigenvalue(HAMILTONIAN)
print(f"VQE Result: {result.eigenvalue.real:.6f} Ha")
```

The script also generates a convergence plot showing energy vs. evaluation count, saved as `vqe_convergence.png`.
