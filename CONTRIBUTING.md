# Contributing to LogPulse

This file records **who built what**, and **how the team works** on this repository.

---

## Team contributions

| Member | GitHub | Focus |
| --- | --- | --- |
| Raahul | [Raahul1237](https://github.com/Raahul1237) | Team lead: architecture, end-to-end pipeline, Day 2 intelligence (correlation, prediction, Advisor), integration |
| Ravi Raj Choubey | [RaviRajChoubey](https://github.com/RaviRajChoubey) | Log ingestion, templates, anomaly analysis and evidence verification (Day 1) |
| Sukriti Chawla | [sukritichawla](https://github.com/sukritichawla) | Anomaly detection, incident correlation, time-to-failure forecasting |
| Kartikey | [05kartikey](https://github.com/05kartikey) | Pipeline integration, testing, dashboard UI, cross-dataset reliability |

### Raahul – Team lead, architecture and integration
- **Leadership:** planned the project and split the work across the team, owned the repository and the `main` branch, and reviewed, tested and merged every teammate's contribution so that nothing broke the pipeline.
- **System architecture:** designed the end-to-end design of 12 agents, the shared-state data contract (`agents/schema.py`), the LangGraph supervisor with fail-safe agents and the agent trace (`trace.json`).
- **Universal parsing and metrics:** a Parser that detects any log format by itself (tested on 16 Loghub datasets), mines Drain3 templates and extracts IDs and metrics; a Metrics agent with per-minute windows, rolling 60-minute baselines, z-scores and VM lifecycle profiles.
- **Anomaly detection and validation:** combined time-window and Isolation Forest detection, with validation that uses labels only after detection. All 4 labelled VM failures were caught, with 1 false alarm (F1 0.89).
- **Incident intelligence:** an explainable 0–100 severity with a point breakdown, incident status, confidence, and an OpenStack-aware playbook with next best actions and typical recovery times.
- **Correlation and root cause:** incidents across services (16 incidents, 13 spanning two services), linked through request and VM IDs, with a timeline, origin service, root-cause candidate, error codes, recurring problems (4), context enrichment and impact. Integrated Sukriti's pairwise correlation score.
- **Failure prediction:** risk per VM from its first 12 events, so all 4 failures were flagged High early; forecasts, resource saturation and a risk score per service.
- **Advisor agent:** prioritised recommendations (P1/P2/P3) with human approval for risky actions, cautions, expected benefit and expected recovery; question answering with LLM tool calling (Groq, 10 tools, up to 5 steps) with fallbacks to rule-based answers.
- **Trust and safety:** an Evidence Verification agent that checks every generated sentence against the facts (33 of 33 statements verified), and the observed / correlated / possible / predicted split of every explanation.
- **Dashboard, quality and documentation:** the 12-tab Streamlit dashboard, a 27-check readiness test and regression checks across datasets, the README with architecture diagrams, and this guide.

### Ravi Raj Choubey – Ingestion and Day 1 agents
- **Log ingestion and template engine:** parsed raw BGL logs from Loghub with Python and pandas, mined repeated log patterns with Drain3, and stored structured logs in Parquet and DuckDB for the other modules.
- **Day 1 agents (second prototype, LogPulse2):** Ingestion, Pattern Analysis, Log Analysis, Anomaly Analysis (explanation, severity, confidence, incident status, recommended action) and Evidence Verification (checks that log IDs and claims are supported by real log records, and removes unsupported ones). These ideas were adapted into the main pipeline's Pattern, Trend, Incident and Verification agents.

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
    PR --> R["Lead reviews and runs<br/>all datasets"]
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
5. The lead reviews the change, runs it on all datasets, and merges it into `main`.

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
