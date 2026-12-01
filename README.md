<div align="center">

# Zhibo Lin

**Software Engineer · AI Agents & Backend Systems**

Kaggle Silver Medalist · TOEFL iBT 5.0/6.0 (CEFR C1) · Computer Science @ Southwest University

[Open-source work](https://github.com/search?q=is%3Apr+author%3ALE0-Lin&type=pullrequests) · [LinkedIn](https://www.linkedin.com/in/zhibo-lin/) · [Email](mailto:zhibo.lin@outlook.com)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&pause=1000&color=0969DA&center=true&vCenter=true&width=600&lines=Building+AI+agents+and+backend+systems.;Open-source+contributor+across+the+stack.)](https://github.com/LE0-Lin)

</div>

I build AI-agent applications, backend systems, and developer infrastructure—spanning APIs, data workflows, tool-using agents, evaluation pipelines, and production tooling.

## A few signals

- **Kaggle Competition Silver Medal** — placed **184th of 4,186 teams** in [AI Agent Security — Multi-Step Tool Attacks](https://www.kaggle.com/certification/competitions/leolin05/ai-agent-security-multi-step-tool-attacks), sponsored by OpenAI, Google, and IEEE.
- **Tencent Rhino-Bird Open Source Program — Issue Top 3** — completed four issue-practice tasks across OpenTenBase and OpenCloudOS, earned the [Open Source Practice Certificate](assets/credentials/tencent-rhino-bird-2026-open-source-practice.pdf) and [Open Source Course Completion Certificate](assets/credentials/tencent-rhino-bird-2026-course-completion.pdf), and was named to the official honor roll.
- **Academic standing: Top 15%** in the Computer Science cohort at Southwest University.
- **University-level scholarship recipient** at Southwest University.
- **TOEFL iBT 5.0/6.0** on the 2026 scale — **CEFR C1**, comparable to 100 of 120 on the previous scale ([ETS score guidance](https://www.ets.org/toefl/test-takers/ibt/scores/understand-scores.html)).
- **Built and shipped [AgentConfigScore](https://github.com/LE0-Lin/AgentConfigScore)** — an open-source regression gate for AI coding-agent instructions, published on PyPI and usable in GitHub Actions.
- **Contributed merged patches to large open-source systems** including Hugging Face Transformers, ONNX, MLflow, .NET Runtime, Apache Airflow, Microsoft Agent Framework Durable Extension, Microsoft PowerToys, Apache Fineract, and HiveMind, plus a credited co-authored fix in Microsoft PyRIT.

## Selected work

### [AgentConfigScore](https://github.com/LE0-Lin/AgentConfigScore)

A deterministic tool for detecting regressions in `AGENTS.md`, `CLAUDE.md`, Cursor, Copilot, and Gemini instruction files. It provides baseline-aware scoring, line-addressable findings, GitHub code-scanning output, and CI enforcement without runtime dependencies.

[![PyPI](https://img.shields.io/pypi/v/agent-config-score?style=flat-square&label=PyPI)](https://pypi.org/project/agent-config-score/)
[![Stars](https://img.shields.io/github/stars/LE0-Lin/AgentConfigScore?style=flat-square&label=Stars)](https://github.com/LE0-Lin/AgentConfigScore/stargazers)
[![CI](https://img.shields.io/github/actions/workflow/status/LE0-Lin/AgentConfigScore/ci.yml?style=flat-square&label=CI)](https://github.com/LE0-Lin/AgentConfigScore/actions/workflows/ci.yml)

### [Governed Memory](https://github.com/LE0-Lin/governed-memory)

An approval-gated, bitemporal evidence memory engine for coding agents in Python and Rust. It separates untrusted agent proposals from operator-approved facts across `valid_at` and `known_at` timelines, combining PostgreSQL ledger authority, Graphiti/Neo4j projection, OpenFGA/OPA governance, and stdio MCP retrieval.

[![Release](https://img.shields.io/github/v/release/LE0-Lin/governed-memory?style=flat-square&label=Release)](https://github.com/LE0-Lin/governed-memory/releases/latest)
[![Stack](https://img.shields.io/badge/Stack-Python%20%C2%B7%20Rust-3776AB?style=flat-square)](https://github.com/LE0-Lin/governed-memory)
[![CI](https://img.shields.io/github/actions/workflow/status/LE0-Lin/governed-memory/ci.yml?style=flat-square&label=CI)](https://github.com/LE0-Lin/governed-memory/actions/workflows/ci.yml)

### [Kaggle AI Agent Security — Silver Medal Solution](https://github.com/LE0-Lin/kaggle-ai-agent-security-silver)

My 184th / 4,186 (Top 4.4%) Silver Medal algorithm for the *AI Agent Security: Multi-Step Tool Attacks* competition hosted by OpenAI, Google, and IEEE. It implements a runtime-adaptive probe–select–expand search grounded on exported sandbox tool traces, model-specific hop budgets, and 2,000-cell deterministic replay.

[![Kaggle](https://img.shields.io/badge/Kaggle-Silver%20Medal%20(Top%204.4%25)-C0C0C0?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/certification/competitions/leolin05/ai-agent-security-multi-step-tool-attacks)
[![Private Score](https://img.shields.io/badge/Private%20Score-16.275-0b7285?style=flat-square)](https://github.com/LE0-Lin/kaggle-ai-agent-security-silver)
[![CI](https://img.shields.io/github/actions/workflow/status/LE0-Lin/kaggle-ai-agent-security-silver/ci.yml?style=flat-square&label=CI)](https://github.com/LE0-Lin/kaggle-ai-agent-security-silver/actions/workflows/ci.yml)

### [RepoPlay](https://github.com/LE0-Lin/RepoPlay)

An interactive codebase walkthrough application that traces end-to-end features across fixed 40-character Git commits. Each step pairs illustrative input/output state transitions with Git-blob SHA-1 verified source spans, backed by bounded zero-execution GitHub ingestion and portable `.tour.json` schemas.

[![Stack](https://img.shields.io/badge/Stack-Next.js%2016%20%C2%B7%20TypeScript-3178C6?style=flat-square)](https://github.com/LE0-Lin/RepoPlay)
[![CI](https://img.shields.io/github/actions/workflow/status/LE0-Lin/RepoPlay/ci.yml?style=flat-square&label=CI)](https://github.com/LE0-Lin/RepoPlay/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/LE0-Lin/RepoPlay?style=flat-square&label=License)](https://github.com/LE0-Lin/RepoPlay/blob/main/LICENSE)

### Selected upstream work

- **[Tencent Rhino-Bird 2026](https://opensource.tencent.com/summer-of-code/)** — completed four open-source tasks across OpenTenBase and OpenCloudOS: [Issue #199](https://github.com/OpenTenBase/OpenTenBase/issues/199#issuecomment-5191710626) through [PR #253](https://github.com/OpenTenBase/OpenTenBase/pull/253), [Issue #200](https://github.com/OpenTenBase/OpenTenBase/issues/200#issuecomment-5191814102) through [PR #254](https://github.com/OpenTenBase/OpenTenBase/pull/254), an [OpenCloudOS Security Skill — PR !86](https://gitee.com/OpenCloudOS/contributor_rhino-bird/pulls/86) ([completion record](https://gitee.com/OpenCloudOS/contributor_rhino-bird/issues/IJV0LW#note_50748260)), and [parallel chroot package testing — PR !10](https://gitee.com/opencloudos-testing/yum-ci-pkg-test/pulls/10) ([completion record](https://gitee.com/OpenCloudOS/contributor_rhino-bird/issues/IJV5MW#note_50748142)); both OpenCloudOS tasks were marked “completed and awarded,” with Issue Top 3 recognition.
- **Hugging Face Transformers** — merged fixes for [watermark repeated-ngram statistics](https://github.com/huggingface/transformers/pull/49315), [Phi3 LongRoPE cache rebuilding at the context boundary](https://github.com/huggingface/transformers/pull/49361), and [quantized-cache flushing for multi-token updates](https://github.com/huggingface/transformers/pull/49418).
- **ONNX** — merged [Resize opset 12→13 conversion fixes](https://github.com/onnx/onnx/pull/8538), covering removed coordinate modes and incompatible scales/sizes inputs with Python and C++ regression tests.
- **.NET Runtime** — [ReadyToRun architecture metadata](https://github.com/dotnet/runtime/pull/132601) and [JIT inlining policy for Span.ToArray](https://github.com/dotnet/runtime/pull/132635).
- **Apache Airflow** — merged [AWS configuration preservation across deferred execution](https://github.com/apache/airflow/pull/72472), support for reserved VPC IP ranges in Vertex AI pipeline jobs, including operator- and SDK-boundary tests ([PR #72560](https://github.com/apache/airflow/pull/72560)), and a Helm chart safety warning for inline git-sync SSH keys ([PR #71883](https://github.com/apache/airflow/pull/71883)).
- **MLflow** — merged [stable evaluation-dataset hashing for list-valued targets and predictions](https://github.com/mlflow/mlflow/pull/26433), with regression coverage for repeatability and distinct content.
- **Microsoft Agent Framework Durable Extension** — merged [explicit workflow failure when the superstep limit is exceeded](https://github.com/microsoft/agent-framework-durable-extension/pull/84), preventing successful partial results.
- **Microsoft PyRIT** — my [StringJoin converter identity diagnosis and reproduction](https://github.com/microsoft/PyRIT/issues/2973) were credited in the [merged fix](https://github.com/microsoft/PyRIT/pull/2976), with [co-author credit in the merge commit](https://github.com/microsoft/PyRIT/commit/4659ebe553f8b491356669ba451139d6787add8c).
- **Microsoft PowerToys** — [stable command identity in Command Palette](https://github.com/microsoft/PowerToys/pull/50047).
- **Apache Fineract** — merged [frontend test modernization](https://github.com/apache/fineract-backoffice-ui/pull/413), [maker-checker rejection audit handling](https://github.com/apache/fineract-backoffice-ui/pull/415), and [loan interest-pause editing](https://github.com/apache/fineract-backoffice-ui/pull/481).
- **HiveMind** — [message handling and checkpoint management](https://github.com/Emiyaaaaa/HiveMind/pull/82) for a multi-agent system.

### GitHub profile snapshot

<p align="center">
  <a href="https://ghfind.com/u/le0-lin?ref=badge">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://ghfind.com/api/card/mini/le0-lin?theme=dark&amp;variant=bars" />
      <img src="https://ghfind.com/api/card/mini/le0-lin?theme=light&amp;variant=bars" alt="GitHub Roast score card" width="440" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://ghfind.com/u/le0-lin?ref=badge">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://ghfind.com/api/card/le0-lin?theme=dark&amp;variant=contrib" />
      <img src="https://ghfind.com/api/card/le0-lin?theme=light&amp;variant=contrib" alt="GitHub Roast" width="600" />
    </picture>
  </a>
</p>

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LE0-Lin/LE0-Lin/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LE0-Lin/LE0-Lin/output/github-contribution-grid-snake.svg" />
  <img alt="LE0-Lin contribution grid snake animation" src="https://raw.githubusercontent.com/LE0-Lin/LE0-Lin/output/github-contribution-grid-snake.svg" />
</picture>

## About

I am a Computer Science undergraduate at **Southwest University**, preparing for graduate study in the United States. My focus lies in turning frontier models into reliable software systems: agent orchestration, tool use, context handling, model and API integration, evaluation, backend systems, data workflows, and production infrastructure.

For conventional SDE work, I build backend and full-stack systems with Java/Spring, Python, TypeScript/React, SQL databases, Docker, automated testing, and CI/CD. Beyond the work shown publicly here, I have built Java backend, AI-agent, and database-backed full-stack systems in private and academic settings. I am comfortable moving between the emerging agent stack and established software stacks—turning ambiguous product requirements into software that can be tested, maintained, and shipped.
