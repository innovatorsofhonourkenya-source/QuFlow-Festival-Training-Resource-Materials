# ZQL-13 Step 1 Notes — TranspilerCache, IR Hashing & CI/CD for SDK Users

---

# A. Structural IR Hashing — CACHING_IR_HASHING artifact + zuntenium source

## Why Caching Matters for SDK Users

In variational algorithms (VQE, QAOA), the circuit **structure** never changes between iterations — 
only the parameters (angles) change. Without caching:
- Every call to `PassManager.run(qc)` re-runs transpilation: O(n² log n) per iteration.
- For 100-iteration VQE with 20-qubit HEA: ~100 full transpilations wasted.

With structural caching:
- First call: full transpile, store compiled layout + DAG in cache keyed by structure hash.
- Subsequent calls: O(1) parameter rebinding, skip transpilation entirely.
- 50–100× speedup in tight optimization loops.

## Structural Hash (from `ir_bridge.py`)

```python
# Structural hash: captures gate topology, names, qubit connectivity — NOT parameter values
# Two circuits with same gates but θ=0.1 vs θ=0.5 get the SAME structural hash.

def structural_hash(qc: QuantumCircuit) -> str:
    """
    Hash = SHA256(sorted gate fingerprints).
    Gate fingerprint = (gate_name, qubit_indices) — no float parameters.
    """
    import hashlib, json
    fingerprints = []
    for instr in qc.instructions:
        # gate name + qubit positions, ignoring parametric values
        fp = (instr.gate_name, tuple(instr.qubits))
        fingerprints.append(fp)
    canonical = json.dumps(fingerprints, sort_keys=True)
    return hashlib.sha256(canonical.encode()).hexdigest()
```

## Parameter Rebinding (O(1) post-cache)

After cache hit, only update angle values in the compiled circuit — no re-routing, no re-scheduling:

```python
def rebind_parameters(compiled_qc: QuantumCircuit, new_params: list) -> QuantumCircuit:
    """
    Replace all Rz/Rx/Ry angles in compiled circuit.
    O(n_params) — avoids full transpilation pass.
    """
    idx = 0
    for instr in compiled_qc.instructions:
        if instr.gate_name in ('rz', 'rx', 'ry') and idx < len(new_params):
            instr.params[0] = new_params[idx]
            idx += 1
    return compiled_qc
```

---

# B. PassManager Pipeline Design (from `pass_manager.py` + ZQL-02A OOP)

## SDK User's PassManager Workflow

```python
from zuntenium import PassManager, QuantumCircuit

# Build once — reuse across all VQE iterations
pm = PassManager([
    "CancelAdjacentInverses",   # H·H = I, X·X = I
    "MergeRotations",           # Rz(θ₁)·Rz(θ₂) → Rz(θ₁+θ₂)
    "VF2PlacementPass",         # Qubit assignment to physical layout
    "SABRERouterV2",            # SWAP insertion for coupling map
    "UnrollToNativeGateSet",    # Decompose to {Rz, SX, CX}
])

# First iteration: full compile + cache store
compiled = pm.run(qc_with_params)               # slow: full pipeline
cache_key = structural_hash(qc_with_params)
cache[cache_key] = compiled                      # store

# Subsequent iterations: cache hit, rebind only
def vqe_energy(params):
    key = structural_hash(ansatz_template)       # same every time
    if key in cache:
        qc_compiled = rebind_parameters(cache[key], params)
    else:
        qc_compiled = pm.run(ansatz_template)
    # ... measure energy
```

---

# C. CI/CD for Quantum SDK Projects — CICD_CRAFTSMANSHIP artifact

## GitHub Actions Workflow for zuntenium

Key workflow triggers for SDK users:
1. **On every push**: run unit tests + circuit regression tests.
2. **On PR**: compile all example circuits, check gate counts within budget.
3. **Weekly**: run integration tests against live simulator.

### Circuit Regression Tests
```python
# tests/test_circuits_regression.py
import pytest
from zuntenium import QuantumCircuit, PassManager, StatevectorSimulator

@pytest.fixture
def pm():
    return PassManager(["CancelAdjacentInverses", "MergeRotations"])

def test_bell_circuit_gate_count(pm):
    qc = QuantumCircuit(2); qc.h(0); qc.cx(0, 1)
    compiled = pm.run(qc)
    assert compiled.num_gates <= 2, f"Bell should have ≤ 2 gates, got {compiled.num_gates}"

def test_vqe_energy_deterministic():
    """VQE with fixed seed must give same energy within 1 mHartree."""
    import numpy as np
    np.random.seed(42)
    # ... run VQE → assert abs(E - E_reference) < 0.001
```

### Gate Count Budget Enforcement
```yaml
# .github/workflows/circuit_budget.yml
- name: Check circuit gate budgets
  run: python scripts/check_gate_budget.py --max-cx 50 --max-depth 30
```


---

## Seminal Citations Cross-Reference

| Ref | Citation | DOI / Identifier |
|---|---|---|
| **[SHOR]** | Peter W. Shor — *Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer* (SIAM J. Comput. 26(5), 1997) | [10.1137/S0097539795293172](https://doi.org/10.1137/S0097539795293172) |
| **[PERUZZO]** | Peruzzo et al. — *A variational eigenvalue solver on a photonic quantum processor* (Nat. Commun. 5, 2014) | [10.1038/ncomms5213](https://doi.org/10.1038/ncomms5213) |
| **[SABRE]** | Li et al. — *Tackling the qubit mapping problem for NISQ-era quantum devices* (ASPLOS 2019) | [10.1145/3297858.3304023](https://doi.org/10.1145/3297858.3304023) |
| **[GROVER]** | Lov K. Grover — *A fast quantum mechanical algorithm for database search* (STOC 1996) | [10.1145/237814.237866](https://doi.org/10.1145/237814.237866) |
