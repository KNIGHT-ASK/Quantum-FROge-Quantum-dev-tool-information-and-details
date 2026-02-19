# hamiltonian_builder

## What It Does

Converts real-world physics problems — molecules or lattice models — into qubit Hamiltonians that quantum computers can actually work with. You specify a molecule (like H₂ or LiH) or a lattice model (Ising, Heisenberg, Hubbard), and the tool generates a complete Python script that:

1. Defines the molecular geometry or lattice structure
2. Runs the electronic structure calculation using PySCF
3. Maps the fermionic Hamiltonian to qubits using Jordan-Wigner, Bravyi-Kitaev, or Parity mapping
4. Reports qubit requirements and Pauli term counts
5. Generates a classical CCSD(T) reference script for benchmarking

## Why It Matters

Building a Hamiltonian by hand is tedious and error-prone. Getting the geometry, basis set, active space, and fermion-to-qubit mapping right requires expertise in both quantum chemistry and quantum computing. This tool handles that entire pipeline and includes safety checks — it warns you if your basis set is too small, your active space is inadequate, or your system is too large for NISQ hardware.

## When to Use It

- Before running VQE or QPE for molecular ground states
- When studying condensed matter physics (spin chains, Hubbard model)
- When you need a qubit Hamiltonian as input for other tools like `run_vqe`
- For benchmarking quantum chemistry approaches against classical references

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `molecule` | object | No* | Molecular specification: formula, atoms with positions, basis set, charge, multiplicity |
| `lattice` | object | No* | Lattice model: model type, number of sites, coupling, topology |
| `mapping` | string | No | Fermion-to-qubit mapping: `jordan_wigner`, `bravyi_kitaev`, `parity`. Default: `jordan_wigner` |
| `active_space` | object | No | Number of electrons and orbitals to include |
| `max_qubits` | number | No | Qubit budget — tool selects the largest basis that fits |

*At least one of `molecule` or `lattice` is needed.

## Example

**Input:**
```
molecule: {formula: "H2", basis_set: "sto-3g"}
mapping: "jordan_wigner"
```

**Output** (key section):
```python
# Molecular geometry
driver = PySCFDriver(
    atom="H 0 0 0; H 0 0 0.735",
    basis="sto-3g", charge=0, spin=0
)

es_problem = driver.run()
mapper = JordanWignerMapper()
qubit_hamiltonian = mapper.map(es_problem.hamiltonian.second_q_op())

# Result:
#   Qubits required: 4
#   Pauli terms: 15
#   Nuclear repulsion: 0.719447 Ha
```

The tool also generates a classical CCSD(T) reference at the cc-pVTZ level, so you can validate your quantum results against established benchmarks.
