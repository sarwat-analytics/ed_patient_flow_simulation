# ED Patient Flow Simulation

**Emergency Department Capacity Planning | Monte Carlo + Discrete-Event Simulation | Python + SimPy**

**Business Question:** How many patients can our Emergency Department handle before wait times become dangerously long — and what operational changes make the biggest difference?

---

## Project Overview

This project builds a complete ED patient flow simulation using two methods:
- **Monte Carlo Simulation** — models the realistic range of daily patient volume across 1,000 simulated days
- **Discrete-Event Simulation (SimPy)** — models individual patient journeys through triage and treatment, identifying where queues form and bottlenecks occur

---

## Key Findings

| Metric | Current Setup | Recommended (5B+2N) | Improvement |
|---|---|---|---|
| Avg triage wait | 7.4 min | 0.3 min | 97% ↓ |
| Avg bed wait | 131.9 min | 8.0 min | 94% ↓ |
| Avg total time in ED | 172.1 min | 42.3 min | 75% ↓ |
| Patients seen per day | 139 | 185 | 33% ↑ |

---

## Simulation Setup

### ED Parameters
| Parameter | Value |
|---|---|
| Average arrivals | 8 patients/hour |
| Triage time | 5 min avg (Exponential distribution) |
| Treatment time | 30 min avg (Exponential distribution) |
| Simulation duration | 24 hours |
| Monte Carlo runs | 1,000 simulated days |

### Interventions Tested
| Scenario | Avg Bed Wait | Avg Total Time |
|---|---|---|
| Current (1 Nurse, 3 Beds) | 131.9 min | 172.1 min |
| Option A (1 Nurse, 4 Beds) | 133.3 min ↑ | 179.8 min ↑ |
| Option B (1 Nurse, 5 Beds) | 28.7 min | 75.6 min |
| **Recommended (2 Nurses, 5 Beds)** | **8.0 min** | **42.3 min** |

---

## Surprising Finding

Adding 1 bed (Option A) made wait times **worse** — more capacity pushed more patients through triage, overwhelming the single nurse further. The system needed 2 additional beds AND 1 additional nurse to resolve both bottlenecks simultaneously.

---

## Project Structure

```
ed_patient_flow_simulation/
│
├── python/
│   └── ed_patient_flow_simulation.ipynb   # Full simulation notebook
│
└── outputs/
    ├── monte_carlo_patient_volume.png      # Daily volume distribution
    ├── intervention_comparison.png         # 3-scenario bar charts
    └── full_scenario_comparison.png        # Complete journey visualization
```

---

## Analytics Type

This project demonstrates **Prescriptive Analytics** — the highest level of the 4-type analytics framework. The simulation does not just predict what will happen — it identifies what to DO and proves it with data before any real-world change is made.

---

## Limitations

- **Synthetic parameters** — arrival rate (8/hour) and service times (5 and 30 min avg) are based on typical ED benchmarks, not real hospital records. A production model would use actual historical data.
- **Single-priority queue** — all patients treated equally regardless of severity. A real ED uses triage levels (critical, urgent, non-urgent) with separate queues.
- **No shift changes** — staff availability assumed constant across 24 hours. Real EDs have shift handovers that temporarily reduce capacity.
- **No patient diversions** — real EDs can divert ambulances when at capacity. This simulation does not model that.

---

## Tools

- **Python** — SimPy, NumPy, pandas, matplotlib, seaborn (Jupyter Notebook)
- **SimPy** — Discrete-Event Simulation engine
- **NumPy** — Monte Carlo random sampling (Poisson + Exponential distributions)
- **GitHub** — sarwat-analytics/ed_patient_flow_simulation

---

*Analyst: Sarwat Naz | August 2026 | Week 7 — Healthcare Analytics Learning Path*
