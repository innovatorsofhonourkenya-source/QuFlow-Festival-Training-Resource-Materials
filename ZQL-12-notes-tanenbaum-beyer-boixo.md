# ZQL-12 Step 1 Notes — Tanenbaum (Distributed) + Beyer SRE + Boixo (Benchmarking)

---

# A. Tanenbaum & van Steen — *Distributed Systems: Principles & Paradigms* (2e)

## Orchestration Patterns for Quantum Backends

### Load Balancing
- Round-robin: distribute jobs across backends evenly.
- Weighted: use backend with highest fidelity/availability.
- **[SDK]** `MHOS` (Multi-Hardware Orchestration System): routes quantum jobs to optimal backend.

### Fault Tolerance Patterns
- **RACING** (speculative execution): submit to N backends simultaneously, return first success.
  - Cost: N× resources, but latency = min(N backends).
  - Use when: time-critical, backends often queued.
- **FAILOVER**: submit to primary, retry on secondary if primary fails.
  - Cost: potentially 2× latency.
  - Use when: conserving resources.
- **Checkpointing**: save intermediate variational state → resume if node fails.

### Two-Phase Commit (2PC) for Job Submission
```
Phase 1 (prepare): submit job, backend returns job_id or REJECT.
Phase 2 (commit):  if all acks → execute; if any REJECT → abort.
```
**[SDK]** `ionq_adapter.py` uses `JobContext` with deadline tracking — similar to distributed transaction.

### CAP Theorem (applied to QPU scheduler)
- **Consistency**: all nodes agree on current job state.
- **Availability**: always respond to job status queries.
- **Partition tolerance**: works even if QPU comms drop.
- Real QPU scheduler: AP (available + partition tolerant) — can't require strong consistency across cloud providers.

---

# B. Beyer et al. — *Site Reliability Engineering* (Google, O'Reilly, free online)

## SLIs and SLOs for Quantum Jobs

### Key SLIs (Service Level Indicators)
| SLI | Definition | Measurement |
|---|---|---|
| Job success rate | % jobs that return valid result | (successful / total) |
| P99 job latency | 99th percentile end-to-end time | histogram |
| Queue depth | Number of jobs waiting | gauge |
| QPU utilisation | Fraction of time QPU running | counter |
| QBER (for QKD) | Measured bit error rate | per-run |

### SLOs for Zuntenium Platform
- 99.5% job success rate (30-day window).
- P99 compile latency < 2s for circuits up to 20 qubits.
- P99 QPU result latency < 30s for IBM backends.

### Circuit Breaker Pattern
```
States: CLOSED → (failures > threshold) → OPEN → (cool-down) → HALF-OPEN → (probe) → CLOSED
CLOSED: requests pass through normally
OPEN:   immediately return error (fail fast), no QPU calls
HALF-OPEN: allow one probe request → if OK: CLOSED; if error: OPEN
```
**[SDK]** `T7_CHAOS_SECURITY_OBS.md` implements circuit breaker for QPU backend health.

### Retry Policy
- Max retries: 3 for transient errors (network timeout, backend busy).
- Exponential backoff: base 1s, multiplier 2, jitter ±20%.
- Do NOT retry: circuit too large, authentication error, QPU calibration down.

### Health Probes for QPU Backends
- **Liveness**: can we reach the backend API? (HTTP 200 on health endpoint)
- **Readiness**: is the QPU calibrated and accepting jobs? (backend status API)
- **Canary circuit**: submit a known Bell circuit → verify result correctness.

---

# C. Boixo et al. — *Characterizing Quantum Supremacy in Near-Term Devices* (Nature Physics, 2018)

## Randomized Benchmarking Parameters

### Random Circuit Sampling (RCS)
- Generate random circuits of n qubits, m cycles.
- Measure output probability distribution P_device.
- Ideal distribution: approximately Porter-Thomas (uniform on exponentially many outcomes).

### Cross-Entropy Benchmarking (XEB)
```
F_XEB = 2^n · ⟨P_ideal(x)⟩_x_sampled - 1

where P_ideal(x) = |⟨x|U|0ⁿ⟩|² (simulator predicted probability)
      ⟨...⟩_x_sampled = average over device-sampled bitstrings x
```

- F_XEB = 1 for perfect hardware, 0 for random noise, ≈ depolarising fidelity.

### Interpreting XEB
| F_XEB | Interpretation |
|---|---|
| 0.99+ | Near-perfect hardware |
| 0.8-0.99 | High fidelity NISQ |
| 0.3-0.8 | Moderate noise |
| < 0.3 | Severe noise / spoofing possible |

### Benchmarking vs VQE Accuracy
- XEB measures gate-level fidelity (short circuits).
- VQE accuracy requires longer coherent evolution → more sensitive to noise.
- A device with F_XEB=0.98 might give VQE errors of 5-10% for n=10, d=20 circuits.

### **[SDK]** `benchmarking.py`
- `RandomCircuitConfig` + `generate_random_circuit()` + `XEBEstimator.compute()`.
- `predict_fidelity_from_errors()` uses Pauli error model Eq.19.


---

## Seminal Citations Cross-Reference

| Ref | Citation | DOI / Identifier |
|---|---|---|
| **[SHOR]** | Peter W. Shor — *Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer* (SIAM J. Comput. 26(5), 1997) | [10.1137/S0097539795293172](https://doi.org/10.1137/S0097539795293172) |
| **[PERUZZO]** | Peruzzo et al. — *A variational eigenvalue solver on a photonic quantum processor* (Nat. Commun. 5, 2014) | [10.1038/ncomms5213](https://doi.org/10.1038/ncomms5213) |
| **[GROVER]** | Lov K. Grover — *A fast quantum mechanical algorithm for database search* (STOC 1996) | [10.1145/237814.237866](https://doi.org/10.1145/237814.237866) |
