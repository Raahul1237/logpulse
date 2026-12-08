# Contributing to LogPulse

This file records **who built what**, and **how the team works** on this repository.

---

## Team contributions

| Member | Role | Main contributions |
| --- | --- | --- |
| Raahul ([Raahul1237](https://github.com/Raahul1237)) | Team lead · integration | Overall architecture and agent pipeline; LangGraph supervisor with fail-safe agents and trace; Parser, Metrics, Anomaly and Validation agents; Correlation, Prediction and Advisor agents; Evidence Verification; Streamlit dashboard; merging and verifying all team code; repository and releases |
| Ravi Raj Choubey ([RaviRajChoubey](https://github.com/RaviRajChoubey)) | Second prototype (LogPulse2) | Pattern, Trend, Incident and Evidence Verification agent ideas, adapted into the main pipeline |
| Teammate (correlation) | Correlation scoring | Pairwise relation score between findings (time, services, event types, error codes, shared evidence); UTF-8 file handling for Windows |
| Teammate (Person 3) | Advisor safety | Human-approval flags and cautions for risky actions, expected benefit, observed / correlated / possible / predicted explanation split, hosts and evidence questions |
| Kartikey ([05kartikey](https://github.com/05kartikey)) | Person 4 · orchestration and UI | Day 2 orchestration, extra fixtures and tests, dashboard filters and risk charts, fix for the Pattern agent on datasets with no new warning/error types |

> Every merged contribution was tested on the full pipeline before it went to `main`.

### How the work was split

```mermaid
flowchart LR
    L["Lead: architecture,<br/>supervisor, core agents,<br/>integration"] --> M[(main)]
    P2["LogPulse2 prototype:<br/>pattern, trend,<br/>incident, verify ideas"] --> L
    C["Correlation teammate:<br/>pairwise score, UTF-8"] --> L
    A["Person 3:<br/>advisor safety and<br/>explanations"] --> L
    K["Person 4:<br/>orchestration, tests,<br/>dashboard UI, fixes"] --> L
```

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
