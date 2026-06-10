# ai_ai4s

## AI for Science Applied to Algorithmic Trading  
### An Agent-Governed, Closed-Loop Discovery Architecture

This repository hosts the computational materials for **AI for Science Applied to Algorithmic Trading: An Agent-Governed, Closed-Loop Discovery Architecture**, a research project that translates the AI for Science paradigm into a governed algorithmic trading research workflow.

The central idea is simple but important: a large language model should not be treated as an oracle that directly selects stocks, authorizes trades, or replaces empirical finance. Instead, the LLM is placed inside a disciplined research architecture where it proposes bounded hypotheses, deterministic code validates them, stress tests probe fragility, an evaluation agent governs continuation, and an audit layer preserves the research record.

The project is designed as an educational and methodological blueprint for AI-assisted financial research. It is not an investment product, not a trading recommendation, and not a deployable strategy.

---

## Repository Purpose

This repository demonstrates how AI4S principles can be applied to algorithmic equity selection under explicit governance.

AI4S, or Artificial Intelligence for Science, refers to a research paradigm in which artificial intelligence participates actively in the scientific method. The system does not merely compute a result after all questions have been specified. It helps organize the discovery loop:

- observe a system;
- build representations;
- generate hypotheses;
- test hypotheses;
- stress the surviving candidates;
- interpret failures;
- update the next search direction;
- preserve an auditable record.

In this repository, the scientific system is a synthetic equity market. The AI-assisted discovery object is an alpha hypothesis. The validation environment is a deterministic backtesting and stress-testing engine. The governance layer is an EvaluationAgent supported by model cards, risk registers, approval gates, and audit artifacts.

The contribution is methodological. The repository shows how generative AI can be placed inside a rigorous financial research envelope: typed, auditable, scenario-aware, explicit about failure, and careful about the distinction between research and deployment.

---

## Core Research Question

Can generative AI be used responsibly inside a governed algorithmic trading research process?

The answer explored here is:

> Yes, but only if the LLM is constrained to generate testable hypotheses, only if deterministic code validates every candidate, and only if governance prevents the research artifact from being confused with a deployable trading strategy.

The repository therefore focuses on process quality rather than performance claims.

---

## Project Architecture

The architecture is built around a closed-loop AI4S research cycle.

    Synthetic Market Laboratory
            ↓
    Feature Representation
            ↓
    Claude Strategy Generator
            ↓
    Parser and Repair Layer
            ↓
    Safe Scoring Engine
            ↓
    Backtesting Engine
            ↓
    Stress Testing
            ↓
    Paper Simulation
            ↓
    Simulated Live Evaluation
            ↓
    EvaluationAgent
            ↓
    Failure Context Injection
            ↓
    Next Research Cycle

The process repeats for a minimum number of research loops and stops only when the EvaluationAgent determines that continuation is no longer justified or when the maximum loop limit is reached.

---

## Main Components

### 1. Synthetic Market Laboratory

The notebooks generate a synthetic equity market with:

- stock prices;
- returns;
- volumes;
- sectors;
- volatility regimes;
- momentum effects;
- reversal effects;
- liquidity variation;
- idiosyncratic noise.

Synthetic data are used intentionally. They create a controlled laboratory for teaching and research. They do not prove real-market profitability.

### 2. Feature Representation

Raw observations are transformed into interpretable trading features, including:

- short-term momentum;
- medium-term momentum;
- reversal;
- realized volatility;
- liquidity;
- trend quality;
- sector-relative momentum;
- stress proxy.

This representation layer is central to the AI4S workflow. The LLM can only propose hypotheses over the approved feature vocabulary.

### 3. Claude Strategy Generator

Claude is used as a research generator.

Its role is to propose structured alpha hypotheses. It does not trade directly and does not authorize deployment.

