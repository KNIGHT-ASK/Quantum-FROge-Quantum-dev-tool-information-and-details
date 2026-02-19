# generate_code

## What It Does

Generates working quantum circuit code from a plain English description. You describe what you want — "Create a Bell state" or "Trotter simulation of Heisenberg model" — and the tool gives you a ready-to-run script in your choice of Qiskit, Cirq, or raw OpenQASM.

The generated code includes state preparation, measurement, simulation execution, and even self-validation checks. It's not toy code. The output is structured with clear sections: imports, circuit construction, measurement, and execution.

## Why It Matters

Writing quantum circuits from scratch involves a lot of boilerplate — imports, register declarations, measurement mappings, simulator setup. This tool eliminates that overhead. You get a clean, correct starting point in seconds instead of minutes.

## When to Use It

- Rapid prototyping of circuit ideas
- Teaching and demonstrations
- When you need code in a specific framework (switching between Qiskit and Cirq)
- As a starting template that you'll customize further

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `description` | string | Yes | Plain language description of the circuit |
| `framework` | string | No | Target: `qiskit`, `cirq`, or `qasm`. Default: `qiskit` |
| `num_qubits` | number | No | Qubit count (auto-inferred if omitted) |
| `physics_context` | string | No | Output from `validate_physics` for validated generation |

## Example

**Input:**
```
description: "Create a Bell state between two qubits"
framework: "qiskit"
```

**Output** (condensed):
```python
from qiskit import QuantumCircuit

qc = QuantumCircuit(2)

# State Preparation
qc.h(0)        # Create superposition
qc.cx(0, 1)    # Entangle qubits

# Measurement
qc.measure_all()

# Execution
from qiskit.primitives import Sampler
sampler = Sampler()
job = sampler.run(qc)
result = job.result()
print(f"Quasi-dist: {result.quasi_dists[0]}")
```

The Bell state produces measurement outcomes `|00⟩` and `|11⟩` with equal probability — a textbook demonstration of quantum entanglement.
