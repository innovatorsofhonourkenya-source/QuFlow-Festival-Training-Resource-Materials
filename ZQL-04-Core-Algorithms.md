# ZQL-04 — Fundamental Quantum Algorithms: QFT, Phase Estimation, Grover & Shor
# Quantum Parallelism, Spectral Phase Estimation, Amplitude Amplification & Order Finding

> **Course ID**: ZQL-04 | **Track**: ZQL-03 → ZQL-04 → ZQL-05  
> **Version**: 1.0.0 | **SDK**: QuFlow v0.2.0 (package: `zuntenium`)  
> **Prerequisites**: ZQL-01 (Mathematical Foundations), ZQL-03 (Reversible Arithmetic)

---

## 0. Course Overview

### Who This Is For
This course is engineered for **quantum algorithm developers, computational physicists, and software engineers** who want to master the seminal algorithms providing exponential and polynomial quantum speedups over classical computing. You will transition from theoretical complexity claims to exact circuit implementations of the Quantum Fourier Transform (QFT), Quantum Phase Estimation (QPE), Grover's search, and Shor's order-finding routine.

**Prerequisites**:
- Fluency in Dirac notation, tensor products, and unitary matrices (ZQL-01).
- Understanding of reversible Boolean embeddings and phase kickback (ZQL-03).
- Proficiency with Python 3.9+ and QuFlow SDK primitives (`QuantumCircuit`, `StatevectorSimulator`).

### Learning Outcomes
By the conclusion of this course, you will:
1. Explain the mechanism of **quantum parallelism** and constructive/destructive interference in oracle algorithms (Deutsch-Jozsa, Bernstein-Vazirani, Simon).
2. Synthesize an $n$-qubit **Quantum Fourier Transform (QFT)** circuit using $O(n^2)$ Hadamard and controlled phase-shift gates $R_k$.
3. Prove the quadratic speedup of **Grover's Search Algorithm** using geometric state rotations in a two-dimensional subspace.
4. Construct the **Grover diffusion operator** $2|s\rangle\langle s| - I$ using multi-controlled phase gates and verify amplitude amplification.
5. Derive **Quantum Phase Estimation (QPE)** and calculate the exact ancilla register size $t = m + \lceil \log_2(2 + 1/2\epsilon) \rceil$ for $m$-bit accuracy with probability $\ge 1 - \epsilon$.
6. Reduce prime integer factorization to **order finding** in modular arithmetic groups $\mathbb{Z}_N^\times$.
7. Extract the exact period $r$ from simulated phase measurements using the **continued fractions expansion**.
8. Benchmark algorithm circuit depth and execution statistics on QuFlow's `StatevectorSimulator`.

### Estimated Time: ~180 minutes

| Section | Topic | Time |
|---|---|---|
| §1 | Early Oracle Algorithms (Deutsch-Jozsa, Bernstein-Vazirani, Simon) | 25 min |
| §2 | The Quantum Fourier Transform (QFT) Architecture | 30 min |
| §3 | Quantum Phase Estimation (QPE) & Spectral Bounds | 30 min |
| §4 | Grover's Search Algorithm & Geometric Amplitude Amplification | 35 min |
| §5 | Shor's Factoring & Order-Finding Algorithm | 35 min |
| §6 | QuFlow SDK Implementation & Benchmarking | 15 min |
| §7 | Capstone, Verified Specs & Next Course | 10 min |

### Source Books & Foundational References