The governed notebook constrains Claude to produce structured JSON objects such as:

    {
      "name": "Regime-aware momentum",
      "economic_intuition": "Momentum may be more reliable in calmer markets when combined with liquidity and volatility controls.",
      "weights": {
        "mom_60": 0.45,
        "low_vol_20": 0.25,
        "liq_20": 0.20,
        "stress_proxy": -0.10
      },
      "regime_preference": "calm_or_mixed",
      "risk_warning": "Momentum may reverse sharply during stress transitions."
    }

This structure prevents the LLM from directly generating executable trading logic. Claude proposes research objects. Deterministic Python validates and tests them.

### 4. Parser and Repair Layer

The notebooks include a strict parsing and validation layer.

This layer:

- extracts JSON;
- validates required fields;
- checks approved feature names;
- verifies numeric weights;
- retries malformed Claude output;
- discloses fallback usage when needed.

This prevents malformed LLM output from silently contaminating the research loop.

### 5. Safe Scoring Engine

The model does not evaluate arbitrary LLM-generated code.

Instead, structured hypotheses are converted into deterministic alpha scores using approved feature weights. This design separates LLM creativity from execution logic.

### 6. Backtesting Engine

The backtesting engine evaluates each candidate under a common protocol:

- weekly-style rebalancing;
- top-ranked stock selection;
- transaction-cost adjustment;
- train and validation windows;
- return, volatility, Sharpe ratio, drawdown, turnover, and final-value metrics.

A generated hypothesis has no evidentiary status until it survives deterministic validation.

### 7. Stress Testing

The best candidate is tested under adverse scenarios, including:

- volatility spikes;
- crowding decay;
- crisis shock;
- liquidity pressure.

A candidate that performs well only in the base backtest but fails under stress is treated as fragile.

### 8. Paper Simulation

The paper-simulation stage examines behavior after the validation period. It is not live trading. It is a controlled post-validation observation stage.

### 9. Simulated Live Evaluation

The simulated-live stage uses scaled exposure and a kill-switch logic. This teaches staged evidence and risk control without implying real deployment.

### 10. EvaluationAgent

The EvaluationAgent governs the loop.

It decides whether to:

- continue;
- stop for success;
- stop because improvement is too small;
- stop because the maximum number of loops has been reached.

The EvaluationAgent also creates failure context for the next loop.

### 11. Failure Context Injection

Weaknesses from prior cycles are injected into the next Claude prompt. This is the core AI4S mechanism:

    failure → diagnosis → new hypothesis generation → new test

The system learns from what failed rather than discarding negative evidence.

### 12. Governance Layer

The governed notebook includes:

- model card;
- risk register;
- approval checklist;
- reproducibility manifest;
- model-gate decision;
- readable critique;
- final research memo.

Governance is not an appendix. It is part of the model.

### 13. Audit Bundle

The final notebook exports an auditable research bundle containing:

- audit_manifest.json;
- audit_hashes.json;
- governance_model_card.json;
- risk_register.json;
- approval_checklist.json;
- model_gate_decision.json;
- decision_log.json;
- selected_candidate.json;
- final_critique.md;
- final_research_memo.md;
- README_AUDIT_BUNDLE.md;
- ai4s_audit_bundle.zip.

The audit bundle makes the research process reviewable outside the notebook runtime.

---

## Companion Notebooks

### Notebook I  
## Basic Closed-Loop AI4S for Trading Model

This notebook implements the compact proof-of-concept architecture.

It includes:

- synthetic market generation;
- feature engineering;
- Claude-generated hypotheses;
- backtesting;
- stress testing;
- paper trading;
- simulated live deployment;
- feedback;
- multi-round dashboard.

It demonstrates the core idea of an agent-governed AI4S trading loop.

### Notebook II  
## AI4S in Algorithmic Trading Under Governance

This notebook extends the basic architecture into a stronger governance-oriented research system.

It adds:

- structured JSON hypotheses;
- parser and repair layer;
- safe scoring instead of executable LLM-generated conditions;
- minimum 5 and maximum 10 research loops;
- deterministic EvaluationAgent governance;
- stitched chronological performance curves;
- readable critique and final memo;
- model card;
- risk register;
- approval checklist;
- reproducibility manifest;
- cryptographic hashes;
- auditable export bundle.

