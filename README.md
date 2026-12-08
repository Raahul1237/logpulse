# LogPulse – Predictive Incident Intelligence

**Bosch BGSW AI Innovation Hackathon 2026 · VIT Chennai**

LogPulse is a **multi-agent log intelligence system**. It reads raw, unstructured logs from any system and works out:

- what is going wrong right now (anomalies);
- which alerts belong to the same problem, and where that problem started (correlation);
- what is likely to fail next (prediction);
- what an engineer should do about it (recommendations).

Every finding comes with the log lines that support it, and every sentence the system writes is checked against the facts before it is shown.

> **Core idea: ML first, LLM last.** Detection, scoring, correlation and prediction are statistics and machine learning, so they are reproducible and explainable. The LLM only explains results and chooses which tools to call, and its output is verified. The whole system also works with no API key.

---

## Contents

1. [Headline results](#headline-results)
2. [Architecture](#architecture)
3. [End-to-end flow](#end-to-end-flow)
4. [The 12 agents](#the-12-agents)
5. [How each stage works](#how-each-stage-works)
6. [Advisor agent and tool calling](#advisor-agent-and-tool-calling)
7. [Trust and safety](#trust-and-safety)
8. [Dashboard](#dashboard)
9. [Technology stack](#technology-stack)
10. [Setup and run](#setup-and-run)
11. [Project structure](#project-structure)
12. [Data contract](#data-contract)
13. [Testing](#testing)
14. [Hackathon requirements coverage](#hackathon-requirements-coverage)
15. [Limitations and future work](#limitations-and-future-work)
16. [Team](#team)

---

## Headline results

Main dataset: **OpenStack** (Loghub), **207,820 log lines**, normal runs plus runs with labelled VM failures.

| What | Result |
| --- | --- |
| Failed VMs detected | **4 of 4**, 1 false alarm: precision 0.80, recall 1.00, F1 0.89 (labels used only for scoring) |
| Failures predicted early | **4 of 4** ranked High risk from their first 12 events, a median of **29.5 s** before the VM's last event |
| Incidents | **16**, of which 13 span two services; **4** recurring problems |
| Recommendations | **12** (3 act now, 6 today, 3 watch); 10 need human approval |
| Generated statements verified | **33 of 33** |
| Pipeline | 12 agents under one LangGraph supervisor; readiness check 27/27; all tests pass |

The same pipeline also runs on the other Loghub samples, including BGL, HDFS, Linux, Hadoop, Spark, Windows, Mac and OpenSSH.

---

## Architecture

```mermaid
flowchart TB
    RAW[("Raw logs<br/>OpenStack · BGL · HDFS · Linux · any text/JSON log")]
    SUP{{"Supervisor<br/>LangGraph StateGraph · fail-safe · trace.json"}}
    RAW --> SUP

    subgraph DAY1["Day 1 · Understand and detect"]
        P1[1 Parser] --> P2[2 Metrics] --> P3[3 Pattern] --> P4[4 Trend] --> P5[5 Anomaly] --> P6[6 Validation]
    end

    subgraph DAY2["Day 2 · Correlate, predict, recommend"]
        P7[7 Incident] --> P8[8 Correlation] --> P9[9 Prediction] --> P10[10 Advisor] --> P11[11 Log Analysis Report] --> P12[12 Evidence Verification]
    end

    SUP --> P1
    P6 --> P7
    P12 --> OUT[("data/processed/<br/>JSON · Parquet · Markdown")]
    OUT --> UI["Streamlit dashboard<br/>12 tabs"]
    OUT --> CHAT["Advisor chat<br/>LLM + 10 tools"]
    LLM(["Groq LLM · Gemini fallback"]) -.-> CHAT
    CHAT -.->|every sentence| P12
```

**How agents communicate:** they share a state dictionary and write their results to files in `data/processed/`. Each agent reads what earlier agents wrote, so every intermediate result can be opened and checked on its own.

**Fail-safe orchestration:** only the Parser and Metrics agents are required. If any other agent fails, the supervisor records the error in `trace.json`, the remaining agents still run, and the dashboard shows a warning instead of crashing.

---

## End-to-end flow

```mermaid
flowchart LR
    A[Raw log lines] -->|Parser: format detection,<br/>Drain3 templates| B[Structured events]
    B -->|Metrics: per-minute windows,<br/>rolling 60-min baseline| C[Z-scores and<br/>VM profiles]
    C -->|Anomaly: z-score spikes +<br/>Isolation Forest| D[Anomalies]
    D -->|Incident: severity 0-100,<br/>status, confidence| E[Findings]
    E -->|Correlation: time window +<br/>shared request/VM IDs| F[Incidents with<br/>timeline and root cause]
    F -->|Prediction: first 12 events,<br/>forecasts, saturation| G[Risk per VM<br/>and service]
    G -->|Advisor: priorities,<br/>approval, evidence| H[Recommendations]
    H -->|Verify: facts check| I[Dashboard and chat]
```

---

## The 12 agents

| # | Agent | File | What it does | Main output |
| --- | --- | --- | --- | --- |
| 1 | Parser | `agents/parser.py` | Detects the log format and extracts time, level, service, VM/request IDs and numbers; groups lines into event types with Drain3 | `logs.parquet` |
| 2 | Metrics | `agents/metrics.py` | Per service and minute: counts, rates, response times, z-scores against the previous 60 minutes; one lifecycle profile per VM | `windows.parquet`, `instance_features.parquet`, `summary.json` |
| 3 | Pattern | `agents/patterns.py` | Frequent, rare, new and bursting event types; new warning/error types (early warning) | `patterns.json` |
| 4 | Trend | `agents/trends.py` | Metrics rising steadily (straight-line fit, R² ≥ 0.7) | `trends.json` |
| 5 | Anomaly | `agents/anomaly.py` | Time-window spikes (z-score) plus unusual VMs (Isolation Forest trained on normal runs) | `anomalies.json` |
| 6 | Validation | `agents/validate.py` | Scores detection against labels, after detection only | `validation.json` |
| 7 | Incident | `agents/incidents.py` | Turns anomalies into findings: severity 0–100 with breakdown, status, confidence, action | `findings.json` |
| 8 | Correlation | `agents/correlation.py` | Groups findings into incidents across services; timeline, origin, root-cause candidate, recurring problems, context, impact | `correlation.json` |
| 9 | Prediction | `agents/prediction.py` | Failure risk per VM from its first 12 events; metric forecasts with time to threshold; resource saturation; service risk | `predictions.json` |
| 10 | Advisor | `agents/advisor.py` | Prioritised recommendations; answers questions using LLM tool calling | `advisor.json` + chat |
| 11 | Log Analysis Report | `agents/log_report.py` | Health verdict, service status, key findings, early warnings | `log_analysis_report.json` / `.md` |
| 12 | Evidence Verification | `agents/verify.py` | Checks every generated statement against the facts | `verification.json` |
| – | Insights (on demand) | `agents/insights.py` | LLM summary report (Groq → Gemini → offline), verified | `insights.md` |
| – | Custom Analysis (on demand) | `agents/custom.py` | Anomalies for a metric the user defines | `custom_anomalies.json` |

Every agent exposes `run(state: dict) -> dict` and can also run alone, for example `python -m agents.correlation`.

---

## How each stage works

### Detection (Day 1)

```mermaid
flowchart LR
    W[Per-minute window] --> Z{"z ≥ 3 in 2 of 3 minutes<br/>or z ≥ 6 once?"}
    Z -->|yes| S[Spike anomaly]
    V[VM lifecycle profile] --> IF{"Isolation Forest score<br/>> 99.5th percentile of normal?"}
    IF -->|yes| U[Unusual VM]
    S --> A[Anomaly with reason<br/>and evidence lines]
    U --> A
```

- **Z-score:** (value − baseline mean) / baseline spread, where the baseline is the same service over the previous 60 minutes. A value of 3 means three standard deviations above normal.
- **Isolation Forest:** an unsupervised model that isolates unusual points in fewer random splits. It is trained only on VMs from normal runs, so "unusual" means "unlike healthy behaviour".
- **No label leakage:** labels are read only by the Validation agent, after detection, and scored on VMs outside the training runs.

### Incident scoring

| Part | Rule |
| --- | --- |
| Severity (0–100) | 40 × anomaly score + 15 per agreeing detector (max 3) + deviation 5/10/15 at ≥1.5×/2×/5× normal + 15 for error lines + up to 10 for volume + 5 for persistence + 5 for early warning. High ≥ 65, Medium ≥ 40 |
| Status | **Confirmed incident:** High severity, at least 2 detectors, and error lines. **Benign noise:** only log volume rose, with no error lines. Otherwise **suspected** |
| Confidence | 0.3 + 0.1 per detector + 0.2 if failure lines + 0.15 × severity/100, capped at 0.95 |

### Correlation and enrichment

```mermaid
flowchart LR
    F1[Finding A<br/>nova-api] -- "starts within 10 min" --> G((Incident))
    F2[Finding B<br/>nova-compute] -- "shared request / VM ID" --> G
    G --> T[Timeline]
    G --> RC["Root-cause candidate<br/>(earliest warning/error line)"]
    G --> REC[Recurring problem?<br/>same root event type / error codes]
    G --> CTX["Context: role, dependencies,<br/>host, IP, environment, version"]
    G --> IMP["Impact: VMs, requests,<br/>services, duration"]
```

- **Pairwise relation score:** 0.30 time + 0.20 services + 0.25 event types (Jaccard) + 0.15 error codes + 0.10 shared evidence. Two findings are related at ≥ 0.60 within 300 s.
- The root cause is reported as a **candidate**, because correlation does not prove causation.
- Context the logs don't contain (environment, version) is shown as "not in logs", never guessed.

### Prediction

```mermaid
flowchart LR
    E12["Each VM's first 12 events:<br/>time span, longest gap,<br/>errors, warnings, event types"] --> M["Isolation Forest<br/>trained on normal VMs"]
    M --> R{"Score vs normal"}
    R -->|"> 99th percentile"| H[High risk]
    R -->|"> 95th percentile"| Md[Medium risk]
    FC["Last 12 buckets of a metric"] --> LF["Straight-line forecast,<br/>6 h horizon"]
    LF --> ETA["Hours until it crosses<br/>median + 3 robust σ"]
    RES["Host resource reports"] --> SAT["Saturation ≥ 85%"]
    H & Md & ETA & SAT --> SR["Service risk 0–100<br/>High ≥ 50 · Medium ≥ 20"]
```

The failed VMs produced **no warning lines** before they failed. Rules that look for error text would miss them, but the abnormal shape of their start-up (timing, gaps, mix of events) is enough for the model to flag them early.

---

## Advisor agent and tool calling

The Advisor builds prioritised recommendations:

- **P1:** recurring problems and confirmed incidents.
- **P2:** high-risk services and High-severity findings.
- **P3:** high-risk VMs.

Each recommendation has an action, a next best action, checks, a human-approval flag, a caution, the expected benefit, impact, expected recovery time, an explanation and evidence.

The explanation keeps four kinds of statement apart:

| Kind | Meaning |
| --- | --- |
| **Observed** | Facts read directly from the logs |
| **Correlated** | Linked by time and IDs; correlation does not prove causation |
| **Possible** | A plausible cause, not confirmed |
| **Predicted** | A model estimate |

It answers questions in three modes:

| Mode | How it works |
| --- | --- |
| **Agent** | The LLM (Groq) chooses among 10 tools, up to 5 steps, then writes the answer from the tool results |
| **Single answer** | Facts are gathered for the question's intent; the LLM only rewords them |
| **Facts only** | No LLM; a rule-based answer built from the facts |

```mermaid
sequenceDiagram
    actor User
    participant A as Advisor
    participant L as LLM (Groq)
    participant T as Tools (get_vm, get_incident, ...)
    participant V as Evidence Verification
    User->>A: "Why did VM 544fd51c fail and what should I do?"
    A->>L: question + tool descriptions
    L->>T: get_vm("544fd51c")
    T-->>L: risk, early features, evidence lines
    L->>T: get_incident(...)
    T-->>L: timeline, root-cause candidate, action
    L-->>A: draft answer
    A->>V: check every number, time, quote and claim
    V-->>User: verified answer (failing sentences removed)
```

If the LLM is unavailable, or its answer fails verification, the Advisor falls back to the facts-only answer.

---

## Trust and safety

1. **ML first, LLM last.** Results are reproducible, and the system runs without any API key.
2. **No label leakage.** Labels are used only to score results, never to detect.
3. **Evidence on everything.** Findings, incidents and recommendations carry their log lines, timestamps, detectors and score breakdowns.
4. **Verification agent.** Numbers, timestamps, quotes, "confirmed" claims and precision/recall/F1 values must exist in the facts; failing sentences are removed.
5. **Human in the loop.** Actions with risky verbs (restart, delete, rollback, scale, drain, kill, failover, disable, migrate, …) are marked `requires_human_approval`, with a caution. LogPulse recommends; it never executes.
6. **Operational safety.** API keys stay in `.env`, which is never committed. Agents are fail-safe and logged in `trace.json`, and each dashboard tab is isolated so one failure doesn't break the page.

---

## Dashboard

`streamlit run app.py`: choose or upload a dataset in the sidebar, then click **Re-analyse**.

| Tab | Shows |
| --- | --- |
| Dataset | Lines, time span, services, detected format |
| Agents | The 12 agents with status, time and outputs (from `trace.json`) |
| Overview | Health verdict and key numbers |
| Events | Event types (templates) and counts |
| Log Analysis Agent | Health report, service status, early warnings |
| Anomalies | Spikes over time, unusual VMs, reasons and evidence |
| Incidents | Findings with severity breakdown, status, confidence and action |
| Correlation | Incidents, timeline, root-cause candidate, recurring problems, relation scores, impact |
| Prediction | High/Medium-risk VMs, forecasts with time to threshold, resources, early-warning windows, service risk |
| Advisor | Prioritised recommendations with approval flags, and the chat |
| Custom Analysis | Anomalies for a metric you define |
| Insights | LLM summary report, verified |

---

## Technology stack

| Technology | Used for | Why |
| --- | --- | --- |
| Python 3, pandas, numpy | All agents | Fast grouping by service and minute; rolling baselines |
| Drain3 | Parser | Mines log templates without hand-written rules |
| scikit-learn (Isolation Forest) | Anomaly, Prediction | Unsupervised, needs no failure labels, explainable features |
| LangGraph | Supervisor (`run_pipeline.py`) | Multi-agent graph with shared state (sequential fallback if not installed) |
| Groq API (gpt-oss-20b) | Advisor agent mode, Insights | Tool calling and low latency |
| Google Gemini API | Insights fallback | Keeps working if Groq is unavailable |
| Streamlit + Altair | Dashboard | Interactive UI in pure Python |
| Parquet / JSON / Markdown | `data/processed/` | Fast tables, machine-readable agent outputs, readable reports |
| python-dotenv | API keys | Keeps secrets out of the code |
| Git + GitHub | Collaboration | Branches and reviewed merges |

---

## Setup and run

```bash
git clone https://github.com/Raahul1237/logpulse.git
cd logpulse
python3 -m venv hack && source hack/bin/activate     # Windows: hack\Scripts\activate
pip install -r requirements.txt
cp .env.example .env      # optional: add GROQ_API_KEY / GEMINI_API_KEY for the LLM features
```

**Data.** Put the OpenStack logs (`openstack_normal1.log`, `openstack_normal2.log`, `openstack_abnormal.log`, `anomaly_labels.txt`) in `data/raw/openstack/`:

```bash
mkdir -p data/raw/openstack && cd data/raw/openstack
curl -L -o OpenStack.tar.gz "https://zenodo.org/records/3227177/files/OpenStack.tar.gz?download=1"
tar -xzf OpenStack.tar.gz && cd ../../..
```

Other Loghub samples go in `data/raw/loghub-repo/<Name>/<Name>_2k.log`. You can also upload any log file from the dashboard.

**Run.**

```bash
python run_pipeline.py                                 # all 12 agents on OpenStack
python run_pipeline.py data/raw/loghub-repo/HDFS/HDFS_2k.log   # any other log file or folder
python check_day1.py                                   # readiness check (27 checks)
python tests/run_tests.py                              # tests on mock fixtures
streamlit run app.py                                   # dashboard
python -m agents.advisor "Which services are at risk?" # Advisor from the terminal
python -m agents.schema                                # data contract of every agent
```

---

## Project structure

```
logpulse/
├── run_pipeline.py          # LangGraph supervisor entry point
├── app.py                   # Streamlit dashboard (12 tabs)
├── check_day1.py            # readiness check
├── requirements.txt
├── .env.example             # API key template (copy to .env, never commit .env)
├── agents/
│   ├── supervisor.py        # agent list and order, fail-safe runner, trace
│   ├── parser.py            # 1  Parser
│   ├── metrics.py           # 2  Metrics
│   ├── patterns.py          # 3  Pattern
│   ├── trends.py            # 4  Trend
│   ├── anomaly.py           # 5  Anomaly
│   ├── validate.py          # 6  Validation
│   ├── incidents.py         # 7  Incident (severity, status, confidence, playbook)
│   ├── correlation.py       # 8  Correlation (incidents, root cause, recurring, enrichment, impact)
│   ├── prediction.py        # 9  Prediction (VM risk, forecasts, saturation, service risk)
│   ├── advisor.py           # 10 Advisor (recommendations, Q&A, tool calling)
│   ├── log_report.py        # 11 Log Analysis Report
│   ├── verify.py            # 12 Evidence Verification
│   ├── actions.py           # human approval, caution, expected benefit
│   ├── insights.py          # LLM summary (on demand)
│   ├── custom.py            # custom metric analysis (on demand)
│   ├── schema.py            # input/output contract of every agent
│   ├── runner.py            # runs and caches the pipeline for the dashboard
│   └── io_utils.py          # shared paths and file helpers
├── tests/
│   ├── test_day2.py         # agent tests
│   ├── run_tests.py         # test runner
│   └── fixtures/            # mock inputs for testing agents on their own
└── data/
    ├── raw/                 # input logs (not committed)
    └── processed/           # agent outputs (generated)
```

---

## Data contract

Each agent reads the files of the agents before it and writes its own. The full contract of state keys and files is printed by `python -m agents.schema`.

| Agent | Reads | Writes |
| --- | --- | --- |
| Parser | `data/raw/...` | `logs.parquet` |
| Metrics | `logs.parquet` | `windows.parquet`, `instance_features.parquet`, `summary.json` |
| Pattern | `logs.parquet` | `patterns.json` |
| Trend | `windows.parquet` | `trends.json` |
| Anomaly | `windows`, `instance_features`, `logs` | `anomalies.json` |
| Validation | `anomalies.json`, labels | `validation.json` |
| Incident | `anomalies`, `logs`, `trends`, `patterns` | `findings.json` |
| Correlation | `findings.json`, `logs` | `correlation.json` |
| Prediction | `logs`, `windows`, `findings`, `trends`, `patterns`, `correlation` | `predictions.json` |
| Advisor | `findings`, `correlation`, `predictions`, report, validation | `advisor.json` |
| Log Analysis Report | `logs`, `windows`, `summary`, `anomalies` | `log_analysis_report.json`, `.md` |
| Evidence Verification | `findings`, `advisor`, LLM text | `verification.json` |
| Supervisor | all | `trace.json` |

---

## Testing

- `python tests/run_tests.py` runs the agent tests on mock fixtures. These cover the scoring rules, correlation pairs, forecasts, service risk, human approval, separate explanation kinds, tool calling with a fake LLM, the verifier rejecting invented facts, and the pipeline continuing when an optional agent fails.
- `python check_day1.py` runs the full pipeline and checks every agent and output end to end.
- Regression: core outputs for OpenStack, BGL, HDFS and Linux are compared before and after every change.

---

## Hackathon requirements coverage

| Requirement | Where |
| --- | --- |
| Correlate related events across services and time; enrich with context; event timeline | Correlation agent, Correlation tab |
| ML/AI prediction; risk patterns (error spike, resource saturation, rising latency); High/Medium/Low | Anomaly and Prediction agents, Prediction tab |
| Remediation recommendations, next best actions, confidence and impact (expected recovery time) | Incident and Advisor agents, Advisor tab |
| AI Advisor agent (LLM + rules + tools), natural-language questions, root cause explained with evidence | Advisor agent and chat |
| End-to-end multi-agent workflow and dashboard | Supervisor + Streamlit |
| Stretch: trend forecasting (time to failure) | Forecasts with estimated hours to threshold |
| Stretch: natural-language query | Advisor chat |
| Stretch: dashboard with service health and risk | Overview, Prediction tabs |
| Stretch: LLM / agentic framework | LangGraph + Groq tool calling |
| Stretch: root cause with evidence | Root-cause candidate, timeline and evidence lines per incident |

---

## Limitations and future work

**Limitations**

- The labelled evaluation is small (4 failed VMs on one dataset), so the metrics are promising rather than proof at scale.
- Prediction lead time is seconds on OpenStack, because VM builds are short.
- The root cause is a candidate based on timing and shared IDs, not proven causation.
- Confidence is a transparent rule, not a calibrated probability.
- The playbook and service roles are OpenStack-specific; other systems get generic advice.
- Logs are processed in batches, not streamed live.

**Future work**

- Streaming input (Kafka or a log shipper) with incremental agents.
- Outputs stored in a database.
- Integration with alerting and ticketing.
- A Docker image.
- An evidence graph view.
- Calibrated confidence.

---

## Team

See [CONTRIBUTING.md](CONTRIBUTING.md) for team contributions and the contribution workflow.

Dataset: [Loghub](https://github.com/logpai/loghub) (He et al.), used for research and evaluation.
