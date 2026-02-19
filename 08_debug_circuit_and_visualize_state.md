# debug_circuit

## What It Does

Diagnoses what went wrong with your quantum circuit by comparing ideal (simulated) results against noisy (hardware) results. The key insight: it distinguishes between two fundamentally different types of errors:

- **Coherent errors (logic bugs)**: Your circuit does the wrong thing. A gate angle is off, the qubit ordering is wrong, or you're missing an operation entirely. Purity stays high but the distribution shifts.
- **Incoherent noise (hardware)**: Your circuit is correct but the hardware introduces random decoherence. Purity drops, entropy increases, and the distribution smears outward.

The tool computes multiple diagnostic metrics:
- **Purity** — how "mixed" the observed state has become
- **Entropy** — information-theoretic measure of disorder
- **Hellinger distance** — statistical distance between ideal and observed distributions
- **Chi-squared test** — statistical significance of the deviation

## Why It Matters

When your quantum results don't match expectations, the first question is always: "Is it my code or the hardware?" This tool answers that question quantitatively. If it's coherent error, you need to fix your circuit. If it's incoherent noise, you need error mitigation or better qubit selection.

## When to Use It

- When simulation and hardware results disagree
- When debugging a circuit that "should work" but doesn't
- Before deciding whether to apply error mitigation or redesign the circuit

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `ideal_counts` | object | Yes | Noiseless measurement counts (from simulator) |
| `observed_counts` | object | Yes | Noisy measurement counts (from hardware) |
| `num_qubits` | number | Yes | Number of qubits in the circuit |

## Example

**Input:**
```
ideal_counts: {"00": 500, "11": 500}
observed_counts: {"00": 400, "01": 80, "10": 70, "11": 450}
num_qubits: 2
```

**Output:**
```json
{
  "classification": "HARDWARE_NOISE",
  "confidence": 23,
  "metrics": {
    "purity_ideal": 0.50,
    "purity_observed": 0.37,
    "entropy_ratio": 1.61,
    "hellinger_distance": 0.28
  },
  "explanation": "Strong incoherent noise signature. Purity dropped 25.2%.
    Consistent with depolarizing/thermal noise channels.",
  "recommendations": [
    "Apply Zero-Noise Extrapolation (ZNE)",
    "Add Dynamical Decoupling sequences",
    "Reduce circuit depth",
    "Try different physical qubits with better T1/T2"
  ]
}
```

The output tells you exactly what type of error you're dealing with and what to do about it.

---

# visualize_state

## What It Does

Generates Python scripts that create publication-quality visualizations of quantum states. Give it a QASM circuit and choose your visualization type:

- **Bloch sphere** — each qubit shown on its own Bloch sphere
- **City plot** — density matrix elements as a 3D bar chart
- **Hinton plot** — density matrix with block sizes proportional to magnitude
- **Q-sphere** — state amplitudes on a sphere with color-coded phases
- **Circuit diagram** — textual or graphical circuit rendering

The tool handles simulation automatically — it runs the circuit on a statevector simulator (or MPS for circuits above 14 qubits) and then generates the plot.

## Why It Matters

Visualizing quantum states is essential for building intuition about what a circuit does. A Bloch sphere immediately shows you whether a qubit is in superposition, and a city plot reveals the entanglement structure of a multi-qubit state. These visualizations are also valuable for papers, presentations, and teaching.

## When to Use It

- When debugging circuits (seeing the state helps)
- For presentations, papers, and teaching materials
- When exploring what different gates do to a state
- After running an algorithm to understand the output state

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `circuit_qasm` | string | Yes | QASM circuit to visualize |
| `viz_type` | string | No | `bloch`, `city`, `hinton`, `qsphere`, `circuit`, `bloch_multivector`. Default: `bloch_multivector` |
| `method` | string | No | Simulation backend: `statevector`, `mps`, `stabilizer`, `auto`. Default: `auto` |
| `qubits_to_plot` | array | No | Specific qubits to trace out and visualize |
| `filename` | string | No | Save plot to file instead of displaying |

## Example

**Input:**
```
circuit_qasm: "OPENQASM 2.0; ... h q[0]; cx q[0], q[1];"
viz_type: "bloch_multivector"
```

The output is a complete Python script that simulates the circuit and renders the Bloch sphere visualization of the Bell state, where both qubit Bloch vectors point to the center of the sphere (maximally entangled — no local state information).
