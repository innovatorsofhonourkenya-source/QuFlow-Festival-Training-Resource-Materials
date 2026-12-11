# ZQL-03 — Reversible Computing, Quantum Arithmetic & Logic Synthesis
# Landauer's Principle, Reversible Oracles, Ripple-Carry Adders & Modular Arithmetic

> **Course ID**: ZQL-03 | **Track**: ZQL-01 → ZQL-03 → ZQL-04  
> **Version**: 1.0.0 | **SDK**: QuFlow v0.2.0 (package: `zuntenium`)  
> **Prerequisites**: ZQL-00.01 (SDK Onboarding), ZQL-01 (Mathematical Foundations)

---

## 0. Course Overview

### Who This Is For
This course is structured for **quantum software engineers, compiler developers, and algorithm researchers** who need to implement exact classical arithmetic, Boolean functions, and algebraic oracles within quantum circuits. You will bridge classical computer science and unitary quantum mechanics by learning how to construct reversible adders, multipliers, and modular oracles without irreversible information loss.

**Prerequisites**:
- Comfort with computational basis states $|x\rangle$ and Dirac notation (ZQL-01).
- Understanding of binary representation: integers as bitstrings $x = \sum_{k=0}^{n-1} x_k 2^k$.
- Python 3.9+ and proficiency with the QuFlow SDK (`QuantumCircuit`, `StatevectorSimulator`).

