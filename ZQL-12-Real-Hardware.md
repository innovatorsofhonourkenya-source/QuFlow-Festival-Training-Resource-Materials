# ZQL-12 — Real Hardware Execution: From Simulator to Device
# NISQ Device Characteristics, Transpilation, Calibration, and Hardware-Aware Optimization

> **Course ID**: ZQL-12 | **Track**: ZQL-11 → ZQL-12 → ZQL-13
> **Version**: 1.0.0 | **SDK**: QuFlow v0.2.0 (package: `zuntenium`)
> **Prerequisites**: ZQL-11 (Error Mitigation), ZQL-04 (Core Algorithms), ZQL-02B (Multi-Qubit Gates)
> **Status**: Active | **Last Verified**: 2026-11-09

---

## 0. Course Overview

### Who This Is For
This course bridges the gap between ideal simulator results and real NISQ hardware execution. You will learn how to characterize device noise, compile circuits to native gate sets, understand connectivity constraints, apply hardware-aware optimization, and interpret real-hardware results against simulator baselines. All labs run on `zuntenium` **simulators only** — hardware-specific concepts are demonstrated through calibration-data-driven noise models and transpilation exercises.

### Learning Outcomes
By the end of this course, you will:
1. Identify the native gate set of common NISQ platforms (superconducting: `{CX, U3}`; trapped-ion: `{XX, Rz}`; photonic) and explain why circuit transpilation is necessary.
2. Apply qubit connectivity constraints (coupling map) to avoid SWAP insertion: estimate SWAP overhead and total gate count after transpilation.
3. Interpret calibration data: $T_1$ (relaxation time), $T_2^*$ (dephasing), gate fidelity, readout error, and cross-talk.
4. Build a hardware-aware circuit: minimize two-qubit gate count, respect topology, and add error mitigation (ZNE from ZQL-11).
5. Explain the measurement error (readout error) correction matrix method and apply it to raw hardware counts.
6. Identify when hardware execution is scientifically necessary vs. when simulators suffice.

### Estimated Time: ~150 minutes

| Section | Topic | Time |
|:---|:---|:---|
| §1 | NISQ Platform Taxonomy | 20 min |
| §2 | Native Gate Sets and Transpilation | 30 min |
| §3 | Device Calibration Data | 25 min |
| §4 | SWAP Networks and Connectivity-Aware Routing | 20 min |
| §5 | Readout Error Correction | 20 min |
| §6 | Hardware-Aware Circuit Optimization | 20 min |
| §7 | Honest Limits and Capstone | 15 min |

### Foundational References

