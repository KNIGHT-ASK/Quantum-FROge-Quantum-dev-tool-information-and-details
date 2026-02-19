# quantum_kernel

## What It Does

Generates quantum kernel estimation scripts that plug directly into scikit-learn's SVM classifier. Quantum kernels measure the similarity between data points using a quantum circuit — if the quantum feature map is well-chosen, this can capture patterns that classical kernels miss.

The tool supports three kernel types:
- **Fidelity kernel**: Measures overlap between quantum states. The standard approach.
- **Projected kernel**: Projects quantum states into a classical feature space, then computes similarity. More noise-resilient.
- **Trainable kernel**: Variational parameters in the feature map, optimized during training.

Every generated script includes kernel concentration detection — an automated check for whether your quantum kernel degrades to a trivial (uniform similarity) kernel as qubits increase. It also runs a classical SVM with RBF kernel as a baseline.

## Why It Matters

Quantum kernel methods are one of the most promising paths to practical quantum advantage in machine learning. But they have a known pitfall: kernel concentration, where all data points look equally similar to the quantum circuit, making classification impossible. This tool detects that failure mode automatically.

## When to Use It

- When you want quantum-enhanced classification without variational training
- When comparing kernel-based vs. circuit-based QML approaches
- When your dataset has complex structure that RBF kernels struggle with

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `num_features` | number | Yes | Number of input features |
| `kernel_type` | string | No | `fidelity`, `projected`, or `trainable`. Default: `fidelity` |
| `num_qubits` | number | No | Auto-determined if omitted |
| `encoding` | string | No | `angle`, `iqp`, `data_reuploading`. Default: `iqp` |
| `shots` | number | No | Measurement shots. Default: 1024 |
| `include_classical` | boolean | No | Include classical SVM comparison. Default: true |

## Example

**Input:**
```
num_features: 4
kernel_type: "fidelity"
```

The output is a complete script with dataset preparation, quantum kernel matrix computation, SVM fitting, accuracy reporting, and a head-to-head comparison with classical RBF kernel SVM.

---

# error_mitigate

## What It Does

Analyzes your quantum circuit and automatically selects the best combination of error mitigation techniques. It doesn't just apply one method — it stacks them in the correct order:

1. **REM** (Readout Error Mitigation) — fixes measurement errors first
2. **ZNE** (Zero-Noise Extrapolation) — runs the circuit at artificially higher noise levels and extrapolates to zero noise
3. **CDR** (Clifford Data Regression) — trains on near-Clifford circuits to learn a noise correction model
4. **PEC** (Probabilistic Error Cancellation) — mathematically exact but sample-hungry
5. **Symmetry Post-Selection** — discards results that violate known conservation laws

The tool generates a complete Mitiq-based Python script with layered improvement tracking, showing exactly how much each technique improves the result.

## Why It Matters

Error mitigation is the bridge between noisy hardware and useful results. But choosing the right technique — and applying them in the right order — requires deep expertise. ZNE is useless if your readout errors dominate. PEC is mathematically exact but may need 10× more shots than you can afford. This tool makes those decisions for you based on your circuit's properties.

## When to Use It

- Before running important experiments on real quantum hardware
- When noisy simulation results look suspect
- When you need to extract maximum fidelity from NISQ devices
- When comparing mitigation strategies

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `circuit_qasm` | string | Yes | Quantum circuit in OpenQASM format |
| `observable` | string | Yes | Observable to measure (e.g., `ZZ`, `XXI`) |
| `technique` | string | No | `auto`, `zne`, `pec`, `cdr`, `compare`. Default: `auto` |
| `hardware` | object | No | Backend details: error rate, T2 time, noise model |
| `problem_domain` | string | No | `chemistry`, `optimization`, `qml`, etc. Helps auto-detect symmetries |

## Example

**Input:**
```
circuit_qasm: "OPENQASM 2.0; ... (Bell state circuit)"
observable: "ZZ"
technique: "auto"
```

The output is a complete script that applies the optimal mitigation stack and reports estimated improvement at each layer.