This is the institutionalized version of the proof-of-concept.

---

## Relationship Between the Two Notebooks

The first notebook shows the idea working.

The second notebook makes the idea safer, more formal, and more auditable.

The basic model is a compact demonstration of the AI4S trading loop. The governed model preserves that loop but strengthens it through structured-output discipline, deterministic validation, stronger governance, explicit non-deployment boundaries, and exportable audit artifacts.

---

## Key Design Principles

### LLM designs hypotheses, not trades directly

The LLM proposes structured alpha hypotheses. It does not execute trades, authorize deployment, or control portfolio risk.

### Deterministic code validates every candidate

Every hypothesis must be converted into a deterministic score and tested under the same validation protocol.

### Failure is preserved as evidence

Weak results are not discarded. They are converted into failure context and injected into the next research loop.

### Governance separates research from deployment

A research artifact is not a production system. The notebooks explicitly distinguish educational research from real-market deployment.

### Auditability is part of the architecture

The final system produces reviewable artifacts, hashes, decision logs, and governance records.

---

## What This Repository Demonstrates

By working through the notebooks, users can study how to:

- translate AI4S principles into algorithmic trading research;
- constrain an LLM to generate bounded hypotheses;
- validate hypotheses through deterministic code;
- run closed-loop strategy discovery;
- stress-test candidate signals;
- use an EvaluationAgent to govern continuation;
- inject failure context into the next research cycle;
- produce readable critique and memo artifacts;
- build an audit bundle for review;
- separate research evidence from deployment approval.

---

## What This Repository Does Not Prove

This repository does not prove that any strategy is profitable in real markets.

It does not provide investment advice.

It does not provide a production-ready trading system.

It does not replace:

- real-market data validation;
- point-in-time datasets;
- survivorship-bias controls;
- realistic execution modeling;
- factor attribution;
- capacity analysis;
- independent model validation;
- risk committee review;
- legal and compliance approval.

The notebooks use synthetic data and simplified assumptions. Their contribution is methodological, not commercial.

---

## Educational and Research Use

The repository is intended for:

- students of algorithmic trading;
- AI for finance researchers;
- quantitative finance practitioners;
- financial machine learning instructors;
- model governance professionals;
- financial innovation students;
- AI governance researchers;
- advanced learners interested in AI-assisted scientific discovery.

The materials may be used to understand how generative AI can be placed inside a disciplined financial research workflow.

---

## Non-Reliance and Disclaimer

All notebooks, diagrams, examples, outputs, audit artifacts, and research memos in this repository are educational and methodological materials.

They are not investment advice, financial advice, legal advice, tax advice, accounting advice, regulatory advice, fiduciary advice, or a recommendation to buy, sell, short, hold, or trade any financial instrument.

No output from this repository should be used for live trading or capital allocation without independent verification, real-market validation, professional review, risk approval, legal and compliance review, and institutional authorization.

---


## Source Materials

This README is based on the manuscript **AI for Science Applied to Algorithmic Trading: An Agent-Governed, Closed-Loop Discovery Architecture**, the companion notebooks, and the repository-format example provided for comparison.

The manuscript describes the closed-loop AI4S trading architecture as a governed workflow in which hypotheses are proposed, encoded, tested, stress-tested, and either rejected or retained under explicit criteria. It also distinguishes the compact proof-of-concept notebook from the governed audit-oriented extension.

---

## Author

Alejandro Reynoso  
Chief Scientist, DEFI Capital  
Cambridge Judge Business School · University of Cambridge

---

## License

MIT License

Copyright (c) 2026 Alejandro Reynoso

Permission is hereby granted, free of charge, to any person obtaining a copy of this material and associated documentation files (the "Material"), to deal in the Material without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Material, and to permit persons to whom the Material is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Material.

THE MATERIAL IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE, ARISING FROM, OUT OF, OR IN CONNECTION WITH THE MATERIAL OR THE USE OR OTHER DEALINGS IN THE MATERIAL.
