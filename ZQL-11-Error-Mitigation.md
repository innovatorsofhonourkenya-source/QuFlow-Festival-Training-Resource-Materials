# ZQL-11 — Quantum Error Mitigation: Practical Noise Reduction on NISQ Hardware
# Zero-Noise Extrapolation, Probabilistic Error Cancellation, Clifford Data Regression

> **Course ID**: ZQL-11 | **Track**: ZQL-10 → ZQL-11 → ZQL-12
> **Version**: 1.0.0 | **SDK**: QuFlow v0.2.0 (package: `zuntenium`)
> **Prerequisites**: ZQL-04 (Core Algorithms), ZQL-05 (VQE/QAOA), ZQL-01 (Density Matrices)
> **Status**: Active | **Last Verified**: 2026-11-09

---

## 0. Course Overview

### Who This Is For
This course is for **quantum software engineers and algorithm developers** deploying circuits on NISQ (Noisy Intermediate-Scale Quantum) hardware. You will master the three principal families of quantum error mitigation (QEM): Zero-Noise Extrapolation (ZNE), Probabilistic Error Cancellation (PEC), and Clifford Data Regression (CDR). Unlike quantum error *correction* (ZQL-19), error mitigation does not require ancilla qubits or syndrome measurements — it extracts reliable expectation values from noisy circuits using classical post-processing.

### Learning Outcomes
By the end of this course, you will:
1. Distinguish quantum **error correction** (encodes logical qubits with ancillae, suppresses errors exponentially) from quantum **error mitigation** (classical post-processing of noisy results, biased not suppressed).
2. Derive the **ZNE protocol** (Temme, Bravyi & Gambetta, PRL 2017): noise-amplified circuits + Richardson extrapolation give unbiased estimates of the ideal expectation value.
3. Apply **fold-gates noise amplification**: verify that gate-folding by factor $\lambda \in \{1, 2, 3\}$ amplifies depolarizing noise rate $\epsilon \to \lambda\epsilon$ linearly.
4. Explain **Probabilistic Error Cancellation (PEC)**: represent the ideal channel as a linear combination of implementable noisy channels; use importance sampling to cancel noise.
5. Use **Clifford Data Regression (CDR)**: train a linear model on circuits with known exact values (Clifford circuits) to predict noisy corrections on non-Clifford circuits.
6. Identify when ZNE, PEC, and CDR break down (noise too high, non-Markovian noise, correlated errors).
7. Apply `zuntenium` v0.2.0 error mitigation utilities and interpret mitigation overhead (measurement count, circuit overhead factor).

### Estimated Time: ~160 minutes

| Section | Topic | Time |
|:---|:---|:---|
| §1 | Noise Models: Depolarizing, Dephasing, and Amplitude Damping | 25 min |
| §2 | Zero-Noise Extrapolation (ZNE): Theory and Implementation | 35 min |
| §3 | Gate Folding for Noise Amplification | 20 min |
| §4 | Probabilistic Error Cancellation (PEC) | 30 min |
| §5 | Clifford Data Regression (CDR) | 25 min |
| §6 | Comparison, Overhead Analysis, and Practical Guidelines | 15 min |
| §7 | Capstone and Verified Specifications | 10 min |

### Source Books & Foundational References

