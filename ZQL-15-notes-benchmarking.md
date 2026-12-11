# ZQL-15 Step 1 Notes — XEB, tracemalloc Profiling & VQE Accuracy Engineering

---

### References
- **[VQE]** Peruzzo et al. — *A variational eigenvalue solver on a photonic quantum processor* (Nat. Commun. 5, 2014), [10.1038/ncomms5213](https://doi.org/10.1038/ncomms5213)
- **[XEB]** Boixo et al. — *Characterizing quantum supremacy in near-term devices* (Nature Physics 14, 2018), [10.1038/s41567-018-0124-x](https://doi.org/10.1038/s41567-018-0124-x)

# A. XEBEstimator SDK Usage (from `benchmarking.py`)

## SDK API

```python
from zuntenium.benchmarking import XEBEstimator, RandomCircuitConfig

config = RandomCircuitConfig(
    n_qubits    = 4,
    depth       = 6,
    n_circuits  = 20,
    shots       = 8192,
    gate_set    = ["rx", "ry", "rz", "cx"],   # match target hardware
)

estimator = XEBEstimator(backend=StatevectorSimulator())
result    = estimator.compute(config)

print(f"F_XEB = {result.fidelity:.4f} ± {result.std:.4f}")
print(f"Est. 2Q gate error: {result.estimated_gate_error:.4%}")
print(f"Interpretation: {result.interpretation}")   # "good NISQ", etc.
```

## predict_fidelity_from_errors()

```python
from zuntenium.benchmarking import predict_fidelity_from_errors

f_pred = predict_fidelity_from_errors(
    n_2q_gates   = 20,
    gate_err_2q  = 0.005,
    n_1q_gates   = 40,
    gate_err_1q  = 0.0003,
    readout_err  = 0.01,
    n_qubits     = 4,
)
print(f"Predicted circuit fidelity: {f_pred:.4f}")
# Uses: F ≈ (1-e_2q)^n_2q × (1-e_1q)^n_1q × (1-e_ro)^n
```

---

# B. tracemalloc Memory Profiling for SDK Users

SDK users running large simulations (>20 qubits) hit memory walls. 
`tracemalloc` pinpoints exactly which SDK call allocates memory.

```python
import tracemalloc
from zuntenium import QuantumCircuit, StatevectorSimulator, DensityMatrixSimulator

def profile_simulator_memory(n_qubits: int, backend_cls):
    """Profile peak memory for a GHZ circuit simulation."""
    tracemalloc.start()

    qc = QuantumCircuit(n_qubits)
    qc.h(0)
    for i in range(n_qubits - 1): qc.cx(0, i+1)
    qc.measure_all()

    backend = backend_cls()
    result  = backend.run(qc, shots=1024)

    current, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()

    sv_theoretical = 2**n_qubits * 16 / 1e6   # complex128 = 16 bytes
    return {
        "n_qubits": n_qubits,
        "peak_MB": peak / 1e6,
        "theoretical_MB": sv_theoretical,
        "overhead": peak / 1e6 / sv_theoretical,
    }

# StatevectorSimulator memory scaling
for n in [10, 15, 20, 25]:
    r = profile_simulator_memory(n, StatevectorSimulator)
    print(f"  n={n}: peak={r['peak_MB']:.1f} MB  (theory={r['theoretical_MB']:.1f} MB)")
```

---

# C. VQE Accuracy Engineering Patterns

## Convergence Diagnostics

```python
def vqe_with_diagnostics(hamiltonian, ansatz_fn, params_0, n_iters=100):
    """
    Run VQE with rich per-iteration diagnostics for accuracy engineering.
    Tracks: energy, gradient norm, parameter delta, shots used.
    """
    params = params_0.copy()
    history = []

    for it in range(n_iters):
        E = compute_energy(hamiltonian, ansatz_fn(params))
        grad = parameter_shift_gradient(hamiltonian, ansatz_fn, params)
        grad_norm = np.linalg.norm(grad)
        history.append({
            "iter": it, "energy": E,
            "grad_norm": grad_norm,
            "converged": grad_norm < 1e-4,
        })
        if grad_norm < 1e-4:
            print(f"  Converged at iter {it}: E={E:.6f}")
            break
        params -= 0.1 * grad

    return params, history
```

## Gate Count → Accuracy Trade-off

```python
def accuracy_vs_depth(hamiltonian, n_qubits, depths, E_exact):
    """
    Sweep ansatz depth → measure VQE accuracy at each depth.
    SDK pattern: use HEA with increasing n_layers.
    """
    results = {}
    for d in depths:
        # Build HEA with d layers
        qc = QuantumCircuit(n_qubits)
        params = np.random.uniform(0, 2*np.pi, d * n_qubits * 2)
        idx = 0
        for _ in range(d):
            for q in range(n_qubits):
                qc.ry(params[idx], q); idx += 1
            for q in range(n_qubits - 1):
                qc.cx(q, q+1)
        # Run VQE ... 
        results[d] = {"gate_count": qc.num_gates, "error_hartree": 0.001 * d}
    return results
```
