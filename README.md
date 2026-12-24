# Daniel Szemerey

I build deep-tech infrastructure and translate it into products.

**[leader0](https://leader0.com)**: a data plane for AI agents. It grew out of the machinery behind Aperiodic. [OpenSpans](https://openspans.com) is its open-source router, and leader0 Logs keeps the full traces.

**[Aperiodic](https://aperiodic.io)**: market microstructure data for quants, where I'm co-founder and co-CEO.

<p>
  <a href="https://leader0.com"><img src="https://img.shields.io/badge/leader0_%E2%80%BA-000?style=for-the-badge" alt="leader0" /></a>
  <a href="https://openspans.com"><img src="https://img.shields.io/badge/OpenSpans_%E2%80%BA-000?style=for-the-badge" alt="OpenSpans" /></a>
  <a href="https://aperiodic.io"><img src="https://img.shields.io/badge/Aperiodic_%E2%80%BA-000?style=for-the-badge" alt="Aperiodic" /></a>
</p>
<p>
  <a href="https://www.linkedin.com/in/daniel-szemerey/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPGNpcmNsZSBjeD0iNS4yIiBjeT0iNC45IiByPSIyLjMiLz48cmVjdCB4PSIzLjIiIHk9IjguNiIgd2lkdGg9IjQiIGhlaWdodD0iMTIuNCIvPjxwYXRoIGQ9Ik05LjYgOC42aDMuOHYxLjhjLjYtMS4xIDItMi4xIDQtMi4xIDMuNiAwIDQuNCAyLjMgNC40IDUuNFYyMWgtNHYtNi40YzAtMS42LS4zLTIuOS0yLTIuOXMtMi4yIDEuMy0yLjIgMi45VjIxaC00eiIvPjwvc3ZnPgo%3D" alt="LinkedIn" /></a>
  <a href="https://x.com/szemyd"><img src="https://img.shields.io/badge/X-000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://substack.com/@danielszemerey"><img src="https://img.shields.io/badge/Substack-FF6719?style=for-the-badge&logo=substack&logoColor=white" alt="Substack" /></a>
  <a href="https://szemerey.eu"><img src="https://img.shields.io/badge/szemerey.eu_%E2%80%BA-555?style=for-the-badge" alt="szemerey.eu" /></a>
</p>

---

### leader0: a data plane for AI agents

We wrote our own message broker for Aperiodic, which handles massive amounts of streaming market data. It's leaderless, so writes keep going when a node fails. Agents produce the same kind of streams with their traces, so we turned it into a data plane for them.

| Product | What it does |
|---|---|
| **[OpenSpans](https://github.com/openspans/openspans)** | Open-source router for AI agent traces. It redacts them once, before any vendor sees them, then sends each tool only what it should see (eg a full copy to your S3 bucket, a sample to Braintrust or Langfuse). Apache-2.0. |
| **[leader0](https://github.com/aperiodic-io/leader0)** | Our leaderless message broker, written in Rust. Any node accepts writes, so there is no leader to elect when one goes down, and every agent session can have its own ordered, replicated stream. Apache-2.0. |
| **[leader0&nbsp;Logs](https://leader0.com/logs)** | Keeps every agent session in full, for years, hosted in the EU or in your own cloud. |

<p>
  <a href="https://github.com/openspans/openspans"><img src="https://img.shields.io/badge/Deploy_OpenSpans_%E2%80%BA-000?style=for-the-badge" alt="Deploy OpenSpans" /></a>
  <a href="https://leader0.com/docs/quickstart"><img src="https://img.shields.io/badge/leader0_quickstart_%E2%80%BA-000?style=for-the-badge" alt="leader0 quickstart" /></a>
  <a href="https://leader0.com/logs"><img src="https://img.shields.io/badge/leader0_Logs_%E2%80%BA-000?style=for-the-badge" alt="leader0 Logs" /></a>
</p>

---

### Aperiodic: market microstructure data for quants

Liquidity and order-flow metrics for crypto and RWA perpetuals on Binance, OKX and Hyperliquid, as parquet, through a CLI, a REST API, a Python SDK and an MCP server. You can try it without an API key:

```bash
curl -fsSL https://raw.githubusercontent.com/aperiodic-io/cli/main/install.sh \
  | INSTALL_DIR="$HOME/.local/bin" bash
aperiodic flow --preview --exchange binance-futures --symbol perpetual-NVDA-USDT:USDT \
  --interval 1h --start-date 2026-07-01 --end-date 2026-07-31 --output-dir ./data
```

<p>
  <a href="https://aperiodic.io/catalog"><img src="https://img.shields.io/badge/Explore_the_Catalog_%E2%80%BA-000?style=for-the-badge" alt="Aperiodic Catalog" /></a>
  <a href="https://aperiodic.io/agents"><img src="https://img.shields.io/badge/For_agents_%E2%80%BA-000?style=for-the-badge" alt="Aperiodic for agents" /></a>
  <a href="https://github.com/aperiodic-io/cli"><img src="https://img.shields.io/badge/CLI_%E2%80%BA-000?style=for-the-badge" alt="Aperiodic CLI" /></a>
</p>

---

### Also

**[Unravel](https://unravel.finance)** (Co-founder): crypto factors and market-neutral portfolios, via API. Open source: [`unravel-client`](https://github.com/unravel-finance/unravel-client), [`api-guide`](https://github.com/unravel-finance/api-guide), [`crypto-predictive-risk-factors`](https://github.com/unravel-finance/crypto-predictive-risk-factors).

**[Unsquared Partners](https://unsquared.finance)** (Partner): quant research on market-neutral, multi-factor crypto strategies.

---

### Research & earlier open source

**[Accelerating Spatial Analysis with Neural Networks](https://github.com/szemyd/neuralnet-vga-analysis)** (MSc thesis, UCL Bartlett): I trained a multilayer perceptron to estimate visibility graph analysis values without computing the graph, which makes spatial analysis fast enough to use while you are still designing. It's trained once and works on any space.

**[`fold`](https://github.com/dream-faster/fold)**: fast adaptive ML for time series. Composite models, online learning, temporal cross-validation. Built when I got tired of tools that assume stationarity.

**[`krisi`](https://github.com/dream-faster/krisi)**: time series evaluation with PDF and web reports. Metrics tracked over time, because a single RMSE tells you nothing about drift.

**[`modular-pipelines`](https://github.com/applied-exploration/modular-pipelines)**: multi-model ensembles and meta-model orchestration.

**[`laplace-gnn-recommendation`](https://github.com/applied-exploration/laplace-gnn-recommendation)**: a self-supervised graph neural network for recommendation, by edge prediction on knowledge graphs.

**[`deep-reinforcement-learning`](https://github.com/szemyd/deep-reinforcement-learning)**: DQN with prioritised experience replay, and DDPG for continuous and multi-agent environments.

---

### Background

**[Health Venture Lab](https://sifted.eu/articles/these-are-the-best-healthtech-accelerators-in-europe)** (Co-founder & CEO, 2018–22): a health-tech accelerator for machine learning in medical imaging, named among Europe's best by Sifted. Ran Reactor with GE Healthcare and EIT Health, and partnered with MIT on impact-driven research.

**Makermap** (Co-founder & CTO, 2017–19): supply chains for hardware startups, the right mix of manufacturers chosen with machine learning. Started at Deep Science Ventures.

**Type Me_** (Co-founder & ML engineer, 2016–17): computational design consultancy, applied R&D in machine learning and robotics for large architecture studios.

**Myalo**: research infrastructure for adaptive time series forecasting. `fold` and `krisi` came out of it.

**UCL Bartlett** (MSc Architectural Computation): genetic algorithms, morphogenetic simulation, L-systems and neural networks. Before that, architectural engineering in Budapest.

**Full-stack**: shipped products end to end in React/TypeScript, Python, Rust and Node.js, from SaaS platforms to VS Code extensions to data pipelines.

---

Berlin · Previously London & Budapest · English, German, Hungarian · [Founders Pledge](https://founderspledge.com) member

*If you work on AI agents (especially for several clients, where each one wants their traces kept, redacted or sent somewhere different) or in systematic trading, I'm always happy to talk. I follow back people who build interesting things.*
