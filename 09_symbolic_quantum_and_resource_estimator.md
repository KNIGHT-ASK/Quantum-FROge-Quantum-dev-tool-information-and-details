# symbolic_quantum

## What It Does

Generates SymPy scripts for symbolic quantum mathematics. Instead of numerical simulation, this tool lets you work with quantum operators algebraically — computing commutators, expanding products, simplifying expressions, and deriving identities.

Supported operations:
- **Commutator**: [A, B] = AB - BA
- **Anti-commutator**: {A, B} = AB + BA
- **Simplify**: Reduce complex operator expressions
- **Expand**: Distribute products
- **Inner product**: ⟨ψ|φ⟩
- **Tensor product**: A ⊗ B

The tool understands Pauli matrices natively (X, Y, Z, I) and can simplify Pauli algebra automatically.

## Why It Matters

Symbolic computation is invaluable when deriving new results — checking whether two observables commute (and thus can be simultaneously measured), verifying operator identities, or simplifying Hamiltonians before encoding them on qubits. It's the kind of calculation you'd do on a whiteboard, but without the sign errors.

## When to Use It

- When verifying commutation relations for observables
- When simplifying Hamiltonian expressions
- When teaching or deriving quantum mechanics results
- When checking if two operators share eigenstates

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `operation` | string | Yes | `simplify`, `commutator`, `anti_commutator`, `expand`, `inner_product`, `tensor_product` |
| `expression_a` | string | Yes | First expression (e.g., `X * Y`) |
| `expression_b` | string | No | Second expression (required for commutators, products) |

## Example

**Input:**
```
operation: "commutator"
expression_a: "X * Y"
expression_b: "Y * X"
```

The output is a SymPy script that computes [XY, YX], expands it symbolically, and attempts Pauli simplification. For Pauli operators, it will correctly reduce the result using identities like [σᵢ, σⱼ] = 2iεᵢⱼₖσₖ.

---

# resource_estimator

## What It Does

Estimates the hardware resources needed to run a quantum algorithm on a specific backend. Before you commit to hours of simulation or expensive hardware time, this tool tells you:

- How many qubits you'll need
- The expected circuit depth
- CNOT gate count
- Estimated runtime
- Whether it's feasible on your target hardware
- What the bottleneck is (usually circuit depth vs. coherence time)

## Why It Matters

Running a 20-qubit VQE sounds reasonable until you realize the circuit depth is 6,000 and T2 on your target device is 150 microseconds. The circuit time dwarfs the coherence time — your results will be pure noise. This tool catches that before you waste resources finding out the hard way.

## When to Use It

- Before running any algorithm on real hardware
- When deciding between different ansatze or problem sizes
- In grant proposals when estimating quantum resource requirements
- When comparing algorithms: which one fits on today's hardware?

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `algorithm` | string | Yes | `vqe`, `qaoa`, `qpe`, `grover`, `shor`, `hamiltonian_simulation`, `qml_classifier` |
| `problem_size` | number | Yes | Problem size (qubits, variables, etc.) |
| `target_backend` | string | No | `ideal`, `ibm_brisbane`, `ibm_sherbrooke`, `ionq_aria`, `quantinuum_h2`. Default: `ideal` |
| `target_precision` | number | No | Desired accuracy. Default: 0.01 |
| `error_correction` | string | No | `none`, `surface_code`, `color_code`. Default: `none` |

## Example

**Input:**
```
algorithm: "vqe"
problem_size: 10
target_backend: "ibm_brisbane"
```

**Output:**
```json
{
  "logical_qubits": 10,
  "physical_qubits": 10,
  "circuit_depth": 6644,
  "cnot_count": 5000,
  "estimated_runtime_seconds": 8980,
  "feasibility": "NEAR_TERM",
  "bottleneck": "Circuit time (4385μs) exceeds 50% of T2 (150μs)",
  "recommendations": [
    "Apply ZNE error mitigation",
    "Use shorter-depth ansatz (HEA instead of UCCSD)"
  ]
}
```

The feasibility verdict — `NEAR_TERM`, `FEASIBLE_NOW`, or `FAULT_TOLERANT_ONLY` — gives you an instant answer to the critical question of whether to proceed.
