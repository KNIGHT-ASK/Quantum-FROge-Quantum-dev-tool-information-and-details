# query_hardware

## What It Does

Generates a Python script that connects to a real IBM Quantum backend and pulls its latest calibration data. The script retrieves per-qubit metrics (T1 coherence, T2 coherence, readout error) and per-gate metrics (CNOT error rates), then produces a summary report with best, worst, and average values across the device.

It also includes a simple heuristic for recommending the best qubit subgraph — finding qubits with the lowest readout error as starting points for your circuit layout.

## Why It Matters

Quantum hardware changes daily. Qubit calibrations drift, error rates fluctuate, and a qubit that performed well yesterday might be the worst on the chip today. Running your circuit on stale calibration data is like navigating with an outdated map. This tool keeps you current.

## When to Use It

- Before submitting a job to real hardware
- When choosing which device to run on
- When selecting initial_layout for your circuit
- When monitoring device quality over time

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `backend` | string | No | Backend name (e.g., `ibm_brisbane`, `ibm_osaka`). Default: `ibm_brisbane` |
| `metric` | string | No | Focus on specific metric: `T1`, `T2`, `gate_error`, `readout_error`, or `all`. Default: `all` |

## Example

**Input:**
```
backend: "ibm_brisbane"
metric: "all"
```

The script connects to the backend, pulls calibration data, and outputs a report like:

```
HARDWARE STATUS: ibm_brisbane
T1 Coherence: Avg=202.5us, Best=350.1us, Worst=85.3us
T2 Coherence: Avg=150.2us, Best=285.0us, Worst=42.1us
Readout Error: Avg=0.012, Best=0.003, Worst=0.045
CNOT Error: Avg=0.008, Best=0.002, Worst=0.035

[Recommendation] Best qubit to start: Qubit 42
```

---

# compare_routing

## What It Does

Runs a head-to-head competition between different transpiler routing strategies (SABRE, Stochastic, Basic, Lookahead) to find the optimal way to map your circuit onto physical hardware. The winner is determined by estimated circuit fidelity — the strategy that produces the fewest CNOT gates and uses the lowest-error qubit connections wins.

The output script transpiles your circuit under each strategy, measures depth, CNOT count, SWAP insertions, and estimates fidelity as the product of individual gate fidelities.

## Why It Matters

Routing strategy can make a 10-20% difference in circuit fidelity for non-trivial circuits. SABRE is usually the best, but not always — some circuit topologies work better with stochastic search. Testing takes 30 seconds and can meaningfully improve your results.

## When to Use It

- When optimizing circuits for real hardware
- When your circuit has non-trivial connectivity requirements
- When squeezing maximum fidelity out of NISQ devices

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `circuit_qasm` | string | Yes | QASM circuit to route |
| `strategies` | array | No | Routing methods to compare. Default: `["sabre", "stochastic"]` |
| `backend` | string | No | Target backend. Default: `ibm_brisbane` |

## Example

**Input:**
```
circuit_qasm: "OPENQASM 2.0; ... 3-qubit circuit"
strategies: ["sabre", "stochastic"]
```

**Output format:**
```
STRATEGY        | DEPTH    | CNOTS    | SWAPS    | EST. FIDELITY
sabre           | 8        | 3        | 0        | 98.50%
stochastic      | 10       | 4        | 1        | 97.20%
-----------------------------------------------------------------
WINNER: sabre (Fidelity: 98.50%)
```

---

# noise_aware_transpile

## What It Does

Goes beyond standard transpilation by using fidelity-weighted routing. Standard transpilers minimize gate count. This tool minimizes *total error probability* — a fundamentally different objective. It considers current per-gate error rates and routes your circuit through the highest-fidelity qubit connections.

The algorithm combines SABRE heuristic with an error-weighted connectivity graph, where edge weights reflect the measured CNOT error rate on each qubit pair.

## Why It Matters

On a 127-qubit chip, some CNOT gates have 0.2% error while others have 3.5%. Standard routing ignores this entirely — it just finds any valid path. Noise-aware routing finds the *best* path. The difference can be significant for deep circuits.

## When to Use It

- When running circuits on real hardware
- When circuit fidelity is critical
- When you've already chosen your routing strategy and want to optimize further

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `qasm` | string | Yes | Quantum circuit in QASM format |
| `logic_qubits` | number | Yes | Number of logical qubits used |
| `backend` | string | No | Target backend. Default: `ibm_brisbane` |
| `param_fidelity_weight` | number | No | Weight for fidelity in scoring (0.0-1.0). Default: 0.5 |

## Example

**Input:**
```
qasm: "OPENQASM 2.0; ... Bell state"
logic_qubits: 2
```

The output is a complete transpilation script that fetches live calibration data from the backend, builds a fidelity-weighted routing graph, and maps your circuit to the physically optimal qubits.
