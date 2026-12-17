<!--
  Profile README for github.com/Harshith029
  SVG assets are generated. Edit scripts/gen_assets.py and re-run:
      python scripts/gen_assets.py
  Stats / languages / contribution calendar are built by GitHub Actions
  (.github/workflows/metrics.yml) and committed into assets/.
-->

<div align="center">

<img src="assets/header.svg" width="100%" alt="Harshith"/>

**Pali Krishna Harshith** · Hyderabad, India

B.Tech in Computer Science and Engineering at **Mahindra University** · 2024–2028 (expected)

I build tools for safer database migrations, record matching and service monitoring.
I'm looking for a software engineering internship in summer 2027.

<br/>

<a href="https://github.com/Harshith029?tab=followers"><img src="https://img.shields.io/github/followers/Harshith029?style=flat-square&color=39d353&labelColor=161b22&logo=github&logoColor=white&label=followers"/></a>
<img src="https://komarev.com/ghpvc/?username=Harshith029&color=39d353&style=flat-square&label=profile+views"/>
<a href="https://harshith029.github.io/Portfolio-v2/"><img src="https://img.shields.io/badge/portfolio-projects-39d353?style=flat-square&labelColor=161b22&logo=googlechrome&logoColor=white"/></a>
<a href="mailto:harshith.pali3286@gmail.com"><img src="https://img.shields.io/badge/open_to-internships-58a6ff?style=flat-square&labelColor=161b22"/></a>

</div>

<div align="center"><img src="assets/rule.svg" width="100%" alt=""/></div>

## `$ ls ~/projects`

### [safemigrate-lint](https://github.com/Harshith029/safemigrate-lint) · PostgreSQL migration checks

I published a Python linter that checks SQL for operations that can block reads or writes. It has **32 safety rules** and runs as a GitHub Action, CLI or pre-commit hook. I fixed a duplicate-ID bug by advancing the identity sequence after a backfill. The regression test checks inserts during and after a **25,000-row migration** on PostgreSQL 14–18.

