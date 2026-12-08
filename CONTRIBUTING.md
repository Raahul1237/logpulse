# Contributing to LogPulse

This file records **who built what**, and **how the team works** on this repository.

---

## Team contributions

| Member | GitHub | Focus |
| --- | --- | --- |
| Raahul | [Raahul1237](https://github.com/Raahul1237) | Architecture, Day 1 (parsing, metrics, log analysis, anomaly detection) and Day 2 (correlation, prediction, Advisor), integration |
| Ravi Raj Choubey | [RaviRajChoubey](https://github.com/RaviRajChoubey) | Day 1 (log ingestion, templates, pattern analysis) and Day 2 (anomaly analysis, evidence verification) |
| Sukriti Chawla | [sukritichawla](https://github.com/sukritichawla) | Anomaly detection, incident correlation, time-to-failure forecasting |
| Kartikey | [05kartikey](https://github.com/05kartikey) | Pipeline integration, testing, dashboard UI, cross-dataset reliability |

### Raahul – Architecture, Day 1 and Day 2 agents, integration
- **Architecture:** designed the 12-agent pipeline, the shared-state data contract (`agents/schema.py`) and the fail-safe LangGraph supervisor with its agent trace.
- **Parsing and metrics:** a universal Parser (automatic format detection, Drain3 templates) and the Metrics agent (rolling baselines, z-scores, VM profiles).
- **Log analysis:** the Log Analysis agent, which writes a health report: an overall verdict (Healthy to Critical), the status of each service, key findings and early warnings.
- **Anomaly detection:** the Anomaly agent, which combines z-score spikes per service with an Isolation Forest trained only on normal runs; each anomaly comes with a reason and evidence lines. All 4 VM failures were caught (F1 0.89), validated without label leakage.
- **Incidents and correlation:** explainable severity, status and confidence; incidents across services with a timeline, root-cause candidate and recurring problems.
- **Prediction and Advisor:** failure risk from each VM's first 12 events (4 of 4 failures flagged early); prioritised recommendations with human approval, and LLM tool calling (Groq, 10 tools).
- **LLM and API integration:** integrated the Groq and Gemini APIs (Groq first, Gemini fallback, offline mode without keys), with secure API-key handling through `.env` and python-dotenv.
- **Trust and integration:** Evidence Verification of every generated sentence (33 of 33 verified); merged and tested the team's work, and built the dashboard and documentation.

### Ravi Raj Choubey – Ingestion, Day 1 and Day 2 agents
- **Log ingestion and template engine:** parsed raw BGL logs from Loghub with Python and pandas, mined repeated log patterns with Drain3, and stored structured logs in Parquet and DuckDB for the other modules.
- **Day 1 agents (second prototype, LogPulse2):** Ingestion, Pattern Analysis and Log Analysis agents.
- **Day 2 agents:** the Anomaly Analysis agent (incident intelligence: explanation, severity, confidence, incident status and recommended action) and the Evidence Verification agent (checks that log IDs and claims are backed by real log records, and removes unsupported ones). Adapted into the main pipeline's Incident and Evidence Verification agents.

### Sukriti Chawla – Anomaly detection, correlation and forecasting
- **Anomaly detection:** rolling z-score detection with minimum-jump and persistence checks, plus an Isolation Forest for multi-metric anomalies with blip filtering.
- **Correlation engine:** weighted pairwise score (time, services, templates, error codes, shared evidence) with evidence-aware weight normalisation, graph-based grouping (connected components), recurring-problem detection and explainable scores. Tested on OpenStack, HDFS and BGL.
- **Time-to-failure forecasting:** linear-regression threshold forecasts with R² reliability filtering, minimum slope and bounded ETA over a 6-hour horizon.
- **Dashboard:** Altair forecast charts (history, projection, thresholds, crossing time) and metric health indicators.
- **Windows support:** UTF-8 file handling.

### Kartikey – Integration, testing and dashboard
- **Pipeline integration:** connected the agents into the shared-state LangGraph pipeline with fail-safe error isolation, and clean dataset switching and caching.
- **Testing:** Day 2 mock fixtures and integration tests, so the team could develop in parallel.
- **Dashboard:** service and source filters, KPI summaries, risk and correlation charts, evidence-verification status and one-click Advisor questions.
- **Reliability:** verified all 12 agents and the dashboard on 16 Loghub datasets, fixed the Pattern agent for datasets with no new warning/error types, and sped up the pipeline and dashboard with identical outputs.

---

## Branching and review workflow

```mermaid
flowchart LR
    B["Create a branch<br/>feature/short-name"] --> C[Code + tests]
    C --> T["Run locally:<br/>check_day1.py · tests · dashboard"]
    T --> PR[Open a pull request]
    PR --> R["Reviewer runs<br/>all datasets"]
    R -->|passes| M[(main)]
    R -->|fails| C
```

1. **Never commit directly to `main`.** Create a branch:
   ```bash
   git checkout main && git pull
   git checkout -b feature/<short-name>
   ```
2. Make your change. Keep each agent's `run(state) -> state` signature and its output files as described in `agents/schema.py`.
3. **Run the checks before pushing:**
   ```bash
   python tests/run_tests.py          # all tests must pass
   python check_day1.py               # readiness check must pass
   streamlit run app.py               # Agents tab: every agent ✅
   ```
   If you changed an agent, also run it on at least two other datasets, for example:
   ```bash
   python run_pipeline.py data/raw/loghub-repo/Windows/Windows_2k.log
   python run_pipeline.py data/raw/loghub-repo/HDFS/HDFS_2k.log
   ```
4. Push your branch and open a pull request. Describe what changed, why, and what you tested.
5. A reviewer checks the change, runs it on all datasets, and merges it into `main`.

---

## Rules

- **Never commit secrets.** API keys go in `.env`, which is ignored by Git. Use `.env.example` as the template.
- **Never commit data.** `data/raw/` and `data/processed/` are generated or downloaded locally.
- **Never force-push to `main`.**
- **Labels are only for scoring.** No detector, model or agent may read labels, except the Validation agent after detection.
- **Every claim needs evidence.** New outputs must carry the log lines, values or timestamps they come from. Anything an LLM writes must go through `agents/verify.py`.
- **Risky actions need human approval.** New recommended actions must go through `agents/actions.py`.
- **Keep agents independent and fail-safe.** An agent should read its inputs from files or state, handle empty inputs (for example a dataset with no errors), and never crash the pipeline.
- **Use UTF-8** for every file read or write (`encoding="utf-8"`), so the code works on Windows, macOS and Linux.

---

## Adding a new agent

1. Create `agents/<name>.py` with a `run(state: dict) -> dict` function and a `__main__` block so it can run alone.
2. Add it to `AGENTS` in `agents/supervisor.py`, in the right order and with `required=False`.
3. Add its output files to `OUTPUT_FILES` and its contract to `agents/schema.py`.
4. Add a mock fixture in `tests/fixtures/` and a test in `tests/test_day2.py`.
5. If it should appear in the dashboard, add a tab or section in `app.py`, wrapped so that a failure is shown as a warning.

---

## Code style

- Python 3.10+, with type hints on public functions.
- Small functions with clear names; constants (thresholds, weights) in capitals at the top of the module, with a comment explaining them.
- A short docstring at the top of each agent saying what it reads, what it writes and how to run it alone.
