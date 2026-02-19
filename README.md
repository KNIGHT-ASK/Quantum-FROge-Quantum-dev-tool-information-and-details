# QuantumForge Tool Documentation

A complete reference for all 21 tools in the QuantumForge MCP server. Each document explains what the tool does, why it matters, when to use it, and includes real working examples.

## Tool Index

### Foundation & Validation
| # | Tool | Document | Purpose |
|---|------|----------|---------|
| 1 | `validate_physics` | [01_validate_physics.md](docs/01_validate_physics.md) | Check physics validity before code generation |
| 2 | `generate_code` | [02_generate_code.md](docs/02_generate_code.md) | Generate quantum circuits from plain English |
| 3 | `recommend_algorithm` | [03_recommend_algorithm.md](docs/03_recommend_algorithm.md) | Expert algorithm selection with honest comparison |

### Quantum Chemistry & Simulation
| # | Tool | Document | Purpose |
|---|------|----------|---------|
| 4 | `hamiltonian_builder` | [04_hamiltonian_builder.md](docs/04_hamiltonian_builder.md) | Convert molecules/lattices to qubit Hamiltonians |
| 5 | `run_vqe` | [05_run_vqe.md](docs/05_run_vqe.md) | Full VQE execution pipeline |

### Quantum Machine Learning
| # | Tool | Document | Purpose |
|---|------|----------|---------|
| 6 | `encode_data` | [06_encode_data_and_build_qnn.md](docs/06_encode_data_and_build_qnn.md) | Quantum feature maps (Angle, Amplitude, IQP, Reuploading) |
| 7 | `build_qnn` | [06_encode_data_and_build_qnn.md](docs/06_encode_data_and_build_qnn.md) | Complete QNN training pipeline with classical baselines |
| 8 | `quantum_kernel` | [07_quantum_kernel_and_error_mitigate.md](docs/07_quantum_kernel_and_error_mitigate.md) | Quantum kernel estimation with SVM integration |

### Error Handling & Diagnostics
| # | Tool | Document | Purpose |
|---|------|----------|---------|
| 9 | `error_mitigate` | [07_quantum_kernel_and_error_mitigate.md](docs/07_quantum_kernel_and_error_mitigate.md) | Auto-stacked error mitigation (ZNE, PEC, CDR, REM) |
| 10 | `debug_circuit` | [08_debug_circuit_and_visualize_state.md](docs/08_debug_circuit_and_visualize_state.md) | Diagnose coherent vs. incoherent errors |
| 11 | `visualize_state` | [08_debug_circuit_and_visualize_state.md](docs/08_debug_circuit_and_visualize_state.md) | Bloch sphere, city plot, and Q-sphere visualization |

### Symbolic & Estimation
| # | Tool | Document | Purpose |
|---|------|----------|---------|
| 12 | `symbolic_quantum` | [09_symbolic_quantum_and_resource_estimator.md](docs/09_symbolic_quantum_and_resource_estimator.md) | Symbolic math: commutators, tensor products, simplification |
| 13 | `resource_estimator` | [09_symbolic_quantum_and_resource_estimator.md](docs/09_symbolic_quantum_and_resource_estimator.md) | Estimate qubits, depth, and feasibility for algorithms |

### Hardware & Transpilation
| # | Tool | Document | Purpose |
|---|------|----------|---------|
| 14 | `query_hardware` | [10_hardware_routing_transpile.md](docs/10_hardware_routing_transpile.md) | Live calibration data from IBM Quantum backends |
| 15 | `compare_routing` | [10_hardware_routing_transpile.md](docs/10_hardware_routing_transpile.md) | Head-to-head routing strategy competition |
| 16 | `noise_aware_transpile` | [10_hardware_routing_transpile.md](docs/10_hardware_routing_transpile.md) | Fidelity-weighted transpilation |

### Quantum Error Correction
| # | Tool | Document | Purpose |
|---|------|----------|---------|
| 17 | `generate_qec_experiment` | [11_qec_experiment_and_analyze.md](docs/11_qec_experiment_and_analyze.md) | Full QEC simulation with Stim |
| 18 | `qec_analyze` | [11_qec_experiment_and_analyze.md](docs/11_qec_experiment_and_analyze.md) | Code recommendation, resource estimation, threshold analysis |

### Optimization & Finance
| # | Tool | Document | Purpose |
|---|------|----------|---------|
| 19 | `optimize_portfolio` | [12_optimization_and_pulse_scheduler.md](docs/12_optimization_and_pulse_scheduler.md) | Quantum portfolio optimization with honest benchmarking |
| 20 | `solve_optimization` | [12_optimization_and_pulse_scheduler.md](docs/12_optimization_and_pulse_scheduler.md) | Hybrid QAOA for MaxCut, TSP |
| 21 | `pulse_scheduler` | [12_optimization_and_pulse_scheduler.md](docs/12_optimization_and_pulse_scheduler.md) | Dynamical Decoupling pulse scheduling |

## Design Principles

Every tool in QuantumForge follows three principles:

1. **Physics first** — Validate before you compute. The validator catches impossible operations before you waste time.
2. **Honest benchmarking** — Every quantum result comes with a classical comparison. We don't claim quantum advantage where it doesn't exist.
3. **Research-grade output** — Generated code includes error handling, convergence checks, and publication-quality plotting. Not toy examples.

*** IF YOU LIKE ALL DETAILS AND DOCUMENTATION FEEL FREE TO GO TO 
                https://knight-ask.github.io/quantum__dev/
    CLAIM YOU FREE TRAIL AND TEST + GIVE SOME FEED BACK***