[Install from PyPI](https://pypi.org/project/safemigrate-lint/) · [Regression test](https://github.com/Harshith029/safemigrate-lint/blob/master/tests/integration/test_postgres_claims.py) · [CI results](https://github.com/Harshith029/safemigrate-lint/actions/runs/45051076508)

### [KARMA](https://harshith029.github.io/Portfolio-v2/#project-karma) · Business record matching

**Theme 1 Winner, AI for Bharat Hackathon** · Team Progsolve · May 2026

We built a Python, FastAPI and PostgreSQL service to match businesses across five registries. In our November benchmark, **50,000 synthetic records** modeled on Karnataka registries yielded 941 million possible cross-source pairs. Tax IDs, phonetic name matching and postal codes narrowed the search to **115,101 candidates**. We grouped matches with Union-Find.

I fixed a bug that changed which pairs were selected after a reload. The regression test checks that hashing stable source IDs keeps the selection consistent when database row IDs change.

[Read the project summary](https://harshith029.github.io/Portfolio-v2/#project-karma) · The source repository is private.

### [FAULTLINE](https://github.com/Harshith029/faultline) · Distributed service monitoring

**[Semifinalist (Top 300), AWS 10,000 AIdeas Competition](https://builder.aws.com/content/3BEgQfoDlTFgf6mEH53H9KPrAXR/aideas-top-300-moving-to-the-judging-round)** · March 2026

I built a Node.js agent that ranks services by shifts in latency, errors and retries. It exposes rankings through a REST API, reads from Prometheus and Amazon CloudWatch and includes a React dashboard for simulated outages.

On the Server Machine Dataset, the detector caught **33 of 41 incidents**. A single-metric threshold caught 40. False alerts fell from 1,019 to 544 and F1 rose from 0.135 to 0.239. I use the ranking to guide investigation.

[Read the benchmark](https://github.com/Harshith029/faultline/blob/main/docs/BACKTEST.md) · [AWS competition entry](https://builder.aws.com/content/3AuBMFpv22Kue07Q8ZxD0n1GJGD/aideas-faultline-ai-assisted-predictive-reliability-intelligence-for-distributed-systems)

### [Sentinel](https://github.com/Harshith029/Sentinel) · AI agent security

A Python proxy that tracks the source of inputs to MCP tools. Policies can block a sensitive action when it depends on untrusted content. [View the package on PyPI](https://pypi.org/project/sentinel-prox/).

<details>
<summary><b><code>$ ls ~/projects --all</code></b></summary>

<br/>

| Project | What it does | Stack |
|:---|:---|:---|
| **[OOP Black Box](https://github.com/Harshith029/oop-black-box)** | Interactive models of encapsulation, inheritance and dynamic dispatch | `Java` |
| **[prompt-debugger](https://github.com/Harshith029/prompt-debugger)** | Local-first toolkit for when legitimate prompts trip safeguards | `Python` `LLM` |
| **[Portfolio-v2](https://github.com/Harshith029/Portfolio-v2)** | Personal site, [live](https://harshith029.github.io/Portfolio-v2/) | `HTML` `JS` |
| **[india-runs-track1](https://github.com/Harshith029/india-runs-track1)** | Deterministic candidate discovery and ranking | `Python` `Streamlit` |
| **[nemotron-reasoning-solvers](https://github.com/Harshith029/nemotron-reasoning-solvers)** | Offline pipeline for the NVIDIA Nemotron Reasoning Challenge | `Python` `LLM` |
| **[safemigrate](https://github.com/Harshith029/safemigrate)** | Safety-critical database migration environment for AI agents | `Python` |
| **[UGV-Pathfinding-AI](https://github.com/Harshith029/UGV-Pathfinding-AI)** | Dijkstra + A\* for autonomous vehicle navigation | `Python` |
| **[CSP](https://github.com/Harshith029/CSP)** | Classic Constraint Satisfaction Problem solvers | `Python` |
| **[uninformed-search](https://github.com/Harshith029/uninformed-search)** | Modular BFS / DFS / UCS implementations | `Python` |
| **[aqi-reflex-agent](https://github.com/Harshith029/aqi-reflex-agent)** | Reflex agent computing Air Quality Index from sensor data | `Python` |
| **[paging-adventure](https://github.com/Harshith029/paging-adventure)** | Gamified OS memory-management simulator | `JavaScript` |
| **[Chess-game](https://github.com/Harshith029/Chess-game)** | 2D chess built on HTML5 Canvas | `JavaScript` |

</details>

<div align="center"><img src="assets/rule.svg" width="100%" alt=""/></div>

## `$ ls ~/stack`

| Area | Tools I use |
|:---|:---|
| Languages | Python, Java, SQL, JavaScript, HTML, CSS |
| Web and data | FastAPI, Node.js, React, PostgreSQL, REST APIs |
| Testing and delivery | Git, Docker, GitHub Actions, pytest, Playwright |
| Monitoring | Prometheus, Amazon CloudWatch |

## `$ git log --contributions`

- **listmonk** · I traced out-of-order dates in campaign charts to the Chart.js time axis and submitted a sorting fix with a Playwright test in [PR #3344](https://github.com/knadh/listmonk/pull/3344). The maintainer shipped a separate fix.
- **Enigma Coding Club** · I set up a campus mirror for developer tools used by 20–30 students and made interactive demos and slides for club members to teach programming workshops.

<div align="center"><img src="assets/rule.svg" width="100%" alt=""/></div>

## `$ whoami`

<div align="center">

<img src="assets/neofetch.svg" width="100%" alt="harshith029@github profile card: role, languages, focus, current projects"/>

</div>

<div align="center"><img src="assets/rule.svg" width="100%" alt=""/></div>

## `$ git log --stat`

<div align="center">

<img width="49%" src="assets/metrics.svg" alt="profile metrics"/>
<img width="49%" src="https://streak-stats.demolab.com?user=Harshith029&hide_border=true&background=0D1117&stroke=30363D&ring=39D353&fire=39D353&currStreakLabel=39D353&sideLabels=39D353&currStreakNum=C9D1D9&sideNums=C9D1D9&dates=8B949E" alt="streak"/>

<img width="49%" src="assets/metrics-langs.svg" alt="most used languages"/>

</div>

<div align="center"><img src="assets/rule.svg" width="100%" alt=""/></div>

## `$ git log --graph`

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Harshith029/Harshith029/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Harshith029/Harshith029/output/snake.svg"/>
  <img src="https://raw.githubusercontent.com/Harshith029/Harshith029/output/snake-dark.svg" width="100%" alt="a snake eating my contribution grid"/>
</picture>

<sub>a year of commits, eaten one square at a time, regenerated every 12h by Actions</sub>

</div>

<div align="center"><img src="assets/rule.svg" width="100%" alt=""/></div>

## `$ cat contact.txt`

<div align="center">

<a href="https://www.linkedin.com/in/krishnaharshith/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:harshith.pali3286@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://x.com/HPali3286"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white"/></a>
<a href="https://github.com/Harshith029"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
<a href="https://harshith029.github.io/Portfolio-v2/"><img src="https://img.shields.io/badge/Portfolio-6E40C9?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>

<br/>

<sub>Open to summer 2027 software engineering internships. I’d love to talk about PostgreSQL, testing or service monitoring.</sub>

</div>

<div align="center"><img src="assets/rule.svg" width="100%" alt=""/></div>

## `$ ls ~/badges`

<div align="center">

<table>
  <tr>
    <td align="center">
      <a href="https://cloud.layer5.io/user/6989cfad-e0f4-437f-8071-0133e1f70ad3?tab=badges&badge=certified-meshery-contributor"><img width="175px" height="252px" src="https://badges.layer5.io/assets/badges/certified-meshery-contributor/certified-meshery-contributor.png" alt="Certified Meshery Contributor" /></a><br />
      <sup><a href="https://badges.layer5.io">Get your own badge</a></sup>
    </td>
    <td align="center">
      <a href="https://cloud.layer5.io/user/6989cfad-e0f4-437f-8071-0133e1f70ad3?tab=badges&badge=first-design"><img width="175px" height="252px" src="https://badges.layer5.io/assets/badges/first-design/first-design.png" alt="First Design" /></a><br />
      <sup><a href="https://badges.layer5.io">Get your own badge</a></sup>
    </td>
  </tr>
</table>

</div>

<div align="center">

<img src="assets/rule.svg" width="100%" alt=""/>

<sub><code>harshith029@github:~$</code> thanks for scrolling this far.</sub>

</div>