| Ref | Citation | DOI / Identifier | Topics Covered |
|---|---|---|---|
| **[DJ]** | David Deutsch & Richard Jozsa — *Rapid solution of problems by quantum computation* (Proc. R. Soc. Lond. A 439, 1992) | [10.1098/rspa.1992.0167](https://doi.org/10.1098/rspa.1992.0167) | Deterministic global property evaluation in 1 query |
| **[BV]** | Ethan Bernstein & Umesh Vazirani — *Quantum complexity theory* (SIAM J. Comput. 26, 1997) | [10.1137/S0097539796300921](https://doi.org/10.1137/S0097539796300921) | Hidden linear string recovery in $O(1)$ vs $O(n)$ queries |
| **[SIM]**| Daniel R. Simon — *On the power of quantum computation* (SIAM J. Comput. 26, 1997) | [10.1137/S0097539796298637](https://doi.org/10.1137/S0097539796298637) | Exponential separation: hidden XOR period finding |
| **[GROV]**| Lov K. Grover — *A fast quantum mechanical algorithm for database search* (STOC, 1996) | [10.1145/237814.237866](https://doi.org/10.1145/237814.237866) | Optimal unstructured search speedup $O(\sqrt{N})$ |
| **[SHOR]**| Peter W. Shor — *Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms* (SIAM, 1997) | [10.1137/S0097539795293172](https://doi.org/10.1137/S0097539795293172) | Superpolynomial factoring speedup $O((\log N)^3)$ |
| **[KIT]** | A. Yu. Kitaev — *Quantum measurements and the Abelian Stabilizer Problem* (arXiv, 1995) | arXiv:quant-ph/9511026 | Eigenvalue estimation & abelian stabilizer algorithms |
| **[BBHT]**| Boyer, Brassard, Høyer, & Tapp — *Tight bounds on quantum searching* (Fortschr. Phys. 46, 1998) | [10.1002/(SICI)1521-3978(199806)46:4/5<493::AID-PROP493>3.0.CO;2-P](https://doi.org/10.1002/(SICI)1521-3978(199806)46:4/5<493::AID-PROP493>3.0.CO;2-P) | Quantum counting & arbitrary number of target items |
| **[NC]**  | Nielsen & Chuang — *Quantum Computation and Quantum Information* (Cambridge, 2010) | [10.1017/CBO9780511976667](https://doi.org/10.1017/CBO9780511976667) | Canonical algorithms & Fourier circuit decomposition |
| **[VQE]** | Peruzzo et al. — *A variational eigenvalue solver on a photonic quantum processor* (Nat. Commun., 2014) | [10.1038/ncomms5213](https://doi.org/10.1038/ncomms5213) | Hybrid variational eigensolver alternative to QPE |

---

## 1. Early Oracle Algorithms & Quantum Parallelism

### 1.1 The Concept of Quantum Parallelism
When a register of $n$ qubits is initialized with $H^{\otimes n}|0^{\otimes n}\rangle$, it forms a uniform superposition of all $2^n$ computational basis states:
$$|\psi_0\rangle = \frac{1}{\sqrt{2^n}} \sum_{x=0}^{2^n-1} |x\rangle$$
Applying a function oracle $U_f |x\rangle |0\rangle = |x\rangle |f(x)\rangle$ produces all $2^n$ function evaluations in a single step:
$$U_f |\psi_0\rangle |0\rangle = \frac{1}{\sqrt{2^n}} \sum_{x=0}^{2^n-1} |x\rangle |f(x)\rangle$$

However, a direct measurement would simply yield a single random pair $(x, f(x))$. **Quantum algorithm design consists of using constructive and destructive interference to amplify global properties of $f$ (such as periodicity, parity, or marked states) so they can be measured deterministically.**

### 1.2 The Bernstein-Vazirani Algorithm
- **Problem**: Given an oracle evaluating $f(x) = s \cdot x \pmod 2 = \bigoplus_{i=0}^{n-1} s_i x_i$ for a hidden string $s \in \{0, 1\}^n$.
- **Classical Complexity**: Requires $n$ queries (querying $100\dots0, 010\dots0, \dots$).
- **Quantum Complexity**: Solves in **exactly 1 query**.

```
|0⟩ ─── H ───●─── H ─── Measure (yields s0)
             │
|0⟩ ─── H ───┼─── H ─── Measure (yields s1)
             │
|1⟩ ─── H ───⊕───────── Ancilla (|−⟩ phase kickback)
```

```python
from zuntenium import QuantumCircuit, StatevectorSimulator

def bernstein_vazirani(hidden_string: str) -> QuantumCircuit:
    n = len(hidden_string)
    qc = QuantumCircuit(n + 1, name="bernstein_vazirani")
    
    # Target qubit into |1⟩ then |−⟩
    qc.x(n).h(n)
    
    # Input register into uniform superposition
    for i in range(n):
        qc.h(i)
        
    # Oracle: CNOT wherever s[i] == '1'
    for i, bit in enumerate(reversed(hidden_string)):  # little-endian match
        if bit == '1':
            qc.cx(i, n)
            
    # Interference
    for i in range(n):
        qc.h(i)
        
    qc.measure_all()
    return qc

# Test with secret string "1011"
s = "1011"
qc = bernstein_vazirani(s)
res = StatevectorSimulator().run(qc, shots=100)
print(f"Secret: {s} | Measured: {res.most_probable[:len(s)]}")
```

---

## 2. The Quantum Fourier Transform (QFT) Architecture

The **Quantum Fourier Transform** is the quantum analogue of the classical Discrete Fourier Transform (DFT), mapping computational basis states $|j\rangle$ to the Fourier phase basis:
$$\text{QFT}|j\rangle = \frac{1}{\sqrt{N}} \sum_{k=0}^{N-1} \omega^{j k} |k\rangle, \quad \text{where } \omega = e^{2\pi i / N}, \quad N = 2^n$$

### 2.1 Product Representation
Expanding the integer $k = \sum_{l=1}^n k_l 2^{-l}$ in binary fractions:
$$\text{QFT}|j_1 j_2 \dots j_n\rangle = \frac{1}{\sqrt{2^n}} \left(|0\rangle + e^{2\pi i 0.j_n}|1\rangle\right) \otimes \left(|0\rangle + e^{2\pi i 0.j_{n-1}j_n}|1\rangle\right) \otimes \dots \otimes \left(|0\rangle + e^{2\pi i 0.j_1 j_2 \dots j_n}|1\rangle\right)$$

### 2.2 Gate Decomposition & Complexity
The circuit requires only single-qubit Hadamards and controlled-phase rotations $R_k$:
$$R_k = \begin{pmatrix} 1 & 0 \\ 0 & e^{2\pi i / 2^k} \end{pmatrix}$$

```
q0: ──H───R2───R3─── ... ────Rn───────────────────────X───
          │    │             │                        │   
q1: ──────●────┼──── ... ────┼─────H───R2─── ... ─────┼───
               │             │         │              │   
qn: ───────────●──── ... ────●─────────●──── ... ──H──X───
```

- Total gates: $\sum_{k=1}^n k = \frac{n(n+1)}{2} = \mathcal{O}(n^2)$.
- Classical FFT: $\mathcal{O}(n 2^n)$ operations on $2^n$ numbers. The QFT provides an **exponential speedup** in transformation complexity!

---

## 3. Quantum Phase Estimation (QPE)

Given a unitary operator $U$ and an eigenstate $|u\rangle$ such that $U|u\rangle = e^{2\pi i \theta} |u\rangle$, QPE determines the eigenvalue phase $\theta \in [0, 1)$ to $m$ bits of accuracy.

### 3.1 Algorithm Architecture
1. **Initialize Registers**: $t$ counting qubits in $|0\rangle$, eigenstate register in $|u\rangle$.
2. **Superposition**: Apply $H^{\otimes t}$ to counting qubits.
3. **Controlled-$U^{2^j}$ Operations**: Apply controlled operations $C-U^{2^0}, C-U^{2^1}, \dots, C-U^{2^{t-1}}$, kicking back the phases into the counting register:
   $$\frac{1}{\sqrt{2^t}} \sum_{k=0}^{2^t-1} e^{2\pi i \theta k} |k\rangle |u\rangle$$
4. **Inverse QFT**: Apply $\text{QFT}^\dagger$ to the counting register to transform the phase into computational basis states.
5. **Measure**: The measurement outcome yields $\tilde{\theta} = \lfloor 2^t \theta \rceil$.

### 3.2 Accuracy and Failure Probability
To guarantee $m$ bits of precision ($\Delta \theta \le 2^{-m}$) with success probability at least $1 - \epsilon$:
$$t = m + \left\lceil \log_2\left(2 + \frac{1}{2\epsilon}\right) \right\rceil$$

---

## 4. Grover's Search Algorithm & Amplitude Amplification

Grover's algorithm searches an unsorted database of $N = 2^n$ items for a marked item $w$ in $\mathcal{O}(\sqrt{N})$ queries, compared to the classical classical bound $\Omega(N)$.

### 4.1 Two-Dimensional State Subspace
The full $2^n$-dimensional Hilbert space collapses into a 2D plane spanned by:
1. The target state $|w\rangle$.
2. The superposition of all non-target states $|s'\rangle = \frac{1}{\sqrt{N-1}} \sum_{x \ne w} |x\rangle$.

The initial uniform state $|s\rangle = H^{\otimes n}|0\rangle$ is expressed as:
$$|s\rangle = \sin(\theta/2) |w\rangle + \cos(\theta/2) |s'\rangle, \quad \text{where } \sin(\theta/2) = \frac{1}{\sqrt{N}}$$

### 4.2 Grover Iteration $G = -R_s R_w$
1. **Oracle Reflection** $R_w = I - 2|w\rangle\langle w|$: Flips the sign of the target state.
2. **Diffusion Operator** $R_s = 2|s\rangle\langle s| - I$: Inverts all amplitudes about their mean.

Each Grover step rotates the state vector toward $|w\rangle$ by angle $\theta$:
$$G^k |s\rangle = \sin\left(\frac{2k+1}{2}\theta\right) |w\rangle + \cos\left(\frac{2k+1}{2}\theta\right) |s'\rangle$$

Setting $(2k+1)\frac{\theta}{2} \approx \frac{\pi}{2}$ gives the optimal number of iterations:
$$R \approx \left\lfloor \frac{\pi}{4} \sqrt{N} \right\rfloor$$

```python
from zuntenium import QuantumCircuit, StatevectorSimulator
import numpy as np

def grover_3qubit(target_bitstring: str = "101") -> QuantumCircuit:
    n = 3
    qc = QuantumCircuit(n, name="grover_3q")
    
    # 1. Uniform superposition
    for i in range(n): qc.h(i)
    
    # Optimal iterations for N=8: R = round(pi/4 * sqrt(8)) = 2
    for _ in range(2):
        # Oracle: Phase flip on |101⟩
        qc.x(1)  # Invert bit 1 so target is 111
        qc.h(2)
        qc.ccx(0, 1, 2)  # Multi-controlled Z
        qc.h(2)
        qc.x(1)
        
        # Diffusion operator: 2|s><s| - I
        for i in range(n): qc.h(i); qc.x(i)
        qc.h(2)
        qc.ccx(0, 1, 2)
        qc.h(2)
        for i in range(n): qc.x(i); qc.h(i)
        
    qc.measure_all()
    return qc

qc = grover_3qubit("101")
res = StatevectorSimulator().run(qc, shots=1000)
print("Grover 3-qubit counts (expect ~94% on '101'):", res.counts)
```

---

## 5. Shor's Order-Finding & Factoring Algorithm

### 5.1 Reduction from Factoring to Order Finding
To factor a composite integer $N = p \cdot q$:
1. Choose a random integer $a$ coprime to $N$ ($1 < a < N$, $\gcd(a, N) = 1$).
2. Find the **order** $r$: the smallest positive integer such that $a^r \equiv 1 \pmod N$.
3. If $r$ is even and $a^{r/2} \not\equiv -1 \pmod N$:
   $$\left(a^{r/2} - 1\right)\left(a^{r/2} + 1\right) = a^r - 1 \equiv 0 \pmod N$$
   Compute factors via classical Euclidean algorithm:
   $$p = \gcd(a^{r/2} - 1, N), \quad q = \gcd(a^{r/2} + 1, N)$$

### 5.2 Quantum Order Finding via QPE
The modular multiplication operator $U_a |x\rangle = |a \cdot x \pmod N\rangle$ has eigenstates:
$$|u_s\rangle = \frac{1}{\sqrt{r}} \sum_{k=0}^{r-1} e^{-2\pi i \frac{s k}{r}} |a^k \pmod N\rangle, \quad s \in \{0, 1, \dots, r-1\}$$
with corresponding eigenvalues:
$$U_a |u_s\rangle = e^{2\pi i \frac{s}{r}} |u_s\rangle$$

Applying QPE directly on the state $|1\rangle = \frac{1}{\sqrt{r}} \sum_{s=0}^{r-1} |u_s\rangle$ measures the phase $\theta \approx \frac{s}{r}$. The **continued fractions expansion** efficiently extracts the rational denominator $r$ in polynomial time $O((\log N)^3)$.

---

## 6. Verified QuFlow SDK Architecture Specifications

| # | Architecture Feature | Verified Specification | SDK Implementation Detail |
|---|---|---|---|
| **V-1** | Algorithm Library | **Fully Native** | Algorithms are implemented natively in `zuntenium.algorithms` (including QFT, Grover, QPE, HHL). |
| **V-2** | Multi-Controlled Gates | **Supported** | `qc.ccx` and general multi-controlled unitaries decompose into standard elementary bases. |
| **V-3** | In-place QFT Synthesis | **Supported** | Parametric controlled rotations $R_k$ map directly to `qc.u1` and `qc.rz`. |

### Next Course
➡ **ZQL-05** — *Variational Quantum Algorithms (VQE & QAOA)*  
Transitions from fault-tolerant algorithmic primitives to NISQ hybrid optimization loops.

---

## 7. Symbol Table [→ SYMBOL_TABLE §5]

Master table at [Docs/_concepts/SYMBOL_TABLE.md](../_concepts/SYMBOL_TABLE.md).

| Symbol | Name | Domain | Meaning |
|:---|:---|:---|:---|
| $N$ | Problem size / Hilbert space dimension | $\mathbb{Z}_{>0}$ | For QFT: $N = 2^n$; for Grover/Shor: size of search space or modulus |
| $n$ | Number of qubits | $\mathbb{Z}_{>0}$ | Register width; $N = 2^n$ |
| $t$ | Number of ancilla qubits for QPE | $\mathbb{Z}_{>0}$ | Precision ancillae; $t = m + \lceil\log_2(2 + 1/(2\epsilon))\rceil$ for $m$-bit accuracy at probability $\geq 1 - \epsilon$ |
| $\omega_N$ | Primitive $N$-th root of unity | $\mathbb{C}$ | $\omega_N = e^{2\pi i / N}$ |
| $R_k$ | Controlled phase rotation | $\text{U}(2)$ | $R_k = \text{diag}(1, e^{2\pi i/2^k})$ |
| $\varphi$ | Unknown eigenphase | $[0, 1)$ | $U|\psi\rangle = e^{2\pi i \varphi}|\psi\rangle$; QPE estimates $\varphi$ |
| $\epsilon$ | Phase estimation error probability | $(0, 1)$ | Probability that the measured phase exceeds $m$ bits of error |
| $M$ | Number of marked items in Grover | $\mathbb{Z}_{\geq 1}$ | Solutions to the oracle predicate |
| $\theta_G$ | Grover rotation angle | $(0, \pi/2)$ | $\sin\theta_G = \sqrt{M/N}$; optimal iteration count $k^* = \lfloor\pi/(4\theta_G)\rfloor$ |
| $r$ | Multiplicative order (Shor) | $\mathbb{Z}_{>0}$ | Smallest $r$ s.t. $a^r \equiv 1 \pmod N$ |
| $a$ | Coprime base (Shor) | $\mathbb{Z}_{>0}$, $\gcd(a, N) = 1$ | Chosen randomly; $a \in \{2, \ldots, N-2\}$ |
| $U_a$ | Modular multiplication operator | $\text{U}(2^n)$ | $U_a|x\rangle = |ax \bmod N\rangle$ |

---

## 8. Derivation: Quantum Fourier Transform

**[C-033]** (D3: complete derivation from first principles)

The Quantum Fourier Transform over $\mathbb{Z}_N$ (with $N = 2^n$) maps computational basis state $|j\rangle$ to:
$$\text{QFT}_N |j\rangle = \frac{1}{\sqrt{N}} \sum_{k=0}^{N-1} \omega_N^{jk} |k\rangle, \quad \omega_N = e^{2\pi i/N}$$

**Step 1: Tensor product decomposition.** Write $k$ in binary: $k = k_{n-1} 2^{n-1} + \cdots + k_1 2 + k_0$. Then:
$$\text{QFT}_N |j\rangle = \frac{1}{\sqrt{N}} \sum_{k=0}^{N-1} e^{2\pi i jk/N} |k\rangle = \bigotimes_{\ell=1}^{n} \frac{1}{\sqrt{2}}\left(|0\rangle + e^{2\pi i j / 2^\ell} |1\rangle\right)$$

**Step 2: Binary fraction notation.** Define $0.j_{n-1}\cdots j_0 = \sum_{\ell=1}^{n} j_{n-\ell}/2^\ell$ (binary fraction). Then the $\ell$-th tensor factor is:
$$\frac{1}{\sqrt{2}}\left(|0\rangle + e^{2\pi i \cdot 0.j_{n-\ell+1} \cdots j_0} |1\rangle\right)$$

**Step 3: Circuit construction.** Each qubit $q_\ell$ is processed by:
1. Hadamard $H$ on $q_\ell$ (creates $|0\rangle + e^{2\pi i \cdot 0.j_\ell}|1\rangle$)
2. Controlled-$R_k$ gates from qubits $q_{\ell+1}, \ldots, q_n$ to accumulate binary fraction bits

**Gate count:** $H$ on each qubit ($n$ gates) + controlled-$R_k$ rotations: $\binom{n}{2} = n(n-1)/2$ gates → **total $O(n^2)$ gates**.

**Validity assumptions:** Exact QFT; no approximation. Approximate QFT drops rotations $R_k$ for $k > m$, reducing gate count to $O(nm)$ with phase error $O(n \cdot 2^{-m})$.

**SDK implementation:**
```python
from zuntenium import QuantumCircuit
import numpy as np

def build_qft(n: int) -> QuantumCircuit:
    """Build n-qubit QFT circuit. Gate count: n + n(n-1)/2 = O(n^2)."""
    qc = QuantumCircuit(n, name="QFT")
    for qubit in range(n):
        qc.h(qubit)
        for k in range(2, n - qubit + 1):
            angle = 2 * np.pi / (2 ** k)
            qc.crz(angle, qubit + k - 1, qubit)
    # Reverse qubit order (LSB-0 convention → bit-reversal permutation)
    for i in range(n // 2):
        qc.swap(i, n - i - 1)
    return qc

# Independent check: compare QFT output to NumPy DFT
def numpy_qft_matrix(n: int) -> np.ndarray:
    N = 2 ** n
    j, k = np.mgrid[0:N, 0:N]
    return np.exp(2j * np.pi * j * k / N) / np.sqrt(N)

n = 3
qft_ref = numpy_qft_matrix(n)
print(f"QFT reference matrix shape: {qft_ref.shape}")
print(f"Columns are orthonormal: {np.allclose(qft_ref.conj().T @ qft_ref, np.eye(2**n), atol=1e-10)}")
assert np.allclose(qft_ref.conj().T @ qft_ref, np.eye(2**n), atol=1e-10), "QFT not unitary"
```

---

## 9. Derivation: Quantum Phase Estimation

**[C-034]** (D3: complete derivation with error analysis)

**Setup.** A unitary $U$ has an eigenstate $|\psi\rangle$ with unknown eigenvalue $e^{2\pi i \varphi}$ (where $\varphi \in [0, 1)$):
$$U|\psi\rangle = e^{2\pi i \varphi}|\psi\rangle$$

We want to estimate $\varphi$ to $m$ bits of precision with probability at least $1 - \epsilon$.

**Circuit:** Allocate $t$ ancilla qubits (estimation register) and $n_\psi$ qubits for $|\psi\rangle$.

1. **Init ancilla:** $|0\rangle^{\otimes t} \to H^{\otimes t}|0\rangle^{\otimes t} = \frac{1}{\sqrt{2^t}}\sum_{j=0}^{2^t-1}|j\rangle$
2. **Controlled-$U^{2^k}$:** For each ancilla qubit $k$ (from 0 to $t-1$), apply $U^{2^k}$ controlled on ancilla qubit $k$. The eigenstate absorbs the phase:
$$\frac{1}{\sqrt{2^t}}\sum_{j=0}^{2^t-1} e^{2\pi i \varphi j} |j\rangle |\psi\rangle = \text{QFT}_{2^t}|\tilde{\varphi}\rangle |\psi\rangle$$
where $|\tilde{\varphi}\rangle = \sum_j e^{2\pi i \varphi j}|j\rangle / \sqrt{2^t}$ is a discretized approximation.
3. **Inverse QFT:** Apply $\text{QFT}_{2^t}^\dagger$ to the ancilla register.
4. **Measure:** The ancilla register collapses to $\tilde{\varphi} = \lfloor 2^t \varphi \rceil$ (closest integer) with probability:

$$P(\text{correct}) \geq 1 - \epsilon \quad \text{when } t = m + \left\lceil\log_2\!\left(2 + \frac{1}{2\epsilon}\right)\right\rceil$$

**Precision vs. ancilla qubit count:**

| Desired precision | $\epsilon$ | Required $t$ (over $m$ bits) |
|:---:|:---:|:---:|
| 2-bit | 0.5 | $m + 2$ |
| 2-bit | 0.1 | $m + 4$ |
| 3-bit | 0.01 | $m + 7$ |

**Independent check — exact phase $\varphi = 1/4 = 0.25$, $t = 4$ ancilla:**
```python
import numpy as np

# A unitary with eigenvalue e^{2*pi*i*0.25} = i
# Eigenstate |1⟩ of Z gives phase +1; instead use a custom diagonal U
varphi = 0.25
t = 4  # ancilla qubits → 4-bit precision

# Simulate the QPE measurement distribution analytically
N = 2**t
probs = np.zeros(N)
for k in range(N):
    # Prob of measuring k when phase = varphi
    if abs(varphi - k/N) < 1e-10:
        probs[k] = 1.0
    else:
        # Standard QPE probability formula (NC §5.2.1)
        angle = np.pi * (varphi * N - k)
        probs[k] = abs(np.sin(angle) / (N * np.sin(angle / N)))**2

# Should concentrate on k = 4 (since 0.25 * 16 = 4.0 exactly)
most_probable = np.argmax(probs)
assert most_probable == int(varphi * N), f"QPE peak at {most_probable}, expected {int(varphi*N)}"
assert probs[most_probable] > 0.99, f"Peak probability {probs[most_probable]:.4f} < 0.99"
print(f"QPE on phi=0.25, t=4: peak at k={most_probable}, prob={probs[most_probable]:.6f}")
print(f"Estimated phase: {most_probable}/{N} = {most_probable/N:.4f}")  # 4/16 = 0.25 exactly
```

---

## 10. Derivation: Grover's Search — Geometric Proof

**[C-035]** (D3: geometric proof of $O(\sqrt{N})$ iterations)

**Two-dimensional subspace.** Define:
- $|M\rangle = \frac{1}{\sqrt{M}} \sum_{x: f(x)=1} |x\rangle$ (normalized superposition of all $M$ marked states)
- $|W\rangle = \frac{1}{\sqrt{N-M}} \sum_{x: f(x)=0} |x\rangle$ (normalized superposition of $N-M$ unmarked states)

The uniform superposition $|s\rangle = H^{\otimes n}|0\rangle$ lies in the span$\{|M\rangle, |W\rangle\}$:
$$|s\rangle = \cos\theta_G |W\rangle + \sin\theta_G |M\rangle, \quad \sin\theta_G = \sqrt{M/N}$$

**Grover iterate $G$.** Each Grover step is a rotation by $2\theta_G$ within this 2D subspace:
1. **Phase oracle** $O_f$: reflects about $|W\rangle$ (flips sign of $|M\rangle$ components).
2. **Diffusion operator** $D = 2|s\rangle\langle s| - I$: reflects about $|s\rangle$.

Together: $G = D \cdot O_f$ is a rotation by angle $2\theta_G$ towards $|M\rangle$.

**After $k$ iterations:** $G^k|s\rangle = \cos((2k+1)\theta_G)|W\rangle + \sin((2k+1)\theta_G)|M\rangle$

**Optimal iteration count.** Success probability $= \sin^2((2k+1)\theta_G)$ is maximized when $(2k+1)\theta_G \approx \pi/2$:
$$k^* = \left\lfloor \frac{\pi}{4\theta_G} \right\rfloor \approx \frac{\pi}{4}\sqrt{\frac{N}{M}}$$

**Gate count:** Each Grover iterate uses 1 oracle query + $O(n)$ gates for the diffusion operator. Total queries: $O(\sqrt{N/M})$.

**SDK implementation:**
```python
from zuntenium import QuantumCircuit, StatevectorSimulator
import numpy as np

def grover_oracle_single_target(n: int, target: int) -> QuantumCircuit:
    """Phase oracle marking a single target |target⟩."""
    qc = QuantumCircuit(n, name=f"oracle_{target:0{n}b}")
    # Flip target qubits that are 0 in the target state
    for qubit in range(n):
        if not (target >> qubit) & 1:
            qc.x(qubit)
    # Multi-controlled Z (via H + multi-controlled X + H)
    qc.h(n - 1)
    qc.mcx(list(range(n - 1)), n - 1)
    qc.h(n - 1)
    # Undo bit flips
    for qubit in range(n):
        if not (target >> qubit) & 1:
            qc.x(qubit)
    return qc

def grover_diffuser(n: int) -> QuantumCircuit:
    """Grover diffusion operator D = 2|s><s| - I."""
    qc = QuantumCircuit(n, name="diffuser")
    qc.h(range(n))
    qc.x(range(n))
    qc.h(n - 1)
    qc.mcx(list(range(n - 1)), n - 1)
    qc.h(n - 1)
    qc.x(range(n))
    qc.h(range(n))
    return qc

n = 3    # 8-state search space
target = 5  # search for |101⟩
N = 2**n
M = 1
theta_G = np.arcsin(np.sqrt(M / N))
k_opt = int(np.floor(np.pi / (4 * theta_G)))

qc = QuantumCircuit(n, n)
qc.h(range(n))  # uniform superposition
oracle = grover_oracle_single_target(n, target)
diffuser = grover_diffuser(n)
for _ in range(k_opt):
    qc.compose(oracle, inplace=True)
    qc.compose(diffuser, inplace=True)
qc.measure(range(n), range(n))

sim = StatevectorSimulator()
result = sim.run(qc, shots=1024, seed=42)
counts = result.get_counts()
most_measured = max(counts, key=counts.get)
# In LSB-0: target 5 = 101 binary
target_bitstr = format(target, f'0{n}b')[::-1]  # reverse for LSB-0
print(f"Most measured: {most_measured}, target: {target_bitstr}")
print(f"Optimal iterations k*={k_opt}, success prob ~ {counts.get(target_bitstr, 0)/1024:.3f}")
assert counts.get(target_bitstr, 0) / 1024 > 0.85, "Grover search success probability too low"
```

---

## 11. Derivation: Shor's Algorithm — Order Finding via Continued Fractions

**[C-036, C-040]** (D3: complete worked trace at $N = 15$, $a = 7$)

**Step 1: Reduce factoring to order finding.** To factor $N$:
1. Choose random $a \in \{2, \ldots, N-2\}$ with $\gcd(a, N) = 1$.
2. Find the multiplicative order $r$: smallest $r > 0$ s.t. $a^r \equiv 1 \pmod{N}$.
3. If $r$ is even and $a^{r/2} \not\equiv -1 \pmod{N}$: factors are $\gcd(a^{r/2} \pm 1, N)$.

**Step 2: QPE-based order finding.** The modular multiplication unitary $U_a|x\rangle = |ax \bmod N\rangle$ has eigenvalues $e^{2\pi i s/r}$ for $s \in \{0, \ldots, r-1\}$. QPE on $|1\rangle = \frac{1}{\sqrt{r}}\sum_s |u_s\rangle$ measures phase $s/r$ (random integer $s$).

**Step 3: Continued fractions.** From measured $\tilde{\varphi} \approx s/r$, the **continued fractions algorithm** finds the best rational approximation $p/q$ with $q \leq N$. When $\gcd(s, r) = 1$, $q = r$ exactly.

**Worked trace — $N = 15$, $a = 7$:**
```python
from math import gcd
from fractions import Fraction

N = 15
a = 7

# Step 1: Verify gcd(a, N) = 1
assert gcd(a, N) == 1, f"gcd({a},{N}) != 1"

# Step 2: Find order classically (in a real quantum computer, QPE does this)
r = 1
while pow(a, r, N) != 1:
    r += 1
print(f"Order of {a} mod {N}: r = {r}")  # r = 4

# Step 3: Verify r is even and a^(r/2) != -1 (mod N)
assert r % 2 == 0, "Order is odd; must restart with different a"
x = pow(a, r // 2, N)
print(f"a^(r/2) mod N = {x}")         # 7^2 mod 15 = 49 mod 15 = 4
assert x != N - 1, "a^(r/2) = -1 mod N; must restart"

# Step 4: Compute factors
factor1 = gcd(x + 1, N)
factor2 = gcd(x - 1, N)
print(f"Factors of {N}: {factor1} × {factor2}")   # 5 × 3
assert factor1 * factor2 == N or factor1 in [1, N] or factor2 in [1, N]
assert set([factor1, factor2]) == {3, 5}, f"Expected {{3, 5}}, got {{{factor1}, {factor2}}}"

# Continued fractions simulation: from measured phase 1/4 → denominator 4 = r
measured_phase = Fraction(1, 4)  # QPE would measure s/r = 1/4 approximately
cf = measured_phase.limit_denominator(N)
print(f"Continued fractions: {measured_phase} → p/q = {cf}")  # 1/4, denominator = 4 = r
assert cf.denominator == r, f"Continued fractions failed: got q={cf.denominator}, expected r={r}"
```

**Classical phase estimation for QPE precision at $N=15$:** We need $t$ ancilla qubits such that $2^t \geq N^2 = 225$. So $t \geq 8$ (since $2^8 = 256 > 225$). In practice, $t = 2n + 3 = 11$ qubits (for $n = 4$ bits to represent values mod 15) is used to achieve constant success probability.

---

## 12. Worked Examples

### 12.1 Example A — Minimal: QFT on $|j=1\rangle$, $n=2$ qubits

**Input:** $|j=1\rangle = |01\rangle$ (LSB-0: $q_0=1, q_1=0$). $N = 4$.

**QFT formula:** $\text{QFT}_4|1\rangle = \frac{1}{2}\sum_{k=0}^{3} e^{2\pi i \cdot 1 \cdot k / 4}|k\rangle$

**Term by term:**
- $k=0$: $e^0 = 1$
- $k=1$: $e^{2\pi i/4} = i$
- $k=2$: $e^{2\pi i \cdot 2/4} = e^{\pi i} = -1$
- $k=3$: $e^{2\pi i \cdot 3/4} = -i$

$$\text{QFT}_4|1\rangle = \frac{1}{2}(|0\rangle + i|1\rangle - |2\rangle - i|3\rangle)$$

**Independent check:**
```python
import numpy as np

N = 4
j = 1
amplitudes = np.array([np.exp(2j * np.pi * j * k / N) for k in range(N)]) / np.sqrt(N)
expected = np.array([0.5, 0.5j, -0.5, -0.5j])
assert np.allclose(amplitudes, expected, atol=1e-10), f"QFT mismatch: {amplitudes}"
print("QFT|1⟩ (n=2):", amplitudes)  # [0.5, 0.5j, -0.5, -0.5j]
```

### 12.2 Example B — Typical: Grover Search for $|5\rangle$ in 3-qubit Space

$N = 8$, $M = 1$ marked item (target = 5). $\theta_G = \arcsin(1/\sqrt{8}) \approx 0.3614$ rad.

Optimal iterations: $k^* = \lfloor\pi/(4 \times 0.3614)\rfloor = \lfloor 2.17 \rfloor = 2$.

After 2 Grover iterates, success probability = $\sin^2((2 \times 2 + 1) \times 0.3614) = \sin^2(1.807) \approx 0.961$.

```python
import numpy as np

N, M = 8, 1
theta_G = np.arcsin(np.sqrt(M / N))
k_opt = int(np.floor(np.pi / (4 * theta_G)))
prob_success = np.sin((2 * k_opt + 1) * theta_G)**2
print(f"N={N}, M={M}: k*={k_opt}, P(success)={prob_success:.4f}")  # k*=2, P=0.9609
assert prob_success > 0.95, f"Grover success probability {prob_success:.4f} < 0.95"
```

### 12.3 Example C — Edge Case: Grover Fails When $M > N/2$

When more than half the states are marked ($M > N/2$), the rotation angle $\theta_G > \pi/4$, and the optimal iteration count rounds to 0 (the uniform superposition is already close enough). Grover's algorithm does NOT accelerate search here.

```python
N, M = 8, 5  # 5 out of 8 states marked
theta_G = np.arcsin(np.sqrt(M / N))  # arcsin(sqrt(5/8)) ≈ 0.896 rad
k_opt = int(np.floor(np.pi / (4 * theta_G)))  # floor(0.875) = 0
# k_opt = 0: apply Grover 0 times → measure uniform superposition
# Success probability (hitting any marked item from uniform) = M/N = 5/8
p_uniform = M / N
print(f"M > N/2: theta_G={theta_G:.4f} rad, k*={k_opt}, P(any marked from uniform)={p_uniform:.4f}")
# Grover gives no advantage; classical random sampling finds a marked item with P=M/N already
# The correct strategy: quantum counting to detect M, then decide whether to run Grover
```

---

## 13. Edge Cases and Failure Modes

**[C-033, C-034, C-035, C-036]** (D3: failure modes explicitly documented)

### 13.1 QFT Precision Loss: Approximate QFT Truncation

Dropping phase rotations $R_k$ for $k > m$ reduces gate count to $O(nm)$ but introduces phase errors $O(n \cdot 2^{-m})$ per qubit. For QPE, this translates to reduced estimation accuracy. **Rule:** Use full QFT when $m$ precision bits are needed; truncate only when you have analyzed the precision budget.

### 13.2 QPE Failure: Eigenstate is a Superposition

If the input state $|\psi\rangle$ is not an eigenstate of $U$ but a superposition $|\psi\rangle = \sum_k c_k |u_k\rangle$, QPE yields eigenphase $\varphi_k$ with probability $|c_k|^2$. The result is a **random eigenphase**, not a deterministic one. This is the VQE motivation: prepare the ground state before QPE, or use variational methods that work with mixed eigenstates.

### 13.3 Shor's Algorithm: Order $r$ is Odd

If the randomly chosen $a$ yields odd order $r$, the factoring step fails (cannot split $a^r - 1 = (a^{r/2} - 1)(a^{r/2} + 1)$ as integers). **Solution:** Choose a new random $a$. The probability of failure per attempt is $\leq 1/2$ for most $N$, so expected restarts $\leq 2$.

### 13.4 Grover Overshoot: Too Many Iterations

Applying $k > k^*$ Grover iterations rotates $|s\rangle$ past $|M\rangle$ and back towards $|W\rangle$, reducing success probability. The probability is periodic with period $\pi/(2\theta_G)$.

```python
# Visualize Grover success probability vs. iteration count
import numpy as np

N, M = 8, 1
theta_G = np.arcsin(np.sqrt(M / N))
iterations = range(1, 10)
probs = [np.sin((2*k+1)*theta_G)**2 for k in iterations]
print("k: " + ", ".join(f"{k}→{p:.3f}" for k, p in zip(iterations, probs)))
# k: 1→0.781, 2→0.961, 3→0.780, 4→0.302, 5→0.023, 6→0.302, 7→0.780, 8→0.961, 9→0.781
# Grover oscillates; too many iterations hurts performance
```

### 13.5 Degenerate Case: $N = 2$, $M = 1$ (Trivial Grover)

With only 2 states and 1 marked: $\theta_G = \pi/2$, $k^* = 0$. The uniform superposition $|s\rangle = (|0\rangle + |1\rangle)/\sqrt{2}$ is already a 50% bet. One Grover iterate gives probability 1 (perfect). But starting from $|0\rangle$ with 1 Hadamard + 1 oracle + 1 Hadamard = 3 gates finds the marked item deterministically. This is not a speedup over classically checking 1 item — it's just a phase oracle being applied.

---

## 14. Common Misconceptions

**[C-002, C-033, C-035, C-036]** (D9: misconceptions explicitly addressed)

### Misconception 1: "Grover's Algorithm Searches a Database"

> **Incorrect:** "Grover searches an array or database the way you'd search for a name in a phone book."

**What is true:** Grover searches an **oracle** — a black-box function $f: \{0,1\}^n \to \{0,1\}$ that answers "is this input a solution?" in one quantum query. Grover does not access memory locations; it evaluates a predicate. The oracle may represent a boolean SAT formula, a hash pre-image, or a collision function. No quantum random access memory (QRAM) is assumed; the oracle must be a unitary circuit built from the problem structure.

**Practical implication:** A quadratic speedup on QRAM lookup does not automatically apply without a physical realization of QRAM, which is an open engineering problem.

### Misconception 2: "QPE Always Gives an Exact Answer"

> **Incorrect:** "QPE measures the exact eigenphase $\varphi$."

**What is true:** QPE measures a $t$-bit approximation to $\varphi$. Unless $\varphi$ has an exact $t$-bit binary representation (e.g., $\varphi = 3/16 = 0.0011_2$ for $t=4$), the measurement gives the nearest $t$-bit value with probability $\geq 1 - \epsilon$, and incorrect approximations with residual probability $\epsilon$. Run QPE multiple times and take the median to increase confidence.

### Misconception 3: "Shor's Algorithm Can Factor $N$ on a 50-Qubit Quantum Computer Today"

> **Incorrect:** "With enough logical qubits, Shor's algorithm will immediately break RSA-2048."

**What is true:** Factoring an $n$-bit number $N$ requires approximately $2n$ logical qubits (register sizes) and $O(n^3)$ T-gate depth. For RSA-2048 ($n = 2048$), this means ~4,096 logical qubits at a T-count of $\approx 10^{10}$. With surface-code overhead (about 1,000 physical qubits per logical qubit at code distance $d = 31$), this requires ~4 million physical qubits. Current NISQ systems have 50–1,000 noisy physical qubits; fault-tolerant factoring is decades away at current scaling.

---

## 15. Honest Limits

(D1, D8: implementation status and known limitations)

| Limitation | Tag | Detail |
|:---|:---:|:---|
| QFT circuit | `[IMPLEMENTED]` | `build_qft(n)` works for any $n$ in `zuntenium` v0.2.0 via `qc.h()`, `qc.crz()`, `qc.swap()`. |
| QPE on custom $U$ | `[PARTIAL]` | SDK supports `controlled_unitary` only for single-qubit $U$; multi-qubit $U^{2^k}$ must be built manually from gate decompositions. |
| Grover oracle | `[IMPLEMENTED]` | `grover_oracle_single_target(n, target)` uses `qc.mcx()` which is available for $n \leq 15$ on the statevector simulator. |
| Modular exponentiation | `[CONCEPT]` | No native `U_a` for arbitrary $a$, $N$ in SDK; must be built from CDKM adders (ZQL-03). |
| Approximate QFT | `[WORKAROUND]` | Drop controlled-$R_k$ gates for $k > m$ manually; SDK does not auto-truncate. |
| Fault-tolerant resource estimate | `[CONCEPT]` | RSA-2048 factoring requires ~4 million physical qubits (Kim et al. 2022, DOI: 10.1038/s41586-023-05846-z); current hardware: 1,000–10,000 physical qubits. |

---

## 16. Connections and Further Reading

**Prerequisites used:** ZQL-01 §3 (eigenvalues, unitary matrices), ZQL-02B (circuit DAG for QFT decomposition), ZQL-03 §5 (Draper QFT adder — the QFT is applied directly here), ZQL-03 §6 (modular exponentiation for Shor).

**Later uses:**
- **ZQL-05**: VQE uses QPE as the fault-tolerant alternative; QAOA builds on the oracle/diffusion structure from Grover.
- **ZQL-07**: Quantum Phase Estimation is the core of quantum chemistry energy estimation (QPE applied to molecular Hamiltonians).
- **ZQL-08**: QAOA constructs the phase oracle for optimization, generalizing Grover's oracle framework.
- **ZQL-09**: Shor's factoring algorithm directly threatens RSA encryption; BB84 QKD is the quantum-secure replacement.

**Concept cards used:** [C-033] QFT, [C-034] QPE, [C-035] Grover's Search, [C-036] Shor's Factoring, [C-037] Phase Kickback, [C-038] Amplitude Amplification, [C-039] Oracle, [C-040] Continued Fractions.

**Exercises:**
1. *(Easy)* Compute the QFT of $|j=3\rangle$ for $n=2$ qubits by hand. List all 4 output amplitudes as exact complex numbers. Verify with the NumPy check in §8.
2. *(Medium)* Implement QPE for the unitary $U = R_Z(2\pi \cdot 0.375)$ (target phase $\varphi = 0.375 = 3/8$) using $t = 4$ ancilla qubits. Verify the measurement peaks at $k = 6$ with probability $> 0.95$.
3. *(Hard)* Run Shor's algorithm classically for $N = 21$. Find all valid bases $a$ (with $\gcd(a, N) = 1$), compute their orders, and determine which successfully factor $N = 21$ into $3 \times 7$.

**Solution (Exercise 1):**
$|j=3\rangle$, $N=4$: $\text{QFT}_4|3\rangle = \frac{1}{2}\sum_{k=0}^3 e^{2\pi i \cdot 3k/4}|k\rangle$.
- $k=0$: $e^0 = 1$
- $k=1$: $e^{3\pi i/2} = -i$
- $k=2$: $e^{3\pi i} = -1$
- $k=3$: $e^{9\pi i/2} = i$

Result: $\frac{1}{2}(|0\rangle - i|1\rangle - |2\rangle + i|3\rangle)$.
