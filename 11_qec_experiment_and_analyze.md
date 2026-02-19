# generate_qec_experiment

## What It Does

Generates complete Quantum Error Correction simulation experiments using Stim, the high-performance stabilizer simulator from Google. You specify a QEC code, noise model, and decoder, and the tool produces a self-contained Python script that:

1. Constructs the QEC circuit (Surface, Repetition, Color, XZZX Surface, Bacon-Shor, Honeycomb)
2. Applies the chosen noise model (depolarizing, phenomenological, circuit-level, biased)
3. Samples detection events and decodes them
4. Reports the logical error rate
5. Optionally runs a threshold sweep across multiple code distances

Supported decoders: MWPM (PyMatching), Union-Find, BP+OSD (for LDPC codes).

## Why It Matters

QEC simulations underpin every roadmap to fault-tolerant quantum computing. But setting up a proper experiment — with correct circuit constructions, noise channels, and decoder integration — is a multi-day effort if done from scratch. The biggest source of bugs isn't the algorithm but the plumbing: detector definitions, observable tracking, and noise placement.

## When to Use It

- When evaluating which error correction code works best for your hardware
- When running threshold studies for research papers
- When teaching QEC concepts with working examples
- When estimating resources needed for fault-tolerant quantum computing

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `code_type` | string | No | `surface`, `repetition`, `color`, `steane`, `xzzx_surface`, `bacon_shor`, `honeycomb`. Default: `surface` |
| `distance` | number | No | Code distance (single run). Ignored if `distances` is provided |
| `distances` | array | No | Multiple distances for threshold sweep (e.g., [3, 5, 7]) |
| `noise_model` | string | No | `depolarizing`, `phenomenological`, `circuit_level`, `biased`. Default: `depolarizing` |
| `physical_error_rate` | number | No | Physical error rate. Default: 0.001 |
| `decoder` | string | No | `mwpm`, `union_find`, `bp_osd`. Default: `mwpm` |
| `rounds` | number | No | Measurement rounds. Default: 3× distance |
| `bias_eta` | number | No | Bias parameter for biased noise. Default: 100 |

## Example

**Input:**
```
code_type: "surface"
distance: 3
noise_model: "depolarizing"
physical_error_rate: 0.001
```

The script outputs:
```
🚀 Starting QEC Simulation: surface | depolarizing | mwpm

[surface d=3] generating circuit...
[surface d=3] sampling 5000 shots at p=0.001...
✅ d=3 | p_phys=0.001 | LER=2.600e-04 | Time=0.45s
   🎉 Error Suppression! (LER < p)
```

For threshold sweeps with multiple distances, the tool also generates a publication-ready plot of logical error rate vs. distance.

---

# qec_analyze

## What It Does

Provides three analysis capabilities for quantum error correction:

1. **Recommend code**: Given your hardware specs (qubit count, connectivity, gate errors, coherence times), it recommends the best QEC code and configuration.
2. **Estimate resources**: Given an algorithm's requirements (logical qubits, depth, T-gate count), it estimates the physical resources needed — how many physical qubits, what code distance, and how many magic state factories.
3. **Analyze threshold**: Takes results from a threshold sweep and calculates the error suppression factor (Lambda) — the rate at which logical error decreases with increasing code distance.

## Why It Matters

QEC code selection isn't one-size-fits-all. Surface codes need grid connectivity. Color codes have different threshold behavior. If your hardware has biased noise (mostly Z errors), XZZX surface codes dramatically outperform standard surface codes. This tool makes the right call based on your actual hardware specifications.

## When to Use It

- When planning a QEC experiment
- When estimating resources for a fault-tolerant algorithm
- After running a threshold sweep to quantify error suppression
- When deciding between hardware architectures

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `action` | string | Yes | `recommend_code`, `estimate_resources`, or `analyze_threshold` |
| `hardware` | object | Conditional | For `recommend_code`: connectivity, gate error, qubit count, T1, T2 |
| `algorithm` | object | Conditional | For `estimate_resources`: logical qubits, depth, T-gates, target error rate |
| `simulation_results` | object | Conditional | For `analyze_threshold`: distance-level results from a sweep |

## Example

**Input:**
```
action: "recommend_code"
hardware: {
  connectivity: "grid",
  gate_error: 0.005,
  qubits: 127,
  t1: 100e-6,
  t2: 150e-6
}
```

**Output:**
```json
{
  "code": "surface",
  "score": 0.5,
  "reason": "Robust standard choice for 2D grid.",
  "config": {
    "noise_model": "depolarizing",
    "decoder": "mwpm"
  }
}
```