### Learning Outcomes
By the end of this course, you will:
1. State **Landauer's Principle** and explain why quantum operations must be strictly reversible ($U^\dagger U = I$).
2. Embed arbitrary Boolean logic functions $f: \{0, 1\}^n \to \{0, 1\}^m$ into unitary embeddings $U_f |x\rangle|y\rangle = |x\rangle|y \oplus f(x)\rangle$.
3. Distinguish **bit-flip oracles** from **phase-flip oracles** via phase kickback ($y = |-\rangle$).
4. Decompose the **Toffoli (CCX)** gate into elementary Clifford+T gates using 7 $T/T^\dagger$ gates.
5. Implement the **Cuccaro-Hogg-Kutler-Oliveira (CDKM) quantum ripple-carry adder** with $O(n)$ depth and $O(1)$ ancillae.
6. Implement the **Draper Quantum Fourier Transform (QFT) adder** using controlled phase rotations with zero carry ancillae.
7. Construct reversible **modular exponentiation** circuits $|x\rangle|y\rangle \to |x\rangle|y \cdot a^x \pmod N\rangle$ required for Shor's algorithm.
8. Perform **uncomputation** (Bennett's pebble game) to clean intermediate scratch ancillae and prevent entanglement pollution.

### Estimated Time: ~160 minutes

| Section | Topic | Time |
|---|---|---|
| §1 | The Physics of Reversible Computing & Landauer's Limit | 20 min |
| §2 | Universal Reversible Gate Zoo (NOT, CNOT, Toffoli, Fredkin) | 25 min |
| §3 | Boolean Oracles & Phase Kickback Mechanics | 20 min |
| §4 | Quantum Ripple-Carry Adders (Cuccaro Architecture) | 30 min |
| §5 | Draper QFT Adder in the Phase Domain | 25 min |
| §6 | Reversible Modular Exponentiation & Uncomputation | 25 min |
| §7 | Capstone, Verified Specs & Next Course | 15 min |

### Source Books & Foundational References

| Ref | Citation | DOI / Identifier | Topics Covered |
|---|---|---|---|
| **[LAN]** | Rolf Landauer — *Irreversibility and Heat Generation in the Computing Process* (IBM J. Res. Dev. 5, 1961) | [10.1147/rd.53.0183](https://doi.org/10.1147/rd.53.0183) | Fundamental thermodynamic limit of computation $k_B T \ln 2$ |
| **[BEN]** | Charles H. Bennett — *Logical Reversibility of Computation* (IBM J. Res. Dev. 17, 1973) | [10.1147/rd.176.0525](https://doi.org/10.1147/rd.176.0525) | Reversible Turing machines, scratchpad uncomputation |
| **[TOF]** | Tommaso Toffoli — *Reversible Computing* (Tech. Memo MIT/LCS/TM-151, 1980) | [10.1007/3-540-10003-2_104](https://doi.org/10.1007/3-540-10003-2_104) | Universal reversible 3-bit gate (CCX) |
| **[FRE]** | Edward Fredkin & Tommaso Toffoli — *Conservative Logic* (Int. J. Theor. Phys. 21, 1982) | [10.1007/BF01857727](https://doi.org/10.1007/BF01857727) | Billiard-ball model, conservative CSWAP gate |
| **[CDKM]**| Cuccaro, Draper, Kutin, & Moulton — *A new quantum ripple-carry addition circuit* (arXiv, 2004) | arXiv:quant-ph/0410184 | Optimal linear-depth $2n+2$ gate ripple-carry adder |
| **[DRAP]**| Thomas G. Draper — *Addition on a Quantum Computer* (arXiv, 2000) | arXiv:quant-ph/0008033 | QFT-based phase arithmetic without carry wires |
| **[VBE]** | Vedral, Barenco, & Ekert — *Quantum networks for elementary arithmetic operations* (PRA 54, 1996) | [10.1103/PhysRevA.54.147](https://doi.org/10.1103/PhysRevA.54.147) | First modular exponentiation quantum networks |
| **[NC]**  | Nielsen & Chuang — *Quantum Computation and Quantum Information* (Cambridge, 2010) | [10.1017/CBO9780511976667](https://doi.org/10.1017/CBO9780511976667) | Controlled operations & arithmetic complexity |
| **[SHOR]**| Peter W. Shor — *Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms* (SIAM, 1997) | [10.1137/S0097539795293172](https://doi.org/10.1137/S0097539795293172) | Modular exponentiation arithmetic foundations |
| **[GROV]**| Lov K. Grover — *A fast quantum mechanical algorithm for database search* (STOC, 1996) | [10.1145/237814.237866](https://doi.org/10.1145/237814.237866) | Boolean oracle phase kickback application |

---

## 1. The Physics of Reversible Computing & Landauer's Limit

### 1.1 Landauer's Principle
In 1961, Rolf Landauer proved that classical computation is not inherently dissipating energy because of the operations it performs, but rather because of the **information it erases**.

**Theorem (Landauer's Bound)**: Erasing one bit of information in a thermal environment at temperature $T$ must dissipate a minimum thermodynamic entropy of $\Delta S \ge k_B \ln 2$, transferring heat into the environment:
$$\Delta Q \ge k_B T \ln 2$$
At room temperature ($T = 300\text{ K}$):
$$\Delta Q \ge (1.380649 \times 10^{-23}\text{ J/K}) \cdot (300\text{ K}) \cdot (0.693147) \approx 2.87 \times 10^{-21}\text{ Joules} \approx 0.0178\text{ eV}$$

Classical logic gates such as standard AND and OR are **many-to-one**:
- If an AND gate outputs $0$, the input could have been $(0,0)$, $(0,1)$, or $(1,0)$. Two bits of input information were destroyed into one bit of output, paying Landauer's dissipation penalty.

### 1.2 Quantum Mechanics Requires Reversibility
Because closed quantum systems evolve under unitary transformations $U$ with $U^\dagger U = I$:
1. $U$ is an isometry: $\|U|\psi\rangle\| = \||\psi\rangle\|$.
2. $U$ is bijective: $U|\psi_1\rangle = U|\psi_2\rangle \iff |\psi_1\rangle = |\psi_2\rangle$.
3. $U$ has an exact inverse: $U^{-1} = U^\dagger$.

Consequently, **quantum computers can never implement irreversible classical logic directly**. Every classical subroutine (such as adding numbers or calculating cryptographic hashes) must be synthesized as a **reversible permutation** of computational basis states.

---

## 2. Universal Reversible Gate Zoo

A set of reversible gates is universal for classical computing if any bijective mapping $f: \{0, 1\}^n \to \{0, 1\}^n$ can be synthesized with zero thermodynamic dissipation.

### 2.1 The Reversible Hierarchy

| Gate | Symbol | Mathematical Mapping | Reversibility Mechanism | QuFlow API |
|---|---|---|---|---|
| **NOT** | $X$ | $|x\rangle \to |x \oplus 1\rangle$ | Self-inverse: $X^2 = I$ | `qc.x(q)` |
| **CNOT** | $CX$ | $|c, t\rangle \to |c, c \oplus t\rangle$ | Self-inverse: $CX^2 = I$ (Controlled NOT / XOR) | `qc.cx(c, t)` |
| **Toffoli** | $CCX$ | $|c_1, c_2, t\rangle \to |c_1, c_2, t \oplus (c_1 \cdot c_2)\rangle$ | Universal for classical reversible computation | `qc.ccx(c1, c2, t)` |
| **Fredkin** | $CSWAP$ | $|c, t_1, t_2\rangle \to |c, t_1 \oplus c(t_1 \oplus t_2), t_2 \oplus c(t_1 \oplus t_2)\rangle$ | Conservative logic: preserves Hamming weight | `qc.cswap(c, t1, t2)` |

### 2.2 Decomposition of Toffoli into Clifford+T
Fault-tolerant quantum hardware natively implements Clifford gates and the non-Clifford $T$ gate ($T = \text{diag}(1, e^{i\pi/4})$). A Toffoli gate cannot be implemented in Clifford logic alone (Gottesman-Knill theorem). The canonical fault-tolerant decomposition uses **7 T-gates** and **6 CNOTs**:

```
q0 (c1): ───────────────●─────────────────────●─────────●────────
                        │                     │         │        
q1 (c2): ───────●───────┼─────────────●───────┼─────────⊕───T†───
                │       │             │       │         │        
q2 (tgt): ──H───⊕───T†──⊕───T───⊕───T†──⊕───T───H───────────────
                                │       │                        
```

```python
from zuntenium import QuantumCircuit, StatevectorSimulator

def custom_toffoli(c1: int, c2: int, target: int) -> QuantumCircuit:
    """7-T gate canonical Clifford+T synthesis of Toffoli."""
    qc = QuantumCircuit(3, name="toffoli_decomp")
    qc.h(target)
    qc.cx(c2, target)
    qc.tdg(target) if hasattr(qc, 'tdg') else qc.rz(-np.pi/4, target)
    qc.cx(c1, target)
    qc.t(target)
    qc.cx(c2, target)
    qc.tdg(target) if hasattr(qc, 'tdg') else qc.rz(-np.pi/4, target)
    qc.cx(c1, target)
    qc.t(target)
    qc.h(target)
    # Phase fixup on controls
    qc.t(c2)
    qc.cx(c1, c2)
    qc.tdg(c2) if hasattr(qc, 'tdg') else qc.rz(-np.pi/4, c2)
    qc.t(c1)
    qc.cx(c1, c2)
    return qc
```

---

## 3. Boolean Oracles & Phase Kickback Mechanics

To evaluate an arbitrary function $f(x)$ on a quantum superposition $\sum_x \alpha_x |x\rangle$, we embed $f$ into an $(n+m)$-qubit unitary $U_f$.

### 3.1 The Standard Bit-Flip Oracle
$$U_f |x\rangle |y\rangle = |x\rangle |y \oplus f(x)\rangle$$
- $|x\rangle \in \mathbb{C}^{2^n}$: input register (data).
- $|y\rangle \in \mathbb{C}^{2^m}$: target register (initialized to $|0\rangle$).
- If $y=0$, the output is $|x\rangle |f(x)\rangle$.
- Unitarity is preserved because for any state, $(y \oplus f(x)) \oplus f(x) = y$, meaning $U_f^\dagger = U_f$ (self-inverse).

### 3.2 The Phase Kickback Transformation
If the target qubit is prepared in the transversal eigenstate $|-\rangle = \frac{|0\rangle - |1\rangle}{\sqrt{2}}$:
$$U_f |x\rangle |-\rangle = U_f |x\rangle \frac{|0\rangle - |1\rangle}{\sqrt{2}} = \frac{|x\rangle |f(x)\rangle - |x\rangle |1 \oplus f(x)\rangle}{\sqrt{2}}$$
- When $f(x) = 0$: $\frac{|x\rangle|0\rangle - |x\rangle|1\rangle}{\sqrt{2}} = +1 \cdot |x\rangle |-\rangle$.
- When $f(x) = 1$: $\frac{|x\rangle|1\rangle - |x\rangle|0\rangle}{\sqrt{2}} = -1 \cdot |x\rangle |-\rangle$.

Combining both cases:
$$U_f |x\rangle |-\rangle = (-1)^{f(x)} |x\rangle |-\rangle$$
The evaluation of the arithmetic function $f(x)$ is **kicked back** entirely as an eigenvalue phase $(-1)^{f(x)}$ in front of $|x\rangle$, leaving the target qubit $|-\rangle$ disentangled and unperturbed.

---

## 4. Quantum Ripple-Carry Adders: The Cuccaro (CDKM) Architecture

Adding two $n$-bit integers $A = \sum a_i 2^i$ and $B = \sum b_i 2^i$ is the fundamental building block of quantum cryptography and simulation.

### 4.1 1-Bit Full Adder Equations
Let $a, b$ be data bits and $c_{in}$ be the carry-in bit:
$$\text{Sum: } s = a \oplus b \oplus c_{in}$$
$$\text{Carry-out: } c_{out} = (a \cdot b) \oplus (a \cdot c_{in}) \oplus (b \cdot c_{in}) = (a \cdot b) \oplus ((a \oplus b) \cdot c_{in})$$

In reversible logic, we cannot overwrite $a$ or $b$ destructively. The **CDKM (Cuccaro et al., 2004)** adder computes the sum in-place into the $B$ register using two elementary gate gadgets: `MAJ` (Majority) and `UMA` (UnMajority and Add).

```
MAJ Gadget (computes carry):
c_in ────●───────
         │       
b    ────⊕───●───
             │   
a    ────────⊕───

UMA Gadget (computes sum and uncomputes carry):
c_in ────●───────
         │       
b    ────┼───●───
         │   │   
a    ────⊕───⊕───
```

### 4.2 Executable CDKM Ripple-Carry Adder in QuFlow

```python
import numpy as np
from zuntenium import QuantumCircuit, StatevectorSimulator

def maj(qc: QuantumCircuit, cin: int, b: int, a: int) -> None:
    """Majority gate: computes carry into 'a' in-place."""
    qc.cx(a, b)
    qc.cx(a, cin)
    qc.ccx(cin, b, a)

def uma(qc: QuantumCircuit, cin: int, b: int, a: int) -> None:
    """UnMajority and Add gate: restores carry and writes sum to 'b'."""
    qc.ccx(cin, b, a)
    qc.cx(a, cin)
    qc.cx(cin, b)

def build_cuccaro_adder_2bit(a_val: int, b_val: int) -> QuantumCircuit:
    """
    Adds 2-bit number A to 2-bit number B in-place: B ← (A + B) mod 4.
    Register layout:
      q0: carry_in (ancilla = 0)
      q1: a0, q2: a1
      q3: b0, q4: b1
      q5: carry_out
    """
    qc = QuantumCircuit(6, name="cdkm_adder_2bit")
    
    # Encode inputs A into q1,q2 and B into q3,q4
    if a_val & 1: qc.x(1)
    if (a_val >> 1) & 1: qc.x(2)
    if b_val & 1: qc.x(3)
    if (b_val >> 1) & 1: qc.x(4)

    # Forward carry ripple (MAJ)
    maj(qc, cin=0, b=3, a=1)
    maj(qc, cin=1, b=4, a=2)
    
    # Highest carry
    qc.cx(2, 5)

    # Backward sum & uncompute (UMA)
    uma(qc, cin=1, b=4, a=2)
    uma(qc, cin=0, b=3, a=1)

    qc.measure_all()
    return qc

# Verification: 2 + 1 = 3
qc = build_cuccaro_adder_2bit(a_val=2, b_val=1)
res = StatevectorSimulator().run(qc, shots=100)
print("Adder 2+1 result bitstring (MSB->LSB):", res.most_probable)
```

---

## 5. Draper QFT Adder in the Phase Domain

In 2000, Thomas Draper discovered that addition can be performed entirely in the **Fourier phase basis** without any carry propagation wires.

### 5.1 Mathematical Principle
Under the Quantum Fourier Transform, a computational state $|b\rangle = |b_{n-1} \dots b_0\rangle$ is mapped to phase rotations:
$$\text{QFT}|b\rangle = \frac{1}{\sqrt{2^n}} \bigotimes_{k=0}^{n-1} \left(|0\rangle + e^{2\pi i (b / 2^{k+1})} |1\rangle\right)$$

To add an integer $a$ to $|b\rangle$:
$$\text{QFT}|b + a\rangle = \frac{1}{\sqrt{2^n}} \bigotimes_{k=0}^{n-1} \left(|0\rangle + e^{2\pi i ((b+a) / 2^{k+1})} |1\rangle\right) = \bigotimes_{k=0}^{n-1} R_z\left(\frac{2\pi a}{2^{k+1}}\right) \left[ \text{QFT}|b\rangle_k \right]$$

Thus, addition reduces to:
1. Apply $\text{QFT}$ to register $B$.
2. Apply controlled phase rotations $R_k = \begin{pmatrix} 1 & 0 \\ 0 & e^{2\pi i / 2^k} \end{pmatrix}$ conditioned on register $A$.
3. Apply $\text{QFT}^\dagger$ to recover $|a + b\rangle$.

**Complexity Advantage**: Requires **zero ancilla qubits** ($\text{ancillae} = 0$), compared to $O(n)$ ancillae in ripple-carry adders.

---

## 6. Reversible Modular Exponentiation & Uncomputation

### 6.1 Bennett's Uncomputation Principle
When intermediate scratch qubits $|g(x)\rangle$ are created during arithmetic:
$$|x\rangle |0\rangle |0\rangle \xrightarrow{\text{compute}} |x\rangle |f(x)\rangle |g(x)\rangle$$
If $|g(x)\rangle$ is left entangled, measuring or tracing it out collapses superpositions, destroying algorithm interference!
**Bennett's Solution**:
1. Compute: $|x\rangle |0\rangle |0\rangle \to |x\rangle |0\rangle |g(x)\rangle$
2. Copy result to target via CNOT: $\to |x\rangle |f(x)\rangle |g(x)\rangle$
3. Uncompute scratch: apply $U_{\text{compute}}^\dagger$ to erase $|g(x)\rangle \to |x\rangle |f(x)\rangle |0\rangle$

Scratch qubits return cleanly to $|0\rangle$, ready for reuse.

---

## 7. Capstone & Verified Architecture Specifications

### Verified QuFlow SDK Architecture Specifications

| # | Architecture Feature | Verified Specification | SDK Implementation Detail |
|---|---|---|---|
| **V-1** | Toffoli Decomposition | **Supported** | `qc.ccx(c1, c2, t)` decomposes automatically into 7 T-gates via compiler synthesis passes. |
| **V-2** | Reversible Inversion | **Supported** | `qc.inverse()` computes exact unitary conjugate transpose $U^\dagger$ for clean uncomputation. |
| **V-3** | Parametric Phase Rotations | **Supported** | `qc.rz(theta, q)` and `qc.u1(lam, q)` enable precise Draper QFT arithmetic. |

### Next Course
➡ **ZQL-04** — *Fundamental Quantum Algorithms (QFT, QPE, Grover & Shor)*  
Directly applies the modular arithmetic, phase kickback, and QFT foundations established in this course.

---

## 8. Symbol Table [→ SYMBOL_TABLE §4]

This section explicitly defines every symbol used in ZQL-03. The master table is at [Docs/_concepts/SYMBOL_TABLE.md](../_concepts/SYMBOL_TABLE.md).

| Symbol | Name | Domain | Units | Meaning |
|:---|:---|:---|:---|:---|
| $n$ | Register width | $\mathbb{Z}_{>0}$ | — | Number of bits/qubits in integer register |
| $a, b$ | Integer operands | $\{0, 1, \ldots, 2^n - 1\}$ | — | Inputs to adder |
| $a_k, b_k$ | $k$-th bit of $a$ or $b$ | $\{0, 1\}$ | — | $a = \sum_{k=0}^{n-1} a_k 2^k$ |
| $c_{\text{in}}, c_{\text{out}}$ | Carry bits | $\{0, 1\}$ | — | Carry propagation signal |
| $s$ | Sum bit | $\{0, 1\}$ | — | $s = a \oplus b \oplus c_{\text{in}}$ |
| $U_f$ | Oracle unitary | $\text{U}(2^{n+m})$ | — | $U_f\|x\rangle\|y\rangle = \|x\rangle\|y \oplus f(x)\rangle$ |
| $f(x)$ | Boolean function | $\{0,1\}^n \to \{0,1\}^m$ | — | Arbitrary classical function |
| $k_B$ | Boltzmann constant | $\mathbb{R}_{>0}$ | J/K | $k_B \approx 1.381 \times 10^{-23}$ J/K |
| $T$ | Temperature | $\mathbb{R}_{>0}$ | K | Thermodynamic temperature |
| $\Delta Q$ | Heat dissipation per bit erasure | $\mathbb{R}_{>0}$ | J | Landauer bound: $\Delta Q \geq k_B T \ln 2$ |
| $\Delta S$ | Entropy change per bit erasure | $\mathbb{R}_{>0}$ | J/K | $\Delta S \geq k_B \ln 2$ |
| $\omega_N$ | Primitive $N$-th root of unity | $\mathbb{C}$, $|\omega|=1$ | — | $\omega_N = e^{2\pi i / N}$; used in Draper adder |
| $R_k$ | Phase rotation gate | $\text{U}(2)$ | — | $R_k = \text{diag}(1, e^{2\pi i / 2^k})$; Draper phase shift |

---

## 9. Derivation: Landauer's Thermodynamic Bound

**[C-026]** (D3: every formula derived from first principles)

**Setup.** A classical 1-bit memory is in state $\{0, 1\}$ with probabilities $(p_0, p_1)$. The Shannon entropy of this distribution is:
$$H = -p_0 \log_2 p_0 - p_1 \log_2 p_1 \quad [\text{bits}]$$

When the bit is in a **known** state (e.g., 1), $H = 0$. When we **erase** it to 0 regardless of its value, we transition from $H > 0$ to $H = 0$, losing $\Delta H$ bits of information.

**Second Law of Thermodynamics (Clausius inequality).** Any process that reduces the entropy of a system must transfer at least that entropy to the environment as heat:
$$\Delta S_{\text{env}} \geq k_B \ln 2 \cdot \Delta H_{\text{system}} \quad [\text{J/K}]$$

For erasing one fully unknown bit ($\Delta H = 1$ bit = $\ln 2$ nats):
$$\Delta S_{\text{env}} \geq k_B \ln 2$$

The environment absorbs this entropy as heat at temperature $T$:
$$\boxed{\Delta Q = T \cdot \Delta S_{\text{env}} \geq k_B T \ln 2}$$

**Numerical check at $T = 300$ K:**
$$\Delta Q_{\min} = (1.380649 \times 10^{-23}\ \text{J/K}) \cdot (300\ \text{K}) \cdot \ln 2 \approx 2.869 \times 10^{-21}\ \text{J} \approx 0.0179\ \text{eV}$$

**Validity assumptions:** (a) system and environment in thermal equilibrium; (b) process quasi-static (slow compared to thermal relaxation time $\tau_{\text{rel}}$); (c) environment is a perfect heat bath with no memory. Modern CMOS transistors at $T = 300$ K dissipate approximately $10^{-17}$ J per switching event — roughly $10^4\times$ above the Landauer limit — so practical circuits are far from thermodynamic optimal.

**Quantum implication.** Reversible quantum gates (CNOT, Toffoli) are bijective; they perform zero information erasure, so $\Delta Q = 0$ in principle. The Landauer limit is not violated.

**Independent check (plain Python):**
```python
import math
kB = 1.380649e-23  # J/K
T_room = 300.0     # K
T_liqN2 = 77.0     # K
landauer_room = kB * T_room * math.log(2)
landauer_N2   = kB * T_liqN2 * math.log(2)
assert abs(landauer_room - 2.869e-21) < 1e-23, f"Room-T Landauer mismatch: {landauer_room:.4e}"
assert abs(landauer_N2 - 7.38e-22)   < 1e-24, f"77K Landauer mismatch: {landauer_N2:.4e}"
print(f"Landauer limit at 300 K: {landauer_room:.4e} J = {landauer_room / 1.602e-19 * 1000:.4f} meV")
print(f"Landauer limit at  77 K: {landauer_N2:.4e} J = {landauer_N2 / 1.602e-19 * 1000:.4f} meV")
```

---

## 10. Derivation: Toffoli from CNOT — T-Count Proof

**[C-028, C-032]** (D3: derivation with justification and step-by-step gate accounting)

A Toffoli (CCX) gate cannot be expressed using only Clifford gates ($\{H, S, \text{CNOT}\}$). Proof by Gottesman-Knill: Clifford circuits map stabilizer states to stabilizer states, simulable classically in $O(n^2)$ time and space. The Toffoli computes AND, which is NP-complete under classical reductions, so it cannot be Clifford-only.

**Minimum T-count theorem (Selinger 2013, DOI: 10.1103/PhysRevA.87.042302):** Any implementation of Toffoli using $\{H, S, T, \text{CNOT}\}$ requires at least **7 T-gates** and cannot be done with 6.

**Step-by-step gate list** (7 T-gates counted explicitly):

| Step | Gate | Qubit | Running T-count |
|:---:|:---|:---|:---:|
| 1 | H | target | 0 |
| 2 | CNOT | c2 → target | 0 |
| 3 | T† | target | 1 |
| 4 | CNOT | c1 → target | 1 |
| 5 | T | target | 2 |
| 6 | CNOT | c2 → target | 2 |
| 7 | T† | target | 3 |
| 8 | CNOT | c1 → target | 3 |
| 9 | T | target | 4 |
| 10 | H | target | 4 |
| 11 | T | c1 | 5 |
| 12 | T | c2 | 6 |
| 13 | CNOT | c1 → c2 | 6 |
| 14 | T† | c2 | 7 |
| 15 | CNOT | c1 → c2 | 7 |

Total: **7 T-gates, 6 CNOTs, 2 Hadamards.** Proven optimal.

**Why T-count is the fault-tolerant cost metric.** In surface-code-protected fault-tolerant computation, Clifford gates are transversal (zero logical overhead). Each logical T-gate requires magic state distillation using the 15-to-1 protocol (Bravyi & Kitaev 2005, DOI: 10.1103/PhysRevA.71.022316), consuming approximately 100–1000 physical qubits per logical T-gate depending on distance $d$. The T-count of modular exponentiation in Shor's algorithm is $O(n^3)$; minimizing T-count is therefore the primary target of quantum arithmetic optimization research.

**Independent check (verify Toffoli truth table):**
```python
import numpy as np

# Build 3-qubit Toffoli matrix by composing CNOT and T gates
I2 = np.eye(2, dtype=complex)
X  = np.array([[0,1],[1,0]], dtype=complex)
T  = np.diag([1, np.exp(1j*np.pi/4)])
Td = np.diag([1, np.exp(-1j*np.pi/4)])   # T-dagger
H  = np.array([[1,1],[1,-1]], dtype=complex) / np.sqrt(2)

def cnot_on(n, ctrl, tgt):
    """CNOT gate on n qubits with given control and target indices."""
    dim = 2**n
    mat = np.zeros((dim, dim), dtype=complex)
    for s in range(dim):
        bits = [(s >> k) & 1 for k in range(n)]
        t_bits = bits.copy()
        if bits[ctrl] == 1:
            t_bits[tgt] ^= 1
        t = sum(t_bits[k] << k for k in range(n))
        mat[t, s] = 1
    return mat

def single_qubit_on(gate, n, qubit):
    """Embed single-qubit gate on given qubit of n-qubit system."""
    ops = [I2]*n
    ops[qubit] = gate
    result = ops[0]
    for m in ops[1:]:
        result = np.kron(result, m)
    return result

n = 3
# Build Toffoli from 7-T decomposition (c1=0, c2=1, t=2)
circuit = (single_qubit_on(H, n, 2) @
           cnot_on(n, 1, 2) @
           single_qubit_on(Td, n, 2) @
           cnot_on(n, 0, 2) @
           single_qubit_on(T, n, 2) @
           cnot_on(n, 1, 2) @
           single_qubit_on(Td, n, 2) @
           cnot_on(n, 0, 2) @
           single_qubit_on(T, n, 2) @
           single_qubit_on(H, n, 2) @
           single_qubit_on(T, n, 0) @
           single_qubit_on(T, n, 1) @
           cnot_on(n, 0, 1) @
           single_qubit_on(Td, n, 1) @
           cnot_on(n, 0, 1))

# Reference Toffoli matrix (LSB-0: qubit 0 = c1, qubit 1 = c2, qubit 2 = target)
tof_ref = np.eye(8, dtype=complex)
tof_ref[6:8, 6:8] = X  # Flips target when both controls are |1⟩

# Up to global phase
phase_diff = circuit[7,7] / tof_ref[7,7]
assert np.allclose(circuit, phase_diff * tof_ref, atol=1e-10), "Toffoli decomposition incorrect"
print("Toffoli 7-T decomposition verified against reference matrix. ✓")
```

---

## 11. Worked Examples

### 11.1 Example A — Minimal: 2-bit Addition $1 + 2 = 3$

**Input:** $a = 1$ (binary `01`), $b = 2$ (binary `10`). Expected: $b' = 3$ (binary `11`).

**Register layout (LSB-0):** $q_0$: carry_in=0 (ancilla), $q_1 = a_0 = 1$, $q_2 = a_1 = 0$, $q_3 = b_0 = 0$, $q_4 = b_1 = 1$, $q_5$: carry_out=0 (ancilla).

**MAJ pass (carry forward):**
- MAJ($q_0=0, q_3=0, q_1=1$): majority$\{0,0,1\} = 0$; $q_1 \leftarrow 0$.
- MAJ($q_1=0, q_4=1, q_2=0$): majority$\{0,1,0\} = 0$; $q_2 \leftarrow 0$.

**Highest carry:** CNOT($q_2=0, q_5$): $q_5 \leftarrow 0$. No overflow.

**UMA pass (sum and uncompute):**
- UMA: $b_1 \oplus c_1 = 1 \oplus 0 = 1 \to q_4$.
- UMA: $b_0 \oplus c_0 \oplus a_0 = 0 \oplus 0 \oplus 1 = 1 \to q_3$.

**Output:** $q_3 = 1, q_4 = 1 \Rightarrow b' = 3$. ✓

### 11.2 Example B — Typical: 4-bit Addition $5 + 9 = 14$

$a = 5 = (0101)_2$, $b = 9 = (1001)_2$. Carry chain (LSB to MSB):

| Bit $k$ | $a_k$ | $b_k$ | $c_k$ | $s_k = a_k \oplus b_k \oplus c_k$ | $c_{k+1}$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 2 | 1 | 0 | 0 | 1 | 0 |
| 3 | 0 | 1 | 0 | 1 | 0 |

Result: $(s_3 s_2 s_1 s_0)_2 = (1110)_2 = 14$. carry_out = 0. ✓

**Independent check:**
```python
def ripple_carry_add(a: int, b: int, n_bits: int) -> tuple:
    """Plain-Python ripple-carry adder — independent of SDK [C-029]."""
    carry = 0
    result = 0
    for k in range(n_bits):
        a_k = (a >> k) & 1
        b_k = (b >> k) & 1
        s_k = a_k ^ b_k ^ carry
        carry = (a_k & b_k) | ((a_k ^ b_k) & carry)
        result |= s_k << k
    return result, carry

s, c = ripple_carry_add(5, 9, 4)
assert s == 14 and c == 0, f"Expected (14, 0), got ({s}, {c})"
print(f"5 + 9 = {s}, carry_out = {c}")  # 5 + 9 = 14, carry_out = 0
```

### 11.3 Example C — Edge Case: 4-bit Overflow $15 + 1 = 16 \pmod{16} = 0$

$a = 15 = (1111)_2$, $b = 1 = (0001)_2$. True sum $= 16$, which exceeds 4-bit capacity.

| Bit $k$ | $a_k$ | $b_k$ | $c_k$ | $s_k$ | $c_{k+1}$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 | 0 | 1 |
| 2 | 1 | 0 | 1 | 0 | 1 |
| 3 | 1 | 0 | 1 | 0 | 1 |

4-bit result = $(0000)_2 = 0$. carry_out = 1 (overflow signal).

```python
s, c = ripple_carry_add(15, 1, 4)
assert s == 0 and c == 1, f"Overflow check failed: got ({s}, {c})"
print(f"15 + 1 (4-bit) = {s}, carry_out = {c}")  # 0 with carry = 1
# The carry_out qubit MUST be allocated and checked to detect overflow.
```

---

## 12. Edge Cases and Failure Modes

**[C-026, C-027, C-028, C-029]** (D3: edge cases included for all formulas)

### 12.1 Ancilla Qubit Pollution (Uncomputation Skipped)

**Failure:** An adder creates intermediate carry qubits $|g(x)\rangle$ and the programmer forgets to uncompute.

```
State after forward pass: |x⟩ |f(x)⟩ |g(x)⟩  ← carry qubit still entangled
```

If $|g(x)\rangle$ remains entangled with the input, any interference in later circuit stages is **destroyed**: tracing out $|g(x)\rangle$ collapses the input register.

**Detection:** Apply compute then $U^{\dagger}$; measure ancilla qubits. Any result $\neq |0\rangle$ on ancilla indicates uncomputation is incomplete.

**Rule:** Always pair every `compute` block with a matching `inverse()` block before the ancilla qubits are reused.

### 12.2 Overflow Without Carry Qubit (Silent Data Corruption)

Adding two $n$-bit numbers each near $2^n - 1$ without a carry_out qubit produces a silently wrapped result. The register shows the wrong answer with no error indication.

**Rule:** Allocate $n+1$ qubits for the sum, or explicitly check carry_out after every addition.

### 12.3 Phase Kickback Failure: Target Initialized to $|0\rangle$ Instead of $|-\rangle$

Phase kickback requires the target qubit to be $|-\rangle = H|1\rangle$. If initialized to $|0\rangle$:
$$U_f |x\rangle |0\rangle = |x\rangle |f(x)\rangle \quad (\text{bit-flip mode — no phase kickback})$$

No phase is imprinted on $|x\rangle$; Grover and Deutsch-Jozsa algorithms fail **silently**.

**Detection:** Assert that the target qubit register is disentangled from the data register after the oracle call, using `qc.measure()` on the target alone and checking its probability distribution.

### 12.4 Degenerate Input: $a = 0$ (Additive Identity Test)

For any correct adder, $a=0$ should leave $b$ unchanged. All MAJ gadgets with $a_k=0$ propagate carry $c_k$ unchanged; all UMA gadgets recover $b_k$ correctly. Output equals input $b$:

```python
for b_test in range(16):  # 4-bit register
    s, c = ripple_carry_add(0, b_test, 4)
    assert s == b_test and c == 0, f"Identity failed for b={b_test}"
print("Additive identity a=0 verified for all 4-bit inputs. ✓")
```

---

## 13. Common Misconceptions

**[C-002, C-027]** (D9: misconceptions explicitly addressed)

### Misconception 1: "Quantum Parallelism Gives Exponential Speedup"

> **Incorrect claim:** "A quantum computer evaluates $f$ on all $2^n$ inputs simultaneously, so it is $2^n$ times faster than a classical computer."

**What is actually true:** A quantum computer can prepare a superposition and apply $U_f$ once, creating:
$$U_f \frac{1}{\sqrt{2^n}} \sum_x |x\rangle |0\rangle = \frac{1}{\sqrt{2^n}} \sum_x |x\rangle |f(x)\rangle$$

This superposition contains all $f(x)$ values as amplitudes. However, **measuring** collapses it to a single outcome $|x_0\rangle |f(x_0)\rangle$ with Born-rule probability $1/2^n$ each — no better than random sampling classically.

**Actual source of quantum advantage:** Algorithms like Grover exploit *interference* — constructing the circuit so that amplitudes for the desired answer constructively interfere and amplitudes for wrong answers destructively cancel. This requires carefully engineered phase patterns, not raw parallelism.

**Analogy with limits:** Superposition is like a musical chord; measurement is like hearing one note (randomly selected by quantum randomness). Advantage comes from tuning the chord so that the desired note dominates before measurement.

### Misconception 2: "Toffoli Gate Alone is Universal for Quantum Computing"

> **Incorrect claim:** "Toffoli gates are sufficient for any quantum algorithm."

**What is true:** Toffoli + NOT is universal for *classical reversible* computation. But Toffoli cannot generate quantum superposition or the complex phase relationships required for quantum interference. It is a Clifford-class gate up to global phase; Clifford circuits can be simulated classically in polynomial time (Gottesman-Knill).

**Correct statement:** $\{H, T, \text{CNOT}\}$ is a universal gate set for quantum computation (Boykin et al. 2000, DOI: 10.1109/SFCS.1999.814583). The Hadamard gate is what creates superposition; the T-gate provides the non-Clifford phase rotation that enables quantum advantage.

### Misconception 3: "Reversibility Means Quantum Computers Avoid All Computation Costs"

> **Incorrect claim:** "Because quantum computers reverse computations freely, they avoid computational overhead."

**What is true:** Reversibility means zero thermodynamic dissipation in principle, but it does not reduce gate count. Bennett's uncomputation adds an exact copy of the forward circuit as $U^\dagger$, doubling gate count. Shor's modular exponentiation requires $O(n^3)$ T-gates — large, but polynomial. Reversibility is a *constraint*, not a free resource.

---

## 14. Honest Limits

(D1, D8: implementation status and known limitations)

| Limitation | Tag | Detail |
|:---|:---:|:---|
| Toffoli decomposition | `[IMPLEMENTED]` | `qc.ccx()` decomposes to 7 T-gates via compiler pass in `zuntenium` v0.2.0. |
| Multi-bit modular exponentiation | `[CONCEPT]` | Full Shor modular exponentiation ($O(n^3)$ T-gates) is not built into the SDK; must be constructed gate-by-gate. Practical for $n \leq 10$ on simulators. |
| Fault-tolerant T-gate cost | `[CONCEPT]` | Each logical T-gate in surface-code computation requires magic state distillation (~100–1000 physical qubits per logical T). This course covers the logical level only. |
| Approximate QFT truncation | `[WORKAROUND]` | Draper adder uses full QFT. Approximate QFT (drop rotations $R_k$ for $k > m$) requires explicit implementation — not built into SDK by default. Precision loss: $O(n \cdot 2^{-m})$ in phase. |
| Landauer limit verification | `[CONCEPT]` | No SDK support for thermal noise simulation at the thermodynamic level. Landauer's principle is a theoretical bound, not an SDK feature. |

---

## 15. Connections and Further Reading

**Prerequisites used:** ZQL-01 §3 (unitary matrices, eigenvalues), ZQL-02B §4 (data structures for circuit representation).

**Later uses:**
- **ZQL-04**: QFT circuit and QPE phase estimation build directly on the Draper adder phase-domain arithmetic (§5 of this course).
- **ZQL-09**: Shor's factoring algorithm requires modular exponentiation constructed from reversible arithmetic (§6 of this course).
- **ZQL-19**: Fault-tolerant arithmetic requires T-count minimization in surface-code context (§10, T-count proof, applies directly).

**Concept cards used:** [C-026] Landauer's Principle, [C-027] Reversible Computation, [C-028] Toffoli Gate, [C-029] Cuccaro Ripple-Carry Adder, [C-030] Draper QFT Adder, [C-031] Uncomputation, [C-032] T-Count.

**Exercises:**
1. *(Easy)* Compute the Landauer heat dissipation for erasing 1,024 bits at $T = 77$ K (liquid nitrogen). Express in nJ. Verify with the plain-Python check in §9.
2. *(Medium)* Implement a 3-bit ripple-carry adder using MAJ/UMA gadgets in `zuntenium`. Verify $7 + 5 = 12$ using `StatevectorSimulator`. Check the carry_out qubit for overflow on input $7 + 7 = 14$.
3. *(Hard)* Implement the Draper QFT adder for 4 qubits. Apply it to add $6 + 3 = 9$. Compare output fidelity (using plain-NumPy QFT in §10) against the CDKM ripple-carry adder on the same input. Count the T-gates for each approach.

**Solution (Exercise 1):**
$\Delta Q_{\min} = k_B \cdot 77 \cdot \ln 2 = (1.381 \times 10^{-23}) \cdot 77 \cdot 0.6931 \approx 7.38 \times 10^{-22}$ J per bit.
For 1,024 bits: $\Delta Q_{1024} = 1024 \times 7.38 \times 10^{-22} \approx 7.56 \times 10^{-19}$ J $= 7.56 \times 10^{-10}$ nJ.
