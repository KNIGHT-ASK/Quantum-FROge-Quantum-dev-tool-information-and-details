# encode_data

## What It Does

Generates quantum feature map code that translates classical data into quantum states. This is the first step in any quantum machine learning pipeline — you need to encode your data onto qubits before a quantum circuit can process it.

The tool supports four encoding strategies:
- **Angle encoding**: Uses rotation gates (RX, RY, RZ) proportional to feature values. One qubit per feature. Simple but limited to product states.
- **Amplitude encoding**: Packs data into the amplitudes of a quantum state. Exponentially efficient — log₂(N) qubits for N features — but requires deep circuits.
- **IQP encoding**: Uses feature interactions through ZZ entangling gates. Creates non-trivially entangled states that classical kernels can't easily replicate.
- **Data reuploading**: Re-encodes data at every layer, increasing the Fourier spectrum accessible to the model. The most expressive option.

## Why It Matters

The choice of encoding determines the entire expressivity and trainability of your quantum model. Angle encoding is quick but can be replicated classically. IQP gives you genuine quantum feature maps. The tool picks intelligently and warns you about pitfalls — like the fact that single-layer angle encoding is mathematically equivalent to a classical trigonometric model.

## When to Use It

- At the start of a QML pipeline
- When experimenting with different feature maps
- When you need code in PennyLane or Qiskit specifically

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | array | Yes | Example data vector to encode |
| `encoding` | string | No | `angle`, `amplitude`, `iqp`, `data_reuploading`. Default: `angle` |
| `framework` | string | No | `pennylane` or `qiskit`. Default: `pennylane` |

## Example

**Input:**
```
data: [0.5, 1.2, 0.8, 0.3]
encoding: "angle"
framework: "pennylane"
```

**Output** (condensed):
```python
import pennylane as qml
import numpy as np

features = np.array([0.5, 1.2, 0.8, 0.3])

def encode_data(x):
    # Angle Encoding: Rotations proportional to features
    # Uses N qubits for N features. Product states only.
    for i, val in enumerate(x):
        qml.RX(val, wires=i)
```

The tool also prints a note reminding you that single-layer angle encoding has limited expressivity — a detail that's easy to overlook when you're focused on getting something running.

---

# build_qnn

## What It Does

Constructs a complete Quantum Neural Network with your choice of six circuit architectures, then optionally generates an entire training pipeline. This isn't a bare circuit — it's a research-grade setup with data preprocessing, train/val/test splits, early stopping, barren plateau monitoring, learning rate scheduling, and side-by-side comparison against classical baselines (Random Forest, SVM, Logistic Regression).

Supported architectures:
- **EfficientSU2** — hardware-friendly, good all-rounder
- **StronglyEntanglingLayers** — maximally expressive per parameter
- **BasicEntangler** — minimal entanglement, fast training
- **TreeTensorNetwork (TTN)** — hierarchical, resilient to barren plateaus
- **QCNN** — quantum convolutional structure for spatial data
- **DataReuploading** — universal approximator, best for small qubit counts

## Why It Matters

Building a QML training pipeline correctly is harder than it looks. You need proper data splits, the right loss function for your measurement type, gradient monitoring to detect barren plateaus, and honest classical baselines to know if your quantum model is actually doing useful work. This tool handles all of it.

The barren plateau monitor is especially valuable — it tracks gradient magnitudes epoch by epoch and warns you when they drop below 0.001, which means your optimization landscape has gone flat and further training won't help.

## When to Use It

- When building a quantum classifier or regressor
- When comparing quantum vs. classical performance
- When exploring which architecture works for your dataset
- In research where you need reproducible training curves

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `num_features` | number | Yes | Number of input features |
| `num_classes` | number | No | Output classes. Default: 2 |
| `ansatz` | string | No | Architecture name. Default: `StronglyEntanglingLayers` |
| `problem_type` | string | No | `classification` or `regression`. Default: `classification` |
| `generate_training` | boolean | No | Generate full training pipeline. Default: false |
| `framework` | string | No | `pennylane` or `qiskit`. Default: `pennylane` |
| `layers` | number | No | Circuit depth. Default: 2 |
| `optimizer` | string | No | `Adam`, `SPSA`, `QNAdam`. Default: `Adam` |
| `include_classical` | boolean | No | Include classical baselines. Default: true |

## Example

**Input:**
```
num_features: 4
num_classes: 2
generate_training: true
```

The output is a ~350-line script that includes dataset generation, model definition, a full training loop with early stopping, convergence plots, and a comparison table like:

```
Model                Accuracy       Time       Params
Random Forest          92.5%      1.2 ms          -
SVM (RBF)              90.0%      0.8 ms          -
Logistic Reg.          85.0%      0.3 ms          -
QNN (DataReuploading)  87.5%     42.3 s          24
```

This honest comparison lets you decide whether the quantum approach offers any advantage for your specific problem.
