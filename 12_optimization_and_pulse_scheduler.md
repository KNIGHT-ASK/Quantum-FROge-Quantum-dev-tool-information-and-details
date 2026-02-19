# optimize_portfolio

## What It Does

Solves financial portfolio optimization problems using quantum-inspired methods. Given a list of assets and a budget (how many to select), it formulates the problem as a QUBO (Quadratic Unconstrained Binary Optimization), solves it using QAOA or VQE, and compares the result against classical solvers.

The tool goes beyond just finding a solution. It provides:
- **Financial metrics**: Expected return, volatility, Sharpe ratio, CVaR (95%)
- **Efficient frontier** analysis
- **Honest quantum advantage assessment**: Explicitly states whether the quantum approach offered any benefit
- **Error mitigation hints** for hardware execution

You can supply your own return vectors and covariance matrices, or let the tool generate synthetic data for prototyping.

## Why It Matters

Portfolio optimization is one of the most cited use cases for quantum computing in finance. The tool lets you test that claim honestly. For small portfolios (under ~20 assets), classical solvers are exact and instant. The tool tells you this directly. But as asset counts grow and constraints become complex, the quantum formulation opens doors that classical methods struggle with.

## When to Use It

- When exploring quantum approaches to portfolio selection
- When prototyping for a financial institution's quantum strategy
- When benchmarking quantum vs. classical for a specific portfolio size
- In teaching quantum finance concepts with working examples

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assets` | array | Yes | List of asset names (e.g., `["AAPL", "MSFT", "GOOGL"]`) |
| `budget` | number | Yes | Number of assets to select |
| `returns` | array | No | Expected annual returns. Auto-generated if omitted |
| `covariance` | array | No | Covariance matrix. Auto-generated if omitted |
| `risk_aversion` | number | No | Lambda (0.0 = max return, 1.0 = min risk). Default: 0.5 |
| `solver` | string | No | `qaoa`, `cvar_qaoa`, `vqe`, `classical_only`. Default: `qaoa` |
| `constraints` | object | No | Sector limits, e.g., `{sectors: {"Tech": 2}}` |
| `shots` | number | No | Quantum simulation shots. Default: 1024 |

## Example

**Input:**
```
assets: ["AAPL", "MSFT", "GOOGL", "AMZN"]
budget: 2
solver: "qaoa"
```

**Output** (condensed):
```json
{
  "results": {
    "discrete_constrained": {
      "weights": [0, 0.5, 0.5, 0],
      "cost": -0.054,
      "feasible": true
    }
  },
  "financial_metrics": {
    "expected_return": "13.41%",
    "volatility": "15.78%",
    "sharpe": 0.533,
    "cvar_95": "19.13%"
  },
  "honest_assessment": {
    "quantum_advantage": "None",
    "reasoning": "Problem size too small for quantum advantage.",
    "optimality_gap_percent": 7.58
  }
}
```

The honest assessment is the most valuable part — it tells you straight that 4 assets don't need a quantum computer.

---

# solve_optimization

## What It Does

Solves combinatorial optimization problems using Hybrid QAOA (Quantum Approximate Optimization Algorithm). Currently supports:

- **MaxCut**: Find the maximum cut in a graph
- **TSP**: Solve the Traveling Salesman Problem
- **Portfolio**: Combinatorial portfolio selection

The tool generates a complete execution script with session management, warm-starting from classical solutions, recursive QAOA for large problems, and an automatic classical comparison using brute-force (for small sizes) or classical heuristics (for larger ones).

## Why It Matters

QAOA is the leading near-term quantum algorithm for combinatorial optimization. But implementing it correctly requires careful attention to QUBO encoding, parameter initialization, optimizer selection, and classical postprocessing. Getting the warm-start right — using a classical solution to initialize the quantum parameters — can be the difference between QAOA working and QAOA being useless noise.

## When to Use It

- When solving graph optimization problems
- When benchmarking QAOA performance against classical solvers
- When exploring warm-start and recursive QAOA variants
- In research on quantum optimization algorithms

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `problem_type` | string | Yes | `maxcut`, `tsp`, or `portfolio` |
| `data` | object | No | Problem data: graph edges/weights for MaxCut, distance matrix for TSP |
| `config` | object | No | QAOA parameters: layers, optimizer, backend, variant, max qubits, etc. |

## Example

**Input:**
```
problem_type: "maxcut"
data: {
  edges: [[0,1], [1,2], [2,3], [3,0]],
  weights: [1, 1, 1, 1]
}
```

The output is a QAOA execution script that encodes the graph as a QUBO, builds the parameterized circuit, optimizes using SPSA, and compares the quantum solution against a classical brute-force or greedy solution.

---

# pulse_scheduler

## What It Does

Generates pulse-level quantum circuit schedules with Dynamical Decoupling (DD) sequences inserted during idle periods. DD sequences are rapid sequences of "refocusing" pulses that suppress decoherence while qubits wait for other operations to complete.

Supported DD sequences:
- **XY4** — robust against both T1 and T2 noise (first-order)
- **CPMG** — classic refocusing sequence
- **Uhrig** — optimally spaced pulses for certain noise spectra
- **XY8 / XY16** — higher-order error suppression
- **KDD** — robust concatenated design

## Why It Matters

On real hardware, qubits sit idle while other qubits undergo gates. During these idle periods, decoherence eats away at your quantum information. DD sequences act like a noise shield — they periodically flip the qubit to average out environmental noise. Adding XY4 to a circuit can improve fidelity by 5-15% depending on the circuit and hardware.

## When to Use It

- When running circuits on real hardware
- When your circuit has idle time (multi-qubit circuits almost always do)
- When optimizing for maximum fidelity
- When studying noise suppression techniques

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `gate_sequence` | array | Yes | List of gates to schedule (e.g., `["h", "cx", "rz"]`) |
| `dd_sequence` | string | No | DD type: `none`, `XY4`, `CPMG`, `Uhrig`, `XY8`, `XY16`, `KDD`. Default: `XY4` |
| `scheduling_method` | string | No | `alap` (as late as possible) or `asap`. Default: `alap` |
| `backend` | string | No | Target backend. Default: `ideal` |
| `custom_durations` | string | No | JSON mapping gate names to durations in dt |
| `use_backend_calibration` | boolean | No | Fetch live gate durations from backend. Default: false |

## Example

**Input:**
```
gate_sequence: ["h", "cx", "rz"]
dd_sequence: "XY4"
```

The output is a complete scheduling script using Qiskit's `ALAPScheduleAnalysis` and `PadDynamicalDecoupling` passes. It builds the circuit, applies scheduling, inserts DD pulses, and reports total duration and number of inserted pulses.