| Ref | Citation | DOI |
|:---|:---|:---|
| **[NISQ]** | Preskill, *Quantum Computing in the NISQ Era and Beyond*, Quantum 2, 2018 | [10.22331/q-2018-08-06-79](https://doi.org/10.22331/q-2018-08-06-79) |
| **[SABRE]** | Li, Ding & Xie, *Tackling the Qubit Mapping Problem for NISQ-Era Quantum Devices*, ASPLOS 2019 | [10.1145/3297858.3304023](https://doi.org/10.1145/3297858.3304023) |
| **[READOUT]** | Maciejewski et al., *Mitigation of readout noise in near-term quantum devices by classical post-processing*, Quantum 4, 2020 | [10.22331/q-2020-04-24-257](https://doi.org/10.22331/q-2020-04-24-257) |
| **[T1T2]** | Krantz et al., *A quantum engineer's guide to superconducting qubits*, Appl. Phys. Rev. 6, 2019 | [10.1063/1.5089550](https://doi.org/10.1063/1.5089550) |
| **[NC]** | Nielsen & Chuang, *Quantum Computation and Quantum Information*, Cambridge, 2010 | [10.1017/CBO9780511976667](https://doi.org/10.1017/CBO9780511976667) |
| **[ZNE]** | Temme, Bravyi & Gambetta, *Error Mitigation for Short-Depth Quantum Circuits*, PRL 119, 2017 | [10.1103/PhysRevLett.119.180509](https://doi.org/10.1103/PhysRevLett.119.180509) |

---

## 1. Symbol Table [→ SYMBOL_TABLE §11]

| Symbol | Name | Domain | Meaning |
|:---|:---|:---|:---|
| $T_1$ | Longitudinal relaxation | $\mu$s / ms | Time for $|1\rangle \to |0\rangle$ energy decay |
| $T_2$ | Transverse coherence time | $\mu$s / ms | Decay time of off-diagonal density matrix elements |
| $T_2^*$ | Free-induction dephasing | $\mu$s | $T_2$ measured without spin-echo; always $T_2^* \leq T_2 \leq 2T_1$ |
| $F_g$ | Gate fidelity | $[0,1]$ | Average gate fidelity of a specific two-qubit gate |
| $\epsilon_r$ | Readout error | $[0,1]$ | Probability of misidentifying $|0\rangle$ as $|1\rangle$ or vice versa |
| $n_{\text{SWAP}}$ | SWAP count | $\mathbb{Z}_{\geq 0}$ | Number of SWAP gates inserted by routing to satisfy topology |
| $d$ | Circuit depth | $\mathbb{Z}_{\geq 1}$ | Number of parallel layers (critical path length) |
| $A$ | Assignment map | Function | Logical qubit $i \to$ physical qubit $\pi(i)$ |
| $\mathcal{C}$ | Coupling map | Graph $G=(V,E)$ | Directed graph of allowed two-qubit gates on the device |

---

## 2. NISQ Platform Taxonomy

### 2.1 Superconducting Qubits

**Architecture:** Josephson-junction–based transmon qubits on a 2D chip. Gate times: single-qubit ~20 ns, two-qubit (CX) ~300 ns. $T_1 \approx 100$ µs, $T_2 \approx 100$ µs. Native gates: `{X, SX, RZ, CX}`.

**Connectivity:** Heavy-hex lattice (IBM) or grid (Google). Two-qubit gates only on adjacent qubits. Routing via SWAP insertion.

```python
import numpy as np

# Simulated IBM Falcon (27-qubit) calibration data for 5-qubit subset
calibration = {
    "qubit_T1_us":    [89.4, 112.3, 78.9, 95.6, 104.2],  # µs
    "qubit_T2_us":    [67.3,  88.1, 71.2, 83.5,  79.8],  # µs
    "gate_err_1q":    [2.1e-4, 1.8e-4, 2.4e-4, 1.9e-4, 2.2e-4],  # per gate
    "gate_err_cx":    [5.2e-3, 4.8e-3, 6.1e-3, 5.5e-3],  # per CX gate (4 edges)
    "readout_err":    [1.1e-2, 0.9e-2, 1.3e-2, 1.0e-2, 1.2e-2],  # per qubit
    "cx_gate_time_ns": 320,
    "coupling_map": [(0,1),(1,2),(2,3),(3,4)],  # linear chain
}

# T2 ≤ 2*T1 is a physical constraint
for i, (t1, t2) in enumerate(zip(calibration["qubit_T1_us"], calibration["qubit_T2_us"])):
    assert t2 <= 2*t1, f"Qubit {i}: T2={t2} µs > 2*T1={2*t1} µs (physical violation)"
print("Calibration sanity check: T2 ≤ 2T1 for all qubits ✓")

avg_T1 = np.mean(calibration["qubit_T1_us"])
avg_T2 = np.mean(calibration["qubit_T2_us"])
avg_cx_err = np.mean(calibration["gate_err_cx"])
print(f"Average T1: {avg_T1:.1f} µs, T2: {avg_T2:.1f} µs")
print(f"Average CX error: {avg_cx_err:.4f} ({avg_cx_err*100:.2f}%)")
```

### 2.2 Trapped-Ion Qubits

**Architecture:** Individual ions in a linear Paul trap. Gate times: single-qubit ~1 µs, two-qubit (XX Mølmer-Sørensen) ~100–1000 µs. $T_1 \approx$ hours, $T_2 \approx 1$ s. Native gates: `{Rz, Ry, XX}`.

**Connectivity:** All-to-all (small chains). No SWAP insertion needed, but gate times are slower.

```python
# Comparison: superconducting vs trapped-ion
platforms = {
    "Superconducting": {"T1_us": 100, "T2_us": 100, "1q_time_ns": 20,
                        "2q_time_ns": 300, "1q_err": 2e-4, "2q_err": 5e-3,
                        "connectivity": "2D grid (heavy-hex)", "qubit_count": "50-1000"},
    "Trapped-ion":     {"T1_us": 1e9,  "T2_us": 1e6, "1q_time_ns": 1000,
                        "2q_time_ns": 100000, "1q_err": 1e-4, "2q_err": 1e-3,
                        "connectivity": "All-to-all (chain)", "qubit_count": "10-50"},
    "Photonic":        {"T1_us": float('inf'), "T2_us": float('inf'), "1q_time_ns": 1,
                        "2q_time_ns": "probabilistic", "1q_err": 1e-4, "2q_err": 5e-2,
                        "connectivity": "Reconfigurable", "qubit_count": "variable"},
}
print(f"{'Platform':<20} {'T1':>10} {'T2':>10} {'2q gate':>12} {'2q error':>10}")
for name, p in platforms.items():
    if isinstance(p["T1_us"], float) and p["T1_us"] > 1e6:
        t1_str = "∞"
    else:
        t1_str = f"{p['T1_us']} µs"
    if isinstance(p["T2_us"], float) and p["T2_us"] > 1e3:
        t2_str = f"{p['T2_us']/1e6:.0f} s" if p["T2_us"] > 1e5 else f"{p['T2_us']} µs"
    else:
        t2_str = f"{p['T2_us']} µs"
    q_time = str(p["2q_time_ns"]) + " ns" if isinstance(p["2q_time_ns"], (int, float)) else p["2q_time_ns"]
    print(f"{name:<20} {t1_str:>10} {t2_str:>10} {q_time:>12} {p['2q_err']:>10.2e}")

# Verify: trapped-ion T2 >> superconducting T2
assert platforms["Trapped-ion"]["T2_us"] > platforms["Superconducting"]["T2_us"] * 1000
print("Trapped-ion T2 >> superconducting T2 confirmed ✓")
```

---

## 3. Native Gate Sets and Transpilation

### 3.1 Decomposition to Native Gates

A **universal gate set** generates all unitary operations via finite sequences. The IBM native set `{X, SX, RZ, CX}` decomposes any single-qubit gate into at most 3 rotations (Euler decomposition):

$$U = R_z(\alpha) \cdot SX \cdot R_z(\beta) \cdot SX \cdot R_z(\gamma)$$

```python
import numpy as np

def euler_decompose(U: np.ndarray) -> tuple:
    """
    Decompose 2×2 unitary U into ZXZ Euler angles: U = Rz(α) Rx(β) Rz(γ).
    Returns (α, β, γ) in radians.
    """
    # Remove global phase
    if abs(U[0,0]) > 1e-10:
        phase = np.angle(U[0,0])
        U = U * np.exp(-1j * phase)
    # ZXZ decomposition
    beta = 2 * np.arccos(np.clip(abs(U[0,0]), 0, 1))
    if abs(np.sin(beta/2)) < 1e-10:
        alpha = np.angle(U[1,1]) - np.angle(U[0,0])
        gamma = 0.0
    else:
        alpha = np.angle(U[1,0]) - np.angle(U[0,0]) + np.pi
        gamma = np.angle(U[0,1]) - np.angle(U[0,0]) + np.pi
    return alpha, beta, gamma

def Rz(theta): return np.array([[np.exp(-1j*theta/2),0],[0,np.exp(1j*theta/2)]])
def Rx(theta): c=np.cos(theta/2); s=np.sin(theta/2); return np.array([[c,-1j*s],[-1j*s,c]])
def H_mat():   return np.array([[1,1],[1,-1]])/np.sqrt(2)

# Decompose Hadamard: H = Rz(π) Rx(π/2) Rz(π) (up to global phase)
H = H_mat()
alpha, beta, gamma = euler_decompose(H)
H_reconstructed = Rz(alpha) @ Rx(beta) @ Rz(gamma)
# Normalize by global phase
phase_diff = H[0,0] / H_reconstructed[0,0] if abs(H_reconstructed[0,0]) > 1e-10 else 1
H_recon_phased = H_reconstructed * phase_diff

overlap = abs(np.trace(H.conj().T @ H_recon_phased)) / 2
print(f"Hadamard Euler decomposition: α={alpha:.4f}, β={beta:.4f}, γ={gamma:.4f}")
print(f"Reconstruction fidelity: {overlap:.10f}")
assert overlap > 0.99, f"Euler decomposition fidelity {overlap:.6f} too low"
print("Hadamard Euler decomposition verified ✓")
```

### 3.2 SWAP Insertion for Connectivity

```python
# Linear chain connectivity: (0,1,2,3,4)
# If we need CX(0,4), we must route via SWAP gates
# SWAP = 3 CX gates → each routing SWAP costs 3 extra CX gates

coupling_map = [(0,1),(1,2),(2,3),(3,4)]   # linear chain, bidirectional
allowed = {(a,b) for a,b in coupling_map} | {(b,a) for a,b in coupling_map}

def shortest_path(source: int, target: int, coupling: set, n: int) -> list:
    """BFS shortest path on coupling map."""
    from collections import deque
    visited = {source}
    queue = deque([[source]])
    while queue:
        path = queue.popleft()
        if path[-1] == target:
            return path
        for a,b in coupling:
            if a == path[-1] and b not in visited:
                visited.add(b); queue.append(path + [b])
        for a,b in coupling:
            if b == path[-1] and a not in visited:
                visited.add(a); queue.append(path + [a])
    return []

# Compute SWAP overhead for all qubit pairs on 5-qubit linear chain
print("SWAP insertion cost (linear chain, 5 qubits):")
print(f"{'Pair':>8} {'Path length':>13} {'SWAPs needed':>14} {'Extra CX gates':>16}")
for i in range(5):
    for j in range(i+1, 5):
        path = shortest_path(i, j, allowed, 5)
        n_swaps = len(path) - 2  # number of SWAP gates needed
        extra_cx = n_swaps * 3
        print(f"({i},{j}):  {len(path)-1:>12}  {n_swaps:>14} {extra_cx:>16}")

# Verify: adjacent qubits need 0 SWAPs
path_01 = shortest_path(0, 1, allowed, 5)
assert len(path_01) - 2 == 0, "Adjacent qubits: 0 SWAPs needed"
# Non-adjacent: (0,4) needs 3 SWAPs
path_04 = shortest_path(0, 4, allowed, 5)
assert len(path_04) - 2 == 3, f"(0,4) needs 3 SWAPs, got {len(path_04)-2}"
print("SWAP insertion analysis: adjacent=0, (0,4)=3 SWAPs verified ✓")
```

---

## 4. Device Calibration Data

### 4.1 T1 and T2 Measurements

**$T_1$ (energy relaxation):** Prepare $|1\rangle$, wait $\tau$, measure. $P(|1\rangle)(\tau) = e^{-\tau/T_1}$.

**$T_2^*$ (dephasing, free-induction):** Prepare $|+\rangle$, wait $\tau$, measure in X basis. $\langle X\rangle(\tau) = e^{-\tau/T_2^*} \cos(\omega\tau)$.

```python
import numpy as np
from scipy.optimize import curve_fit

# Simulated T1 measurement data (delay times in µs, P(|1>) values)
tau_us    = np.array([0, 10, 20, 50, 80, 100, 150, 200])
P1_signal = np.array([1.0, 0.89, 0.80, 0.57, 0.41, 0.33, 0.21, 0.14])
# Add measurement noise
np.random.seed(42)
P1_noisy = P1_signal + np.random.normal(0, 0.02, len(P1_signal))
P1_noisy = np.clip(P1_noisy, 0, 1)

def t1_decay(tau, T1):
    return np.exp(-tau / T1)

popt, _ = curve_fit(t1_decay, tau_us, P1_noisy, p0=[100.0], bounds=(1, 1000))
T1_fitted = popt[0]
print(f"T1 fit: T1 = {T1_fitted:.2f} µs")

# Verify fit quality
P1_pred = t1_decay(tau_us, T1_fitted)
residuals = P1_noisy - P1_pred
rmse = np.sqrt(np.mean(residuals**2))
print(f"Fit RMSE: {rmse:.6f}")
assert 50 < T1_fitted < 200, f"T1 = {T1_fitted:.2f} µs outside expected range [50, 200]"
assert rmse < 0.05, f"Fit RMSE {rmse:.4f} too large"
print("T1 measurement fit verified ✓")

# Compute maximum circuit duration: d_max ≈ T1 / (n_gates * gate_time_ns * 1e-3)
cx_time_ns = 300    # CX gate time in ns
max_CX_at_T1 = T1_fitted * 1000 / cx_time_ns  # convert µs to ns
print(f"\nMax CX gates before T1 decay dominates: {max_CX_at_T1:.0f}")
assert max_CX_at_T1 > 100, "Should be able to run >100 CX gates within T1"
```

### 4.2 Gate Error Budget

```python
import numpy as np

def total_circuit_error(n_1q: int, n_2q: int, n_meas: int,
                        err_1q=2e-4, err_2q=5e-3, err_ro=1e-2) -> dict:
    """
    Estimate total circuit error from gate error budget.
    Total infidelity ≈ 1 - Π(1-ε_i) ≈ Σε_i for small individual errors.
    """
    contribution_1q  = n_1q  * err_1q
    contribution_2q  = n_2q  * err_2q
    contribution_ro  = n_meas * err_ro
    total = contribution_1q + contribution_2q + contribution_ro
    return {
        "1q_error": contribution_1q,
        "2q_error": contribution_2q,
        "readout_error": contribution_ro,
        "total_infidelity": total,
        "circuit_fidelity": max(0, 1 - total),
    }

# Error budget for a 10-qubit VQE circuit (depth ~20)
budget = total_circuit_error(n_1q=100, n_2q=50, n_meas=10)
print("Gate error budget (100 single-qubit, 50 CX, 10 measurements):")
for k, v in budget.items():
    print(f"  {k}: {v:.6f}")

# Verify: two-qubit gates dominate error budget
assert budget["2q_error"] > budget["1q_error"], "2q gates should dominate error budget"
assert budget["circuit_fidelity"] > 0, "Circuit fidelity should be positive"
print("Error budget: 2q gates dominate (5× higher error than 1q gates) ✓")
```

---

## 5. Readout Error Correction

### 5.1 Calibration Matrix Method

**Readout error correction (REC):** Build a $2^n \times 2^n$ **calibration matrix** $A$ where $A_{ij} = P(\text{measure } i | \text{prepare } j)$. Apply $A^{-1}$ to raw counts to estimate ideal distribution.

For single qubit: $A = \begin{pmatrix} 1-\epsilon_{01} & \epsilon_{10} \\ \epsilon_{01} & 1-\epsilon_{10} \end{pmatrix}$ where $\epsilon_{01} = P(\text{measure 1}|\text{prepared 0})$.

```python
import numpy as np

# Single-qubit readout errors
eps_01 = 0.012   # P(measure 1 | prepared 0) — false positive
eps_10 = 0.018   # P(measure 0 | prepared 1) — false negative

# Calibration matrix A: A[i][j] = P(measure i | prepare j)
A = np.array([[1 - eps_01, eps_10],
              [eps_01,     1 - eps_10]])

# Verify calibration matrix is column-stochastic (columns sum to 1)
assert np.allclose(A.sum(axis=0), 1.0), "Calibration matrix columns must sum to 1"

# A_inv: pseudoinverse for error correction
A_inv = np.linalg.inv(A)

# Simulate noisy measurement of |+⟩ = (|0⟩+|1⟩)/√2
# Ideal: P(0) = 0.5, P(1) = 0.5
# Noisy: P_noisy = A @ P_ideal
P_ideal = np.array([0.5, 0.5])
P_noisy = A @ P_ideal
P_corrected = A_inv @ P_noisy

print(f"Readout error correction:")
print(f"  Ideal distribution:     P(0)={P_ideal[0]:.6f}, P(1)={P_ideal[1]:.6f}")
print(f"  Noisy (after RO error): P(0)={P_noisy[0]:.6f}, P(1)={P_noisy[1]:.6f}")
print(f"  Corrected:              P(0)={P_corrected[0]:.6f}, P(1)={P_corrected[1]:.6f}")

# Corrected should match ideal
assert abs(P_corrected[0] - 0.5) < 1e-10, f"Corrected P(0) = {P_corrected[0]:.6f} ≠ 0.5"
print("Readout error correction recovers ideal distribution ✓")

# 2-qubit correlated readout correction
eps = 0.01   # uniform per-qubit readout error
# Uncorrelated 2-qubit calibration matrix (tensor product)
A2 = np.kron(A, A)
print(f"\n2-qubit uncorrelated calibration matrix shape: {A2.shape}")
assert A2.shape == (4, 4), "2-qubit A must be 4×4"
# Verify column-stochastic
assert np.allclose(A2.sum(axis=0), 1.0), "2-qubit A must be column-stochastic"
print("2-qubit readout calibration matrix is column-stochastic ✓")
```

---

## 6. Hardware-Aware Circuit Optimization

### 6.1 Gate Reduction Strategies

```python
import numpy as np

# Strategy 1: Cancel adjacent inverse gates (e.g., CX·CX = I)
def count_cancellable_cx(gate_list: list) -> int:
    """Count adjacent CX(a,b)·CX(a,b) pairs that can be cancelled."""
    cancel = 0
    i = 0
    while i < len(gate_list) - 1:
        g1, g2 = gate_list[i], gate_list[i+1]
        if g1[0] == 'CX' and g2[0] == 'CX' and g1[1] == g2[1]:
            cancel += 1
            i += 2
        else:
            i += 1
    return cancel

# Example: naive QAOA circuit with redundant CX pairs
gate_sequence = [
    ('CX', (0,1)), ('Rz', (1,)), ('CX', (0,1)),  # edge (0,1) cost unitary
    ('CX', (1,2)), ('Rz', (2,)), ('CX', (1,2)),  # edge (1,2) cost unitary
    ('CX', (0,1)), ('CX', (0,1)),  # <- redundant pair (cancellable!)
    ('Rx', (0,)), ('Rx', (1,)), ('Rx', (2,)),     # mixer
]
n_cancel = count_cancellable_cx(gate_sequence)
print(f"Cancellable CX pairs: {n_cancel}")
assert n_cancel >= 1, "Should find at least 1 cancellable CX pair"
print("Gate cancellation: found redundant CX pairs ✓")

# Strategy 2: Commutative reordering to minimize depth
# Rz commutes with CZ; Rx does not commute with CX on the target
print("\nGate commutation rules:")
print("  Rz ⊗ I commutes with CX (control Rz on control qubit)")
print("  I ⊗ Rz commutes with CX (target Rz on target qubit, before CX)")
print("  Rx does NOT commute with CX on target")

# Strategy 3: Choose qubit assignment to minimize SWAP count
# For a 3-qubit triangle topology vs linear chain:
linear_chain_edges = {(0,1), (1,2)}
target_circuit_edges = {(0,1), (1,2), (0,2)}  # requires all pairs

# Count edges NOT in coupling map (need SWAP)
not_connected = target_circuit_edges - linear_chain_edges
print(f"\nTarget circuit edges: {target_circuit_edges}")
print(f"Linear chain edges:   {linear_chain_edges}")
print(f"Edges needing SWAP:   {not_connected} → {len(not_connected)} SWAP gates")
assert len(not_connected) == 1, "Linear chain should need 1 SWAP for triangle circuit"
print("Qubit assignment analysis complete ✓")
```

---

## 7. Edge Cases and Failure Modes

### 7.1 Decoherence Budget Exceeded

A circuit is **decoherence-limited** when total gate time $t_{\text{total}} > T_2^*$. After this point, adding more gates adds more noise than computation.

**Estimate:** $t_{\text{total}} = n_{\text{1q}} \cdot t_{\text{1q}} + n_{\text{2q}} \cdot t_{\text{2q}} + n_{\text{meas}} \cdot t_{\text{meas}}$

```python
# Check if a circuit fits within coherence window
def coherence_check(n_1q, n_2q, n_meas, T2_us,
                    t_1q_ns=20, t_2q_ns=300, t_meas_ns=1000):
    t_total_ns = n_1q * t_1q_ns + n_2q * t_2q_ns + n_meas * t_meas_ns
    T2_ns = T2_us * 1000
    fraction = t_total_ns / T2_ns
    return t_total_ns, T2_ns, fraction

T2_us = 80  # typical superconducting qubit
for n_2q in [10, 50, 100, 200, 500]:
    t_ns, T2_ns, frac = coherence_check(2*n_2q, n_2q, 5, T2_us)
    status = "✓ OK" if frac < 0.5 else "✗ EXCEEDS COHERENCE"
    print(f"n_CX={n_2q:3d}: t_total={t_ns:6d} ns, t/T2={frac:.3f} {status}")

assert coherence_check(10, 5, 5, T2_us)[2] < 0.5, "Small circuit should fit in T2"
print("Coherence budget check verified ✓")
```

---

## 8. Misconceptions

### Misconception 1: "Longer Circuits Always Give Better Results on Hardware"

> **Wrong:** "Adding more layers (depth) to a QAOA or VQE circuit on hardware improves accuracy because more layers = more expressibility."

**What is true:** Each additional layer adds gate errors. Beyond a critical depth $d^* \approx T_2 / t_{\text{gate}}$, circuit fidelity drops faster than the increase in expressibility. For typical NISQ hardware ($T_2 = 100$ µs, $t_{\text{CX}} = 300$ ns): $d^* \approx 300$ gates. Many VQE experiments show optimal results at depth 2–4.

### Misconception 2: "Simulators Cannot Tell You Anything About Hardware Behavior"

> **Wrong:** "To understand what happens on real hardware, you must run on real hardware."

**What is true:** Noise-model simulators calibrated from hardware data (inserting depolarizing channels, amplitude damping, readout error) accurately reproduce median hardware behavior within ~10–20% for shallow circuits. The key hardware effect **not** captured by standard noise models: **correlated crosstalk** and **1/f flux noise** (non-Markovian). These require real-hardware experiments to characterize.

---

## 9. Honest Limits

| Limitation | Tag | Detail |
|:---|:---|:---|
| Native gate transpilation | `[PARTIAL]` | `zuntenium` v0.2.0 supports circuit composition and `.inverse()`; full transpilation to `{X, SX, RZ, CX}` must be implemented manually using Euler decomposition. |
| Noise model simulation | `[WORKAROUND]` | `StatevectorSimulator` is noiseless; use custom Kraus channels (§2.1 of ZQL-11) to inject noise before measuring expectation values. |
| Readout error correction | `[WORKAROUND]` | Apply calibration matrix correction as a classical post-processing step (§5.1); `zuntenium` v0.2.0 does not include a built-in REC utility. |
| Cross-talk simulation | `[CONCEPT]` | Correlated multi-qubit noise (crosstalk) is not modeled in `zuntenium` v0.2.0 simulator; requires hardware-specific noise characterization. |
| Timing-aware scheduling | `[CONCEPT]` | `zuntenium` v0.2.0 does not support pulse-level scheduling; actual circuit execution time depends on hardware pulse schedules. |

---

## 10. Connections and Further Reading

**Prerequisites used:** ZQL-02B §4 (SWAP gate decomposition); ZQL-11 §3 (ZNE gate folding); ZQL-04 §2 (QPE on hardware).

**Later uses:**
- **ZQL-13** (Research Track): hardware benchmarking experiments (quantum volume, CLOPS, RCS).
- **ZQL-19** (Error Correction): fault-tolerant thresholds require understanding of hardware-specific error rates.

**Exercises:**
1. *(Easy)* For a 5-qubit linear chain: how many SWAP gates are needed to implement a fully-connected 5-qubit circuit? What is the total extra CX gate count?
2. *(Medium)* Compute the coherence fraction $t_{\text{total}}/T_2^*$ for a QAOA p=3 circuit on a 10-qubit ring graph. Use $T_2^* = 70$ µs, $t_{\text{CX}} = 300$ ns, $t_{\text{1q}} = 20$ ns.
3. *(Hard)* Implement the readout error correction matrix for a 3-qubit system (8×8 matrix) assuming uniform per-qubit readout error $\epsilon = 0.015$. Apply it to a simulated noisy GHZ state measurement.

**Solution (Exercise 1):**
Fully-connected 5-qubit circuit has $\binom{5}{2} = 10$ two-qubit interactions. Linear chain has 4 edges. The 6 non-adjacent pairs each require SWAP routing: average of 1.6 SWAPs per pair → approximately 10 SWAP gates total → 30 extra CX gates.


---

## Mathematical Derivation of Readout Inversion

Starting from the classical assignment probability matrix $M \in \mathbb{R}^{2^n 	imes 2^n}$ where $M_{ij} = P(	ext{measured } i | 	ext{prepared } j)$:
$$\mathbf{p}_{	ext{noisy}} = M \mathbf{p}_{	ext{ideal}} \implies \mathbf{p}_{	ext{mitigated}} = M^{-1} \mathbf{p}_{	ext{noisy}}$$

```python
from zuntenium import QuantumCircuit
import numpy as np

# Worked example: 2-qubit readout error mitigation with plain numpy
# Assignment matrix for 5% symmetric flip probability per qubit
p_flip = 0.05
M1 = np.array([[1 - p_flip, p_flip], [p_flip, 1 - p_flip]])
M2 = np.kron(M1, M1)

# Ideal distribution: |00> with probability 1.0
p_ideal = np.array([1.0, 0.0, 0.0, 0.0])
p_noisy = M2 @ p_ideal

# Independent check: invert calibration matrix
p_mitigated = np.linalg.solve(M2, p_noisy)
print(f"Noisy: {p_noisy}, Mitigated: {p_mitigated}")
assert np.allclose(p_mitigated, p_ideal), "Inverted distribution must match ideal state exactly"
print("Plain numpy independent check on readout matrix inversion passed ✓")
```

---

## Practical Limitations & Scope Boundaries

Direct matrix inversion $M^{-1}$ can produce unphysical negative probabilities in low-probability bins; constrained least-squares or maximum likelihood estimation must be applied in production. Furthermore, $2^n 	imes 2^n$ calibration matrices become computationally intractable above 20 qubits unless tensored into localized independent registers.


---

## Seminal Citations Cross-Reference

| Ref | Citation | DOI / Identifier |
|---|---|---|
| **[SHOR]** | Peter W. Shor — *Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer* (SIAM J. Comput. 26(5), 1997) | [10.1137/S0097539795293172](https://doi.org/10.1137/S0097539795293172) |
| **[PERUZZO]** | Peruzzo et al. — *A variational eigenvalue solver on a photonic quantum processor* (Nat. Commun. 5, 2014) | [10.1038/ncomms5213](https://doi.org/10.1038/ncomms5213) |
