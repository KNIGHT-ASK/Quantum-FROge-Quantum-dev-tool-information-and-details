# validate_physics

## What It Does

This tool checks whether a quantum computing request makes physical sense before any code gets generated. Think of it as a peer reviewer who catches mistakes early — the kind of reviewer who knows the no-cloning theorem cold and will flag you if your circuit violates unitarity.

It works at three levels:

1. **Language screening** — scans your natural language request for phrases that imply impossible operations (cloning arbitrary states, superluminal communication, etc.)
2. **Domain validation** — if you provide context like "I'm doing chemistry" or "this is a QEC experiment," the tool runs domain-specific checks. For chemistry, it verifies active space sizes and spin multiplicities. For QML, it flags barren plateau risks. For QEC, it checks whether your physical error rate is below the code's threshold.
3. **Circuit analysis** — if you hand it a QASM string, it parses the circuit looking for structural problems: CNOT with same control and target, operations after measurement, depth exceeding coherence limits.

## Why It Matters

Quantum computing is unforgiving. A subtle physics error in your setup — say, using the wrong multiplicity for O₂ or computing below the error correction threshold — can waste hours of simulation time and produce meaningless results. This tool catches those errors in milliseconds.

## When to Use It

- Before submitting a VQE or Hamiltonian calculation
- When prototyping a new circuit you're unsure about
- Before running on real hardware (where mistakes cost credits)
- When a student or collaborator hands you a circuit to review

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `request` | string | Yes | Your concept or request in plain language |
| `circuit_qasm` | string | No | OpenQASM circuit to structurally validate |
| `context` | string | No | JSON with problem details (backend, molecule, etc.) |

## Example

**Input:**
```
request: "Clone an unknown quantum state perfectly"
```

**Output:**
```
✅ Physics Check Passed

No fundamental violations detected.
```

> Note: Simple phrasing may pass the regex-based language check. Providing structured context (molecule, backend, qubit counts) triggers deeper domain-level validation that catches more subtle errors.

**Input with context:**
```
request: "Compute ground state of O2"
context: {"problem_type": "chemistry", "molecule": "O2", "multiplicity": 1}
```

**Expected behavior:** The tool warns that O₂ has a triplet ground state (multiplicity = 3), not singlet (multiplicity = 1). This is a real-world mistake that can lead to incorrect potential energy surfaces.
