# ZQL-14 Step 1 Notes — SDK Web App, Session Pooling & Config Management

---

### References
- **[ZNE]** Temme, Bravyi, & Gambetta — *Error Mitigation for Short-Depth Quantum Circuits* (PRL 119, 2017), [10.1103/PhysRevLett.119.180509](https://doi.org/10.1103/PhysRevLett.119.180509)
- **[SHOR]** Shor — *Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer* (SIAM J. Comput. 26(5), 1997), [10.1137/S0097539795293172](https://doi.org/10.1137/S0097539795293172)
- **[QCLOUD]** Cross et al. — *The IBM Quantum Experience and Qiskit* (IEEE Micro 42, 2022), [10.1109/MM.2021.3134983](https://doi.org/10.1109/MM.2021.3134983)

# A. Flask / FastAPI Integration for SDK Users

## Serving QuFlow Circuits over HTTP

SDK users often want a **REST API** that accepts circuit parameters and returns quantum results.

```python
# app.py — FastAPI wrapper around zuntenium SDK
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from zuntenium import QuantumCircuit, StatevectorSimulator

app = FastAPI(title="ZQL Live Platform", version="1.0.0")
backend = StatevectorSimulator()

class CircuitRequest(BaseModel):
    n_qubits: int
    shots: int = 4096
    params: list[float] = []

class CircuitResponse(BaseModel):
    counts: dict
    n_qubits: int
    shots: int

@app.post("/run/bell", response_model=CircuitResponse)
def run_bell(req: CircuitRequest):
    if req.n_qubits < 2:
        raise HTTPException(400, "Bell state requires at least 2 qubits")
    qc = QuantumCircuit(req.n_qubits)
    qc.h(0); qc.cx(0, 1); qc.measure_all()
    result = backend.run(qc, shots=req.shots)
    return CircuitResponse(counts=result.counts,
                            n_qubits=req.n_qubits, shots=req.shots)
```

---

# B. Session Pooling for Multi-User QPU Access

When multiple users submit jobs simultaneously, naive code creates one `StatevectorSimulator`
per request → memory explosion. Session pooling reuses backend instances.

```python
import threading
from queue import Queue

class SimulatorPool:
    """Thread-safe pool of StatevectorSimulator instances."""
    def __init__(self, size: int = 4):
        self._pool = Queue(maxsize=size)
        for _ in range(size):
            self._pool.put(StatevectorSimulator())

    def acquire(self, timeout=10.0):
        return self._pool.get(timeout=timeout)

    def release(self, sim):
        self._pool.put(sim)

    def run_circuit(self, qc, shots=1024):
        sim = self.acquire()
        try:
            return sim.run(qc, shots=shots)
        finally:
            self.release(sim)

# Global pool for the web app
POOL = SimulatorPool(size=4)
```

---

# C. Configuration Management for SDK Users

SDK users need to manage multiple environments (local sim, IBM staging, IonQ production).

```python
# config.py
import os
from dataclasses import dataclass

@dataclass
class ZQLConfig:
    backend: str              # "local", "ibm", "ionq"
    api_key: str              # from environment
    max_shots: int
    timeout_s: float
    enable_zne: bool
    zne_scales: list

    @classmethod
    def from_env(cls) -> "ZQLConfig":
        return cls(
            backend    = os.getenv("ZQL_BACKEND", "local"),
            api_key    = os.getenv("IONQ_API_KEY", ""),
            max_shots  = int(os.getenv("ZQL_MAX_SHOTS", "8192")),
            timeout_s  = float(os.getenv("ZQL_TIMEOUT", "30.0")),
            enable_zne = os.getenv("ZQL_ZNE", "false").lower() == "true",
            zne_scales = [1, 3, 5] if os.getenv("ZQL_ZNE") == "true" else [1],
        )

# .env.local
# ZQL_BACKEND=local   ZQL_MAX_SHOTS=4096  ZQL_ZNE=false

# .env.production
# ZQL_BACKEND=ionq    ZQL_MAX_SHOTS=1000  ZQL_ZNE=true  IONQ_API_KEY=sk-...
```
