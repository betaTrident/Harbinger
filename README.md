# Harbinger

**An ICU patient monitoring system that detects silent deterioration before it becomes a crisis.**

Harbinger watches ICU patients whose condition is worsening in ways that standard vitals and handoff tools miss — compensated shock, early AKI, pre-respiratory failure, and other patterns where a patient still *looks* stable on paper. Instead of capturing a snapshot at shift change, it reads the **trajectory**: where the patient is heading, not just where they are right now.

Built for the critical window at **nurse shift handoff**, when communication gaps are the leading cause of preventable adverse events. Harbinger gives clinicians a pre-handoff brief with enough lead time to act — often hours before a coding event.

---

## The Problem

At every ICU shift change, nurses hand off patients using tools like SBAR or I-PASS. These frameworks capture **current state** — vitals, meds, tasks — but not **trajectory**. A patient can look fine at handoff and code two hours later because the warning signs were buried in trends, lab-vitals mismatches, or time-sensitive risks that no single reading reveals.

Silent deterioration is exactly that: decline that is real, measurable, and invisible until it's too late.

---

## How It Works

Harbinger runs three specialized AI agents **in parallel** on each patient's recent clinical data, then synthesizes their findings into a single **SBAR+** pre-handoff brief.

| Agent | What it watches for |
|---|---|
| **Trend Agent** | Vital sign trajectories — subtle directional shifts over time |
| **Lab-Vitals Conflict Agent** | Cross-signal mismatches (e.g., normal-looking vitals masking abnormal labs) |
| **Time Bomb Agent** | Time-sensitive risks with a ticking clock before they escalate |

A **Coordinator** merges all three reports into one ranked, color-coded brief with a full reasoning chain — every flag traceable to the specific data points behind it.

```
MIMIC-IV patient data
        │
        ▼
┌───────────────────────────────────┐
│  Trend │ Conflict │ Time Bomb     │  ← parallel agents
└───────────────┬───────────────────┘
                ▼
         Coordinator → SBAR+ Brief
                │
                ▼
         Dashboard (ranked by risk)
```

---

## What It Catches

- Compensated shock — body masking decline until compensation fails
- Early acute kidney injury — creatinine rising while urine output drops quietly
- Pre-respiratory failure — SpO2 holding while work of breathing increases
- Any pattern where individual readings look normal but the **combined trajectory** does not

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, asyncio |
| Frontend | React, TypeScript, Vite, TanStack Query |
| Data | MIMIC-IV (deidentified ICU records via PhysioNet) |
| AI | Multi-agent orchestration with specialized reasoning agents |

---

## Project Structure

```
├── BE/          # Backend — agents, coordinator, REST API
├── FE/          # Frontend — patient dashboard and SBAR+ detail view
└── api-spec.yaml
```

### Quick Start

**Backend** — see [`BE/README.md`](BE/README.md)

```powershell
cd BE
.\scripts\setup.ps1
.\venv\Scripts\Activate.ps1
cd src
python api_main.py
```

**Frontend** — see [`FE/README.md`](FE/README.md)

```bash
cd FE
npm install
cp .env.example .env
npm run dev
```

API runs at `http://localhost:8000` · Dashboard at `http://localhost:5173`

---

## License

MIT
