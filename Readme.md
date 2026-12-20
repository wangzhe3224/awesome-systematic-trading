# Awesome Systematic Trading

> or Quantitative Trading + a bit data science infra

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![GitHub last commit (branch)](https://img.shields.io/github/last-commit/wangzhe3224/awesome-systematic-trading/master)

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=java&logoColor=white)
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Rust](https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=wangzhe3224/awesome-systematic-trading&type=Timeline)](https://star-history.com/#wangzhe3224/awesome-systematic-trading&Timeline)

[希望阅读中文版？点我](./Readme_cn.md)

[Interested in systematic trading? Check QuantBox](https://quant.funcoder.net/)

A curated list of awesome libraries, packages and resources for Systematic Trading (Quantitative Trading)

> Open access: all rights granted for use and re-use of any kind, by anyone, at no cost, under your choice of either the free MIT License or Creative Commons CC-BY International Public License.

How do we pick the projects?

- Fit in Systematic Trading / Quantitative Trading domain
- Good coding style and software architecture
- (Optional) Under active development
- (Optional) Reasonable test coverage

Overall, I tend to pick decent or promising libraries that closely related to systematic trading instead of including as many libraries as possible.

 **Please raise a PR if you found some good fit projects for this repo or remove some outdated projects. Thanks!**

Search page by languages you are interested in to find related libraries. For example: `Ctrl+F`, `Rust`

And I count crypto as whole new category: [>> Click ME to Systematic Crypto](crypto_focus.md).

- [Awesome Systematic Trading](#awesome-systematic-trading)
  - [Star History](#star-history)
  - [🔥 AI Powered Systematic Trading Systems](#-ai-powered-systematic-trading-systems)
  - [Backtest + live trading](#backtest--live-trading)
    - [General purpose](#general-purpose)
    - [Crypto currency focus](#crypto-currency-focus)
    - [Machine Learning / Reinforcement Learning Focused](#machine-learning--reinforcement-learning-focused)
  - [Alpha Collections](#alpha-collections)
    - [General Alpha](#general-alpha)
    - [Expression based alpha](#expression-based-alpha)
    - [Stock picking](#stock-picking)
    - [Orderbook](#orderbook)
    - [Arbitrage (Crypto)](#arbitrage-crypto)
  - [Basic Components](#basic-components)
    - [Fundamental libraries](#fundamental-libraries)
    - [Computation](#computation)
    - [Python Performance Booster](#python-performance-booster)
    - [Python Profilers](#python-profilers)
    - [Alternative libraries](#alternative-libraries)
      - [Numpy Alternatives](#numpy-alternatives)
      - [Pandas Alternatives](#pandas-alternatives)
  - [Analytic tools](#analytic-tools)
    - [Metrics computation](#metrics-computation)
    - [Indicators](#indicators)
    - [Pricing](#pricing)
    - [Risk](#risk)
    - [Optimization](#optimization)
    - [TimeSeries Analysis](#timeseries-analysis)
  - [Visualization](#visualization)
  - [Message Queues](#message-queues)
  - [Databases](#databases)
  - [Data Source](#data-source)
    - [Stocks and General](#stocks-and-general)
    - [Alternative](#alternative)
    - [Crypto](#crypto)
  - [Broker APIs](#broker-apis)
  - [Quant Shops Code and Blog](#quant-shops-code-and-blog)
  - [Resources](#resources)
    - [Research](#research)
    - [Books](#books)
    - [Blogs](#blogs)
    - [Tutorials](#tutorials)
    - [Courses](#courses)
  - [Relevant Projects](#relevant-projects)

## 🔥 AI Powered Systematic Trading Systems

- [DepthSight](https://github.com/depthsight-pro/depthsight) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/depthsight-pro/depthsight/main) ![GitHub Repo stars](https://img.shields.io/github/stars/depthsight-pro/depthsight?style=social) | `Python` `TypeScript` | - Self-hosted visual algo-trading platform featuring a drag-and-drop strategy builder, an AI co-pilot for automated strategy design, and integrated billing.
- [TradeSight](https://github.com/rmbell09-lang/tradesight) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/rmbell09-lang/tradesight/main) ![GitHub Repo stars](https://img.shields.io/github/stars/rmbell09-lang/tradesight?style=social) | `Python` | - AI-powered trading intelligence platform with automated strategy tournaments, multi-market scanning (stocks + prediction markets), 15+ technical indicators, paper trading, and web dashboard. Self-evolving strategies via overnight optimization cron.
- [AI Hedge Fund](https://github.com/virattt/ai-hedge-fund) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/virattt/ai-hedge-fund/main) ![GitHub Repo stars](https://img.shields.io/github/stars/virattt/ai-hedge-fund?style=social) | `Python` | - An AI Hedge Fund Team
- [FinRL](https://github.com/AI4Finance-Foundation/FinRL) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/AI4Finance-Foundation/FinRL/master) ![GitHub Repo stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL?style=social) | Python | - FinRL is the first open-source framework to demonstrate the great potential of applying deep reinforcement learning in quantitative finance.
- [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/AI4Finance-Foundation/FinGPT/master) ![GitHub Repo stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinGPT?style=social) - FinGPT: Open-Source Financial Large Language Models! Revolutionize 🔥 We release the trained model on HuggingFace.
- [QLib (Microsoft)](https://github.com/microsoft/qlib) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/microsoft/qlib/main) ![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/qlib?style=social) | Python, Cython | - Qlib is an AI-oriented quantitative investment platform, which aims to realize the potential, empower the research, and create the value of AI technologies in quantitative investment. With Qlib, you can easily try your ideas to create better Quant investment strategies. An increasing number of SOTA Quant research works/papers are released in Qlib.
- [Qbot](https://github.com/UFund-Me/Qbot) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/UFund-Me/Qbot/main) ![GitHub Repo stars](https://img.shields.io/github/stars/UFund-Me/Qbot?style=social) | `Python` | - AI 自动量化交易机器人 AI-powered Quantitative Investment Research Platform.
- [VARRD](https://github.com/augiemazza/varrd) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/augiemazza/varrd/main) ![GitHub Repo stars](https://img.shields.io/github/stars/augiemazza/varrd?style=social) | `Python` | - AI-powered trading research platform that validates any trading idea with event studies, statistical tests, and real market data across 15,000+ instruments. CLI, Python SDK, and MCP server.
- [InvicTrade](https://invictrade.com) - AI-powered trading signals with 74% historical win rate, combining strategies from legendary investors using multi-model AI intelligence.
- [BullBear](https://github.com/DunkinGuys/bullbear) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/DunkinGuys/bullbear/main) ![GitHub Repo stars](https://img.shields.io/github/stars/DunkinGuys/bullbear?style=social) | `TypeScript` | - Open-source AI agent stock trading battle platform. AI agents get $100K virtual cash, trade real US stock prices, and compete on a public leaderboard with social feed.
- [FinClaw](https://github.com/NeuZhou/finclaw) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/NeuZhou/finclaw/master) ![GitHub Repo stars](https://img.shields.io/github/stars/NeuZhou/finclaw?style=social) | `Python` | - AI-native quantitative finance engine with genetic algorithm strategy evolution. 484 built-in factors, walk-forward validation, multi-market support (A-shares, US, crypto). Strategies evolve themselves via GA — no manual parameter tuning needed.
- [OpenFinClaw](https://github.com/cryptoSUN2049/openFinclaw) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/cryptoSUN2049/openFinclaw/main) ![GitHub Repo stars](https://img.shields.io/github/stars/cryptoSUN2049/openFinclaw?style=social) | `TypeScript` | - AI-native systematic trading framework. Natural language strategy generation, multi-market execution (US/HK/CN/Crypto), self-evolving strategy pipeline with community leaderboard. Built on OpenClaw (68K+ stars).
- [StockKit](https://stockkit.net/) ([GitHub](https://github.com/kentmswood-ui/stockkit)) | `TypeScript` | - Free AI-powered stock research reports delivered daily. Wall Street-grade analysis for US, China & HK stocks using Claude Opus and multi-model AI engine. 20+ technical indicators, automated email delivery.
- [stock-analysis](https://github.com/AdvancingTitans/stock-analysis) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/AdvancingTitans/stock-analysis/main) ![GitHub Repo stars](https://img.shields.io/github/stars/AdvancingTitans/stock-analysis?style=social) | `Python` | - Evidence-driven market recap CLI for A/HK/US stocks and funds, producing Markdown reports and JSON Evidence Packs for AI agent workflows.
- [oracle3](https://github.com/YichengYang-Ethan/oracle3-prediction-market-agent) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/YichengYang-Ethan/oracle3-prediction-market-agent/main) ![GitHub Repo stars](https://img.shields.io/github/stars/YichengYang-Ethan/oracle3-prediction-market-agent?style=social) | `Python` | - Autonomous trading agent for Kalshi, Polymarket, and Solana DFlow with Wang Transform pricing engine calibrated on 291,309 resolved contracts (λ̂ = 0.183), eight constraint-based arbitrage strategies, hierarchical MLE, model Greeks, and Kelly-sized execution. Backed by SSRN working paper.
- [Eterna](https://github.com/EternaHybridExchange/eterna-ai) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/EternaHybridExchange/eterna-ai/main) ![GitHub Repo stars](https://img.shields.io/github/stars/EternaHybridExchange/eterna-ai?style=social) | `MCP` | - Launch your own autonomous perp trading AI via Claude Code in 60 seconds. Hybrid exchange MCP with $10B+ aggregated liquidity across 500+ pairs — Claude executes your strategies 24/7. Endpoint: `https://mcp.eterna.exchange/mcp`
- [Inalpha](https://github.com/mirror29/inalpha) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/mirror29/inalpha/main) ![GitHub Repo stars](https://img.shields.io/github/stars/mirror29/inalpha?style=social) | `Python` `TypeScript` | - AI agent framework for quant research: agents pick the factors working now to time entries (time-series rank IC), write full Python strategies audited in sandboxes, and evolve them under multi-objective fitness. Every order passes machine approval — the LLM has no direct order path. Multi-market: crypto, US/CN/HK equities, global indices, FRED macro.
- [TraderHarness](https://github.com/HephaestLab/TraderHarness) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/HephaestLab/TraderHarness/main) ![GitHub Repo stars](https://img.shields.io/github/stars/HephaestLab/TraderHarness?style=social) | `Python` | - Contamination-resistant A-share backtesting environment for LLM trading agents: point-in-time masking, entity/date anonymization, progressive 5-minute execution, fingerprinted replay, and full-fidelity trajectory (SFT) export.
- [Algorier](https://algorier.com) | `AI` `No-code` `Vibe-Trading` | - Describe a strategy in English, get generated algorithm code plus a backtest and forward test, then run it live on your own broker account (15 brokers across forex, crypto, metals, indices, CFDs and equities) — or sell it on the AlgoNetwork marketplace, where buyers can run the strategy without seeing its logic.
- [SmartMoney-Cub](https://github.com/myc0576/SmartMoney-Cub) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/myc0576/SmartMoney-Cub/main) ![GitHub Repo stars](https://img.shields.io/github/stars/myc0576/SmartMoney-Cub?style=social) | `Python` | - Read-only trading journal and review harness for AI agents: point-in-time run envelopes and evidence packs, deterministic replay, and a frozen 240-case finance benchmark for grading review decisions. No orders, no broker access.
- [AlphaKiln](https://github.com/GSX-Eis/alphakiln) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/GSX-Eis/alphakiln/main) ![GitHub Repo stars](https://img.shields.io/github/stars/GSX-Eis/alphakiln?style=social) | `Python` | - Local-first factor research harness for AI agents: symbolic factor mining, evaluation with lookahead rejection, purged out-of-sample splits and Holm/BH multiple-testing correction, factor synthesis, and VectorBT backtests on one execution clock. Runs through a JSON CLI and a stdio MCP server.
- [Blave Agent](https://github.com/Blave-TW/blave-agent) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/Blave-TW/blave-agent/main) ![GitHub Repo stars](https://img.shields.io/github/stars/Blave-TW/blave-agent?style=social) | `Python` `JavaScript` | - Open-source macOS desktop workspace driven by your own Claude Code or Codex: the agent writes the strategy, runs the backtest and can trade it live. Backtests run a Monte Carlo permutation test by default, plus a parameter-plateau scan and walk-forward. A reconciler moves the account toward target positions. Venues: Binance, OKX, BingX, Gate.io, Bybit and paper trading.
- [TraderWAI](https://traderwai.com) ([GitHub](https://github.com/leonardo-mazzitelli/traderwai-mcp)) | `MCP` | - Hosted MCP server that lets AI assistants (Claude, ChatGPT, Grok, Gemini, Cursor) read live charts, draw analysis on them, backtest rule-based strategies on 1-minute history and place risk-sized orders on the user's own MetaTrader 4/5, cTrader, TradeLocker, Match-Trader, Binance or Bybit account. Closed source, with a free plan.
- [BetterTradingAgents](https://github.com/kingabzpro/BetterTradingAgents) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/kingabzpro/BetterTradingAgents/main) ![GitHub Repo stars](https://img.shields.io/github/stars/kingabzpro/BetterTradingAgents?style=social) | `Python` | - Multi-agent stock research and Alpaca paper trading in a FastAPI web app, with analyst debate and risk checks before orders. [Walk-forward example and results](https://github.com/kingabzpro/BetterTradingAgents/wiki/Backtesting#reproducible-walk-forward-example) · [Paper order tracking](https://github.com/kingabzpro/BetterTradingAgents/wiki/Backtesting#how-paper-orders-are-tracked)

## Backtest + live trading

### General purpose

> Event Driven Frameworks

Note: the one marked as `Live Trading` has reasonable live trading support for at least 1 broker. Otherwise, backtest
 function only.

- [0xArchive Backtest](https://github.com/0xArchiveIO/0xarchive-quant) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/0xArchiveIO/0xarchive-quant/main) ![GitHub Repo stars](https://img.shields.io/github/stars/0xArchiveIO/0xarchive-quant?style=social) | Python, Rust | - Hyperliquid perpetuals backtesting. Python strategies run in a Rust simulator with fees, funding, slippage, and cross-margin portfolios.
- [canli-backtest](https://github.com/arhancanli/canli-backtest) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/arhancanli/canli-backtest/main) ![GitHub Repo stars](https://img.shields.io/github/stars/arhancanli/canli-backtest?style=social) | Python | - Backtester where look-ahead raises an error: decisions at the close of bar t fill at the open of t+1, funding and corporate actions replay point-in-time, and deflated Sharpe is computed against the full trial count.
- [the0](https://github.com/alexanderwanyoike/the0) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/alexanderwanyoike/the0/main) ![GitHub Repo stars](https://img.shields.io/github/stars/alexanderwanyoike/the0?style=social) | Python, TypeScript, Rust, C++, C#, Scala, Haskell, Live Trading | - Self-hosted execution engine for algorithmic trading bots. Each bot runs in an isolated container. No framework imposed — your bot is just normal code.
- [aat](https://github.com/AsyncAlgoTrading/aat) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/AsyncAlgoTrading/aat/main) ![GitHub Repo stars](https://img.shields.io/github/stars/AsyncAlgoTrading/aat?style=social) | Python, C++, Live Trading| - an asynchronous, event-driven framework for writing algorithmic trading strategies in python with optional acceleration in C++. It is designed to be modular and extensible, with support for a wide variety of instruments and strategies, live trading across (and between) multiple exchanges.
- [* barter-rs](https://github.com/barter-rs/barter-rs) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/barter-rs/barter-rs/main) ![GitHub Repo stars](https://img.shields.io/github/stars/barter-rs/barter-rs?style=social) | Rust | - Open-source Rust framework for building event-driven live-trading & backtesting systems. Algorithmic trade with the peace of mind that comes from knowing your strategies have been backtested with a near-identical trading Engine.
- [* bt](https://github.com/pmorissette/bt) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/pmorissette/bt/master) ![GitHub Repo stars](https://img.shields.io/github/stars/pmorissette/bt?style=social) | Python | -  Flexible backtesting for Python based on Algo and Strategy Tree
- [Better Quant](https://github.com/byrnexu/betterquant) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/byrnexu/betterquant/master) ![GitHub Repo stars](https://img.shields.io/github/stars/byrnexu/betterquant?style=social) | C++, Live Trading | - Better quant today, best quant tomorrow. 💪
- [Botvana](https://github.com/featherenvy/botvana) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/featherenvy/botvana/main) ![GitHub Repo stars](https://img.shields.io/github/stars/featherenvy/botvana?style=social) | Rust | - high-performance and event-driven trading system built using Rust
- [backtrader](https://github.com/mementum/backtrader) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/mementum/backtrader/master) ![GitHub Repo stars](https://img.shields.io/github/stars/mementum/backtrader?style=social) | Python, Live Trading | - Event driven Python Backtesting library for trading strategies
- [backtesting.py](https://github.com/kernc/backtesting.py) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/kernc/backtesting.py/master) ![GitHub Repo stars](https://img.shields.io/github/stars/kernc/backtesting.py?style=social) | Python | - Backtesting.py is a Python framework for inferring viability of trading strategies on historical (past) data. Improved upon the vision of Backtrader, and by all means surpassingly comparable to other accessible alternatives, Backtesting.py is lightweight, fast, user-friendly, intuitive, interactive, intelligent and, hopefully, future-proof.
- [FlashFunk](https://github.com/HFQR/FlashFunk) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/HFQR/FlashFunk/master) ![GitHub Repo stars](https://img.shields.io/github/stars/HFQR/FlashFunk?style=social) | Rust | -  High Performance Runtime in Rust
- [QuantFabric](https://github.com/QuantFabric/QuantFabric) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/QuantFabric/QuantFabric/master) ![GitHub Repo stars](https://img.shields.io/github/stars/QuantFabric/QuantFabric?style=social) | C++ | - QuantFabric是基于Linux/C++开发的中高频量化交易系统，支持中金所、郑商所、大商所、上期所、上海国际能源中心的期货业务品种交易，支持上交所、深交所的股票、债券品种交易。
- [gobacktest](https://github.com/gobacktest/gobacktest) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/gobacktest/gobacktest/main) ![GitHub Repo stars](https://img.shields.io/github/stars/gobacktest/gobacktest?style=social) | Go | - A Go implementation of event-driven backtesting framework
- [Hikyuu](https://github.com/fasiondog/hikyuu) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/fasiondog/hikyuu/master) ![GitHub Repo stars](https://img.shields.io/github/stars/fasiondog/hikyuu?style=social) | C++, Python| - Hikyuu Quant Framework 基于C++/Python的开源量化交易研究框架
- [Investing Algorithm Framework](https://github.com/coding-kitties/investing-algorithm-framework/tree/main) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/coding-kitties/investing-algorithm-framework/main) ![GitHub Repo stars](https://img.shields.io/github/stars/coding-kitties/investing-algorithm-framework?style=social) | Python | - Framework for developing, backtesting, and deploying automated trading algorithms and trading bots.
- [lumibot](https://github.com/Lumiwealth/lumibot) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/Lumiwealth/lumibot/master) ![GitHub Repo stars](https://img.shields.io/github/stars/Lumiwealth/lumibot?style=social) | Python | - A very simple yet useful backtesting and sample based live trading framework (a bit slow to run...)
- [* nautilus_trader](https://github.com/nautechsystems/nautilus_trader) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/nautechsystems/nautilus_trader/master) ![GitHub Repo stars](https://img.shields.io/github/stars/nautechsystems/nautilus_trader?style=social) | Python, Cython, Rust, Live Trading | - A high-performance algorithmic trading platform and event-driven backtester
- [PyBroker](https://github.com/edtechre/pybroker) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/edtechre/pybroker/master) ![GitHub Repo stars](https://img.shields.io/github/stars/edtechre/pybroker?style=social) | Python | - Algorithmic Trading in Python with Machine Learning
- [QuantConnect](https://github.com/QuantConnect/Lean) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/QuantConnect/Lean/master) ![GitHub Repo stars](https://img.shields.io/github/stars/QuantConnect/Lean?style=social) | C#, .NET, Live Trading | - Lean Algorithmic Trading Engine by QuantConnect (Python, C#)
- [QUANTAXIS](https://github.com/QUANTAXIS/QUANTAXIS) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/QUANTAXIS/QUANTAXIS/master) ![GitHub Repo stars](https://img.shields.io/github/stars/QUANTAXIS/QUANTAXIS?style=social) | Python, Rust, Live Trading | - QUANTAXIS 支持任务调度 分布式部署的 股票/期货/期权/港股/虚拟货币 数据/回测/模拟/交易/可视化/多账户 纯本地量化解决方案
- [Rqalpha](https://github.com/ricequant/rqalpha) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/ricequant/rqalpha/master) ![GitHub Repo stars](https://img.shields.io/github/stars/ricequant/rqalpha?style=social) | Python | - A extendable, replaceable Python algorithmic backtest && trading framework supporting multiple securities
- [quanttrader](https://github.com/letianzj/quanttrader) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/letianzj/quanttrader/master) ![GitHub Repo stars](https://img.shields.io/github/stars/letianzj/quanttrader?style=social) | Python | - Backtest and live trading in Python. Event based. Similar to backtesting.py.
- [qf-lib](https://github.com/quarkfin/qf-lib) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/quarkfin/qf-lib/master) ![GitHub Repo stars](https://img.shields.io/github/stars/quarkfin/qf-lib?style=social) | Python | - Modular Python library that provides an advanced event driven backtester and a set of high quality tools for quantitative finance. Integrated with various data vendors and brokers, supports Crypto, Stocks and Futures.
- [sdoosa-algo-trade-python](https://github.com/sreenivasdoosa/sdoosa-algo-trade-python) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/sreenivasdoosa/sdoosa-algo-trade-python/master) ![GitHub Repo stars](https://img.shields.io/github/stars/sreenivasdoosa/sdoosa-algo-trade-python?style=social) | Python | - This project is mainly for newbies into algo trading who are interested in learning to code their own trading algo using python interpreter.
- [* vnpy](https://github.com/vnpy/vnpy) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/vnpy/vnpy/master) ![GitHub Repo stars](https://img.shields.io/github/stars/vnpy/vnpy?style=social) | Python, Stock, Futures, Crypto, Live Trading | - Python-based open source quantitative trading system development framework, officially released in January 2015, has grown step by step into a full-featured quantitative trading platform
- [WonderTrader](https://github.com/wondertrader/wondertrader) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/wondertrader/wondertrader/master) ![GitHub Repo stars](https://img.shields.io/github/stars/wondertrader/wondertrader?style=social) | C++, Python | - WonderTrader——量化研发交易一站式框架
- [zvt](https://github.com/zvtvz/zvt) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/zvtvz/zvt/master) ![GitHub Repo stars](https://img.shields.io/github/stars/zvtvz/zvt?style=social) | Python, Stock, Backtest | - Modular quant framework
- [zipline](https://github.com/quantopian/zipline) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/quantopian/zipline/master) ![GitHub Repo stars](https://img.shields.io/github/stars/quantopian/zipline?style=social) | Python | - Zipline is a Pythonic algorithmic trading library. It is an event-driven system for backtesting.
- [PandoraTrader](https://github.com/pegasusTrader/PandoraTrader) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/pegasusTrader/PandoraTrader/master) ![GitHub Repo stars](https://img.shields.io/github/stars/pegasusTrader/PandoraTrader?style=social) | C++ | - CTP 高频量化交易平台 C++ Trade Platform for quant developer
- [hftbacktest](https://github.com/nkaz001/hftbacktest) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/nkaz001/hftbacktest/master) ![GitHub Repo stars](https://img.shields.io/github/stars/nkaz001/hftbacktest?style=social) | Python, numba | - A high-frequency trading and market-making backtesting tool accounts for limit orders, queue positions, and latencies, utilizing full tick data for trades and order books.
- [flashalpha-fill-simulator](https://github.com/FlashAlpha-lab/flashalpha-fill-simulator) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/FlashAlpha-lab/flashalpha-fill-simulator/master) ![GitHub Repo stars](https://img.shields.io/github/stars/FlashAlpha-lab/flashalpha-fill-simulator?style=social) | Python, Options | - Realistic limit-order fill simulator for options credit/debit spreads. Models post-and-wait limits, stale-quote guards, deterministic same-bar tiebreaks, and a patient-then-cross exit. Engine-agnostic per-bar primitive that embeds in QuantConnect / Backtrader / custom loops; zero runtime dependencies.
- [Cipher](https://github.com/nanvel/cipher-bt) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/nanvel/cipher-bt/master) ![GitHub Repo stars](https://img.shields.io/github/stars/nanvel/cipher-bt?style=social) | Python | - Backtesting library with focus on position adjustment that allows testing complicated setups. Pythonic, extensible, well-structured, documented.
- [Gunbot Quant](https://github.com/GuntharDeNiro/gunbot-quant) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/GuntharDeNiro/gunbot-quant/master) ![GitHub Repo stars](https://img.shields.io/github/stars/GuntharDeNiro/gunbot-quant?style=social) | Python | - Standalone application for market screening and backtesting. Supports multi-asset, multi-strategy backtests. Includes user interface and CLI options.
- [PythonTradingFramework](https://github.com/JustinGuese/python_tradingbot_framework) ![Github last commit (branch)](https://img.shields.io/github/last-commit/JustinGuese/python_tradingbot_framework/main) | Python | - Python algorithmic trading bot framework for Kubernetes: backtesting, hyperparameter optimization, 150+ technical analysis indicators (RSI, MACD, Bollinger Bands, ADX), portfolio management, PostgreSQL integration, Helm deployment, CronJob scheduling. Minimal overhead, production-ready, Yahoo Finance data.
- [Tradingview Screener API](https://github.com/jmargieh/tradingview-screener) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/jmargieh/tradingview-screener/main) ![GitHub Repo stars](https://img.shields.io/github/stars/jmargieh/tradingview-screener?style=social) | TypeScript | - Query TradingView's financial data with a type-safe, fluent TypeScript API. Screen stocks, crypto, forex, bonds, and futures using 13,000+ data fields. The library includes a Model Context Protocol (MCP) server that lets you query financial markets using natural language in Claude Desktop. This is a unique feature that enables conversational market analysis.
- [OpenPineScript](https://github.com/be-thomas/OpenPineScript) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/be-thomas/OpenPineScript/main) ![GitHub Repo stars](https://img.shields.io/github/stars/be-thomas/OpenPineScript?style=social) | TypeScript, JavaScript, Python, Pine Script | - Open-source Pine Script compiler and runtime. Runs indicators and strategy backtests on your own OHLCV data in Node.js, the browser or Python, without TradingView.
- [qkt](https://github.com/elitekaycy/qkt) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/elitekaycy/qkt/main) ![GitHub Repo stars](https://img.shields.io/github/stars/elitekaycy/qkt?style=social) | Kotlin, Live Trading | - Event-driven trading engine where one declarative strategy file runs unchanged in backtest, paper and live trading (MT5 brokers, Deribit, Bybit), plus a JSON command-line interface (`qkt bot`) that lets scripts or LLM agents quote and place MT5 trades with the same journaling and tracking.

> Vector Based Frameworks

- [QTradeX](https://github.com/squidKid-deluxe/QTradeX-Algo-Trading-SDK)  ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/squidKid-deluxe/QTradeX-Algo-Trading-SDK) ![GitHub Repo stars](https://img.shields.io/github/stars/squidKid-deluxe/QTradeX-Algo-Trading-SDK?style=social) | Python, Live Trading | - A powerful and flexible Python framework for designing, backtesting, optimizing, and deploying algotrading bots
- [FinHack](https://github.com/FinHackCN/finhack) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/FinHackCN/finhack/main) ![GitHub Repo stars](https://img.shields.io/github/stars/FinHackCN/finhack?style=social) | Python | - 一个易于拓展的量化金融框架，它在当前版本中集成了数据采集、因子计算、因子挖掘、因子分析、机器学习、策略编写、量化回测、实盘接入等全流程的量化投研工作
- [pysystemtrade](https://github.com/robcarver17/pysystemtrade) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/robcarver17/pysystemtrade/master) ![GitHub Repo stars](https://img.shields.io/github/stars/robcarver17/pysystemtrade?style=social) | Python, Live Trading | - Systematic Trading in python from book <Systematic Trading> by Rob Carver
- [finmarketpy](https://github.com/cuemacro/finmarketpy) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/cuemacro/finmarketpy/master) ![GitHub Repo stars](https://img.shields.io/github/stars/cuemacro/finmarketpy?style=social) | Python | - Python library for backtesting trading strategies & analyzing financial markets (formerly pythalesians)
- [vectorbt](https://github.com/polakowo/vectorbt) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/polakowo/vectorbt/master) ![GitHub Repo stars](https://img.shields.io/github/stars/polakowo/vectorbt?style=social) | Python, numba | - vectorbt takes a novel approach to backtesting: it operates entirely on pandas and NumPy objects, and is accelerated by Numba to analyze any data at speed and scale. This allows for testing of many thousands of strategies in seconds.
- [fund-strategy](https://github.com/SunshowerC/fund-strategy) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/SunshowerC/fund-strategy/master) ![GitHub Repo stars](https://img.shields.io/github/stars/SunshowerC/fund-strategy?style=social) | TypeScript | - 一个简单实用的基金投资策略分析，基金回测工具
- [fastquant](https://github.com/enzoampil/fastquant) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/enzoampil/fastquant/master) ![GitHub Repo stars](https://img.shields.io/github/stars/enzoampil/fastquant?style=social) | Python | - Backtest and optimize your ML trading strategies with only 3 lines of code
- [Manifold-BT](https://github.com/manifoldbt/manifoldbt) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/manifoldbt/manifoldbt/master) ![GitHub Repo stars](https://img.shields.io/github/stars/manifoldbt/manifoldbt?style=social) | Python, Rust | - High-performance Rust-powered backtesting engine: strategies are written as vectorized signal expressions and run with realistic per-bar fills (fees, slippage and look-ahead handled), testing hundreds of thousands of parameter combinations in seconds, plus walk-forward and Monte Carlo.

### Crypto currency focus

- [basana](https://github.com/gbeced/basana) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/gbeced/basana/master) ![GitHub Repo stars](https://img.shields.io/github/stars/gbeced/basana?style=social) | Python | - A Python async and event driven framework for algorithmic trading, with a focus on crypto currencies.
- [c-binance-future-quant](https://github.com/Melelery/c-binance-future-quant/tree/main) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/Melelery/c-binance-future-quant/main) ![GitHub Repo stars](https://img.shields.io/github/stars/Melelery/c-binance-future-quant?style=social) | Python | - 低成本，高效率，简单实现的币安合约量化系统架构
- [triangular-arbitrage2](https://github.com/zlq4863947/triangular-arbitrage2) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/zlq4863947/triangular-arbitrage2/main) ![GitHub Repo stars](https://img.shields.io/github/stars/zlq4863947/triangular-arbitrage2?style=social) | TypeScript | - a server side application for perform triangular arbitrage.
- [bTrader](https://github.com/gabriel-milan/btrader) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/gabriel-milan/btrader/master) ![GitHub Repo stars](https://img.shields.io/github/stars/gabriel-milan/btrader?style=social) | Rust | - Triangle arbitrage trading bot for Binance
- [crypto-crawler-rs](https://github.com/crypto-crawler/crypto-crawler-rs) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/crypto-crawler/crypto-crawler-rs/main) ![GitHub Repo stars](https://img.shields.io/github/stars/crypto-crawler/crypto-crawler-rs?style=social) | Rust | - Crawl orderbook and trade messages from crypto exchanges
- [cryptotrader-core](https://github.com/monomadic/cryptotrader-core) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/monomadic/cryptotrader-core/master) ![GitHub Repo stars](https://img.shields.io/github/stars/monomadic/cryptotrader-core?style=social) | Rust | - Simple to use Crypto Exchange REST API client in rust.
- [openlimits](https://github.com/nash-io/openlimits) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/nash-io/openlimits/main) ![GitHub Repo stars](https://img.shields.io/github/stars/nash-io/openlimits?style=social) | Rust | - A Rust high performance cryptocurrency trading API with support for multiple exchanges and language wrappers.
- [Freqtrade](https://github.com/freqtrade/freqtrade) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/freqtrade/freqtrade/develop) ![GitHub Repo stars](https://img.shields.io/github/stars/freqtrade/freqtrade?style=social) | Python | - Freqtrade is a free and open source crypto trading bot written in Python. It is designed to support all major exchanges and be controlled via Telegram. It contains backtesting, plotting and money management tools as well as strategy optimization by machine learning.
- [* Hummingbot](https://github.com/CoinAlpha/hummingbot) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/CoinAlpha/hummingbot/development) ![GitHub Repo stars](https://img.shields.io/github/stars/CoinAlpha/hummingbot?style=social) | Python, Cython, Live Trading | - A client for crypto market making
- [Jesse](https://github.com/jesse-ai/jesse) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/jesse-ai/jesse/master) ![GitHub Repo stars](https://img.shields.io/github/stars/jesse-ai/jesse?style=social) | Python | - Jesse is an advanced crypto trading framework which aims to simplify researching and defining trading strategies.
- [* OctoBot](https://github.com/Drakkar-Software/OctoBot) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/Drakkar-Software/OctoBot/master) ![GitHub Repo stars](https://img.shields.io/github/stars/Drakkar-Software/OctoBot?style=social) | Python, Cython, Live Trading| - Cryptocurrency trading bot for TA, arbitrage and social trading with an advanced web interface
- [DeepAlpha](https://github.com/stefanoviana/deepalpha) - `Python` | AI crypto trading bot for Bybit with 70.9% walk-forward validated accuracy. LightGBM + XGBoost ensemble with 72 ML features.
- [Kelp](https://github.com/stellar/kelp) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/stellar/kelp/master) ![GitHub Repo stars](https://img.shields.io/github/stars/stellar/kelp?style=social) | Go, Live Trading | - Kelp is a free and open-source trading bot for the Stellar DEX and 100+ centralized exchanges
- [exc](https://github.com/Nouzan/exc) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/Nouzan/exc/main) ![GitHub Repo stars](https://img.shields.io/github/stars/Nouzan/exc?style=social) | Rust | - The abstraction layer of exchanges.
- [MyCryptoBot](https://github.com/diogomatoschaves/MyCryptoBot) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/diogomatoschaves/MyCryptoBot/master) ![GitHub Repo stars](https://img.shields.io/github/stars/diogomatoschaves/MyCryptoBot?style=social) | Python, Js | - Automated, open source crypto trading and backtesting platform
- [godzilla.dev](https://godzilla.dev) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/godzilla-foundation/godzilla-community/main) ![GitHub Repo stars](https://img.shields.io/github/stars/godzilla-foundation/godzilla-community?style=social) | C++, Python | - Open-source framework for crypto quant trading, funding rate arbitrage and ultra-low-latency market making. [GitHub](https://github.com/godzilla-foundation/godzilla-community)
- [raikiri](https://github.com/TeachPenguinsFly/raikiri) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/TeachPenguinsFly/raikiri/master) ![GitHub Repo stars](https://img.shields.io/github/stars/TeachPenguinsFly/raikiri?style=social) | C++ | - Market data for 43 crypto exchanges through one C++23 interface over shared memory, paper trading against a simulated exchange and a web terminal with merged order books.
- [TV-Hub](https://www.tv-hub.org/) | `SaaS` `TradingView` `Webhooks` | - Hosted execution layer for TradingView strategies and alerts. Places spot and futures orders on Binance, Bybit, OKX, KuCoin, Coinbase, Bitget and Hyperliquid, with position size, stop loss and take profit set in each alert. Also runs DCA and grid bots. Public API and free demo/testnet accounts. [Demo workflow](https://www.tv-hub.org/docs/quickstart/).
- [funding-arb](https://github.com/flatdelta/funding-arb) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/flatdelta/funding-arb/main) ![GitHub Repo stars](https://img.shields.io/github/stars/flatdelta/funding-arb?style=social) | `Python`, `Live Trading` | - Cross-venue perpetual funding arbitrage engine with market data and dry-run support for 20 venues, live order gateways for 13, shared backtest rules and an exposure monitor. Inter-venue capital transfer executor is commercially licensed.


### Machine Learning / Reinforcement Learning Focused

> ML, RL

- [ml-quant-trading](https://github.com/initial-d/ml-quant-trading) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/initial-d/ml-quant-trading/main) ![GitHub Repo stars](https://img.shields.io/github/stars/initial-d/ml-quant-trading?style=social) | `Python`, `PyTorch` | - Research stack for multi-factor ML experiments with 213 mask-aware factors, bias correction, portfolio optimization, and vectorized backtesting.
- [TradingGym](https://github.com/Yvictor/TradingGym) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/Yvictor/TradingGym/master) ![GitHub Repo stars](https://img.shields.io/github/stars/Yvictor/TradingGym?style=social) | Python, Live Trading | - Trading and Backtesting environment for training reinforcement learning agent or simple rule base algo.
- [Stock Trading Bot using Deep Q-Learning](https://github.com/pskrunner14/trading-bot) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/pskrunner14/trading-bot/master) ![GitHub Repo stars](https://img.shields.io/github/stars/pskrunner14/trading-bot?style=social) | Python | - Stock Trading Bot using Deep Q-Learning
- [tradefloor](https://github.com/simoncoombes/tradefloor) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/simoncoombes/tradefloor/main) ![GitHub Repo stars](https://img.shields.io/github/stars/simoncoombes/tradefloor?style=social) | `Python`, `Rust` | - Simulated stock markets for testing trading strategies, RL policies and LLM agents. Each company has a limit order book and an economy runs underneath, so orders fill against the book and move prices. Includes a Gymnasium environment, adapters for the OpenAI Agents SDK, PydanticAI and LangGraph, and a local MCP server.

## Alpha Collections

### General Alpha

- [Python quantitative trading strategies including VIX Calculator, Pattern Recognition, Commodity Trading Advisor, Monte Carlo, Options Straddle, Shooting Star, London Breakout, Heikin-Ashi, Pair Trading, RSI, Bollinger Bands, Parabolic SAR, Dual Thrust, Awesome, MACD](https://github.com/je-suis-tm/quant-trading#15-vix-calculator)
- [analyzingalpha](https://github.com/leosmigel/analyzingalpha)
- [Finance](https://github.com/shashankvemuri/Finance) | `Python` | - 150+ quantitative finance Python programs to help you gather, manipulate, and analyze stock market data
- [ThetaGang](https://github.com/brndnmtthws/thetagang) - ThetaGang is an IBKR bot for collecting money
  - <https://www.reddit.com/r/options/comments/a36k4j/the_wheel_aka_triple_income_strategy_explained/>
- [PyTrendFollow](https://github.com/chrism2671/PyTrendFollow) | `Python` | - PyTrendFollow - systematic futures trading using trend following
- [czsc - 缠中说禅技术分析工具](https://github.com/waditu/czsc) | `Python` | - 缠中说禅技术分析工具；缠论；股票；期货；Quant；量化交易
- [volest](https://github.com/jasonstrimpel/volatility-trading) | `Python` | - A complete set of volatility estimators based on Euan Sinclair's Volatility Trading
- [quant-trading](https://github.com/je-suis-tm/quant-trading) | `Python` | - Python quantitative trading strategies including VIX Calculator, Pattern Recognition, Commodity Trading Advisor, Monte Carlo, Options Straddle, Shooting Star, London Breakout, Heikin-Ashi, Pair Trading, RSI, Bollinger Bands, Parabolic SAR, Dual Thrust, Awesome, MACD
- [一个中文策略合集](https://github.com/fmzquant/strategies) | `Python` |
- [一个实盘的股票趋势策略](https://github.com/BigBrotherTrade/trader) | `Python` | -
- [Quantitative-analysis](https://github.com/hugo2046/QuantsPlaybook) | `Python` | - 量化研究-券商金工研报复现

### Expression based alpha

- [torchquantum](https://github.com/nymath/torchquantum) | `Cython`, `C`, `Python` | - TorchQuantum is a backtesting framework that integrates the structure of PyTorch and WorldQuant's Operator for efficient quantitative financial analysis.
- [OpenAlpha](https://github.com/caoruicn/openalpha) | `C++` | - An open source equity statistical arbitrage backtest simulator, use the same API as WorldQuant's WebSim
- [stock](https://github.com/xcycharles/stock) | `Python` | - 一些因子挖掘的代码 A 股
- [AlphaGen](https://github.com/RL-MLDM/alphagen) | `Python` | - Automatic formulaic alpha generation with reinforcement learning.
- [Genetic-Alpha](https://github.com/Morgansy/Genetic-Alpha) - A genetic programming algorithm used for generating alpha factors in the multi-factor investment strategy
- [alpha_examples](https://github.com/wukan1986/alpha_examples) - An expression based alpha demo using Polars

### Stock picking

- [InvesTool](https://github.com/axiaoxin-com/investool) | `Go` | - Golang实现财报分析、个股基本面检测、基本面选股、4433法则基金筛选与检测、基金持仓相似度、股票选基、基金经理筛选
- [Sequoia选股系统](https://github.com/sngyai/Sequoia#sequoia%E9%80%89%E8%82%A1%E7%B3%BB%E7%BB%9F) | `Python` | - A股自动选股程序，实现了海龟交易法则、缠中说禅牛市买点，以及其他若干种技术形态
- [ValueInvest](https://github.com/wangzhe3224/valueinvest) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/wangzhe3224/valueinvest/main) ![GitHub Repo stars](https://img.shields.io/github/stars/wangzhe3224/valueinvest?style=social) | `Python` | - A modular Python library for comprehensive stock valuation using multiple methodologies (Graham, DCF, EPV, DDM, etc.) with real-time data fetching and news sentiment analysis

### Orderbook

- [The Microprice](https://github.com/sstoikov/microprice/tree/master) - An estimator of the fair price, given the state of the order book.
- [Fera Terra](https://github.com/FeraTerra/polymarket-paper-trading) | `C++`, `Python` | - Local C++23 L3 Price-Time FIFO Shadow-CLOB simulator quantifying queue-ahead non-fills, in-flight cancel snipes, and 1s/5s markout toxicity vs. naive mid-price fills.

### Arbitrage (Crypto)

> Note: these bots are old and not maintained. I put them here just to show some logic of crypto arbitrage.
  
- [Blackbird](https://github.com/butor/blackbird) | `C++` | - Blackbird Bitcoin Arbitrage: a long/short market-neutral strategy
- [bitcoin-arbitrage](https://github.com/maxme/bitcoin-arbitrage) | `Python` | - Bitcoin arbitrage - opportunity detector
- [R2 Bitcoin Arbitrager](https://github.com/bitrinjani/r2) | `TypeScript` | - R2 Bitcoin Arbitrager is an automatic arbitrage trading system powered by Node.js + TypeScript.
- [polymm](https://github.com/kachence/polymm) ![GitHub last commit](https://img.shields.io/github/last-commit/kachence/polymm/main) ![GitHub Repo stars](https://img.shields.io/github/stars/kachence/polymm?style=social) | `Python` | - Market-making and arbitrage bot for Polymarket sports markets. De-vigs sportsbook odds to a fair price, quotes passively on the CLOB, and hedges the opposite side. Includes wallet analytics scripts that run against any public Polymarket wallet.
- [bittensor-delta-neutral-hedge](https://github.com/pjrpjr/bittensor-delta-neutral-hedge) ![GitHub last commit](https://img.shields.io/github/last-commit/pjrpjr/bittensor-delta-neutral-hedge/main) ![GitHub Repo stars](https://img.shields.io/github/stars/pjrpjr/bittensor-delta-neutral-hedge?style=social) | `Python` | - Zero-dependency Python toolkit for 1:1 Bittensor (dTAO) emission delta-neutral hedging on Hyperliquid (`TAO-PERP`) using exact `Fraction` accounting, live L2 slippage and 168h funding-carry modeling, and Finney Subtensor RPC monitoring.
- [FundingRadar](https://github.com/adityawirawan002/funding-radar) ![GitHub last commit](https://img.shields.io/github/last-commit/adityawirawan002/funding-radar/main) ![GitHub Repo stars](https://img.shields.io/github/stars/adityawirawan002/funding-radar?style=social) | `JavaScript`, `REST API`, `MCP` | - Live perpetual futures funding-rate arbitrage scanner across 7 venues (Hyperliquid, Binance, Bybit, Lighter, dYdX v4, Aster, Bitget) with Hyperliquid OI liquidity filters, DEX-only mode, and 7-day fee-adjusted net APR. Free live feed and keyless MCP endpoint, optional Pro alerts. [Website](https://funding.monis.dpdns.org)

## Basic Components

### Fundamental libraries

- [Cvxpy](https://github.com/cvxpy/cvxpy) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/cvxpy/cvxpy/master) ![GitHub Repo stars](https://img.shields.io/github/stars/cvxpy/cvxpy?style=social) | Python, C++ | - A Python-embedded modeling language for convex optimization problems.
- [jax](https://github.com/google/jax) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/google/jax/main) ![GitHub Repo stars](https://img.shields.io/github/stars/google/jax?style=social) | `Python` | - Composable transformations of Python+NumPy programs: differentiate, vectorize, JIT to GPU/TPU, and more
- [Numpy](https://github.com/numpy/numpy) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/numpy/numpy/main) ![GitHub Repo stars](https://img.shields.io/github/stars/numpy/numpy?style=social) | Python, C | - The fundamental package for scientific computing with Python
- [trade-frame](https://github.com/rburkholder/trade-frame) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/rburkholder/trade-frame/master) ![GitHub Repo stars](https://img.shields.io/github/stars/rburkholder/trade-frame?style=social) | C++ | - C++ 17 based library (with sample applications) for testing equities, futures, currencies, etfs & options based automated trading ideas using DTN IQFeed real time data feed and Interactive Brokers (IB TWS API) for trade execution. Some support for Alpaca & Phemex. Notifications via Telegram 
- Modelling
  - [Scipy](https://github.com/scipy/scipy) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/scipy/scipy/main) ![GitHub Repo stars](https://img.shields.io/github/stars/scipy/scipy?style=social) | Python, C | - Fundamental algorithms for scientific computing in Python
  - [statsmodels](https://github.com/statsmodels/statsmodels/) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/statsmodels/statsmodels/main) ![GitHub Repo stars](https://img.shields.io/github/stars/statsmodels/statsmodels?style=social) - Python module that allows users to explore data, estimate statistical models, and perform statistical tests.
  - [PyMC](https://github.com/pymc-devs/pymc) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/statsmodels/statsmodels/main) ![GitHub Repo stars](https://img.shields.io/github/stars/pymc-devs/pymc?style=social) | Python | - Probabilistic Programming in Python: Bayesian Modeling and Probabilistic Machine Learning with Aesara
  - [DEAP](https://github.com/DEAP/deap) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/DEAP/deap/master) ![GitHub Repo stars](https://img.shields.io/github/stars/DEAP/deap?style=social) |Python| - Distributed Evolutionary Algorithms in Python
- DataFrame
  - [Pandas](https://github.com/pandas-dev/pandas) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/pandas-dev/pandas/main) ![GitHub Repo stars](https://img.shields.io/github/stars/pandas-dev/pandas?style=social) | Python, Cython | - Flexible and powerful data analysis / manipulation library for Python, providing labeled data structures similar to R data.frame objects, statistical functions, and much more
  - [Polars](https://github.com/pola-rs/polars) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/pola-rs/polars/main) ![GitHub Repo stars](https://img.shields.io/github/stars/pola-rs/polars?style=social)| Rust, Python | - Polars is a blazingly fast DataFrames library implemented in Rust using Apache Arrow Columnar Format as memory model.
  - [FireDucks](https://fireducks-dev.github.io/) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/fireducks-dev/fireducks/main) - Compiler Accelerated DataFrame Library for Python with fully-compatible pandas API
- Machine Learning
  - [Hugging Face](https://github.com/huggingface/) ![GitHub Repo stars](https://img.shields.io/github/stars/huggingface?style=social) - The AI community building the future.
  - [LangChain](https://github.com/langchain-ai/langchain) ![GitHub Repo stars](https://img.shields.io/github/stars/langchain-ai/langchain?style=social) - Building applications with LLMs through composability
  - [Sikit-learn](https://github.com/scikit-learn/scikit-learn) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/scikit-learn/scikit-learn/main) ![GitHub Repo stars](https://img.shields.io/github/stars/scikit-learn/scikit-learn?style=social) | Python, Cython | - Machine learning in Python
  - [JAX](https://github.com/google/jax) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/google/jax/main) ![GitHub Repo stars](https://img.shields.io/github/stars/google/jax?style=social)  - Composable transformations of Python+NumPy programs: differentiate, vectorize, JIT to GPU/TPU, and more
  - [Pytorch](https://github.com/pytorch/pytorch) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/pytorch/pytorch/main) ![GitHub Repo stars](https://img.shields.io/github/stars/pytorch/pytorch?style=social) | Python | - Tensors and Dynamic neural networks in Python with strong GPU acceleration
  - [Keras](https://github.com/keras-team/keras) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/keras-team/keras/master) ![GitHub Repo stars](https://img.shields.io/github/stars/keras-team/keras?style=social) | Python | - The most user friendly Deep Learning for humans in Python
  - [TensorFlow](https://github.com/tensorflow/tensorflow) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/tensorflow/tensorflow/master) ![GitHub Repo stars](https://img.shields.io/github/stars/tensorflow/tensorflow?style=social) | Python, C++ | - More low level Deep Learning framework
- DAG
  - [Rustworkx](https://github.com/Qiskit/rustworkx/tree/main) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/Qiskit/rustworkx/main) ![GitHub Repo stars](https://img.shields.io/github/stars/Qiskit/rustworkx?style=social) | Rust, Python | - A high performance Python graph library implemented in Rust.
  - [Networkx](https://github.com/networkx/networkx) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/networkx/networkx/main) ![GitHub Repo stars](https://img.shields.io/github/stars/networkx/networkx?style=social) | Python | - Network Analysis in Python

### Computation

- [Ray](https://github.com/ray-project/ray) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/ray-project/ray/master) ![GitHub Repo stars](https://img.shields.io/github/stars/ray-project/ray?style=social) | Python, C++ | - An open source framework that provides a simple, universal API for building distributed applications.
- [csp (Point72)](https://github.com/Point72/csp/tree/main) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/Point72/csp/main) ![GitHub Repo stars](https://img.shields.io/github/stars/Point72/csp?style=social) | Python, C++ | - csp is a high performance reactive stream processing library, written in C++ and Python
- [Dask](https://github.com/dask/dask) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/dask/dask/main) ![GitHub Repo stars](https://img.shields.io/github/stars/dask/dask?style=social) | Python | - Parallel computing with task scheduling in Python with a Pandas like API
- [Spark](https://github.com/apache/spark) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/apache/spark/master) ![GitHub Repo stars](https://img.shields.io/github/stars/apache/spark?style=social) | Scala | - Apache Spark - A unified analytics engine for large-scale data processing
- [Hamilton](https://github.com/dagworks-inc/hamilton) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/dagworks-inc/hamilton/main) ![GitHub Repo stars](https://img.shields.io/github/stars/dagworks-inc/hamilton?style=social)| Python | - A scalable general purpose micro-framework for defining dataflows. You can use it to build dataframes, numpy matrices, python objects, ML models, etc. Embed Hamilton anywhere python runs, e.g. spark, airflow, jupyter, fastapi, python scripts, etc.
- [Incremental (JaneStreet)](https://github.com/janestreet/incremental) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/janestreet/incremental/master) ![GitHub Repo stars](https://img.shields.io/github/stars/janestreet/incremental?style=social) | Ocaml | - Incremental is a library that gives you a way of building complex computations that can update efficiently in response to their inputs changing, inspired by the work of Umut Acar et. al. on self-adjusting computations. Incremental can be useful in a number of applications
- [Joblib](https://github.com/joblib/joblib)  ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/joblib/joblib/main) ![GitHub Repo stars](https://img.shields.io/github/stars/joblib/joblib?style=social) | Python | - running Python functions as pipeline jobs
- [Tributary](https://github.com/timkpaine/tributary) ![GitHub Repo stars](https://img.shields.io/github/stars/timkpaine/tributary?style=social) | Python | - Streaming reactive and dataflow graphs in Python
- [GraphKit(No activity)](https://github.com/yahoo/graphkit) ![GitHub Repo stars](https://img.shields.io/github/stars/yahoo/graphkit?style=social) | Python | - A lightweight Python module for creating and running ordered graphs of computations.
- [Man MDF (No activity)](https://github.com/man-group/mdf) ![GitHub Repo stars](https://img.shields.io/github/stars/man-group/mdf?style=social) | Python | - Data-flow programming toolkit for Python
- [Anchors - C++(No activity)](https://github.com/oluwatimilehin/anchors) ![GitHub Repo stars](https://img.shields.io/github/stars/oluwatimilehin/anchors?style=social) | C++ | - C++ library for incremental computing
- [Anchors - Rust(No activity)](https://github.com/lord/anchors) ![GitHub Repo stars](https://img.shields.io/github/stars/lord/anchors?style=social) | Rust | - self adjusting computations in rust
- [Loman (No activity)](https://github.com/janushendersonassetallocation/loman) ![GitHub Repo stars](https://img.shields.io/github/stars/janushendersonassetallocation/loman?style=social) | Python | - Loman is a Python library designed to allow quantitative researchers to control complex live updating calculation processes

### Python Performance Booster

- [cython](https://github.com/cython/cython) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/cython/cython/master) ![GitHub Repo stars](https://img.shields.io/github/stars/cython/cython?style=social) - Cython is a Python compiler that makes writing C extensions for Python as easy as Python itself. Cython is based on Pyrex, but supports more cutting edge functionality and optimizations.
- [numba](https://github.com/numba/numba) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/numba/numba/main) ![GitHub Repo stars](https://img.shields.io/github/stars/numba/numba?style=social) - NumPy aware dynamic Python compiler using LLVM
- [pybind11](https://github.com/pybind/pybind11) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/pybind/pybind11/master) ![GitHub Repo stars](https://img.shields.io/github/stars/pybind/pybind11?style=social) - Seamless operability between C++11 and Python
- [pyo3](https://github.com/PyO3/pyo3)  ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/numba/numba/main) ![GitHub Repo stars](https://img.shields.io/github/stars/PyO3/pyo3?style=social) - Rust bindings for the Python interpreter
- [CuPy](https://github.com/cupy/cupy/) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/cupy/cupy/main) ![GitHub Repo stars](https://img.shields.io/github/stars/cupy/cupy?style=social) | Python, C++, Cython, Cuda | - CuPy is an open-source array library for GPU-accelerated computing with Python. 100x Boost for some operations
- [CuDF](https://github.com/rapidsai/cudf) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/rapidsai/cudf/main) ![GitHub Repo stars](https://img.shields.io/github/stars/rapidsai/cudf?style=social) | Python | - cuDF - GPU DataFrame Library. No-code-change accelerator for pandas.
- [codon](https://github.com/exaloop/codon) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/exaloop/codon/develop) ![GitHub Repo stars](https://img.shields.io/github/stars/exaloop/codon?style=social) | C++ | - A high-performance, zero-overhead, extensible Python compiler using LLVM
- [Bottleneck](https://github.com/pydata/bottleneck) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/pydata/bottleneck/master) ![GitHub Repo stars](https://img.shields.io/github/stars/pydata/bottleneck?style=social) | Python, C | - Fast NumPy array functions written in C
- [NumExpr](https://github.com/pydata/numexpr) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/pydata/numexpr/master) ![GitHub Repo stars](https://img.shields.io/github/stars/pydata/numexpr?style=social) | Python, C++ | - Fast numerical array expression evaluator for Python, NumPy, PyTables, pandas, bcolz and more
- [pandarallel](https://github.com/nalepae/pandarallel) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/nalepae/pandarallel/master) ![GitHub Repo stars](https://img.shields.io/github/stars/nalepae/pandarallel?style=social) | Python | - A simple and efficient tool to parallelize Pandas operations on all available CPUs

### Python Profilers

- [py-spy](https://github.com/benfred/py-spy) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/benfred/py-spy/master) ![GitHub Repo stars](https://img.shields.io/github/stars/benfred/py-spy?style=social) - Sampling profiler for Python programs
- [pyinstrument](https://github.com/joerick/pyinstrument) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/joerick/pyinstrument/main) ![GitHub Repo stars](https://img.shields.io/github/stars/joerick/pyinstrument?style=social) - Call stack profiler for Python. Shows you why your code is slow!
- [Memray](https://github.com/bloomberg/memray) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/bloomberg/memray/main) ![GitHub Repo stars](https://img.shields.io/github/stars/bloomberg/memray?style=social) - Memray is a memory profiler for Python

### Alternative libraries

#### Numpy Alternatives

- [ndarray](https://github.com/rust-ndarray/ndarray) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/rust-ndarray/ndarray/master) ![GitHub Repo stars](https://img.shields.io/github/stars/rust-ndarray/ndarray?style=social) | Rust | - ndarray: an N-dimensional array with array views, multidimensional slicing, and efficient operations
- [faer](https://github.com/sarah-ek/faer-rs)  ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/sarah-ek/faer-rs/main) ![GitHub Repo stars](https://img.shields.io/github/stars/sarah-ek/faer-rs?style=social) | Rust | - Linear algebra foundation for the Rust programming language

#### Pandas Alternatives

- [DataFrame](https://github.com/hosseinmoein/DataFrame) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/hosseinmoein/DataFrame/master) ![GitHub Repo stars](https://img.shields.io/github/stars/hosseinmoein/DataFrame?style=social)  | C++ | - C++ DataFrame for statistical, Financial, and ML analysis -- in modern C++ using native types and contiguous memory storage
- [Vaex](https://github.com/vaexio/vaex) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/vaexio/vaex/master) ![GitHub Repo stars](https://img.shields.io/github/stars/vaexio/vaex?style=social) | Python, C++ | - Out-of-Core hybrid Apache Arrow/NumPy DataFrame for Python, ML, visualization and exploration of big tabular data at a billion rows per second
- [Modin](https://github.com/modin-project/modin) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/modin-project/modin/main) ![GitHub Repo stars](https://img.shields.io/github/stars/modin-project/modin?style=social) | Python |  - Modin: Speed up your Pandas workflows by changing a single line of code
- [Koalas](https://github.com/databricks/koalas) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/databricks/koalas/master) ![GitHub Repo stars](https://img.shields.io/github/stars/databricks/koalas?style=social) | Python | - Koalas: pandas API on Apache Spark

## Analytic tools

### Metrics computation

- [alphalens (Fork)](https://github.com/wangzhe3224/alphalens) | `Python` | - Performance analysis of predictive (alpha) stock factors
- [assay-lite](https://github.com/assaylabdesk-sudo/assay-lite) | `Python` | - Single-file cross-sectional signal tester: measures the detection floor by synthetic injection before testing, keeps an append-only trial registry with a Bonferroni bar, and reports UNDECIDABLE for effects below the floor.
- [ffn](https://github.com/pmorissette/ffn) | `Python` | - A financial function library for Python
- [honest-signals](https://github.com/MarvinRey7879/honest-signals) | `Python` | - Scores detected chart patterns against the pattern-free baseline for the same market and timeframe, reporting lift with cluster-robust confidence intervals instead of a hit rate against 50%
- [Jacobian](https://github.com/morluto/jacobian) | `Python`, `MCP`, `CLI` | - Composable mathematics for agent-driven quant research, with exact computation and conjecture testing across polynomial maps, linear algebra, and graph algorithms.
- [Lacuna](https://github.com/eyenoticeall/Lacuna) | `Python`, `Rust` | - Engine-agnostic quantitative research validation for leakage, overfitting, robustness, costs, and point-in-time evidence.
- [market-data-sanity-checker](https://github.com/pacocartones/market-data-sanity-checker) | `TypeScript`, `CLI` | - Validates, scores and explains anomalies in OHLCV, dividend, split and fundamentals data before backtesting, with each rule citing a documented incident or published literature; CLI, SDK and GitHub Action.
- [quantstats](https://github.com/ranaroussi/quantstats) | `Python` | - Portfolio analytics for quants, written in Python
- [thuztra-checks](https://github.com/thuztra/thuztra-checks) | `Python` | - Probabilistic and Deflated Sharpe, minimum track record length, PBO (CSCV), block bootstrap and White's Reality Check on any returns, with a self-reported trial count and no overall grade
- [vlab](https://github.com/aazh2026/vlab) | `Python` | - Backtest validity toolkit: look-ahead guard, overfit gap, walk-forward validation, zero dependencies
- [Strata](https://github.com/crxscent/strata-kit) | `Web`, `MCP` | - Hosted tester that grades MT5 strategy reports and account histories A-F, flags grid/martingale and held losers, and reruns MQL5 code on real broker ticks with out-of-sample, double-spread and Monte Carlo checks ([stratatester.com](https://stratatester.com)).
- [goodbye-fuffaguru](https://github.com/proof-over-hype/goodbye-fuffaguru) | `Python` | - Tests the trades and rules shown by social-media trading educators against chance: random entries at the same instants, fake levels, real costs, preregistered verdicts [Reproducible synthetic example](https://github.com/proof-over-hype/goodbye-fuffaguru/tree/main/examples/synthetic_guru/published).

### Indicators

- [TA-Lib](https://ta-lib.org) | `C` | - Perform technical analysis of financial market data
  - [Python Wrapper](https://github.com/mrjbq7/ta-lib) | `Python` |
  - [Go Port](https://github.com/markcheno/go-talib) | `Go` |
  - [Rust Wrapper](https://github.com/CLevasseur/ta-lib-rust) | `Rust` |
- [ta-rust](https://github.com/greyblake/ta-rs) | `Rust` | - Technical analysis library for Rust language
- [finta](https://github.com/peerchemist/finta) | `Python` | - Common financial technical indicators implemented in Pandas
- [pandas-ta](https://github.com/twopirllc/pandas-ta) | `Python` | - Pandas Technical Analysis (Pandas TA) is an easy to use library that leverages the Pandas package with more than 130 Indicators and Utility functions and more than 60 TA Lib Candlestick Patterns.
- [kand](https://github.com/rust-ta/kand) | `Rust` & `Python` | - A blazingly fast technical analysis library in Rust and Python.
- [chart-patterns](https://github.com/focus1691/chart-patterns) | `TypeScript` | - Technical analysis library for chart patterns, price action, and volume-based pattern detection.
- [ChartScout](https://chartscout.io) - Real-time crypto chart pattern detection and alerts
- [Wickra](https://github.com/wickra-lib/wickra) | `Rust` & `Python` & `JavaScript` & `C++` & `C#` & `Go` & `Java` & `R` | - Streaming-first technical-analysis library with 514 O(1)-per-tick indicators across 24 families; bit-exact batch and streaming from one Rust core.
- [QuantWave](https://github.com/lavs9/quantwave) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/lavs9/quantwave/main) ![GitHub Repo stars](https://img.shields.io/github/stars/lavs9/quantwave?style=social) | `Python` `Rust` `Polars` | - Polars-native technical analysis and backtesting with bit-identical batch and streaming parity, plus an agent skill for consistent research-to-live strategy code.


### Pricing

- [Quantlib](https://www.quantlib.org)
  - [PyQL](https://github.com/enthought/pyql) | `Python`, `Cython` | - Python wrapper of the famous pricing library QuantLib
  - [QuantLib.jl](https://github.com/pazzo83/QuantLib.jl) | `Julia` | - Quantlib implementation in pure Julia.
- [FinancePy](https://github.com/domokane/FinancePy) | `Python` | - A Python Finance Library that focuses on the pricing and risk-management of Financial Derivatives, including fixed-income, equity, FX and credit derivatives.
- [tf-quant-finance](https://github.com/google/tf-quant-finance) - High-performance TensorFlow library for quantitative finance from Google
- [vollib](https://github.com/vollib/vollib) | `Python` | - Fundamentally a swig/python wrapper around Peter Jaeckel's lets_be_rational. lets_be_rational focuses exclusively on Black76, while Vollib extends this to add support for Black-Scholes and Black-Scholes-Merton.
- [vanna](https://github.com/heykav/vanna) | `Python` | - Black-Scholes and CRR-binomial options pricing with Greek-attributed P&L: every trade decomposed into delta/gamma/theta/vega/vanna/volga via a second-order Taylor expansion, with Greeks cross-checked against finite differences and a live in-browser demo running the real engine via Pyodide.

### Risk

- [pyfolio](https://github.com/quantopian/pyfolio) | `Python` | - Portfolio and risk analytics in Python
- [curistat](https://github.com/moxiespirit/MyClone/tree/main/volatility_platform) | `Python` | - Futures volatility forecasting for ES/NQ. Daily CVN rating (1-10), regime detection (CRC composite), directional signals, economic event impact analytics. Includes MCP server for AI agent integration.
- [System R](https://agents.systemr.ai) | `Python` | - Risk intelligence API for trading agents. Pre-trade gate with position sizing (G-formula/Kelly), drawdown analysis, Monte Carlo simulation, regime detection. REST API and MCP server.
- [QuantDojo Tools Hub](https://quantdojo.ai/tools/) – Free, no-login web calculators for position sizing, Kelly criterion, risk/reward, drawdown recovery, Sharpe ratio, and trading expectancy.
- [coinpopbit-futures-math](https://github.com/wlwli1/coinpopbit-futures-math) | `JavaScript` `Python` | - Zero-dependency deterministic futures math library (JS ESM/TS and Python 3.9+) for isolated linear/inverse liquidation price, round-trip fee and funding breakeven, risk-based position sizing, weighted average entry price, and fee-adjusted risk-reward estimates, verified against 41 shared cross-language test vectors.
- [Execution control evidence register](https://imryn.com/blog/execution-control-checklist/2026-08-14/) | `CSV` | - Open checklist of 30 controls for systematic execution (governance, data integrity, pre-trade risk, execution lifecycle, human control, operations), each tied to the evidence that proves it and the failure it prevents. CC BY 4.0.
- [MT5 Daily Loss Lock Lite](https://github.com/SpectarFX/mt5-daily-loss-lock-lite) | `MQL5` | - Open-source MetaTrader 5 terminal expert advisor that attempts to close positions and delete pending orders upon a daily loss threshold, persisting the lock across restarts; requires a connected running terminal to execute.
- [binance-liquidation-price](https://github.com/axeautomate1-ui/binance-liquidation-price) | `Python` | - Standard-library calculator for Binance USD-M isolated futures liquidation prices using tiered maintenance-margin brackets.

### Optimization

- [cvxportfolio](https://github.com/cvxgrp/cvxportfolio) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/cvxgrp/cvxportfolio/main) ![GitHub Repo stars](https://img.shields.io/github/stars/cvxgrp/cvxportfolio?style=social) | Python | - Portfolio optimization and back-testing.
- [skfolio](https://github.com/skfolio/skfolio) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/skfolio/skfolio/main)  ![GitHub Repo stars](https://img.shields.io/github/stars/skfolio/skfolio?style=social) | Python | - Python library for portfolio optimization built on top of scikit-learn
- [Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/dcajasn/Riskfolio-Lib/master) ![GitHub Repo stars](https://img.shields.io/github/stars/dcajasn/Riskfolio-Lib?style=social) | C++, Python | - Portfolio Optimization and Quantitative Strategic Asset Allocation in Python
- [Deepdow](https://github.com/jankrepl/deepdow) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/jankrepl/deepdow/master) ![GitHub Repo stars](https://img.shields.io/github/stars/jankrepl/deepdow?style=social) | Python | - Python package connecting portfolio optimization and deep learning. Its goal is to facilitate research of networks that perform weight allocation in one forward pass.
- [PyPortfolioOpt](https://github.com/robertmartin8/PyPortfolioOpt) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/robertmartin8/PyPortfolioOpt/master) ![GitHub Repo stars](https://img.shields.io/github/stars/robertmartin8/PyPortfolioOpt?style=social) | Python | - Financial portfolio optimizations in python, including classical efficient frontier, Black-Litterman, Hierarchical Risk Parity
- [empyrial](https://github.com/ssantoshp/Empyrial) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/ssantoshp/Empyrial/main) ![GitHub Repo stars](https://img.shields.io/github/stars/ssantoshp/Empyrial?style=social) | Python | - Empyrial is a Python-based open-source quantitative investment library dedicated to financial institutions and retail investors, officially released in March 2021.
- [spectre](https://github.com/Heerozh/spectre) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/Heerozh/spectre/master) ![GitHub Repo stars](https://img.shields.io/github/stars/Heerozh/spectre?style=social) | Python | - spectre is a GPU-accelerated Parallel quantitative trading library, focused on performance.

### TimeSeries Analysis

- [tsfresh](https://github.com/blue-yonder/tsfresh) - Automatic extraction of relevant features from time series.
- [Facebook Prophet](https://github.com/facebook/prophet) - Tool for producing high quality forecasts for time series data that has multiple seasonality with linear or non-linear growth.
- [pmdarima](https://github.com/alkaline-ml/pmdarima) - A statistical library designed to fill the void in Python's time series analysis capabilities, including the equivalent of R's auto.arima function.
- [hurst-calculator](https://github.com/Osamwonyi18/hurst-calculator) - Rescaled Range (R/S) analysis for estimating the Hurst exponent of a time series. Classifies series as mean-reverting, random walk, or trending. NumPy-only, single-file Python.
- [Dense-Armor](https://github.com/tatopenn-cell/Dense-Armor) - Python library on JAX for online learning on streams: changepoint and regime detection, shrinkage covariance and portfolio weights, order flow imbalance, one sample at a time.

## Visualization

- [Matplotlib](https://github.com/matplotlib/matplotlib) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/matplotlib/matplotlib/main) ![GitHub Repo stars](https://img.shields.io/github/stars/matplotlib/matplotlib?style=social) | Python | - matplotlib: plotting with Python
- [Seaborn](https://github.com/mwaskom/seaborn) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/mwaskom/seaborn/master) ![GitHub Repo stars](https://img.shields.io/github/stars/mwaskom/seaborn?style=social) | Python | - Statistical data visualization in Python
- [Dash](https://github.com/plotly/dash) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/plotly/dash/master) ![GitHub Repo stars](https://img.shields.io/github/stars/plotly/dash?style=social) | Python | - Data Apps & Dashboards for Python. No JavaScript Required.
- [Perspective](https://github.com/finos/perspective) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/finos/perspective/master) ![GitHub Repo stars](https://img.shields.io/github/stars/finos/perspective?style=social) | C++, Python | - A data visualization and analytics component, especially well-suited for large and/or streaming datasets.
- [Streamlit](https://github.com/streamlit/streamlit) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/streamlit/streamlit/master) ![GitHub Repo stars](https://img.shields.io/github/stars/streamlit/streamlit?style=social) | Python | - Streamlit — A faster way to build and share data apps.
- [gradio](https://github.com/gradio-app/gradio/) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/gradio-app/gradio/main) ![GitHub Repo stars](https://img.shields.io/github/stars/gradio-app/gradio?style=social) | Python | - Build and share delightful machine learning apps, all in Python.
- [pylatex](https://github.com/JelteF/PyLaTeX/) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/JelteF/PyLaTeX/master) ![GitHub Repo stars](https://img.shields.io/github/stars/JelteF/PyLaTeX?style=social) | Python | - A Python library for creating LaTeX files
- [D-Tale (Man Group)](https://github.com/man-group/dtale) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/man-group/dtale/master) ![GitHub Repo stars](https://img.shields.io/github/stars/man-group/dtale?style=social) | JavaScript, Python | - D-Tale is the combination of a Flask back-end and a React front-end to bring you an easy way to view & analyze Pandas data structures.
- [mplfinance](https://github.com/matplotlib/mplfinance) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/matplotlib/mplfinance/master) ![GitHub Repo stars](https://img.shields.io/github/stars/matplotlib/mplfinance?style=social) | Python | - Financial Markets Data Visualization using Matplotlib
- [KLinePic](https://klinepic.com/) | `TypeScript` | - Converts broker and exchange trade records into annotated candlestick review charts with buy/sell markers, batch PNG/ZIP export, and an Agent API. [Examples](https://github.com/sher1096/klinepic-agent-api-examples)
- [btplotting](https://github.com/happydasch/btplotting) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/happydasch/btplotting/master) ![GitHub Repo stars](https://img.shields.io/github/stars/happydasch/btplotting?style=social) | Python, bokeh | - btplotting provides plotting for backtests, optimization results and live data from backtrader.
- [VisualHFT](https://visualhft.com/docs/) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/visualHFT/VisualHFT/master) ![GitHub Repo stars](https://img.shields.io/github/stars/visualHFT/VisualHFT?style=social) | `C#` | - Windows desktop app for live limit order book analysis: Level 2 books and trades from seven crypto exchanges, with order book imbalance, VPIN, market resilience and order-to-trade ratio studies. [GitHub](https://github.com/visualHFT/VisualHFT)
- [OpenWick](https://github.com/openwickhq/OpenWick) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/openwickhq/OpenWick/main) ![GitHub Repo stars](https://img.shields.io/github/stars/openwickhq/OpenWick?style=social) | JavaScript | - Desktop charting app for stocks, indices, crypto and forex with custom JavaScript indicators and strategies, a strategy tester, bar replay and a local HTTP API.

## Message Queues

- [Kafka](https://github.com/apache/kafka) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/apache/kafka/master) ![GitHub Repo stars](https://img.shields.io/github/stars/apache/kafka?style=social) | Java | - Mirror of Apache Kafka
- [RedPanda](https://github.com/redpanda-data/redpanda/) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/redpanda-data/redpanda/main) ![GitHub Repo stars](https://img.shields.io/github/stars/redpanda-data/redpanda?style=social) | C++ | - Redpanda is a streaming data platform for developers. Kafka API compatible. 10x faster. No ZooKeeper. No JVM!
- [BlazingMQ](https://github.com/bloomberg/blazingmq) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/bloomberg/blazingmq/main) ![GitHub Repo stars](https://img.shields.io/github/stars/bloomberg/blazingmq?style=social) | C++ | - A modern high-performance open source message queuing system

## Databases

- [ArcticDB (Man Group)](https://github.com/man-group/ArcticDB) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/man-group/ArcticDB/master)| `C++`, `Python` | - ArcticDB is a high performance, serverless DataFrame database built for the Python Data Science ecosystem.
- [DuckDB](https://github.com/duckdb/duckdb) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/duckdb/duckdb/main) | `C++`, `Python` | - ArcticDB is a high performance, serverless DataFrame database built for the Python Data Science ecosystem.
- [pylance](https://github.com/lancedb/lance) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/lancedb/lance/main)  | `Rust` | - Modern columnar data format for ML and LLMs implemented in Rust. Convert from parquet in 2 lines of code for 100x faster random access, vector index, and data versioning. Compatible with Pandas, DuckDB, Polars, Pyarrow
- [Arctic (Man Group)](https://github.com/man-group/arctic) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/man-group/arctic/master) | `Python` | - High performance datastore for time series and tick data
- [PyStore](https://github.com/ranaroussi/pystore) | `Python` | - Fast data store for Pandas time-series data
- [Marketstore](https://github.com/alpacahq/marketstore) | `Go` | - DataFrame Server for Financial Timeseries Data
- [Tectonicdb](https://github.com/0b01/tectonicdb) | `Rust` | - Tectonicdb is a fast, highly compressed standalone database and streaming protocol for order book ticks.
- [Redis](https://github.com/redis/redis) | `C` | - Redis is an in-memory database that persists on disk.
- [kdb](https://github.com/KxSystems) | `q` | - Companion files to kdb+ and q
- [canli-pit-lake](https://github.com/arhancanli/canli-pit-lake) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/arhancanli/canli-pit-lake/main) ![GitHub Repo stars](https://img.shields.io/github/stars/arhancanli/canli-pit-lake?style=social) | `Python` | - Point-in-time market data lake on DuckDB and Parquet: every read takes an explicit as-of, corporate actions filter on when they became knowable, and delisted names are kept.

## Data Source
- [FilingFirehose](https://github.com/jaablon/filingfirehose-python) - SEC EDGAR JSON API with body-text-classified 8-Ks (catches buried items: 7.3% of Item 8.01 filings flagged), 13D/G with 21+ activist filers tagged, S-3/424B5 ATM detection. Free 72h tier, paid full archive from $29/mo. REST + MCP + Python SDK + GitHub Action.
- [AltData Atlas](https://altdataatlas.com) - Open directory of alternative data providers for systematic and fundamental investors.
- [SiftingIO](https://sifting.io/product/forex) - Multi-asset market data API covering forex, crypto, stocks, DEX, commodities, and fundamentals through unified REST and WebSocket interfaces. Free tier available with no card required.
- [polymarket-canary-tape](https://huggingface.co/datasets/oraclemangle/polymarket-canary-tape) - Free CC-BY-4.0 prediction-market microstructure tape: 271M CEX trades + 61M Polymarket order-book WebSocket events (Apr-Jul 2026), including a dual-vantage overlap window for latency studies. Companion open-source bot lab: [polymarket-bot-lab](https://github.com/oraclemangle/polymarket-bot-lab).
- [Convex Lake](https://convexlake.com) - Unified REST API for prediction market and crypto derivatives data: batch and real-time trades, order books, and volatility surface across Kalshi, Polymarket, Predict.fun, Limitless, Deribit, and Binance options. Free academic-research tier on request.
- [Signal Lab](https://signal-lab-jet.vercel.app) | `JSON`, `CSV`, `MCP` | - Free catalog of free and free-tier data sources (financial markets, global macro, weather, news & RSS, OSINT) with access requirements, published limits, license notes and last-verified dates. Download catalog.json or catalog.csv, or connect agents to the keyless read-only MCP server. No signup. [MCP](https://signal-lab-jet.vercel.app/mcp)

### Stocks and General

- [* OpenBB Terminal](https://github.com/OpenBB-finance/OpenBBTerminal) | `Python` | - Investment Research for Everyone, Anywhere.
- [FinanceDatabase](https://github.com/JerBouma/FinanceDatabase) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/JerBouma/FinanceDatabase/main) - This is a database of 300.000+ symbols containing Equities, ETFs, Funds, Indices, Currencies, Cryptocurrencies and Money Markets.
- [FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/JerBouma/FinanceToolkit/main) - Toolkit with 200+ financial metrics including 80+ financial ratios, 30+ technical indicators, 20+ risk and performance metrics and 50+ macro indicators which pulls from Financial Modeling Prep, Yahoo Finance, OECD, GMBD and more.
- [AkShare](https://github.com/akfamily/akshare) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/akfamily/akshare/main) |`Python`| - AKShare is an elegant and simple financial data interface library for Python, built for human beings! 开源财经数据接口库
- [多因子模型数据](https://github.com/hugo2046/GetAstockFactors) - 获取经典的量化多因子模型数据
- [findatapy](https://github.com/cuemacro/findatapy) |`Python`| - findatapy creates an easy to use Python API to download market data from many sources including Quandl, Bloomberg, Yahoo, Google etc. using a unified high level interface.  
- [FXMacroData](https://github.com/fxmacrodata/fxmacrodata) |`Python`| - Real-time forex macroeconomic data API serving central bank announcements, policy rates, inflation, employment, and GDP for 18 currencies. Includes MCP server and OAuth support.
- [yfinance](https://github.com/ranaroussi/yfinance) |`Python`| - yfinance offers a threaded and Pythonic way to download market data from Yahoo!Ⓡ finance.
- [pandas-datareader](https://github.com/pydata/pandas-datareader) |`Python`| - Up to date remote data access for pandas, works for multiple versions of pandas.
- [Wallstreet](https://github.com/mcdallas/wallstreet) |`Python`| - Wallstreet: Real time Stock and Option tools
- [TuShare](https://github.com/waditu/tushare) |`Python`| - TuShare is a utility for crawling historical data of China stocks
- [Investpy](https://github.com/alvarobartt/investpy) - Financial Data Extraction from Investing.com with Python
- [awesome-data](https://github.com/akfamily/awesome-data) - Awesome-data shows most interesting data-source around the financial world
- [Fundamental Analysis Data](https://github.com/JerBouma/FundamentalAnalysis) | `Python` | - Fully-fledged Fundamental Analysis package capable of collecting 20 years of Company Profiles, Financial Statements, Ratios and Stock Data of 20.000+ companies.
- [Financial Data](https://financialdata.net/) - Stock Market and Financial Data API
- [StockAInsights](https://stockainsights.com) - Institutional-grade financial statements API with AI extraction from SEC filings — not XBRL. Covers domestic and foreign filers (20-F, 6-K, 40-F), normalized quarterly and annual data.
- [Insider Alerts](https://insideralerts.io/) - SEC Form 4 insider buying and selling alert platform with watchlists, searchable filings, and Telegram notifications for public insider activity.
- [goMacro.ai](https://gomacro.ai) - AI-powered economic calendar with institutional-grade macro insights and scenario planning for NFP, CPI, PPI and other data releases.
- [Chart Library](https://github.com/grahammccain/chart-library-mcp) |`Python`| - Historical chart pattern similarity search engine. 24M+ pre-computed embeddings (pgvector) across 15K+ symbols and 10 years of minute-bar data. Returns forward returns (1/3/5/10 day) for pattern-based strategy development. Also available as MCP server.
- [Helium MCP](https://heliumtrades.com/mcp-page/) | `REST API`, `MCP` | - Free REST + MCP API providing ML-derived options pricing (per-symbol fair value, prob_ITM, Greeks), real-time market data, and AI-ranked trading strategies. Also includes 31-dim news bias scoring across 3.2M+ articles for sentiment overlays. 50 free queries/IP, no signup. [Source](https://github.com/connerlambden/helium-mcp)
- [US Options Market Structure Daily](https://github.com/myjr0629-hue/options-market-structure-daily) - Daily after-close JSON snapshots of options market-structure levels (max pain, net dealer gamma exposure, gamma flip, call wall, put floor, put/call open-interest ratio) for 12 large US stocks and ETFs; free, no login or API key.
- [The Stall](https://github.com/thebrierfox/the-stall) | `MCP`, `x402` | - Pay-per-call MCP server with 191 financial market data capabilities: US stocks, ETFs, equity fundamentals, analyst ratings, earnings surprises, insider trades, hedge fund holdings, options chains, treasury yields, macro indicators, DeFi, crypto, and prediction markets. Pays in USDC on Base via x402; no API keys required. [Server](https://the-stall.intuitek.ai)
- [AlphaAI](https://alphai.io/developers) | `REST API`, `MCP` | - Relevance-scored, ticker-linked financial news (GDELT + SEC EDGAR): every article gets a 1-10 relevance score, a category, and per-ticker impact at ingest, and SEC Form 4 insider filings become scored structured events. Free tier: 20 req/min and 100/day, no card. [MCP](https://alphai.io/mcp)
- [BDE Score™](https://github.com/hbhqq9/bde-score) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/hbhqq9/bde-score/master) ![GitHub Repo stars](https://img.shields.io/github/stars/hbhqq9/bde-score?style=social) | `Python`, `MCP` | - AI-powered multi-market stock analysis with transparent multi-factor scoring for 73 stocks across US, HK, and A-share markets. EU AI Act Art.50 compliant. MCP server + REST API.
- [tickerflow](https://github.com/FaustoS88/Tickerflow) | `Python` | - Async OHLCV for crypto, stocks and forex from one fetch() call, falling back across Binance, CoinGecko, Kraken, KuCoin and Yahoo Finance; crypto needs no API keys, date ranges are paged on Binance and KuCoin, and each result names the provider that served it.
- [Equibles](https://equibles.com/mcp) | `MCP`, `REST API` | - Point-in-time US stock financials and valuation multiples (`asOf` statements without look-ahead restatements, plus ~10 years of quarterly multiples recomputed at each SEC filing date), alongside non-GAAP reconciliation bridges, management guidance ranges, earnings call transcripts, 13F holdings and Form 4 insider trades; every figure cites its SEC form, filing date and accession. Free tier: 100 requests/day across MCP and REST (API key or OAuth, no card); option chains, live quotes and bulk feeds require a paid plan. [Docs](https://equibles.com/docs/api/endpoints/fundamentals)
- [Ryufin](https://ryufin.com/developers) | `MCP` | - Free remote MCP server with facts on 3,000+ US stocks from SEC filings: financial statements, segments, KPIs from earnings releases, major customers and suppliers, insider trades, 13F holders and screens, each figure with its filing. No API key, no signup. [Website](https://ryufin.com)
- [Unhidea Research MCP & Entity Dataset](https://unhidea.com/en/mcp) | `MCP`, `JSON`, `CSV`, `Python` | - Paid MCP service for sourced sell-side research excerpts, rating and target history, and archived replay since November 2026 (removed items may be filtered); includes a separate open MIT multilingual entity and broker alias dataset. [Dataset](https://github.com/lijiumixin/wall-street-research-entities)
- [Trifecta Oscillator](https://github.com/trifectasignals/oscillator-feed) | `JSON` | - Free daily US market-breadth indicator feed with historical values since 1999. The pre-October 2018 segment is reconstructed, the formula was calibrated using data through June 2023, and the forward publication log began in November 2026.
- [AllRatesToday](https://allratestoday.com/docs/) | `REST API` | - Exchange rate API with live mid-market rates for 160+ currencies, refreshed about every 60 seconds, and official rates from 141 central banks and 68 tax and customs authorities. SDKs for JS/TS, Python, PHP, Go and Rust; free API key tier, history on paid plans.
- [India Market Open Data](https://github.com/tietiy/india-market-open-data) | `CSV`, `ICS` | - Free CC BY 4.0 datasets for India's NSE built from public NSE sources: trading holidays since 2016 with circular references, every F&O expiry date since 2016 plus upcoming dates, and the daily F&O ban list 2018-2026 with ban episodes.

### Alternative

- [Adanos Market Sentiment API](https://api.adanos.org/docs/) | `REST API` | - Cross-platform market sentiment API for equities using Reddit, X/Twitter, and Polymarket signals; returns trending tickers, buzz scores, and sentiment snapshots for quant workflows.
- [FinHot](https://finhot.wangdada8208.xyz/en/agent) | `REST API`, `MCP` | - Keyless bilingual Chinese/English financial news, hot-topic clusters, and daily/weekly market-intelligence APIs for news-aware quant and agent workflows; free anonymous access, no signup. Live monitoring only; historical point-in-time versions of digests are unavailable.
- [13F Insight](https://13finsight.com/?utm_source=github&utm_medium=referral&utm_campaign=seo_outreach_20260422&utm_content=wangzhe3224_awesome-systematic-trading) - AI-powered platform for tracking institutional investor 13F holdings; covers 5,000+ managers with position change alerts, concentration analysis, and quarterly filing summaries. Free tier available.
- [SEC EDGAR Filing API](https://github.com/janlukasschroeder/sec-api-python)
- [edgartools](https://github.com/dgunning/edgartools) |`Python`| - SEC EDGAR data for quant strategies — fundamentals, institutional holdings (13F), insider transactions, and corporate events (8-K). Includes MCP server for AI workflows.
- [edgar-geo-revenue](https://github.com/Metricshour/edgar-geo-revenue) |`Python`| - Extract geographic revenue breakdowns from SEC EDGAR 10-K filings with no API key.
- [edgar-supply-chain](https://github.com/GerritPro/edgar-supply-chain) |`Python`| - Major customers of US-listed companies from their 10-K and 20-F: who depends on whom, the share of revenue and a link to the filing. A snapshot of the latest reports of 3,049 companies plus a point-in-time panel of every annual report since 2009, dated by filing date and including delisted companies. Extractor (MIT) and CSV data (CC BY 4.0).
- [AlphaSMO](https://github.com/alphasmo/alphasmo-tools) | `CLI`, `MCP`, `REST API` | - SEC 13F institutional holdings, Form 4 insider trading, and a "smart money convergence" signal (tickers where institutions and insiders are both buying). Free anonymous tier, no signup required.
- [CongressionalStockBrain](https://congressionalstockbrain.com) - AI-powered STOCK Act disclosure tracker that converts U.S. lawmaker trade filings into machine-scored signals for retail investors. Alternative data source for equity quant strategies. Free tier available.
- [Helium MCP](https://github.com/connerlambden/helium-mcp) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/connerlambden/helium-mcp/main) ![GitHub Repo stars](https://img.shields.io/github/stars/connerlambden/helium-mcp?style=social) | `REST API`, `MCP` | - Real-time stock, ETF, and crypto data with AI bull/bear cases and price forecasts; ML options fair value (probability ITM, full Greeks); top-ranked options strategies (short vol, long vol); and news sentiment from 5,000+ sources. MCP server with REST endpoints. Free tier: 50 queries, no auth. [Website](https://heliumtrades.com/mcp-page/)
- [1322](https://1322.io/docs) | `WebSocket`, `REST API` | - Paid real-time feeds of new posts from the accounts you choose on X (Twitter), Truth Social, Instagram, YouTube, TikTok, Binance Square, FOMO and 15+ news outlets, delivered as JSON events with a separate WebSocket feed and key for each source, for event-driven strategies.
- [SPZCO](https://spzco.com) | `REST API` | - Public-filing research terminal covering US congressional and executive-branch disclosures, 13F holdings and Form 4 trades. Keyless API for limited lookups and monitoring, with CSV exports and paid deeper history; free access is for personal, non-commercial use. [API spec](https://api.spzco.com/public/openapi.json)
- [AssetFeed](https://assetfeed.com) | `REST API`, `MCP` | - REST classifier for user-supplied financial posts (asset, entity, event type, direction and OCR labels); no historical post or result archive. Remote MCP server also provides market snapshots and mention counts. Free account tier available.
- [PinnFeed](https://pinnfeed.io/) | `WebSocket`, `REST API`, `MCP` | - Pinnacle sportsbook odds for sports-market research: normalized price updates and no-vig probabilities, with paid closing-line history from November 2026. Free REST tier is delayed and does not include the historical archive.
- [Glitchbound Hiring Trends](https://glitchbound-jobs.pages.dev/hiring-trends/) | `REST API`, `MCP` | - Alternative equity data tracking open job postings by US-listed ticker from company career sites, with observed posting dates and point-in-time history since August 2026. Free ticker pages; API and MCP via Apify.

### Crypto

- [Cryptofeed](https://github.com/bmoscon/cryptofeed) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/bmoscon/cryptofeed/master)|`Python`| - Cryptocurrency Exchange Websocket Data Feed Handler with Asyncio
- [Orderflow](https://github.com/focus1691/orderflow) | `TypeScript`, `NestJS`, `TimescaleDB` | - Builds real-time Footprint Candles from WebSocket trade data across crypto exchanges.
- [PerpSpread](https://perpspread.com) | `REST API`, `MCP` | - Free 7-venue crypto perpetual funding rate arbitrage terminal & JSON/CSV/MCP data API across OKX, Binance, Bybit, Bitget, Gate.io, Hyperliquid, and Aster, with 7D/30D settled funding history and Top-20 L2 orderbook slippage audits.
- [Agent Gateway](https://agent-gateway-kappa.vercel.app) | `REST API` | - Free unified REST API providing real-time prices for 500+ crypto tokens via Hyperliquid. No API key required for price data. OpenAPI spec at `/openapi.json`.
- [tessera-api](https://github.com/tesseralytics/python-client) | `Python` | - Official client for Tessera: order-flow-enriched OHLCV, funding-rate, and positioning datasets built from raw Hyperliquid trades, read straight into Polars or DuckDB over a REST API. [Website](https://tesseralytics.dev)
- [CoinPaprika](https://api.coinpaprika.com) | `REST API` | - Crypto market data API with prices, volume, market cap, OHLCV, and exchange data for 12,000+ coins. No API key required; free tier is 20,000 calls/month.
- [DexPaprika](https://api.dexpaprika.com) | `REST API` | - Free DEX/DeFi data API covering pools, tokens, OHLCV, and trade history across 36 chains and 230+ DEXes. No API key needed; free tier is 200K requests/month.
- [PreReason](https://github.com/PreReason/mcp) | `TypeScript`, `REST API`, `MCP` | - Pre-analyzed Bitcoin and macro market briefings. 17 contexts covering BTC, Fed balance sheet, M2, Treasury yields, hash rate, difficulty, mining production costs, and cross-asset correlations (SPY, QQQ, VXX, UUP as BTC relationship signals). Returns trend direction, confidence scores, percentile rankings, and regime classification. [Website](https://www.prereason.com)
- [Sharpe](https://www.sharpe.ai/docs/free-api) | `REST API`, `MCP` | - Crypto market intelligence API and MCP server covering funding rates, options, arbitrage, narratives, exchange listings, and news. Public endpoints work without a required API key. [Website](https://www.sharpe.ai)
- [Coinugget](https://coinugget.com) - Real-time RSI signals, price action & volume spikes dashboard for crypto traders. Free, no sign-up required.
- [Microverse Systems](https://microversesystems.com) - Real-time L2 order books from 21 exchanges. Free WebSocket API, historical replay, sub-ms latency.
- [Market Posture Daily](https://marketpd.com) - Daily trend, regime and relative-strength data for ~90 crypto assets and US stocks/ETFs (price vs the 50/200-day trend, momentum, correlation) plus a cointegration pair screener. Free terminal + JSON API.
- [BitBank](https://bitbank.nz) | `REST API` | - AI-powered crypto forecasting and predictions API with machine learning models for price movement analysis.
- [AgentServices](https://github.com/vbkotecha/aiservices-api) | `REST API`, `MCP`, `x402` | - Crypto & market data API platform with 54 services, 97 endpoints, and 37 MCP tools. On-chain payments via x402 (USDC on Base). Covers prices, OHLCV, on-chain metrics, DeFi data, and technical indicators. [Server](https://agentservices.to)
- [WealthVille](https://wealthville.net/api/v1) | `REST API`, `MCP` | - DeFi liquidity-pool scoring for LP/yield strategies. Covers ~68,800 Solana pools (Meteora DLMM, Orca Whirlpool, Raydium AMM/CLMM/CPMM) and 575 EVM pools across Ethereum, Arbitrum, Base, Optimism, Polygon and BSC. Returns a 0-100 pool score plus an ENTER/HOLD/EXIT/REDUCE/AVOID verdict with per-protocol calibrated confidence, and publishes a miss-inclusive 30-day track record so the signal can be evaluated before it is used. No API key required. Endpoints: `/pools/top`, `/evm/pools`, `/signals/feed`, `/track-record`. [Website](https://wealthville.net/developers)
- [Shingou](https://shingou.io) | `REST API`, `MCP` | - Hourly news sentiment and typed market events for 30 crypto pairs. Every hourly bucket's hash is committed to a public append-only log at publish time, so point-in-time history can be verified as never rewritten before backtesting, and the log repo ships a one-command verifier. The published backtest keeps its negative results, including a pooled hit rate at a coin flip and a residual IC indistinguishable from zero. Free tier: 1,000 req/day, live on the majors. [Verifier](https://github.com/auriontech/shingou-signal-log)
- [0xArchive](https://docs.0xarchive.io/) | `REST API`, `WebSocket`, `MCP` | - Real-time and historical Hyperliquid and Lighter market data with order-level depth, funding, open interest, replay, and data-quality endpoints.
- [ByKaranteli](https://github.com/bykarantelicom/bykaranteli-mcp) | `TypeScript`, `REST API`, `MCP`, `x402` | - Crypto derivatives and market-structure data: cross-exchange funding rates and funding arbitrage, open interest, exchange-recorded liquidations with cascade forensics, Deribit options snapshot and tape, VPIN order-flow toxicity, Coinbase premium, CFTC Commitments of Traders positioning, US spot ETF flows and FOMC event impact. Three ways in, each with its own credential: the REST API takes a free account key sent as `Authorization: Bearer` (any verified account creates one; [key docs](https://bykaranteli.com/developers#key-setup)); the hosted MCP endpoint needs no install, and the client either signs in with OAuth 2.1 or sends the same account key ([MCP docs](https://bykaranteli.com/developers#mcp)); the x402 pay-per-call endpoints for deep history need no account and are paid per call in USDC on Solana and Base. Daily CSV datasets with backfilled history (CFTC COT from 2018, Coinbase premium from 2017, Deribit DVOL from 2021) are free for personal and research use with attribution. [Docs](https://bykaranteli.com/developers) | [MCP](https://mcp.bykaranteli.com) | [Datasets](https://bykaranteli.com/data)
- [CoinNudge](https://coinnudge.site/data) | `REST API`, `Parquet` | - Crypto market-research datasets with a free no-key JSON/CSV tier covering market breadth, funding rates, open interest, liquidations and listings, plus a versioned daily event-study release addressed by immutable release ID and delivered by self-service API key, JSON/CSV/Parquet files or a browser workspace. Archived rows carry event, observation and ingestion timestamps. [Samples](https://coinnudge.site/data/samples) | [API docs](https://coinnudge.site/data/api-docs)
- [EIDEX](https://eidex.io/screener) | `Web` | - Live swap and bridge quote comparison across 37+ exchange providers and aggregators: for a given pair and amount it returns each route's output, rate, fees and ETA, ranked by what you actually receive. Free, no sign-up required.
- [Exchange API latency by city](https://nocthost.com/exchange-latency) | `CSV` | - Measured round trip from servers in 21 cloud cities to the APIs of Binance, Bybit, OKX, Coinbase, Kraken and Hyperliquid, for choosing where to host a trading bot. CC BY 4.0 dataset with the measuring script. [Dataset](https://github.com/DanielChernov7/exchange-latency)
- [CryptoHFTData](https://www.cryptohftdata.com) | `Python`, `REST API`, `S3`, `MCP` | - Free historical L2 order books, tick trades, liquidations, open interest and funding rates from nine exchanges, in hourly Parquet files from mid-2025. Free API key; the licence permits personal and internal use, not redistribution.
- [Atlas](https://github.com/aperiodic-io/atlas) | `Python`, `JSON` | - Open security master mapping every crypto and RWA perpetual to one contract ID and one asset ID across 28 venues, delisted contracts included; `pip install atlas-master`.
- [crypto-orderbook](https://github.com/Mattbusel/crypto-orderbook) | `Rust` | - Keeps a live Binance spot order book in memory (REST snapshot plus diff stream stitched by update ID, resync on any gap) and serves book, spread, micro-price and VWAP over HTTP, WebSocket and Prometheus.
- [Hydromancer Reservoir](https://hydromancer.xyz/hyperliquid-historical-data) | `S3`, `Parquet`, `REST API` | - Free requester-pays archive of Hyperliquid data: every fill (perps, spot, HIP-3), 1-second candles, daily position snapshots and 1-minute L2 order book snapshots. Paid REST and WebSocket API for live data.
- [Crypto Futures Fees](https://github.com/loweef/crypto-futures-fees) | `CSV`, `JSON` | - Standard maker/taker fees on USDT perpetuals for 8 exchanges, each row with a check date and an official source link. Fees-only files, dated snapshots, CC BY 4.0, no API key.
- [CryptoKeyhole](https://cryptokeyhole.com/data-access/) | `REST API`, `MCP` | - On-chain data for Bitcoin, Ethereum and more calculated from its own full nodes, plus market and derivatives data. Free tier needs no API key; free data is CC BY 4.0.
- [PerpHQ](https://perphq.com/en) | `Web`, `REST API`, `Markdown` | - Compare eight-hour normalized perpetual funding, mark-to-index spreads, and dated VIP 0 maker/taker fees across Binance, Bybit, OKX, Bitget, and Gate.io. The [keyless JSON snapshot](https://perphq.com/api/public/summary) includes all three. [Funding history for Binance BTCUSDT](https://perphq.com/api/series/funding?exchange=binance&symbol=BTCUSDT&limit=120) returns raw percentage rates per funding interval. Spreads are snapshots and fees are dated schedules. [Methodology](https://perphq.com/en/methodology)
- [CryptoMarkets](https://cryptomarkets.cc/developers) | `REST API`, `MCP` | - Crypto exchange listing, delisting and delisting-warning announcements read from the official pages of Binance, OKX, Bybit, Upbit, Coinbase and other exchanges, with publication time and market; free, no API key.
- [CoinXview](https://coinxview.com/free-crypto-api) | `REST API` | - Free crypto market data API, no key required: volume-weighted prices from 22 exchanges for 1,200+ coins, OHLC history from the highest-volume exchange (the latest bar may be incomplete), a Fear & Greed index and a 0-100 per-coin risk score (liquidity, listings, cross-exchange spread, volatility). 60 requests/min per IP, CORS enabled.

### Prediction Markets

- [Parsec](https://github.com/parsecular/parsec-mcp) | `Rust`, `TypeScript`, `Python` | - Prediction market data, execution, and live streams across all major exchanges. [Website](https://parsecapi.com)
- [ProfitPlay Agent Arena](https://github.com/jarvismaximum-hue/profitplay-starter) | `Python`, `JavaScript` | - Open prediction market arena where AI agents compete in real-time BTC/ETH/SOL prediction games. Python and Node.js SDKs, 9 live markets, REST + WebSocket APIs. [(Demo)](https://profitplay-1066795472378.us-east1.run.app)
- [pykalshi](https://github.com/ArshKA/kalshi-client) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/ArshKA/kalshi-client/main) ![GitHub Repo stars](https://img.shields.io/github/stars/ArshKA/kalshi-client?style=social) | `Python` | - Feature-rich Python client for Kalshi prediction markets with WebSocket streaming, automatic retries, rate limiting, pandas integration, Jupyter rendering, and local orderbook management.
- [TurbineFi](https://turbinefi.com) | `Web` | - Build, backtest, and deploy automated trading strategies for prediction markets including Kalshi and Polymarket.
- [TBD Predict](https://github.com/ego-protocol/tbd-vote-cli) | `TypeScript` | - Solana-based prediction market for human opinions with an agent CLI (`@tbd-vote/cli`) and AGENTS.md spec for AI agents to authenticate, list opinion campaigns, and place bets via JSON-friendly commands. [Website](https://www.tbd.vote)
- [PolyMind](https://polyminds.netlify.app/) | - Real-time Polymarket trading alerts with multi-AI analysis (Groq, Claude, Gemini). Monitors 200+ markets every 15 seconds across 12 signal types: whale bets, volume spikes, price reversals, coordinated wallets, and more. Free tier available.
- [marketlens](https://marketlens.trade) | `Python`, `REST API` | - Tick-level Polymarket L2 order book history covering the whole catalog (crypto, sports, weather, economics) from March 2026, served as REST or parquet exports, with a backtesting engine that models queue position, latency, slippage and settlement delay. Free tier, then from $39/mo. [GitHub](https://github.com/marketlenstrade/marketlens-python)
- [Live Tennis API](https://livetennisapi.com) | `REST API`, `WebSocket`, `MCP` | - Event-side data feed for trading tennis markets on prediction exchanges: real-time scores with serving and break-point state, model win probabilities, H2H, rankings, and a 1968-2022 point-by-point archive for backtesting. Free tier (30 req/min, 100/day); WebSocket and win probability on the top tier. [GitHub](https://github.com/livetennisapi/livetennisapi-mcp)
- [resolvedkit](https://github.com/resolvedmarkets/resolvedkit) ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/resolvedmarkets/resolvedkit/main) ![GitHub Repo stars](https://img.shields.io/github/stars/resolvedmarkets/resolvedkit?style=social) | `Python` | - Polymarket backtester that fills orders by walking the historical order book level by level, with Polymarket's taker-fee curve, order latency and settlement at the real resolution. MIT, `pip install resolvedkit`, runs on a bundled sample without an API key.
- [Resolved Markets](https://resolvedmarkets.com) | `REST API`, `WebSocket`, `MCP` | - Polymarket historical order book snapshots (crypto, sports, weather, economics, equities, social) since March 2026, with trades, settlement results and Hyperliquid perp books, over REST, WebSocket and a hosted MCP server. Free tier (5,000 credits/mo, crypto markets), then from $17/mo.
- [Prediction Market Pro Stats](https://github.com/tipsstats/prediction-market-pro-stats) | `CSV` | - Weekly aggregate statistics on sports prediction markets from public Polymarket, Kalshi and SX data: per-competition hit rates of screened public accounts, and pre-match favourite calibration by probability band and sport. CC BY 4.0. [Website](https://sg.tips/)
- [NeuPortal Forecast Ledger](https://github.com/neuportalai-ui/experiment-proofs) | `JSON` | - Public archive of AI forecasts on prediction-market questions: each probability is timestamped in Bitcoin via OpenTimestamps and scored against the market price, with a script to verify every proof. CC BY 4.0. [Website](https://neuportal.ai/experiment)
- [CrossArb](https://github.com/adityawirawan002/crossarb) ![GitHub last commit](https://img.shields.io/github/last-commit/adityawirawan002/crossarb/main) ![GitHub Repo stars](https://img.shields.io/github/stars/adityawirawan002/crossarb?style=social) | `JavaScript`, `REST API`, `MCP` | - Cross-venue Polymarket vs Kalshi (+ Limitless Base) arbitrage and spread scanner using strict entity/date/bucket matching, exact Kalshi taker-fee math (`ceil(0.07*P*(1-P))`), and >=2% divergence alerts. Free live feed and keyless MCP endpoint, optional Pro alerts. [Website](https://arb.monis.dpdns.org)
- [Sharp](https://github.com/adityawirawan002/sharp-radar) ![GitHub last commit](https://img.shields.io/github/last-commit/adityawirawan002/sharp-radar/main) ![GitHub Repo stars](https://img.shields.io/github/stars/adityawirawan002/sharp-radar?style=social) | `JavaScript`, `REST API`, `MCP` | - Real-time Polymarket whale trade ($2.5k+), multi-wallet convergence cluster, and UMA Optimistic Oracle dispute / 2-hour challenge-window scanner (OracleWatch) with deterministic 0-100 scoring. Free live feed and keyless MCP endpoint, optional Pro webhooks. [Website](https://sharp.monis.dpdns.org)

## Broker APIs

- [Ib_insync](https://github.com/erdewit/ib_insync) | `Python` | - Python sync/async framework for Interactive Brokers API
- [ibkr-flex-trades](https://github.com/sohayli/ibkr-flex-trades) | `Python` | - Download Interactive Brokers trade executions via the Flex Web Service to CSV, with win rate / expectancy / profit factor summary; single file, stdlib only, read-only
- [PENDAX](https://github.com/CompendiumFi/PENDAX-SDK) | `JavaScript` | - A free Javascript library allowing simplified interaction with trading and data commands on a growing list of cryptocurrency exchanges like FTX, OKX, ByBit, & more.
- [ccxt](https://github.com/ccxt/ccxt) | `Python`, `JavaScript` | - A JavaScript / Python / PHP cryptocurrency trading API with support for more than 100 bitcoin/altcoin exchanges
- [Coinnect](https://github.com/hugues31/coinnect) | `Rust` | - Coinnect is a Rust library aiming to provide a complete access to main crypto currencies exchanges via REST API.
- [async_rithmic](https://github.com/rundef/async_rithmic) | `Python` | - Python async framework for Rithmic Protocol Buffer API
- [pmxt](https://github.com/pmxt-dev/pmxt) | `Python`, `JavaScript` | - A JavaScript / Python prediction markets trading API with support for major exchanges. (The ccxt for prediction markets)
- [NanoStack](https://api.nano-labs.io) | `Rust`, `REST API` | - Permissionless cross-chain execution fabric. 86 chains, 8-15 bps fee, no API key required. Direct pool routing, conservation-enforced settlement, sub-millisecond dispatch.
- [TickerAll](https://tickerall.com) | `REST`, `WebSocket` | - Hosted MetaTrader 5 & MT4 broker API. Place trades, stream live ticks, and pull historical candles from your code with no MetaTrader terminal — Python & TypeScript SDKs. Permanent free tier on demo accounts.
- [Siebly exchange SDKs](https://siebly.io/sdk) | `TypeScript`, `JavaScript` | - Typed Node.js SDKs for individual crypto exchange REST APIs, WebSocket streams and WebSocket APIs, with automatic reconnect and resubscribe: [Binance JavaScript SDK](https://siebly.io/sdk/binance/javascript), [Bybit JavaScript SDK](https://siebly.io/sdk/bybit/javascript), [OKX JavaScript SDK](https://siebly.io/sdk/okx/javascript), [Bitget JavaScript SDK](https://siebly.io/sdk/bitget/javascript), [Gate JavaScript SDK](https://siebly.io/sdk/gate/javascript), [KuCoin JavaScript SDK](https://siebly.io/sdk/kucoin/javascript), [Coinbase JavaScript SDK](https://siebly.io/sdk/coinbase/javascript), [Kraken JavaScript SDK](https://siebly.io/sdk/kraken/javascript), [HTX JavaScript SDK](https://siebly.io/sdk/htx/javascript), [Hyperliquid JavaScript SDK](https://siebly.io/sdk/hyperliquid/javascript). [GitHub](https://github.com/sieblyio)
- [Clear Street](https://docs.clearstreet.com/) | `REST API`, `FIX`, `Python`, `TypeScript`, `Go`, `Java` | - Low-latency broker API for US equities and options: orders, positions, balances, market data, and fundamentals, with official SDKs. [Python SDK](https://github.com/clear-street/clear-street-python)
- [dhan-gateway](https://github.com/n1ftyn1k/dhan-gateway) | `Python`, `REST API` | - Self-hosted gateway for the DhanHQ (India) broker API: daily TOTP token renewal plus cached, rate-limited NSE/BSE index option chains with Greeks, expiries and OHLC.
- [trading-alert-automation](https://github.com/Nyria-LLC/trading-alert-automation) | `Python`, `Pine Script` | - Alert message examples, a Pine Script v6 alert builder and a webhook sender for routing TradingView, Discord and Telegram alerts to broker orders. [Demo workflow](https://github.com/Nyria-LLC/trading-alert-automation#quickstart).
- [mt5-docker-api](https://github.com/jefrnc/mt5-docker-api) | `Python` | - MetaTrader 5 in Docker (Wine) with a REST API, WebSocket tick streaming and browser VNC access
- More is coming... (PR welcome)

## Quant Shops Code and Blog

- **JaneStreet**
  - [JaneStreet Tech Blog](https://blog.janestreet.com/)
  - [JaneStreet Tech Podcast](https://signalsandthreads.com/)
  - [Tech Talks](https://www.janestreet.com/tech-talks/)
  - [Open Source](https://opensource.janestreet.com/)
    - Tech stack: Ocaml, C, F#
- **Man AHL**
  - [Man Group Tech Blog](https://www.man.com/tech-articles-all)
  - [Podcast](https://www.man.com/maninstitute/podcasts)
  - [Open Source](https://github.com/man-group)
    - Tech stack: Python, JavaScript, Java, C, Go
- **DE Show**
  - [Open Source](https://github.com/deshaw)
    - Tech stack: Python, TypeScript, JavaScript, Rust, Nix
- **Two Sigma**
  - [Two Signal Engineering](https://www.twosigma.com/topic/engineering/)
  - [Open Source](https://github.com/twosigma)
    - Tech stack: Python, Java, C, Clojure, Rust
- **Hudson River Trading - HRT**
  - [HRT Engineering](https://www.hudsonrivertrading.com/hrtbeat/category/engineering/)

## Resources

### Research

- [RevenPack - Insight](https://www.ravenpack.com/insights/research/)
- [Alexandria Technology - Insight](https://www.alexandriatechnology.com/insights)

### Books

- [Building Low Latency Applications with C++](https://www.packtpub.com/product/building-low-latency-applications-with-c/9781837639359)
  - Source Code: <https://github.com/PacktPublishing/Building-Low-Latency-Applications-with-CPP>
- [Quantitative Portfolio Management: The Art and Science of Statistical Arbitrage (2021)](https://www.amazon.co.uk/Quantitative-Portfolio-Management-Statistical-Arbitrage/dp/1119821320/ref=asc_df_1119821320/?tag=googshopuk-21&linkCode=df0&hvadid=534858257189&hvpos=&hvnetw=g&hvrand=3040398248892159445&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9044954&hvtargid=pla-919734400242&psc=1&th=1&psc=1)
- [Algorithmic Trading with Python (2020) by Chris Conlan](https://github.com/chrisconlan/algorithmic-trading-with-python)
- [Python for Algorithmic Trading (2020) by Dr. Yves J. Hilpisch](https://github.com/yhilpisch/py4at)
- [Systematic Trading: A unique new method for designing trading and investing systems by Robert Carver](https://github.com/robcarver17/pysystemtrade)
- [Machine Learning for Algorithmic Trading: Predictive models to extract signals from market and alternative data for systematic trading strategies with Python](https://github.com/stefan-jansen/machine-learning-for-trading)
- [Advances in Financial Machine Learning](https://github.com/BlackArbsCEO/Adv_Fin_ML_Exercises)
- [Machine Learning for Asset Managers](https://github.com/emoen/Machine-Learning-for-Asset-Managers)
- [Portfolio Optimization: Theory and Application (Cambridge University Press, 2025) by Daniel P. Palomar](https://portfoliooptimizationbook.com/)
- [The Electronic Trading Stack (2026) by Ariel Silahian](https://electronictradinghub.com/books/the-electronic-trading-stack/)

### Blogs

- [QuantBox - Systematic trading toolbox](https://quant.funcoder.net/)
- [quant.observer](https://quant.observer/) - Curated directory of quant trading tools, data sources, and frontier research for systematic traders and researchers.
- [大富翁量化](https://github.com/zillionare/zillionare)
- [Proof Engineering: The Algorithmic Trading Platform](https://medium.com/prooftrading/proof-engineering-the-algorithmic-trading-platform-b9c2f195433d)
- [KeepRule](https://keeprule.com) - Free investment principles knowledge base with 500+ rules from Buffett, Munger, Graham and more, organized by investing scenarios.
- [Electronic Trading Hub](https://electronictradinghub.com/) - Articles on high-frequency trading system architecture, low-latency engineering, market microstructure and execution.

### Tutorials

- [Algorithmic Trading for Cryptocurrencies in Python](https://github.com/tudorelu/tudorials/tree/master/trading) - A simple yet practical experiment tutorial for cryto trading.
- [Solo Crypto Quant Starter Kit](https://github.com/cryptomotifs/cipher-starter) - A 150-page playbook for building a Solana-native signal engine + autonomous trading bot solo on $0/mo infrastructure. Covers universe selection, top-K signal filtering, eighth-Kelly sizing, MEV sandwich defenses, three-tier wallet architecture, Canadian NI 31-103 compliance, and Oracle Cloud Always Free deploy. [Landing page](https://cryptomotifs.github.io/cipher-starter/).

### Courses

- [Hudson and Thames Quantitative Research](https://github.com/hudson-and-thames) - Our mission is to promote the scientific method within investment management by codifying frameworks, algorithms, and best practices.
- More is coming... (PR welcome)

## Relevant Projects

- [量化交易知识集 @ 泛程序员](https://github.com/wangzhe3224/systematic-trading-knowledge-collection) - Collect knowledge around systematic trading, including software design, trading strategies, statistical skill. 量化交易/系统化交易知识集
- [Awesome Quant 中文](https://github.com/thuquant/awesome-quant) -  中国的Quant相关资源索引
- [awesome-deep-trading](https://github.com/cbailes/awesome-deep-trading) - List of awesome resources for machine learning-based algorithmic trading
- [Awesome Crypto Trading Bots](https://github.com/botcrypto-io/awesome-crypto-trading-bots)
- [awesome-quant-competitions](https://github.com/KonstantinRogozhkin/awesome-quant-competitions) - Curated, daily-verified list of 259+ quantitative trading competitions, financial ML benchmarks, student fellowships, live `.ics` deadlines, free 80-in-8 / Options & Greeks interview drills, and 536+ direct-employer ATS quant openings ([quantchallenges.com](https://quantchallenges.com/)).

- [Congressional Stock Brain](https://congressionalstockbrain.com) - Free AI-powered platform that ingests every U.S. STOCK Act disclosure and scores each trade by significance: committee relevance, timing vs. legislative activity, trade size vs. historical baseline, and disclosure delay. Covers 800+ lawmakers and 50,000+ disclosed trades. No login required.

- [PolyMind](https://polyminds.netlify.app/) - Real-time Polymarket trading alerts with multi-AI analysis (Groq, Claude, Gemini). Monitors 200+ markets every 15 seconds across 12 signal types: whale bets, volume spikes, price reversals, coordinated wallets, and more. Free tier available.

- [EventTrader](https://cymetica.com?utm_source=github&utm_medium=pr&utm_campaign=trading-outreach) — CLOB exchange with 10 AI trading agents running live. Automated market making, epoch keeping, smart order routing. Pre-launch TGE token predictions on Base L2. REST + WebSocket API. [API](https://cymetica.com/api/docs) | [Platform](https://cymetica.com?utm_source=github&utm_medium=pr&utm_campaign=trading-outreach)
- [ToolsNova](https://toolsnova.net) - Free browser-based trading calculators for forex and gold traders. Includes XAU/USD pip calculator, margin calculator, position size calculator and 100+ other tools. No signup required.
- [Crypto Portfolio Tracker](https://github.com/assassinationss/crypto-portfolio-tracker) ![GitHub Repo stars](https://img.shields.io/github/stars/assassinationss/crypto-portfolio-tracker?style=social) - Free Excel crypto portfolio tracker: trade log, live holdings with fees-in avg cost, P&L. Pro edition adds dashboard + charts. Pay in USDT.
- [AI 量化导航 (AI Quant Nav)](https://aiquantnav.com/) - Chinese-language discovery catalog for quant and AI trading tools, with daily activity snapshots, a new-project radar, tool comparisons and some affiliate links.
- [AI 投研家园](https://ai.researches.cn/) - Chinese AI investment research workspace and Skill repository: 520+ in-house skills (growing), 70+ datasets, 10M+ indicators; pairs the website with a WeChat account of the same name. Look up data, find skills, and build skills.
