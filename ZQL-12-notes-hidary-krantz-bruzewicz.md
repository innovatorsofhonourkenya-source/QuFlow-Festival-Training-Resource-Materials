# ZQL-12 Step 1 Notes — Hidary (Multi-Cloud) + Krantz (Superconducting) + Bruzewicz (Trapped-Ion)

---

# A. Jack Hidary — *Quantum Computing: An Applied Approach* (Ch. IBM, IonQ, Multi-Cloud)

## IBM Quantum (IBM Q)
### Native Gate Set
- Single-qubit: Rz, SX (√X), X. All other gates decomposed to these.
- Two-qubit: CNOT (CX) — the entangling gate.
- Measurement: destructive Z-basis.
- **[SDK]** IBM transpiler decomposes all QuFlow gates to {Rz, SX, CX}.

### OpenQASM 2.0 / 3.0
- IBM's circuit description language — textual IR.
- Supported by ZQL-12 via `OpenQASMEmitter` (from `ir_bridge.py`).
- QASM3 adds: real-time classical compute, mid-circuit measurement, feedforward.

### Coupling Maps — Heavy Hex (IBM Eagle)
- IBM Eagle (127Q): heavy-hex topology — each qubit has 2-3 neighbours.
- Heavy-hex: reduces crosstalk vs fully-connected grid.
- SWAP overhead: ~3 SWAP gates per long-range connection.

### Backend Properties
```python
# Typical IBM backend calibration data:
{
  "qubit_T1": [100e-6, 120e-6, ...],    # seconds
  "qubit_T2": [80e-6,  90e-6, ...],     # seconds
  "gate_error": {
    "cx": {(0,1): 0.005, (1,2): 0.007},  # 2Q gate error rates
    "sx": {0: 0.0003, 1: 0.0004},         # 1Q gate error rates
  },
  "readout_error": [0.01, 0.02, ...],    # per qubit
}
```

## IonQ
### Native Gate Set
- All-to-all connectivity (no SWAP needed).
- Native gates: Rx, Ry, Rz (single-qubit), MS gate (Mølmer-Sørensen, two-qubit).
- MS gate = XX interaction = CX up to single-qubit rotations.

### IonQ Advantages
- Long coherence times: T₂ ~ 10 seconds (vs ~100 μs superconducting).
- Higher gate fidelity: ~99.5% 2Q gate (vs ~99% for best superconducting).
- Fewer qubits: current hardware ~25-30 trapped ions.

### IonQ API
- REST API at https://api.ionq.co/v0.3/jobs.
- **[SDK]** `ionq_adapter.py`: `IonQAdapter.submit(circuit)` → `JobContext`.
- Response includes `job_id`, `status`, `results`.

## Multi-Cloud Strategy
- **Provider abstraction**: single ZQL circuit → compile for any backend.
- **RACING**: submit to multiple backends simultaneously, take fastest result.
- **FAILOVER**: if primary fails, retry on secondary.
- **Cross-validation**: compare results across backends → detect backend errors.

---

# B. Krantz et al. — *Superconducting Qubits: Current State of Play* (Appl. Phys. Rev., 2019)

## Transmon Qubit Design
- Josephson junction-based qubit: nonlinear LC oscillator.
- Energy levels: E_n = (n + ½)ħω₀ − n(n-1)/2 · E_C.
- Qubit: two lowest energy levels |0⟩, |1⟩. Frequency: 4-8 GHz.
- Anharmonicity: E₁ − E₀ ≠ E₂ − E₁ → selectively drive |0⟩↔|1⟩.

## Gate Implementation
- **Rz**: virtual Z rotation — instantaneous phase shift in classical control software.
- **SX (X/2)**: physical microwave π/2 pulse at resonance frequency.
- **CX**: cross-resonance gate — drive qubit at neighbour's frequency.

## Error Sources
| Error type | Mechanism | Typical rate |
|---|---|---|
| Relaxation (T1) | qubit→environment energy decay | 10⁻³/gate |
| Dephasing (T2) | phase noise | 10⁻³/gate |
| Leakage | excitation to |2⟩ state | 10⁻⁴/gate |
| Crosstalk | ZZ coupling between neighbours | 0.1–1 kHz |
| Readout | measurement-induced |0⟩,|1⟩ confusion | 1–3% |

## Coupling Map Implications for ZQL
- Heavy-hex topology: max 3 neighbours per qubit.
- Long-range 2Q gate = multiple SWAPs (3 CX per SWAP).
- **[SDK]** `VF2PlacementPass` + `SABRERouterV2` needed for any backend with <full connectivity.

---

# C. Bruzewicz et al. — *Trapped-Ion Quantum Computing: Progress and Challenges* (Appl. Phys. Rev., 2019)

## Physical Implementation
- Ytterbium (Yb) or Barium (Ba) ions in Paul trap.
- Qubit encoding: hyperfine levels |↓⟩=|0⟩, |↑⟩=|1⟩ (MHz splitting).
- Laser or microwave control — laser achieves highest fidelity.

## Gate Set
- Single-qubit: Rx(θ), Ry(θ) via resonant laser pulses.
- Two-qubit: Mølmer-Sørensen (MS) gate via shared motional modes.
  - MS = exp(−iθ·X₁X₂/2) — maximally entangled at θ=π/2 → |Φ+⟩.
  - CX from MS: `CX = Rx(-π/2) · MS(π/2) · Rx(π/2)⊗Rx(π/2)`.

## All-to-All Connectivity
- All ions in same trap → any pair can interact via shared modes.
- No SWAP overhead — native arbitrary 2Q gate.
- **Scale**: up to ~25 qubits in a single trap (motional mode crowding).
- QCCD: quantum charge-coupled device — shuttle ions between zones.

## Decoherence
- T1: minutes to hours (hyperfine qubit, RF trap).
- T2: seconds to minutes (coherence limited by magnetic field noise).
- Gate time: ~1 μs (single), ~100-1000 μs (two-qubit via motional mode).
- **[SDK]** `ms_decomposition.py`: MS → CX decomposition for cross-backend compilation.


---

## Seminal Citations Cross-Reference

| Ref | Citation | DOI / Identifier |
|---|---|---|
| **[SHOR]** | Peter W. Shor — *Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer* (SIAM J. Comput. 26(5), 1997) | [10.1137/S0097539795293172](https://doi.org/10.1137/S0097539795293172) |
| **[SABRE]** | Li et al. — *Tackling the qubit mapping problem for NISQ-era quantum devices* (ASPLOS 2019) | [10.1145/3297858.3304023](https://doi.org/10.1145/3297858.3304023) |
| **[GROVER]** | Lov K. Grover — *A fast quantum mechanical algorithm for database search* (STOC 1996) | [10.1145/237814.237866](https://doi.org/10.1145/237814.237866) |
