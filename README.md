# Daniel Szemerey

I build infrastructure for data that never stops arriving, and turn it into products.

**[leader0](https://leader0.com)**: a data plane for AI agents. [OpenSpans](https://openspans.com), its open-source router, redacts agents' traces once and sends each tool only its share. leader0 Logs keeps every session for years.

**[Aperiodic](https://aperiodic.io)**: market microstructure data for quants. leader0 grew out of the streaming we built to run it.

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

Aperiodic moves a lot of streaming market data, so we wrote our own broker. AI agents turned out to need the same thing for their traces.

| Product | What it does |
|---|---|
| **[OpenSpans](https://github.com/openspans/openspans)** | Open-source router for AI agent traces. Redacts once, before any vendor sees them, then sends each tool its share: a full copy to your S3 bucket, samples to Braintrust or Langfuse. Apache-2.0. |
| **[leader0](https://github.com/aperiodic-io/leader0)** | The leaderless message broker underneath. Every agent session gets its own ordered, replicated stream, and any node accepts writes, so writing continues through a node failure. Apache-2.0. |
| **[leader0&nbsp;Logs](https://leader0.com/logs)** | Keeps every agent session in full and for years, hosted in the EU or in your own cloud. |

<p>
  <a href="https://github.com/openspans/openspans"><img src="https://img.shields.io/badge/Deploy_OpenSpans_%E2%80%BA-000?style=for-the-badge" alt="Deploy OpenSpans" /></a>
  <a href="https://leader0.com/docs/quickstart"><img src="https://img.shields.io/badge/leader0_quickstart_%E2%80%BA-000?style=for-the-badge" alt="leader0 quickstart" /></a>
  <a href="https://leader0.com/logs"><img src="https://img.shields.io/badge/leader0_Logs_%E2%80%BA-000?style=for-the-badge" alt="leader0 Logs" /></a>
</p>

---

### Aperiodic: market microstructure data for quants

Liquidity and order-flow metrics for crypto and RWA perpetuals on Binance, OKX and Hyperliquid, as parquet, through a CLI, a REST API, a Python SDK and an MCP server. A preview slice needs no API key:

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

**[Accelerating Spatial Analysis with Neural Networks](https://github.com/szemyd/neuralnet-vga-analysis)** (MSc thesis, UCL Bartlett): a multilayer perceptron that estimates visibility graph analysis values without the graph computation, fast enough to make spatial analysis interactive while you design. Trained once, it works on any space.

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

*If you run agents for several clients and each one wants its traces kept, sampled or sent somewhere different, I'd like to hear how you handle it. Same if you work in systematic trading. I follow back people who build interesting things.*
