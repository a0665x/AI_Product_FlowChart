# Product Development Flow & Roles/Responsibilities (R&R)

This repository provides a concise template to align **end-to-end product development** across hardware, firmware, software, app, cloud, QA, manufacturing, security/compliance, PM, and data/MLOps. The goal is to make **who-does-what-by-when** explicit through a clean **Sankey flow** and minimal reference docs.

---

## Phases

1. **EVT – Engineering Validation**
   - **Goal:** Feasibility & bring-up of key modules.
   - **Outputs:** Prototype, bring-up report, baseline perf/thermal/RF, initial test plan.
   - **Gate:** Critical functions feasible, risks mitigated.

2. **DVT – Design Validation**
   - **Goal:** Stability & integration at product level.
   - **Outputs:** System test (EMC/ESD/vibration/env), AI evaluation, app flows, stress report.
   - **Gate:** Stability KPIs met, coverage acceptable, zero blocking defects.

3. **PVT – Production Validation**
   - **Goal:** Process, fixtures, ATE, yield, version lock.
   - **Outputs:** Locked versions (FW/AI/App), fixtures/ATE docs, yield/cost, activation SOP.
   - **Gate:** Pilot run passed, repeatable & traceable process.

4. **OOB – Out-of-Box Experience**
   - **Goal:** Frictionless first-run, pairing, update.
   - **Outputs:** OOB script, UX recording/defects, FAQ, version consistency report.
   - **Gate:** New user passes first-run reliably; no critical issues.

5. **MP – Mass Production**
   - **Goal:** Stable quality & safe releases.
   - **Outputs:** Sampling/failure stats, OTA cadence, telemetry board, rollback drills.
   - **Gate:** Quality KPIs stable; upgrade/rollback under control.

---

## Functions & R&R (RACI)

- **RD-HW/EE/ME** – Hardware/mechanical/thermal/RF/power  
- **RD-FW** – Firmware/drivers/sensor fusion/control  
- **RD-SW** – Edge AI, navigation/planning, system glue  
- **App** – Mobile workflows, permissions, UX/first-run  
- **Cloud/SRE** – Fleet/task mgmt, deployment, monitoring, logs  
- **QA** – Strategy, environments, reports, gatekeeping  
- **MFG** – Process, fixtures/ATE, pilot runs, yield, quality  
- **PM** – Requirements, roadmap, risk/change mgmt, sign-off  
- **Data/MLOps** – Data loop, labeling policy, training/eval, releases  
- **Security/Compliance** – SDL, privacy, regulatory & certifications

**Typical RACI examples**

| Activity                 | R                 | A   | C                     | I         |
|-------------------------|-------------------|-----|-----------------------|-----------|
| HW prototype            | RD-HW             | PM  | RD-FW, QA             | App, Cloud |
| FW bring-up             | RD-FW             | PM  | RD-HW, QA             | App, Cloud |
| AI PoC / perf estimate  | RD-SW, Data       | PM  | QA, Cloud             | MFG       |
| System reliability (DVT)| QA                | PM  | RD-HW, RD-SW, RD-FW   | MFG, Cloud |
| Fixtures/ATE (PVT)      | MFG               | PM  | QA, RD-FW             | Cloud, App |
| OOB experience          | QA, App           | PM  | Cloud, RD-SW          | MFG       |

> Adjust RACI to your org; ensure a single **Accountable** owner per gate.

---

## AI & MLOps (generic)

- **Data sources:** field, simulation, edge uploads, cloud return  
- **Governance:** labeling consistency, dual review, long-tail capture, dataset versioning  
- **Metrics:** mAP/F1, MOTA/MOTP, latency/throughput, power, stability  
- **Deployment:** runtime baseline/compatibility, version matrix (FW/AI/App/Cloud), canary, rollback  
- **Monitoring:** FPS/latency, CPU/GPU/NPU, temperature, memory, crashes; privacy-preserving feedback

---

## Testing & Stress (generic)

- **Hardware/Env:** thermal/power, vibration/drop/fatigue, RF/comms, power integrity & protection, environmental
- **Software/System:** long-run stability, end-to-end latency/FPS, comms reliability, fail-safe, OTA consistency
- **AI/Algorithms:** accuracy & long-tail, performance & power, robustness & calibration drift, degraded modes, privacy/compliance

---

## Deliverables by Phase

| Phase | Deliverables | Gate |
|------|--------------|------|
| EVT  | Prototype, bring-up, baseline perf/thermal/RF, PoC, test plan | Feasibility & risk mitigation |
| DVT  | System test report, AI eval, app flows, stress report | Stability, coverage, zero blockers |
| PVT  | Locked versions, fixtures/ATE docs, yield/cost, activation SOP | Pilot pass, traceability |
| OOB  | OOB script, UX recording/defects, FAQ, version consistency | Frictionless first-run |
| MP   | Sampling/failure stats, OTA cadence, telemetry board, rollback drills | Stable quality KPIs |

---

## Visualization

Use the included **Sankey** HTML pages:
- `product_flow_cn.html` (Chinese)
- `product_flow_en.html` (English)

They render a non-cyclic flow:  
**Backlog → AI Convergence → System Design (HW/SW) → EVT → DVT → PVT → OOB → MP → Data Loop → AI Convergence (Next Cycle)**

> Note: ECharts Sankey does **not** support cycles; feedback is modeled via `Data Loop → Next Cycle`.

Here is a rendered PNG of the flow:

![Product Flow Sankey Diagram](product_flow_sankey.png)

---

## How to Use

1. Open the HTML in a browser.  
2. Toggle departments to focus on specific ownership.  
3. Use **Highlight Core** to emphasize the main path.  
4. Export PNG for slideware/docs.

---

## License

MIT (adjust as needed).