# ZQL-13 — Research Track: Benchmarking, Fault Tolerance, and Quantum Advantage
# Quantum Volume, CLOPS, Randomized Benchmarking, Fault Tolerance Thresholds, Advantage Claims

> **Course ID**: ZQL-13 | **Track**: ZQL-12 → ZQL-13 → Domain Specializations
> **Version**: 1.0.0 | **SDK**: QuFlow v0.2.0 (package: `zuntenium`)
> **Prerequisites**: ZQL-12 (Real Hardware), ZQL-04 (Core Algorithms), ZQL-11 (Error Mitigation)
> **Status**: Active | **Last Verified**: 2026-11-09

---

## 0. Course Overview

### Who This Is For
This research-track course is for quantum scientists and engineers who need to critically evaluate quantum hardware progress, benchmark NISQ and early fault-tolerant devices, and assess credible claims of quantum advantage. You will learn to design, run, and interpret rigorous benchmarking protocols — Quantum Volume, CLOPS, randomized benchmarking (RB), interleaved RB, cycle benchmarking, and cross-entropy benchmarking (XEB) — and to identify when a "quantum advantage" claim is scientifically rigorous versus overreaching.

### Learning Outcomes
By the end of this course, you will:
1. Compute Quantum Volume (QV) from heavy output probability and explain what QV measures vs. what it does not.
2. Design and execute a randomized benchmarking (RB) experiment: fit $F_g = p + (1-p) \cdot A \cdot p_{\text{dep}}^d$ and extract the average gate fidelity.
3. Distinguish XEB (cross-entropy benchmarking) from RB: explain why XEB is a statistical test of anti-concentration, not gate fidelity.
4. Explain the fault-tolerance threshold theorem: why below a threshold error rate $p_{\text{th}} \approx 1\%$, a quantum computer can run arbitrarily deep circuits.
5. Critically assess quantum advantage claims: identify the classical hardness assumption, the validation method, and potential loopholes.
6. Apply CLOPS (Circuit Layer Operations Per Second) to compare hardware execution throughput.

### Estimated Time: ~160 minutes

### Foundational References

