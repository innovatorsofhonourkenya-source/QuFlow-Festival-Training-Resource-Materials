# QuFlow — 5-Minute Quickstart Guide

> **Install → first circuit → first reproducible experiment → CLI → what's next**
>
> No cloud credentials. No quantum hardware. Runs entirely on your laptop.

---

## 1. Install

```bash
pip install zuntenium
```

Verify:

```bash
zqc version        # → QuFlow 0.2.0
zqc doctor         # → all checks green
zqc backends       # → lists statevector, stabilizer, mps, gpu (if CUDA present)
```

---

## 2. First Circuit — Bell State (< 1 second)

```python
from zuntenium import QuantumCircuit, get_backend

qc = QuantumCircuit(2)
qc.h(0).cx(0, 1).measure_all()

backend = get_backend("statevector")
result  = backend.run(qc, shots=1024)

print(result.counts)        # → {'00': ~512, '11': ~512}
print(result.most_probable) # → '00' or '11'
```

Or run the included example:

```bash
python examples/01_bell_state.py
```

---

## 3. Get All Examples

```bash
zqc quickstart
```

This copies 6 example scripts to `./examples/` and prints an ordered run guide:

| # | File | Topic | Time |
|---|---|---|---|
| 1 | `01_bell_state.py` | Bell state | < 1s |
| 2 | `02_teleportation.py` | Quantum teleportation | < 2s |
| 3 | `03_vqe_h2.py` | VQE H₂ ground-state energy | ~9s |
| 4 | `04_qaoa_maxcut.py` | QAOA MaxCut graph partition | ~5s |
| 5 | `05_hybrid_pytorch.py` | Hybrid quantum-classical training | ~20s |
| 6 | `06_full_experiment.py` | Full reproducible experiment | ~1s |

---

## 4. The 10x Experience — `run_experiment()` (< 2 minutes)

One call does everything: execute → capture tamper-evident EvidenceRecord → compare baseline → return typed result.

```python
from zuntenium import QuantumCircuit
from zuntenium.quickflow import run_experiment

# Build any circuit
qc = QuantumCircuit(2)
qc.h(0).cx(0, 1).measure_all()

# One call: execute + evidence + (optional) baseline
result = run_experiment(qc, shots=1024)

# Inspect the result
print(result.summary())
# → QuFlow | backend=statevector | shots=1024 | qubits=2 | most_probable=|00⟩ | verdict=SKIPPED | evidence=abc12345…

print(result.counts)           # {'00': 532, '11': 492}
print(result.evidence_id)      # UUID of the tamper-evident record
print(result.to_dict())        # serialize to JSON

# Inspect the evidence chain
er = result.evidence_record
print(er.circuit_hash)         # SHA-256 of the input circuit
print(er.hash_chain)           # chained hash — changes if any field is tampered
print(er.compile_verdict)      # 'EQUIVALENT' — transpiled circuit verified
```

### Optional: compare against a classical baseline

```python
def my_baseline(circuit):
    # Your classical solver — return the predicted most-probable bitstring
    return "00"

result = run_experiment(qc, shots=1024, baseline=my_baseline)
print(result.baseline_verdict)  # 'PASS' or 'FAIL'
```

### Or via CLI on any QASM file

```bash
zqc experiment examples/bell_state.qasm --shots 1024
# → prints counts, EvidenceRecord ID, hash chain, timing
zqc experiment examples/bell_state.qasm --shots 2048 --output result.json
```

---

## 5. Variational Algorithms (< 10 minutes)

### VQE — H₂ ground-state energy

```bash
python examples/03_vqe_h2.py
```

```
VQE energy  : -1.118006 Ha
Exact (FCI) : -1.137300 Ha
Error       : 0.019 Ha
```

Uses a 4-qubit hardware-efficient ansatz, scipy COBYLA optimiser. No credentials needed.

### QAOA — MaxCut on a graph

```bash
python examples/04_qaoa_maxcut.py
```

```
Best bitstring : 0101
Actual cut     : 4 / 4   ← optimal
Cut edges      : [(0,1), (1,2), (2,3), (3,0)]
```

---

## 6. Hybrid Quantum-Classical (PyTorch)

Install the AI extra first:

```bash
pip install zuntenium[ai]   # adds torch
```

Then:

```bash
python examples/05_hybrid_pytorch.py
```

Trains a `Linear → QuantumLayer → Linear` network on an XOR dataset, printing loss + accuracy per epoch.

---

## 7. Architecture Overview

```
Your code
   │
   ▼
QuantumCircuit         ← circuit builder (gates, measurements)
   │
   ├──▶ get_backend()  ← statevector | stabilizer | mps | gpu | auto
   │         │
   │         ▼
   │    backend.run()  ← ExecutionResult (counts, most_probable)
   │
   └──▶ run_experiment()  ← one-call facade (quickflow)
              │
              ├── execute()          → counts
              ├── CheckedTranspiler  → CompileCertificate (EQUIVALENT)
              ├── EvidenceRecord     → tamper-evident hash chain
              └── optional baseline  → PASS / FAIL verdict
```

---

## 8. CLI Reference

```bash
zqc version                             # SDK version
zqc info                                # system info + backend status
zqc backends                            # list available backends
zqc doctor                              # diagnostics + GPU check

zqc quickstart                          # get all examples + run guide
zqc run circuit.qasm                    # execute QASM, print counts
zqc experiment circuit.qasm             # run_experiment() + EvidenceRecord
zqc experiment circuit.qasm --shots 2048 --output result.json

zqc login ibm                           # store IBM Quantum token (keyring-first)
zqc login ionq                          # store IonQ API key
zqc logout ibm                          # remove credentials
zqc whoami                              # show auth status (no plaintext)
```

---

## 9. What's Next

| Task | Where to go |
|---|---|
| Use VQE/QAOA solvers | `zuntenium.hybrid.solver.VQESolver` / `QAOASolver` |
| Run on IBM Quantum | `zqc login ibm` then `get_backend("ibm")` |
| Tamper-evident audit chain | `EvidenceRecord` — see `ZQL-14-DevOps-Platform.md` |
| Workflow orchestration | `zuntenium.orchestrator` — see `ZQL-17-QuFlow-Platform.md` |
| Hybrid PyTorch training | `zuntenium.pytorch.ZunteniumLayer` |
| Submit SLURM HPC job | `zuntenium.hpc.QuantumHpcBridge` |
| Lint your circuits | `zuntenium.devplatform.CircuitLinter` |
| Publish a circuit package | `zuntenium.devplatform.PackageRegistry` |
| Benchmark & validate | `zuntenium.validate.ValidateRunner` |
| Read the full course | `Docs/INDEX.md` |

---

*Last updated: 2026-11-07 · QuFlow v0.2.0 · All examples verified on Python 3.11.9*