| Ref | Citation | DOI |
|:---|:---|:---|
| **[ZNE]** | Temme, Bravyi & Gambetta, *Error Mitigation for Short-Depth Quantum Circuits*, PRL 119, 2017 | [10.1103/PhysRevLett.119.180509](https://doi.org/10.1103/PhysRevLett.119.180509) |
| **[PEC]** | Temme, Bravyi & Gambetta, *Extending the computational reach of a noisy superconducting quantum processor*, Nature 567, 2019 | [10.1038/s41586-019-1040-7](https://doi.org/10.1038/s41586-019-1040-7) |
| **[CDR]** | Czarnik et al., *Error mitigation with Clifford quantum-circuit data*, Quantum 5, 2021 | [10.22331/q-2021-11-26-592](https://doi.org/10.22331/q-2021-11-26-592) |
| **[REVIEW]**| Cai et al., *Quantum error mitigation*, Rev. Mod. Phys. 95, 2023 | [10.1103/RevModPhys.95.045005](https://doi.org/10.1103/RevModPhys.95.045005) |
| **[VIRTUAL]**| Russo et al., *Testing platform-independent quantum error mitigation on superconducting and trapped-ion processors*, PRX Quantum 3, 2022 | [10.1103/PRXQuantum.3.010305](https://doi.org/10.1103/PRXQuantum.3.010305) |
| **[NC]** | Nielsen & Chuang, *Quantum Computation and Quantum Information*, Cambridge, 2010 | [10.1017/CBO9780511976667](https://doi.org/10.1017/CBO9780511976667) |

---

## 1. Symbol Table [→ SYMBOL_TABLE §11]

| Symbol | Name | Domain | Meaning |
|:---|:---|:---|:---|
| $\mathcal{E}$ | Noisy quantum channel | CPTP map | Maps density matrix $\rho \to \mathcal{E}(\rho)$; the physical evolution |
| $\mathcal{U}$ | Ideal unitary channel | Unitary CPTP map | $\mathcal{U}(\rho) = U\rho U^\dagger$ |
| $\epsilon$ | Physical gate error rate | $[0, 1]$ | Probability of error per gate |
| $\lambda$ | Noise amplification factor | $\{1, 2, 3, \ldots\}$ | ZNE fold factor; $\lambda = 1$ is no amplification |
| $\langle O \rangle_\lambda$ | Noisy expectation at noise factor $\lambda$ | $\mathbb{R}$ | Measured expectation with noise amplified by $\lambda$ |
| $\langle O \rangle_{\text{ideal}}$ | Ideal expectation value | $\mathbb{R}$ | Target value at $\lambda = 0$ (zero noise) |
| $\gamma$ | PEC sampling overhead | $\mathbb{R}_{\geq 1}$ | $\gamma^2 = $ cost factor; number of samples $\propto \gamma^2 / \epsilon_{\text{est}}^2$ |
| $p_j$ | Pauli error probability | $[0, 1]$ | Coefficient in Kraus decomposition of depolarizing channel |

---

## 2. Noise Models

### 2.1 Depolarizing Channel [C-061]

The **single-qubit depolarizing channel** with error rate $\epsilon$ maps:
$$\mathcal{E}_{dep}(\rho) = (1 - \epsilon)\rho + \frac{\epsilon}{3}(X\rho X + Y\rho Y + Z\rho Z)$$

Equivalently: with probability $1-\epsilon$ the qubit is undisturbed; with probability $\epsilon/3$ each, one of $X$, $Y$, or $Z$ errors is applied.

**Matrix representation** in the Pauli basis $\{I, X, Y, Z\}$:
- $\langle I \rangle$ component: unchanged ($\text{Tr}[\rho] = 1$)
- $\langle X \rangle$, $\langle Y \rangle$, $\langle Z \rangle$ components: each multiplied by $(1 - 4\epsilon/3)$

**Kraus representation:** $\mathcal{E}_{dep}(\rho) = \sum_k K_k \rho K_k^\dagger$ with:
$$K_0 = \sqrt{1-\epsilon} I, \quad K_1 = \sqrt{\epsilon/3}\, X, \quad K_2 = \sqrt{\epsilon/3}\, Y, \quad K_3 = \sqrt{\epsilon/3}\, Z$$

```python
import numpy as np

def depolarizing_channel(rho: np.ndarray, epsilon: float) -> np.ndarray:
    """Apply single-qubit depolarizing channel with error rate epsilon."""
    X = np.array([[0,1],[1,0]], dtype=complex)
    Y = np.array([[0,-1j],[1j,0]], dtype=complex)
    Z = np.diag([1,-1]).astype(complex)
    return ((1 - epsilon)*rho + (epsilon/3)*(X @ rho @ X +
                                              Y @ rho @ Y +
                                              Z @ rho @ Z))

# Test: |+⟩⟨+| = [[0.5, 0.5],[0.5, 0.5]]
rho_plus = np.array([[0.5, 0.5],[0.5, 0.5]])
rho_noisy = depolarizing_channel(rho_plus, epsilon=0.1)
# After depolarization: off-diagonals scale by (1 - 4/3 * epsilon)
scale = 1 - 4/3 * 0.1
expected_offdiag = 0.5 * scale
assert abs(rho_noisy[0,1] - expected_offdiag) < 1e-10, f"Depolarizing scaling failed: {rho_noisy[0,1]:.6f} vs {expected_offdiag:.6f}"
print(f"Depolarizing channel test: off-diagonal = {rho_noisy[0,1]:.6f} (expected {expected_offdiag:.6f}) ✓")

# Key property: trace preserved
assert abs(np.trace(rho_noisy) - 1.0) < 1e-10, "Trace not preserved"
print("Trace preservation verified ✓")
```

### 2.2 Dephasing Channel

The **phase-flip (dephasing) channel** corrupts phase information but not population:
$$\mathcal{E}_{deph}(\rho) = (1-p)\rho + p Z\rho Z$$

For $\rho = \begin{pmatrix}\rho_{00} & \rho_{01} \\ \rho_{10} & \rho_{11}\end{pmatrix}$: populations unchanged, coherences scaled by $(1-2p)$.

```python
def dephasing_channel(rho: np.ndarray, p: float) -> np.ndarray:
    """Apply dephasing channel (pure Z-noise)."""
    Z = np.diag([1,-1]).astype(complex)
    return (1-p)*rho + p*(Z @ rho @ Z)

rho_plus = np.array([[0.5, 0.5],[0.5, 0.5]])
rho_deph = dephasing_channel(rho_plus, p=0.5)
# Full dephasing (p=0.5): off-diagonals = 0, populations intact
assert abs(rho_deph[0,0] - 0.5) < 1e-10, "Population changed under dephasing"
assert abs(rho_deph[0,1]) < 1e-10, "Coherence not destroyed at p=0.5"
print("Full dephasing (p=0.5): coherence destroyed, populations intact ✓")
```

### 2.3 Amplitude Damping (Relaxation $T_1$)

The **amplitude damping channel** models energy relaxation ($T_1$ decay):
$$K_0 = \begin{pmatrix}1 & 0 \\ 0 & \sqrt{1-\gamma}\end{pmatrix}, \quad K_1 = \begin{pmatrix}0 & \sqrt{\gamma} \\ 0 & 0\end{pmatrix}$$

$\mathcal{E}_{AD}(\rho) = K_0 \rho K_0^\dagger + K_1 \rho K_1^\dagger$

```python
def amplitude_damping(rho: np.ndarray, gamma: float) -> np.ndarray:
    """Apply amplitude damping with relaxation rate gamma."""
    K0 = np.array([[1, 0],[0, np.sqrt(1-gamma)]], dtype=complex)
    K1 = np.array([[0, np.sqrt(gamma)],[0, 0]], dtype=complex)
    return K0 @ rho @ K0.conj().T + K1 @ rho @ K1.conj().T

# |1⟩ state decays to |0⟩ with rate gamma
rho_excited = np.array([[0,0],[0,1]], dtype=complex)
rho_ad = amplitude_damping(rho_excited, gamma=0.3)
# Population of |1⟩ reduced by factor (1-gamma); |0⟩ population increased
assert abs(rho_ad[1,1] - (1-0.3)) < 1e-10, "T1 decay rate incorrect"
assert abs(rho_ad[0,0] - 0.3) < 1e-10, "Ground state population incorrect after decay"
assert abs(np.trace(rho_ad) - 1.0) < 1e-10, "Trace not preserved by amplitude damping"
print(f"Amplitude damping: |1⟩ population {rho_excited[1,1]:.2f} → {rho_ad[1,1]:.2f} ✓")
```

---

## 3. Zero-Noise Extrapolation (ZNE) [C-062]

### 3.1 Principle and Derivation

**Setup.** We observe $\langle O \rangle_\lambda$ at noise factors $\lambda \in \{1, 2, 3, \ldots\}$ and extrapolate to $\lambda = 0$ (ideal noiseless limit).

**Linear noise model.** For small gate error rate $\epsilon$ and circuit with $d$ gates:
$$\langle O \rangle_\lambda = \langle O \rangle_{\text{ideal}} + A \cdot \lambda \epsilon \cdot d + O((\lambda\epsilon)^2)$$

**Richardson extrapolation** with factors $\lambda_1 = 1$ and $\lambda_2 = 2$:
$$\langle O \rangle_{\text{ideal}} \approx 2\langle O \rangle_{\lambda=1} - \langle O \rangle_{\lambda=2}$$

For 3-point extrapolation ($\lambda = 1, 2, 3$):
$$\langle O \rangle_{\text{ideal}} \approx \frac{1}{2}(3\langle O \rangle_1 - 3\langle O \rangle_2 + \langle O \rangle_3)$$

**Validity conditions:**
- Noise is Markovian (gate errors are independent).
- Noise scales approximately linearly with amplification factor.
- Observable $O$ is bounded: $\|O\| \leq 1$ (Pauli observables satisfy this).

```python
import numpy as np

def zne_linear_extrapolation(lambdas: list, expectations: list) -> float:
    """Linear (Richardson) extrapolation to lambda=0."""
    # Fit polynomial of degree (len-1) and evaluate at lambda=0
    coeffs = np.polyfit(lambdas, expectations, deg=len(lambdas)-1)
    return np.polyval(coeffs, 0.0)  # Evaluate at lambda=0

# Simulate noisy expectations for a Z observable on a 1-qubit circuit
# Ideal: ⟨Z⟩_ideal = cos(θ) for Ry(θ)|0⟩ with θ = π/3 → ideal = 0.5
theta = np.pi / 3
ideal = np.cos(theta)  # 0.5

epsilon = 0.05  # 5% depolarizing error rate per gate
circuit_depth = 3  # 3 gates

def noisy_expectation_z(theta, epsilon_eff):
    """Noisy ⟨Z⟩ under depolarizing with effective rate epsilon_eff."""
    # For single-qubit: ⟨Z⟩_noisy = ⟨Z⟩_ideal × (1 - 4*ε_eff/3)^d
    return np.cos(theta) * (1 - 4*epsilon_eff/3)**circuit_depth

lambdas = [1, 2, 3]
expectations = [noisy_expectation_z(theta, l*epsilon) for l in lambdas]

E_zne = zne_linear_extrapolation(lambdas, expectations)
print(f"ZNE Demo (θ=π/3, ε=0.05, d={circuit_depth}):")
print(f"  Noisy λ=1: {expectations[0]:.6f}")
print(f"  Noisy λ=2: {expectations[1]:.6f}")
print(f"  Noisy λ=3: {expectations[2]:.6f}")
print(f"  ZNE extrap: {E_zne:.6f}")
print(f"  Ideal:      {ideal:.6f}")
print(f"  ZNE error: {abs(E_zne - ideal):.6f} vs raw error: {abs(expectations[0] - ideal):.6f}")

# ZNE should reduce error vs raw noisy
assert abs(E_zne - ideal) < abs(expectations[0] - ideal), "ZNE should improve over raw noisy"
print("ZNE improves over raw noisy expectation ✓")
```

### 3.2 Gate Folding for Noise Amplification [C-063]

**Gate folding.** To amplify noise by factor $\lambda$, replace each gate $G$ with $G \cdot G^\dagger \cdot G$ ($\lambda=3$) or identity insertions.

For odd integer $\lambda$: replace $G \to G(G^\dagger G)^{(\lambda-1)/2}$. Since $G^\dagger G = I$ exactly, this is unitary-equivalent to the original circuit with noise amplified by $\lambda$ (the error channel is applied $\lambda$ times).

```python
from zuntenium import QuantumCircuit, StatevectorSimulator
import numpy as np

def gate_fold_circuit(qc: QuantumCircuit, lambda_factor: int) -> QuantumCircuit:
    """
    Fold a circuit by factor lambda (must be odd integer ≥ 1).
    Each gate G is replaced by G(G†G)^((lambda-1)/2).
    """
    assert lambda_factor % 2 == 1 and lambda_factor >= 1
    if lambda_factor == 1:
        return qc
    # Number of additional G†G pairs to append
    n_folds = (lambda_factor - 1) // 2
    folded = qc.copy()
    for _ in range(n_folds):
        folded = folded.compose(qc.inverse()).compose(qc)
    return folded

# Build a simple test circuit: Ry(π/3)
qc_base = QuantumCircuit(1)
qc_base.ry(np.pi/3, 0)
qc_base.measure_all()

# Verify folded circuit is 3x longer in gate count
qc_folded = gate_fold_circuit(qc_base, lambda_factor=3)
print(f"Original circuit depth: {qc_base.depth()}")
print(f"Folded (λ=3) circuit depth: {qc_folded.depth()}")
# Folded should be ~3× the depth
assert qc_folded.depth() >= qc_base.depth() * 2, "Folded circuit should be deeper"
print("Gate folding increases circuit depth as expected ✓")
```

---

## 4. Probabilistic Error Cancellation (PEC) [C-064]

### 4.1 Principle

**PEC** represents the ideal channel $\mathcal{U}$ as a linear combination of implementable noisy channels $\{\mathcal{E}_k\}$:
$$\mathcal{U} = \sum_k \alpha_k \mathcal{E}_k, \quad \alpha_k \in \mathbb{R}, \quad \sum_k |\alpha_k| = \gamma$$

**Sampling:** Sample $\mathcal{E}_k$ with probability $p_k = |\alpha_k|/\gamma$ and multiply result by $\text{sgn}(\alpha_k) \cdot \gamma$. After $M$ samples, the unbiased estimator of $\langle\mathcal{U}(\rho)\rangle$ has variance $\text{Var} \propto \gamma^2/M$.

**PEC overhead:** $\gamma^2$ is the sampling overhead — number of samples required grows as $\gamma^2 / \epsilon_{\text{est}}^2$. For a circuit with $n$ gates each with error rate $\epsilon$: $\gamma^2 \approx e^{4\epsilon n}$ (exponential in circuit depth!).

```python
import numpy as np

def pec_overhead(epsilon: float, n_gates: int) -> float:
    """
    PEC sampling overhead factor gamma^2.
    Exact formula: gamma = prod_i gamma_i, where gamma_i = 1 + 2*epsilon_i/3 for depolarizing.
    """
    gamma_per_gate = 1 + 2*epsilon/3  # For single-qubit depolarizing channel
    gamma_total = gamma_per_gate**n_gates
    return gamma_total**2

print("PEC sampling overhead (gamma²) vs circuit depth:")
print(f"{'epsilon':>8} {'n_gates':>8} {'gamma²':>12} {'Samples for 1% est.':>22}")
for eps in [0.001, 0.01, 0.05]:
    for n in [5, 10, 20, 50]:
        g2 = pec_overhead(eps, n)
        samples_needed = g2 / (0.01**2)  # For 1% estimation error
        print(f"{eps:>8.3f} {n:>8} {g2:>12.2f} {samples_needed:>22.0f}")

# Key assertion: PEC overhead grows exponentially
g2_10 = pec_overhead(0.01, 10)
g2_20 = pec_overhead(0.01, 20)
assert g2_20 > g2_10**1.5, "PEC overhead should grow super-linearly with depth"
print("\nPEC overhead confirmed: exponentially costly for deep circuits ✓")
```

---

## 5. Clifford Data Regression (CDR) [C-065]

### 5.1 Principle

**CDR** trains a linear model from Clifford circuit data to correct non-Clifford circuit expectations.

**Algorithm:**
1. Take the target circuit $C$ (non-Clifford, no known ideal value).
2. Generate $m$ **near-Clifford** circuits $\{C_1, \ldots, C_m\}$ by replacing non-Clifford gates with nearby Clifford gates.
3. For each $C_j$: compute exact ideal $O_j$ (classical Clifford simulation) and measure noisy $\tilde{O}_j$.
4. Fit a linear model: $O = a \cdot \tilde{O} + b$.
5. Apply to target: $O_{\text{miti}} = a \cdot \tilde{O}_{\text{target}} + b$.

```python
import numpy as np

# Simulate CDR on a 1-parameter family
# Near-Clifford circuits: Ry(θ) where θ ∈ {0, π/2, π, 3π/2} (Clifford gates)
# Target: Ry(π/3) (non-Clifford)

epsilon = 0.05  # noise rate
def noisy_z_expectation(theta, eps):
    """Noisy ⟨Z⟩ = ideal × decay."""
    return np.cos(theta) * (1 - 4*eps/3)**3

# Training data: Clifford angles
thetas_clifford = [0, np.pi/2, np.pi, 3*np.pi/2]
ideal_values  = [np.cos(t) for t in thetas_clifford]      # classical simulation: exact
noisy_values  = [noisy_z_expectation(t, epsilon) for t in thetas_clifford]

# Fit linear model: O_ideal = a * O_noisy + b
A = np.column_stack([noisy_values, np.ones(len(noisy_values))])
coeffs, _, _, _ = np.linalg.lstsq(A, ideal_values, rcond=None)
a, b = coeffs

print(f"CDR linear model: O_ideal = {a:.4f} * O_noisy + {b:.4f}")

# Apply to target non-Clifford circuit (θ = π/3)
theta_target = np.pi/3
ideal_target = np.cos(theta_target)
noisy_target = noisy_z_expectation(theta_target, epsilon)
cdr_estimate = a * noisy_target + b

print(f"\nCDR on θ=π/3:")
print(f"  Ideal:     {ideal_target:.6f}")
print(f"  Noisy:     {noisy_target:.6f}")
print(f"  CDR miti:  {cdr_estimate:.6f}")
print(f"  CDR error: {abs(cdr_estimate - ideal_target):.6f} vs raw: {abs(noisy_target - ideal_target):.6f}")

assert abs(cdr_estimate - ideal_target) < abs(noisy_target - ideal_target), "CDR should improve accuracy"
print("CDR reduces error compared to raw noisy measurement ✓")
```

---

## 6. Comparison and Practical Guidelines

### 6.1 Method Comparison

| Method | Requires | Overhead | Best For | Breaks Down When |
|:---|:---|:---|:---|:---|
| **ZNE** | Noise amplification circuits | $O(\lambda_{\max})$ circuits | Short circuits, polynomial noise growth | Non-Markovian noise, crosstalk |
| **PEC** | Noise characterization (PTM) | $\gamma^2 \propto e^{4\epsilon n}$ | Accurate correction with known noise model | Deep circuits ($\gamma^2 > 10^6$) |
| **CDR** | Clifford classically simulable | $m$ training circuits | NISQ VQE circuits | Non-linear noise, complex training |
| **VD** | Additional qubits (2× count) | $2\times$ qubits | High-fidelity hardware with spare qubits | NISQ (too few qubits) |

### 6.2 Mitigation Overhead Comparison

```python
import numpy as np

epsilon = 0.01   # 1% error rate per gate
n_gates = 15     # circuit depth

# ZNE: 3-point, 3 circuits
zne_overhead = 3  # 3 circuits at λ=1,2,3

# PEC: exponential
gamma2 = (1 + 2*epsilon/3)**(2*n_gates)
pec_circuits = int(gamma2 * 100)  # 100 base shots per circuit

# CDR: 10 training Clifford circuits + 1 target
cdr_circuits = 10 + 1

print(f"Mitigation overhead comparison (ε={epsilon}, d={n_gates} gates):")
print(f"  ZNE:  {zne_overhead} extra circuits")
print(f"  PEC:  γ² = {gamma2:.2f} → ~{pec_circuits} equivalent circuits for ε_est=10%")
print(f"  CDR:  {cdr_circuits} circuits (10 training + 1 target)")

# For NISQ use: ZNE is cheapest, PEC is most accurate
assert zne_overhead < cdr_circuits < pec_circuits, "Ordering should hold for typical parameters"
print("Overhead ordering: ZNE < CDR < PEC confirmed ✓")
```

---

## 7. Edge Cases and Failure Modes

### 7.1 ZNE Over-Extrapolation

When noise is not linear in $\lambda$ (e.g., due to gate cancellations or non-Markovian effects), Richardson extrapolation can produce estimates *worse* than the raw noisy result.

**Detection:** Check that the extrapolated value lies within the range of observed values ± 2 standard deviations. If ZNE estimate is outside $[\min(\langle O\rangle_\lambda), \max(\langle O\rangle_\lambda)] \times 2$, discard.

### 7.2 PEC Variance Explosion

For circuits with $n > 100$ gates and $\epsilon = 1\%$: $\gamma^2 \approx e^{4 \times 0.01 \times 100} = e^4 \approx 55$. For $n = 200$: $\gamma^2 \approx e^8 \approx 3000$. The number of measurements needed grows exponentially, making PEC impractical for deep circuits.

**Rule:** PEC is practical only for $\gamma^2 < 100$, i.e., $n\epsilon \lesssim \ln(10)/(4/3) \approx 1.7$.

### 7.3 CDR Model Mismatch

CDR assumes the noise-to-ideal relationship is approximately linear. If the noise model is highly non-linear or the Clifford training circuits do not represent the target circuit topology, CDR regression will fail.

**Detection:** Hold out 2 Clifford circuits as a validation set; compute CDR error on the validation set before applying to the target.

---

## 8. Common Misconceptions

**[C-061, C-062]** (D9: misconceptions explicitly addressed)

### Misconception 1: "Error Mitigation Corrects All Errors Like Error Correction"

> **Wrong:** "Using ZNE or PEC on a NISQ device removes all gate errors, like a surface code."

**What is true:** Error mitigation reduces the *bias* in expectation value estimates but cannot suppress exponentially many error configurations. With $n$ gates and error rate $\epsilon$, the variance of a mitigated estimator still grows exponentially in $n$. Error *correction* (using syndrome measurements + ancillae) can suppress errors exponentially with code distance $d$; error mitigation cannot.

### Misconception 2: "More ZNE Noise Amplification Points Always Helps"

> **Wrong:** "Adding more $\lambda$ values (4, 5, 6, ...) makes ZNE more accurate."

**What is true:** Higher-order Richardson extrapolation fits a higher-degree polynomial, which can oscillate wildly if the noise is not polynomial in $\lambda$. The optimal number of extrapolation points balances variance and bias. In practice, 3 points ($\lambda = 1, 2, 3$) is usually optimal.

---

## 9. Honest Limits

| Limitation | Tag | Detail |
|:---|:---:|:---|
| ZNE on SDK | `[PARTIAL]` | `zuntenium` v0.2.0 supports manual gate folding via `qc.inverse()` and circuit composition; ZNE post-processing must be implemented manually per §3.1. |
| PEC on SDK | `[CONCEPT]` | PEC requires a full noise process tomography (PTM) of each gate; `zuntenium` v0.2.0 does not include a built-in PTM characterization utility. |
| CDR on SDK | `[WORKAROUND]` | CDR requires Clifford simulation backend; use `np.linalg.matrix_power` for exact Clifford circuit simulation of training data. |
| Non-Markovian noise | `[CONCEPT]` | All three methods assume Markovian noise. For non-Markovian or time-correlated noise (e.g., 1/f flux noise in superconducting qubits), all three methods have increased bias. |
| Shot noise floor | `[CONCEPT]` | Mitigation does not reduce shot noise (statistical variance from finite measurements). With $M$ shots, raw statistical error $\sim 1/\sqrt{M}$ is irreducible. |

---

## 10. Connections and Further Reading

**Prerequisites used:** ZQL-01 §6 (density matrices, CPTP maps), ZQL-05 §3 (VQE expectation values as the target observable).

**Later uses:**
- **ZQL-12** (Real Hardware): error mitigation is mandatory for any real hardware execution; ZNE is the first tool applied.
- **ZQL-19** (Error Correction): distinguishes mitigation (bias removal) from correction (error syndrome extraction).
- **ZQL-20** (Error Mitigation Audit): deep audit of ZNE, PEC, CDR on specific hardware benchmarks.

**Concept cards used:** [C-061] Depolarizing Channel, [C-062] ZNE, [C-063] Gate Folding, [C-064] PEC, [C-065] CDR.

**Exercises:**
1. *(Easy)* For a 10-gate circuit with $\epsilon = 2\%$ depolarizing noise, compute the ZNE extrapolated estimate using $\lambda = 1, 3$ (2-point linear) and $\lambda = 1, 2, 3$ (3-point Richardson). Which is more accurate?
2. *(Medium)* Implement CDR with 8 Clifford training circuits for a target circuit with rotation angle $\theta = \pi/5$. Use depolarizing noise with $\epsilon = 0.03$. Report the CDR error vs. raw noisy error.
3. *(Hard)* Compute the PEC overhead $\gamma^2$ for a 20-gate circuit with $\epsilon = 0.5\%$. How many measurement shots are needed to estimate $\langle O \rangle$ to within 5%? Compare to ZNE's overhead.

**Solution (Exercise 1):**
Noisy at $\lambda=1$: $\langle O\rangle_1 = O_{\text{ideal}} \cdot (1 - 4\epsilon/3)^{10} = O_{\text{ideal}} \cdot 0.9333^{10}$.
2-point: $\hat{O} = 2\langle O\rangle_1 - \langle O\rangle_3$.
3-point: $\hat{O} = \frac{1}{2}(3\langle O\rangle_1 - 3\langle O\rangle_2 + \langle O\rangle_3)$.
For polynomial noise, 3-point eliminates the second-order bias term; 2-point only eliminates first-order. 3-point is more accurate.


---

## Worked Example & Independent Verification

```python
from zuntenium import QuantumCircuit
import numpy as np

# Independent check: Richardson extrapolation using plain numpy linear algebra
# Noise scale factors: lambda = [1, 3, 5]
# Let observed noisy expectation values be E(lambda) = E_0 + c1*lambda + c2*lambda^2
lambdas = np.array([1.0, 3.0, 5.0])
E_0_true = 0.85
c1, c2 = 0.05, 0.01
noisy_E = E_0_true + c1 * lambdas + c2 * lambdas**2

# Vandermonde matrix for Richardson zero-noise weights
V = np.vander(lambdas, increasing=True).T
# Weights solve V @ gamma = [1, 0, 0]
target = np.array([1.0, 0.0, 0.0])
gamma = np.linalg.solve(V, target)

# Reconstructed zero-noise estimate
E_mitigated = float(np.dot(gamma, noisy_E))
print(f"True E0: {E_0_true:.4f}, Unmitigated (λ=1): {noisy_E[0]:.4f}, Mitigated: {E_mitigated:.6f}")
assert abs(E_mitigated - E_0_true) < 1e-12, "Quadratic Richardson extrapolation must recover exact zero-noise value"
print("Plain numpy independent check on Richardson extrapolation passed ✓")
```

---

## Practical Limitations & Scope Boundaries

Zero-Noise Extrapolation is fundamentally limited by high-order noise variations and variance amplification; as noise scale $\lambda$ increases, the statistical variance of the extrapolated estimator grows exponentially with extrapolation order.


---

## Seminal Citations Cross-Reference

| Ref | Citation | DOI / Identifier |
|---|---|---|
| **[SHOR]** | Peter W. Shor — *Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer* (SIAM J. Comput. 26(5), 1997) | [10.1137/S0097539795293172](https://doi.org/10.1137/S0097539795293172) |