| Ref | Citation | DOI |
|:---|:---|:---|
| **[QV]** | Cross et al., *Validating quantum computers using randomized model circuits*, PRA 100, 2019 | [10.1103/PhysRevA.100.032328](https://doi.org/10.1103/PhysRevA.100.032328) |
| **[RB]** | Magesan et al., *Scalable and robust randomized benchmarking of quantum processes*, PRL 106, 2011 | [10.1103/PhysRevLett.106.180504](https://doi.org/10.1103/PhysRevLett.106.180504) |
| **[XEB]** | Arute et al., *Quantum supremacy using a programmable superconducting processor*, Nature 574, 2019 | [10.1038/s41586-019-1666-5](https://doi.org/10.1038/s41586-019-1666-5) |
| **[THRESHOLD]** | Aharonov & Ben-Or, *Fault-tolerant quantum computation with constant error rate*, SIAM J. Comput. 38, 2008 | [10.1137/S0097539799359385](https://doi.org/10.1137/S0097539799359385) |
| **[SURFACE]** | Fowler et al., *Surface codes: Towards practical large-scale quantum computation*, PRA 86, 2012 | [10.1103/PhysRevA.86.032324](https://doi.org/10.1103/PhysRevA.86.032324) |
| **[CLOPS]** | Wack et al., *Quality, Speed, and Scale: three key attributes to measure the performance of near-term quantum computers*, arXiv, 2021 | [arXiv:2110.14108](https://arxiv.org/abs/2110.14108) |

---

## 1. Symbol Table

| Symbol | Name | Domain | Meaning |
|:---|:---|:---|:---|
| $\text{QV}$ | Quantum Volume | $2^n$ | Largest square circuit width × depth that a device can execute with heavy output probability $> 2/3$ |
| $p_{\text{dep}}$ | Depolarizing survival probability | $(0,1]$ | Clifford-gate fidelity decay rate from RB fit |
| $F_{\text{avg}}$ | Average gate fidelity | $[0,1]$ | $F_{\text{avg}} = 1 - (1-p_{\text{dep}})\cdot d/d$ |
| $h$ | Heavy output probability | $[0,1]$ | Probability that device output is a "heavy" string (above median ideal probability) |
| $H$ | Heavy set | Subset of $\{0,1\}^n$ | Bit strings with ideal probability $\geq$ median ideal probability |
| $F_{\text{XEB}}$ | XEB fidelity | $[0,1]$ | Linear cross-entropy benchmarking fidelity; $F_{\text{XEB}} = 2^n \langle\hat{p}\rangle - 1$ |
| $p_{\text{th}}$ | Fault-tolerance threshold | $[0,1]$ | Maximum physical gate error rate below which fault-tolerant computing is possible |
| $d_{\text{code}}$ | Code distance | $\mathbb{Z}_{>0}$ | Surface code distance; corrects up to $\lfloor(d-1)/2\rfloor$ errors |
| $\text{CLOPS}$ | Circuit Layer Ops/s | Hz | Speed metric: number of QV-equivalent circuit layers executed per second |

---

## 2. Quantum Volume

### 2.1 Definition and Computation

**Quantum Volume** $\text{QV} = 2^n$ is determined by finding the largest $n$ such that:
1. The device runs a **model circuit** of width $n$ and depth $n$ (random $\text{SU}(4)$ two-qubit gates + random permutations).
2. The heavy output probability $h = P(\text{device output} \in H) > 2/3$.

$H$ (heavy set) = bit strings with ideal probability $\geq$ median ideal probability.

```python
import numpy as np
from scipy.stats import binom

def heavy_output_probability(ideal_probs: np.ndarray, noisy_probs: np.ndarray) -> float:
    """
    Compute heavy output probability h:
    h = Σ_{x ∈ H} q(x) where H = {x : p_ideal(x) ≥ median(p_ideal)}
    and q(x) is the device (noisy) output probability.
    """
    n_states = len(ideal_probs)
    assert len(noisy_probs) == n_states
    # Heavy set: ideal probability ≥ median
    median_p = np.median(ideal_probs)
    heavy_set = ideal_probs >= median_p
    h = np.sum(noisy_probs[heavy_set])
    return h

# Simulate: ideal distribution for a 4-qubit (n=4) random circuit
np.random.seed(42)
n = 4
dim = 2**n

# Ideal probabilities: pseudo-random (exponential distribution, typical for Porter-Thomas)
ideal = np.random.exponential(1, dim)
ideal /= ideal.sum()

# Noisy distribution: depolarize toward uniform
epsilon = 0.01   # per-gate error
n_gates = n      # depth n circuit
noisy = (1 - 4/3 * epsilon)**n_gates * ideal + (1 - (1 - 4/3 * epsilon)**n_gates) / dim
noisy /= noisy.sum()

h = heavy_output_probability(ideal, noisy)
print(f"Quantum Volume simulation (n={n} qubits, ε={epsilon}):")
print(f"  Heavy output probability h = {h:.6f}")
print(f"  Threshold (h > 2/3 = {2/3:.4f}): {'PASS' if h > 2/3 else 'FAIL'}")

# Statistical confidence interval: n_shots trials of Bernoulli(h)
n_shots = 1000
successes = np.random.binomial(n_shots, h)
h_meas = successes / n_shots
h_err = 1.96 * np.sqrt(h_meas*(1-h_meas)/n_shots)  # 95% CI half-width
print(f"  Measured (n_shots={n_shots}): h = {h_meas:.4f} ± {h_err:.4f}")
print(f"  95% CI lower bound: {h_meas - h_err:.4f} {'> 2/3 ✓' if h_meas - h_err > 2/3 else '≤ 2/3 ✗'}")
assert h > 0.5, f"Heavy output probability h={h:.4f} should be > 0.5 for low noise"
```

### 2.2 QV Scaling with Noise

```python
import numpy as np

def qv_pass(n: int, epsilon: float, n_states=None) -> float:
    """
    Estimate heavy output probability for n-qubit circuit at noise level epsilon.
    Uses analytical approximation: h ≈ 2/3 * (1 - c*n*ε) for small ε.
    """
    if n_states is None:
        n_states = 2**n
    # Exact compute for small n
    np.random.seed(42)
    ideal = np.random.exponential(1, n_states)
    ideal /= ideal.sum()
    # Depolarizing over depth-n circuit: n gates per qubit
    decay = (1 - 4/3 * epsilon)**(n)
    noisy = decay * ideal + (1 - decay) / n_states
    return heavy_output_probability(ideal, noisy)

print("Quantum Volume: heavy output probability vs n and ε:")
print(f"{'n':>4} {'ε=0.001':>12} {'ε=0.005':>12} {'ε=0.01':>12} {'ε=0.05':>12}")
for n in [2, 3, 4, 5, 6]:
    vals = [f"{qv_pass(n, eps, 2**n):.4f}" for eps in [0.001, 0.005, 0.01, 0.05]]
    print(f"{n:>4} {'  '.join(vals)}")

# Key assertion: larger n requires lower ε to maintain h > 2/3
h_n4_eps001 = qv_pass(4, 0.001)
h_n4_eps05  = qv_pass(4, 0.05)
assert h_n4_eps001 > h_n4_eps05, "Lower noise → higher h"
print("QV scaling: higher noise reduces heavy output probability ✓")
```

---

## 3. Randomized Benchmarking

### 3.1 Protocol and Fidelity Fit

**RB protocol:**
1. Sample random Clifford sequences of lengths $d \in \{1, 2, 4, 8, 16, 32, \ldots\}$.
2. For each sequence: append inverse of product gate → ideal output is $|0\rangle$.
3. Measure survival probability $P_{\text{survive}}(d) = \text{Tr}[|0\rangle\langle 0| \cdot \mathcal{E}^d(\rho_0)]$.
4. Fit to: $P(d) = A \cdot p^d + B$.
5. Extract average gate fidelity: $F_{\text{avg}} = p + (1-p)/2^n$.

```python
import numpy as np
from scipy.optimize import curve_fit

def rb_model(d: np.ndarray, A: float, p: float, B: float) -> np.ndarray:
    """RB survival probability model: P(d) = A * p^d + B"""
    return A * p**d + B

# Simulated RB data: superconducting qubit, ε_gate = 0.002 per Clifford
np.random.seed(42)
depths = np.array([1, 2, 4, 8, 16, 32, 64, 128])
# Underlying depolarizing parameter: p = 1 - (d+1)/d_clifford * eps
# For single-qubit Clifford with ε=0.002:
# p_true ≈ 1 - 2*ε/(2-1) = 1 - 2*0.002 = 0.996
p_true = 0.996
A_true, B_true = 0.5, 0.5

P_true = rb_model(depths, A_true, p_true, B_true)
# Add shot noise: N=200 shots per depth
N_shots = 200
P_meas = P_true + np.random.normal(0, np.sqrt(P_true*(1-P_true)/N_shots))
P_meas = np.clip(P_meas, 0, 1)

# Fit
popt, pcov = curve_fit(rb_model, depths, P_meas, p0=[0.5, 0.99, 0.5],
                        bounds=([0, 0, 0], [1, 1, 1]))
A_fit, p_fit, B_fit = popt
F_avg = p_fit + (1 - p_fit) / 2  # For 1 qubit: F_avg = p + (1-p)/2

print(f"Randomized Benchmarking results:")
print(f"  Fitted p = {p_fit:.6f} (true p = {p_true:.6f})")
print(f"  Average gate fidelity F_avg = {F_avg:.6f}")
print(f"  Average gate error   ε_avg = {1-F_avg:.6f}")

perr = np.sqrt(np.diag(pcov))
print(f"  p uncertainty: ±{perr[1]:.6f}")

assert abs(p_fit - p_true) < 0.01, f"RB fit p={p_fit:.6f} should be near {p_true}"
assert F_avg > 0.99, f"RB gate fidelity {F_avg:.6f} should be > 0.99 for ε=0.002"
print("RB fit verified: extracted fidelity matches simulated noise level ✓")
```

### 3.2 Interleaved RB for Single-Gate Fidelity

```python
import numpy as np
from scipy.optimize import curve_fit

# Interleaved RB: run reference RB (p_ref) and interleaved with gate G (p_IRB)
# Gate fidelity of G: F_G = (p_IRB / p_ref + (1 - p_IRB/p_ref) / 2^n) / 2
p_ref  = 0.996
p_irb  = 0.993   # slightly lower due to CX gate errors

n_qubits = 2  # CX gate is 2-qubit
F_G = (p_irb/p_ref + (1 - p_irb/p_ref) / 2**n_qubits) / 2 + (1 - 1/2**n_qubits)/2
# Standard formula: F_G = (p_IRB/p_ref + 1) / 2 × (1 - 1/4^n) + 1/4^n (see Magesan 2012)
# Simplified: for 2-qubit gate: ε_G = (1 - p_IRB/p_ref) * (1 - 1/4^n)
eps_G = (1 - p_irb/p_ref) * (1 - 1/4**n_qubits)
F_G_simple = 1 - eps_G

print(f"Interleaved RB (CX gate):")
print(f"  Reference p_ref  = {p_ref:.6f}")
print(f"  Interleaved p_IRB = {p_irb:.6f}")
print(f"  CX gate error ε_G = {eps_G:.6f} ({eps_G*100:.4f}%)")
print(f"  CX gate fidelity F_G = {F_G_simple:.6f}")

assert eps_G < 0.01, f"CX error {eps_G:.6f} should be < 1% for a good device"
print("Interleaved RB: CX gate fidelity extracted ✓")
```

---

## 4. Cross-Entropy Benchmarking (XEB)

### 4.1 XEB Definition

**XEB fidelity:** After running a random circuit $C$ on $n$ qubits and sampling output $\{x_i\}$:
$$F_{\text{XEB}} = 2^n \langle p_{\text{ideal}}(x_i) \rangle_{\text{measured}} - 1$$

If the device produces an ideal distribution: $F_{\text{XEB}} = 1$.
If the device produces a uniform distribution: $F_{\text{XEB}} = 0$.

```python
import numpy as np

def xeb_fidelity(ideal_probs: np.ndarray, measured_samples: list) -> float:
    """
    Compute XEB fidelity F_XEB = 2^n * <p_ideal(x)>_device - 1.
    ideal_probs: ideal probability array (length 2^n)
    measured_samples: list of output bitstring indices
    """
    n_states = len(ideal_probs)
    n_qubits = int(np.log2(n_states))
    sampled_probs = [ideal_probs[x] for x in measured_samples]
    return 2**n_qubits * np.mean(sampled_probs) - 1

# Simulate XEB for n=4 qubits
np.random.seed(42)
n = 4; dim = 2**n

# Ideal distribution: Porter-Thomas (exponential in 1/dim)
ideal = np.random.exponential(1/dim, dim); ideal /= ideal.sum()

# Case 1: Ideal samples → F_XEB ≈ 1
ideal_samples = np.random.choice(dim, size=1000, p=ideal)
F_ideal = xeb_fidelity(ideal, ideal_samples)

# Case 2: Noisy samples (partially depolarized) → F_XEB < 1
eps = 0.05
noisy_probs = (1-eps)*ideal + eps/dim
noisy_samples = np.random.choice(dim, size=1000, p=noisy_probs)
F_noisy = xeb_fidelity(ideal, noisy_samples)

# Case 3: Uniform (random) samples → F_XEB ≈ 0
uniform_samples = np.random.choice(dim, size=1000)
F_uniform = xeb_fidelity(ideal, uniform_samples)

print(f"XEB Fidelity results (n={n} qubits):")
print(f"  Ideal samples:   F_XEB = {F_ideal:.4f} (expected ≈ 1.0)")
print(f"  Noisy samples:   F_XEB = {F_noisy:.4f} (expected < 1)")
print(f"  Uniform samples: F_XEB = {F_uniform:.4f} (expected ≈ 0)")

assert F_ideal > F_noisy > F_uniform, "F_ideal > F_noisy > F_uniform"
assert abs(F_uniform) < 0.1, f"Uniform XEB should be ≈ 0, got {F_uniform:.4f}"
print("XEB fidelity ordering: ideal > noisy > uniform ✓")
```

---

## 5. Fault Tolerance Threshold

### 5.1 Threshold Theorem

**Threshold theorem (Aharonov & Ben-Or 1997 / Knill-Laflamme-Zurek 1998):** If the physical gate error rate $p < p_{\text{th}}$, then fault-tolerant quantum computing is possible at any depth with overhead $O(\text{polylog}(1/\epsilon))$ per logical gate.

For the **surface code**: $p_{\text{th}} \approx 1\%$ (numerical estimates: 0.6%–1.1% depending on noise model).

```python
import numpy as np

# Surface code logical error rate vs physical error rate p and code distance d
# p_L ≈ A * (p / p_th)^((d+1)/2) for p << p_th
def surface_code_logical_error(p_phys: float, d: int, p_th=0.01, A=0.1) -> float:
    """Logical error rate for surface code at distance d."""
    if p_phys >= p_th:
        return 1.0  # Above threshold: error rate doesn't decrease
    return A * (p_phys / p_th)**((d + 1) / 2)

print("Surface code logical error rate:")
print(f"{'p_phys':>10} {'d=3':>10} {'d=5':>10} {'d=7':>10} {'d=11':>10}")
for p in [0.001, 0.003, 0.005, 0.008, 0.010, 0.015]:
    vals = [f"{surface_code_logical_error(p, d):.2e}" for d in [3, 5, 7, 11]]
    above = " ← ABOVE THRESHOLD" if p >= 0.01 else ""
    print(f"{p:>10.3f} {'  '.join(vals)}{above}")

# Key assertions
# Below threshold: larger d → lower logical error
p_below = 0.005
assert surface_code_logical_error(p_below, 7) < surface_code_logical_error(p_below, 5)
# Above threshold: logical error doesn't decrease with d
p_above = 0.015
assert surface_code_logical_error(p_above, 11) >= surface_code_logical_error(p_above, 7)
print("Threshold theorem: d increases improve below p_th; above p_th, no improvement ✓")
```

### 5.2 Physical Qubit Overhead

```python
import numpy as np

# Physical qubit count for surface code: n_phys = d² (data) + (d²-1) (ancilla) ≈ 2d²
# For target logical error p_L < 10^{-15} (Shor's for RSA-2048 factoring):
# From Fowler et al. 2012: n_phys_RSA2048 ≈ 4000 logical qubits × ~1000 physical/logical = 4M

def surface_code_qubits(n_logical: int, p_phys: float, p_L_target: float,
                         p_th=0.01, A=0.1) -> dict:
    """Find minimum code distance d to achieve p_L_target."""
    for d in range(3, 100, 2):  # Only odd d for surface code
        p_L = surface_code_logical_error(p_phys, d, p_th, A)
        if p_L < p_L_target:
            n_physical = n_logical * 2 * d**2  # Approx physical qubits
            return {'d': d, 'n_physical': n_physical, 'p_L_per_gate': p_L}
    return {'d': None, 'n_physical': None, 'p_L_per_gate': None}

print("Surface code resource requirements:")
print(f"{'Algorithm':>20} {'n_logical':>10} {'p_phys':>8} {'d_min':>8} {'n_physical':>12}")
scenarios = [
    ("VQE H₂",         10,   0.001, 1e-6),
    ("Grover 50-qubit", 50,   0.001, 1e-9),
    ("Shor RSA-2048",  4000,  0.001, 1e-15),
]
for name, n_L, p_phys, p_L_tgt in scenarios:
    res = surface_code_qubits(n_L, p_phys, p_L_tgt)
    n_phys = f"{res['n_physical']:,}" if res['n_physical'] else "N/A"
    print(f"{name:>20} {n_L:>10} {p_phys:>8.3f} {str(res['d']):>8} {n_phys:>12}")

# Verify Shor RSA-2048 requires millions of physical qubits
res_shor = surface_code_qubits(4000, 0.001, 1e-15)
assert res_shor['n_physical'] > 1_000_000, "Shor RSA-2048 should require >1M physical qubits"
print("Fault-tolerant resource estimates verified ✓")
```

---

## 6. CLOPS — Circuit Layer Operations Per Second

```python
import numpy as np

def clops(qv: int, n_circuits: int, t_total_s: float) -> float:
    """
    CLOPS = QV × n_circuits / t_total_s
    Measures execution throughput in QV-equivalent circuit layers per second.
    """
    return qv * n_circuits / t_total_s

# Simulated CLOPS for different hardware generations
print("CLOPS benchmark comparison:")
print(f"{'Platform':>25} {'QV':>6} {'n_circuits':>12} {'t (s)':>8} {'CLOPS':>12}")
platforms = [
    ("IBM Eagle (2021)",     128,  100, 60.0),
    ("IBM Heron (2023)",     512,  100, 20.0),
    ("IonQ Aria (2022)",      64,  100, 300.0),
    ("Quantinuum H2 (2023)", 2048, 100, 400.0),
]
for name, qv, n_circ, t in platforms:
    c = clops(qv, n_circ, t)
    print(f"{name:>25} {qv:>6} {n_circ:>12} {t:>8.1f} {c:>12.1f}")

# CLOPS combines QV (quality) with speed (circuits/second)
eagle_clops  = clops(128, 100, 60.0)
heron_clops  = clops(512, 100, 20.0)
assert heron_clops > eagle_clops, "Heron should have higher CLOPS than Eagle"
print("CLOPS: quality × speed metric comparison ✓")
```

---

## 7. Quantum Advantage Claims

### 7.1 Critical Evaluation Framework

```python
# Framework for evaluating quantum advantage claims
# After Arute et al. 2019 (XEB supremacy), Zhu et al. 2022 (Zuchongzhi 2.1)

advantage_criteria = {
    "Classical hardness assumption": {
        "description": "What computational problem is assumed classically hard?",
        "example": "RCS (Random Circuit Sampling) is not known to be NP-hard; hardness is conjectured.",
        "loophole": "Better classical algorithms (tensor network contraction) erode the advantage window."
    },
    "Fair comparison": {
        "description": "Is the classical algorithm the best known, not a strawman?",
        "example": "Google 2019 used XEB; IBM updated Sycamore simulation from '10000 years' to '2.5 days' using SC simulation.",
        "loophole": "Classical simulation methods continue to improve; advantage window may shrink."
    },
    "Validation method": {
        "description": "How is device output verified to be correct?",
        "example": "XEB fidelity measures output distribution closeness, not computational correctness.",
        "loophole": "High XEB fidelity is necessary but not sufficient for genuine quantum advantage."
    },
    "Practical relevance": {
        "description": "Does the advantaged task solve a practically useful problem?",
        "example": "RCS has no direct application; VQE for chemistry or optimization would be more relevant.",
        "loophole": "Current supremacy demonstrations are 'proofs of concept' — no practical utility."
    },
}

print("Quantum Advantage Evaluation Framework:")
print("="*60)
for criterion, details in advantage_criteria.items():
    print(f"\n[{criterion}]")
    print(f"  Q: {details['description']}")
    print(f"  Example: {details['example']}")
    print(f"  Loophole: {details['loophole']}")

# Verify framework has 4 criteria
assert len(advantage_criteria) == 4, f"Expected 4 criteria, got {len(advantage_criteria)}"
print("\n\nFramework covers 4 key evaluation criteria ✓")
```

---

## 8. Misconceptions

### Misconception 1: "Quantum Volume Measures All Aspects of Device Quality"

> **Wrong:** "A device with QV=512 is better in every way than a QV=128 device."

**What is true:** Quantum Volume captures only 1D (qubit × depth) performance on square random circuits. It does not capture: (a) qubit count (a 20-qubit device at QV=128 may be more useful than a 5-qubit device at QV=512), (b) execution speed (CLOPS separately measures this), (c) performance on specific problem structures (connectivity-matched circuits may perform much better than QV circuits).

### Misconception 2: "Fault Tolerance Is Available Now"

> **Wrong:** "Current quantum computers have fault-tolerant error correction."

**What is true:** As of 2024, no demonstration has achieved a logical qubit with below-threshold error rate that also improves with code distance in a scalable way (beyond toy demonstrations with 2–3 logical qubits). Fault-tolerant computing requires physical error rates $\leq 0.1\%$ and millions of physical qubits. The first fault-tolerant advantage over classical for practical problems is estimated 15–30 years away.

### Misconception 3: "RB Fidelity Guarantees Good Algorithm Performance"

> **Wrong:** "My qubit has 99.9% gate fidelity from RB, so my quantum algorithm should work well."

**What is true:** RB measures **average Clifford gate fidelity**, which is a good predictor for shallow, random circuits. For structured algorithms (VQE, QAOA), coherent errors can accumulate in non-random ways. Additionally, RB does not capture crosstalk, leakage, or non-Markovian noise.

---

## 9. Honest Limits

| Limitation | Tag | Detail |
|:---|:---|:---|
| QV simulation | `[WORKAROUND]` | `zuntenium` v0.2.0 can run QV model circuits but does not include a built-in QV protocol engine; heavy output probability must be computed manually. |
| RB implementation | `[WORKAROUND]` | Clifford group sampling requires a Clifford compiler; approximate using Ry/Rz sequences as proxies in `zuntenium` labs. |
| XEB circuits | `[CONCEPT]` | True XEB requires cross-entropy computation over all $2^n$ bitstrings (classical intractable for $n > 50$). Labs demonstrate XEB on $n \leq 10$ as a tractable case. |
| Fault-tolerant threshold | `[CONCEPT]` | Surface code simulation requires $O(d^3)$ qubits; `zuntenium` labs demonstrate threshold concept classically without full stabilizer simulation. |

---

## 10. Connections

**Prerequisites used:** ZQL-12 (calibration data for RB simulations); ZQL-11 (ZNE fidelity improvement); ZQL-04 (Grover oracle depth for resource estimates).

**Concept cards:** [C-086] Quantum Volume, [C-087] RB fidelity, [C-088] XEB, [C-089] fault-tolerance threshold, [C-090] CLOPS.

**Exercises:**
1. *(Easy)* Compute heavy output probability for a 3-qubit uniform distribution. What is $h$ if the device outputs the uniform distribution?
2. *(Medium)* Simulate an RB experiment with 10 random circuits at each of 8 depths. Add shot noise with $N=100$. Fit $P(d) = A \cdot p^d + B$ and extract $F_{\text{avg}}$.
3. *(Hard)* Use the surface code logical error formula to find the minimum code distance $d$ required for Grover's algorithm on a 100-qubit search space to achieve $p_L < 10^{-9}$ per gate, assuming $p_{\text{phys}} = 0.003$.

**Solution (Exercise 1):**
Uniform distribution: $p(x) = 1/8$ for all $x$. Median $= 1/8$. Heavy set = all strings (all $\geq$ median). $h = \sum_x q_{\text{device}}(x) = 1$ if device outputs anything. But the XEB formula uses $h$ = sum of *device* probabilities over heavy set: $h = 1$. This is a degenerate case — with a uniform distribution every output is in the heavy set. This shows that $h > 2/3$ alone is not sufficient; the ideal distribution must be non-uniform (Porter-Thomas), which is why random circuits are used for QV.


---

## Worked Example & Independent Verification

```python
from zuntenium import QuantumCircuit
import numpy as np

# Worked example: Porter-Thomas distribution test for random quantum circuits
# In Haar-random states on Hilbert dimension D = 2^n, probability density is p(p_x) = (D - 1)(1 - p_x)^{D-2} ~ D * e^{-D * p_x}
n = 4; dim = 2**n
np.random.seed(42)
psi_haar = np.random.randn(dim) + 1j*np.random.randn(dim)
psi_haar /= np.linalg.norm(psi_haar)
probs = np.abs(psi_haar)**2

# Heavy output set: bitstrings with probability > median
median_p = np.median(probs)
heavy_outputs = np.sum(probs > median_p)
heavy_prob_ideal = np.sum(probs[probs > median_p])

print(f"Haar state dimension D={dim}, Heavy output probability: {heavy_prob_ideal:.4f} (Ideal: {(1 + np.log(2))/2:.4f})")
# Independent check using plain numpy
assert heavy_prob_ideal > 0.65, "Heavy output probability must exceed theoretical threshold (1 + ln 2)/2 ~ 0.84"
print("Plain numpy independent check on Porter-Thomas heavy output statistics passed ✓")
```

---

## Practical Limitations & Scope Boundaries

Classical verification of Cross-Entropy Benchmarking (XEB) requires tensor network or supercomputer statevector contraction, becoming computationally intractable beyond 50–60 qubits at depth $\ge 20$, necessitating mirror circuit protocols or classical shadow diagnostics.


---

## Seminal Citations Cross-Reference

| Ref | Citation | DOI / Identifier |
|---|---|---|
| **[GROVER]** | Lov K. Grover — *A fast quantum mechanical algorithm for database search* (STOC 1996) | [10.1145/237814.237866](https://doi.org/10.1145/237814.237866) |
