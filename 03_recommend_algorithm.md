# recommend_algorithm

## What It Does

Describe your problem in plain language — "find the ground state energy of a water molecule" or "solve a vehicle routing problem for 20 cities" — and this tool tells you which quantum algorithm to use, whether it's actually feasible on today's hardware, and what classical alternatives you should benchmark against.

It returns a structured recommendation that includes:
- The recommended quantum algorithm and why
- A feasibility verdict (feasible now, near-term, or fault-tolerant only)
- An honest comparison with the best classical algorithm
- Concrete next steps with suggested tool calls

## Why It Matters

Choosing the wrong algorithm is the most expensive mistake in quantum computing research. You can spend weeks implementing Grover's search for a problem where a classical heuristic is faster, or attempt QPE on hardware that can't support the circuit depth. This tool acts as an expert advisor — the kind of colleague who's read all the benchmark papers and will tell you straight.

## When to Use It

- At the start of any new quantum project
- When evaluating whether "going quantum" makes sense for your problem
- When a reviewer asks why you chose VQE over QPE (or the other way around)
- When teaching students about algorithm selection

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `description` | string | Yes | Natural language problem description |
| `domain` | string | No | One of: chemistry, materials, finance, logistics, pharma, energy, fundamental_physics |
| `problem_type` | string | No | optimization, simulation, machine_learning, cryptography, sampling, linear_algebra |
| `structure` | object | No | Details: variable type, objective, symmetries, constraint type |
| `constraints` | object | No | Hardware limits, max qubits, time budget, precision needs |

## Example

**Input:**
```
description: "Find the ground state energy of a water molecule"
domain: "chemistry"
problem_type: "simulation"
```

**Output** (condensed):
```json
{
  "recommended_algorithm": "VQE with UCCSD",
  "algorithm_family": "Variational Quantum Simulation",
  "physics_reasoning": {
    "why_this_algorithm": "VQE minimizes ⟨H⟩. UCCSD represents electron excitations.",
    "quantum_advantage_status": "heuristic"
  },
  "classical_comparison": {
    "best_classical_algorithm": "CCSD(T) or FCI (small systems)",
    "honest_verdict": "Classical FCI is exact for small systems. VQE is approximate on NISQ."
  },
  "next_steps": [
    {"tool": "hamiltonian_builder", "purpose": "Generate the molecular Hamiltonian"},
    {"tool": "run_vqe", "purpose": "Run VQE with chemistry-aware ansatz"}
  ]
}
```

Notice the honesty baked in: the tool explicitly states when classical methods outperform quantum ones. That's by design.
