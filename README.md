<div align="center">

# Rob Savage

**Senior Software Engineer at Nike. Applied AI: LLM evals, merge gates, and agent infrastructure.**

On my own time I build sports analytics and research projects where a model proposes and code checks it.

San Diego native, based near Portland, OR. Personal projects here are independent of my employer.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/robsavage/)
[![Email](https://img.shields.io/badge/rob.savage%40me.com-000000?style=for-the-badge&logo=apple&logoColor=white)](mailto:rob.savage@me.com)

</div>

---

## agent-eval-kit

**[Evals for the coding agent a team runs](https://github.com/robsavage619/agent-eval-kit)** · MIT

A Python kit that runs a real agent CLI in a fresh copy of a test repo, with the team's contract and skills laid over it, and grades what the session did: tests, changed files, skills loaded, commands run, cost. It compares a setup with and without one skill on the same cases and says whether the difference is bigger than chance. It also puts confidence intervals on pass rates, finds flaky cases, and scores an LLM judge against human labels. In one pre-registered run through Claude Code (20 cases, 120 trials), a team skill moved the pass rate from 60% to 97%, and reading the failures showed the agent twice treating the skill as optional. That is one small repo and one model, and only Claude Code has been run for real; the README says which claims are checked. Runs in CI as a GitHub Action.

## xFriars

**[Padres analytics where SQL owns every number](https://github.com/robsavage619/xfriars)** · Powers [@xFriars](https://x.com/xFriars) on X

SQL detectors compute every stat. A language model writes only the prose around them and cannot add a digit. A digit audit and five adversarial referee checks can block a post, and I approve every post before it goes out.

## savage-trade-evaluator

**[MLB trade forecasts scored on trades the model never saw](https://github.com/robsavage619/savage-trade-evaluator)**

Prices a trade for the club receiving the player, as a distribution of the WAR each side captures. On a 2018-2021 holdout it beats simple baselines only narrowly. My original thesis was rejected after 35 pre-registered research rounds, and the README reports that.

## savage-vault-showcase

**[How coding agents use a private knowledge base](https://github.com/robsavage619/savage-vault-showcase)**

The structure behind my private Obsidian corpus: metadata schema, evidence grading, routing that always ends at the live repo, and a CI script that enforces what can be published. The corpus stays private. The system is public.

## savage-labs

**[A model writes the plan, code can veto it](https://github.com/robsavage619/savage-labs)**

A sports-science project with a sample size of one. Claude drafts each training session and a deterministic validator can reject it, naming the rule. It publishes its own nulls: next-day predictive validity of the readiness score is r = -0.07 (n = 54), reported rather than buried.

## cortex

**[Pre-registered backtests and honest negative results](https://github.com/robsavage619/cortex)**

Point-in-time factor research on public data, with pre-registered backtests and calibration checks. As of the latest run, no factor clears the significance bar, so live trading is disabled.

---

## How these are built

I use Claude Code heavily, and the commit trailers in these repos say so. I decide the questions, the constraints, and what counts as a pass. Claude writes most of the code and prose inside those limits. What keeps the work honest is checks that do not depend on a model: tests and CI, holdouts the model never trained on, pre-registered tests, and deterministic validators. Some commits only normalize wording and punctuation in docs. Where a result is negative, the README says so.

---

## Stack

![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PyMC](https://img.shields.io/badge/PyMC_Bayesian-E97627?style=flat-square)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-111827?style=flat-square&logo=openai&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-4B5563?style=flat-square)
![Claude API](https://img.shields.io/badge/Claude_API-CC785C?style=flat-square)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=astral&logoColor=white)

<div align="center">

<br/>

</div>
