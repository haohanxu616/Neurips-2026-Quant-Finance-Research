# Workshop Papers

Times are local to the venue. Where no individual slot is published, the time shown is for the full workshop.

## Order Books, Volatility and Market Dynamics

### 31. A Non-Adversarial World Agent for Limit Order Book Simulation: Training a Conditional Limit Order Book Generator with Signature Kernel Scores

- **Authors:** Veer Vij, Haohan Xu, Gary Kazantsev, Pawel Polak, Ajay Alva
- **Track:** Workshop: AI for Stochastic Dynamics (poster)
- **Time:** Fri 11 Dec, 10:20–11:05 and 14:10–14:55 AEDT (two poster sessions; assignment not listed)
- **Location:** ICC Sydney, Room C3.2
- **Links:** [OpenReview](https://openreview.net/forum?id=TgI15AUuo4) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137519) · [Workshop](https://eethanshi.github.io/stochastic-dynamics-2026/)

Trains a conditional limit order book generator against a fixed signature kernel score in place of an adversarial critic. One configuration works across all experiments, while the adversarial baseline needed a shorter window and three stabilization losses. It matches several order-flow, price, volume and tail statistics more closely and transfers to an unseen security. Spread and order-size dispersion remain open issues.

### 32. StochLOB: Heavy-Tailed Score Matching for Robust Limit Order Book Trend Prediction

- **Authors:** Arshia Abolghasemi, Seyed Reza Tavakoli, Parsa Naderi, Nazanin Mirzaei, Behrad Jahani, Saba Yousefzadeh, Tahereh Javaheri, Mohammad Hosein Rohban, Gholamali Aminian, Ali Habibnia
- **Track:** Workshop: AI for Stochastic Dynamics (oral)
- **Time:** Fri 11 Dec, 11:40–12:00 AEDT
- **Location:** ICC Sydney, Room C3.2
- **Links:** [arXiv](https://arxiv.org/abs/2610.21081) · [OpenReview](https://openreview.net/forum?id=V5TaLvZ5Nn) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137519) · [Workshop](https://eethanshi.github.io/stochastic-dynamics-2026/) · [Code](https://github.com/ArshiAbolghasemi/Penny)

Replaces Gaussian noise in score-matching training with jump-Lévy or clipped alpha-stable noise, to reflect heavy-tailed order flow. Inference stays deterministic. On held-out Coinbase data, it remains competitive in normal conditions and improves several tail-window diagnostics. Includes an exploratory A-share transfer study with transaction costs and trading rules.

### 33. The Wrong Clock for Transaction Streams: Why Equal-Time Windows Fail as Trading Thins

- **Authors:** Arush Gumber, Sidhant Gumber, Tejas Pratap Singh, Pranav Viksar Garg, Ishaan Shekhar
- **Track:** Workshop: Foundation Models for Temporal Systems (poster)
- **Time:** Fri 11 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Room C4.5
- **Links:** [OpenReview](https://openreview.net/forum?id=kfitgafGIs) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137514)

Compares calendar-time, event-count and traded-volume windows for order-flow prediction on 2,248 NASDAQ securities over fourteen sessions. Order-flow imbalance trails a simple baseline in calendar time but beats it by 5.1 points in volume time. The gain is concentrated in the first tens of milliseconds and does not imply a profitable strategy.

### 34. Structured SDEs for Realized GARCH: Continuous-Time Volatility Modeling with Component-Level Analysis

- **Authors:** Hongyu Yao, Zhengyang Chi, Junbin Gao
- **Track:** Workshop: AI for Stochastic Dynamics (poster)
- **Time:** Fri 11 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Room C3.2
- **Links:** [arXiv](https://arxiv.org/abs/2610.17732) · [OpenReview](https://openreview.net/forum?id=Y5boQJ1kXy) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137519) · [Workshop](https://eethanshi.github.io/stochastic-dynamics-2026/)

A continuous-time stochastic volatility model in which a realized volatility measure feeds directly into the latent variance. Forecasts one-day-ahead integrated variance by Monte Carlo simulation. Shows strong out-of-sample results on 17 equity indices against GARCH, Realized GARCH, HAR and HEAVY benchmarks.

### 35. Do Scalar Features from News Embeddings Improve Weekly Stock Volatility Forecasts?

- **Authors:** Arush Gumber, Sidhant Gumber
- **Track:** Workshop: Foundation Models for Temporal Systems (poster)
- **Time:** Fri 11 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Room C4.5
- **Links:** [OpenReview](https://openreview.net/forum?id=nfgtvnMKLt) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137514)

Tests whether simple features from news headline embeddings improve weekly volatility forecasts for 120 US stocks from 2009 to 2023. The main feature looks significant in training under six of seven encoders, but adds an out-of-sample R² of only 0.0006 and fails multiple-testing and held-out-stock checks.

### 36. Same Models, Different Winners: How Evaluation Design Changes Model Selection in Financial Volatility Forecasting

- **Authors:** Vivan Rangra
- **Track:** Workshop: Can We Trust AI Evaluation? (poster)
- **Time:** Sat 12 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Rooms C2.2–C2.3
- **Links:** [OpenReview](https://openreview.net/forum?id=4iWS0BK34e) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137525) · [Workshop](https://tai-eval.github.io)

Scores one fixed set of forecasts from six volatility models on 150 series under 1,044 evaluation protocols. Changing the volatility regime, backtest design, loss function or data filter changes the leading model in roughly half of matched comparisons. Recommends reporting the model confidence set together with ranking stability.

### 37. When the Label Measures the Estimator: Threshold Leakage in Estimate-Scaled Evaluation Labels

- **Authors:** Arush Gumber, Sidhant Gumber
- **Track:** Workshop: Can We Trust AI Evaluation? (poster)
- **Time:** Sat 12 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Rooms C2.2–C2.3
- **Links:** [OpenReview](https://openreview.net/forum?id=gJqq9RjLfv) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137525) · [Workshop](https://tai-eval.github.io)

Shows that labels scaled by estimated volatility can leak information about estimation error, so a score can appear predictive without forecasting volatility. On the 1,000 most liquid US stocks, changing the estimator in both score and label removes 24-55% of the AUC above 0.5.

### 38. Forecasting Financial Spillover Under Endogenous Trading Halts

- **Authors:** Julia Manso
- **Track:** Workshop: AI for Stochastic Dynamics (poster)
- **Time:** Fri 11 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Room C3.2
- **Links:** [OpenReview](https://openreview.net/forum?id=RN5fWp123F) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137519) · [Workshop](https://eethanshi.github.io/stochastic-dynamics-2026/)

Models how financial distress spreads between firms when the worst-affected firms halt trading and their data goes missing. Gaussian process transitions clearly improve simulated forecasts over boosting, linear and persistence baselines. Modeling the halts themselves adds no practically meaningful gain.

### 39. RegimeWorld: A Calibrated Multiscale World Model for Long-Horizon Financial Market Simulation Under Distribution Shift

- **Authors:** Bisiriyu Maqsudhat Kofoworola
- **Track:** Workshop: Muslims in ML (poster)
- **Time:** Mon 7 Dec, 10:00–16:45 AEDT (full event)
- **Location:** ICC Sydney, Rooms C2.2–C2.3
- **Links:** [OpenReview](https://openreview.net/forum?id=CGE1dxQfIO) · [NeurIPS](https://neurips.cc/virtual/2026/affinity-event/137771)

A lightweight market world model that combines a hidden Markov regime filter, Kalman filtering across daily and intraday scales, and online conformal calibration. On a synthetic regime-switching market, calibrated intervals reach 0.895 coverage against a 0.90 target and hold up through a crisis episode.

### 40. Towards Financial World Modeling: An Open Efficiency Question

- **Authors:** Tirtho Roy, Nilutpaul Sarker Yash, Ushashi Bhattacharjee, Adrito Roy
- **Track:** Workshop: AXIOM: Foundations of Efficient Deep Learning (poster)
- **Time:** Sun 13 Dec, 08:30–18:30 CET (full workshop)
- **Location:** Palais des Congrès de Paris, Room 252; posters in Hall Paris
- **Links:** [OpenReview](https://openreview.net/forum?id=1zswKubgPs) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137620)

Raises an open question about why compact latent world models can be efficient on financial data. On 319 equities from 2018 to 2026, such a model matched or exceeded a Transformer's directional accuracy with a fraction of the training time. The authors present this single-dataset result as a starting point for theory.

### 41. Pick, Don't Blend: Label-Free Selection of Models, Layers, and Seeds for Financial Asset Representations

- **Authors:** Arnesh Batra
- **Track:** Workshop: Foundation Models for Temporal Systems (poster)
- **Time:** Fri 11 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Room C4.5
- **Links:** [OpenReview](https://openreview.net/forum?id=xxWxGY2k8Z) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137514)

Selects among asset representations without using downstream labels, by measuring each candidate's agreement with the consensus of the others. Across five equity panels and nine tasks, the label-free ranking has a Spearman correlation of 0.93 with the downstream ranking. Also reports where the rule fails, such as very small or mixed panels.

### 42. Mechanistic Interpretability of Financial Time-Series Transformers via Sparse Autoencoders

- **Authors:** Nikhil Verma, Jianguo Liu
- **Track:** Workshop: Interpretability for Discovery
- **Time:** Sat 12 Dec, 08:00–17:00 EST (full workshop)
- **Location:** Georgia World Congress Center, Rooms C108–C109
- **Links:** [OpenReview](https://openreview.net/forum?id=2rXQHReBlH) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137578) · [Workshop](https://interpretability4discovery.github.io/)

Applies sparse autoencoders to Kronos, a financial time series transformer, to find interpretable features for six assets. Commodity features respond to FOMC and OPEC events, and equity features to earnings. Causally filtered features turn slightly negative forecasting skill into slightly positive skill.

## Pricing, Hedging, Portfolios and Risk

### 43. When the Simulator Is Wrong, Do Better Derivatives Improve Decisions?

- **Authors:** Loh Yi Hung Melvin, Prathamesh Dinesh Joshi
- **Track:** Workshop: Sim2Science: ML with Imperfect Scientific Models
- **Time:** Sat 12 Dec, 08:30–18:30 CET (full workshop)
- **Location:** Palais des Congrès de Paris, Room 342A; posters in Hall Paris
- **Links:** [OpenReview](https://openreview.net/forum?id=BW6rgkHnna) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137629) · [Workshop](https://www.sim2science.com/)

Uses a neural Heston surrogate to test whether training on price sensitivities improves hedging when the assumed model is wrong. Sensitivity errors fall sharply, but hedging gains do not follow consistently. At a 1% transaction cost, the fully supervised model is worse than the baseline in all ten misspecified settings.

### 44. Adversarial Training for Deep Hedging in Nonstationary Markets

- **Authors:** Philipp J. Schneider, Lukas Looser, Antoine Garin, Shuhan Liu, Daniel Kuhn
- **Track:** Workshop: MLxOR: Machine Learning and Operations Research (poster)
- **Time:** Sun 13 Dec, 08:00–17:00 EST (full workshop)
- **Location:** Georgia World Congress Center, Rooms C111–112
- **Links:** [arXiv](https://arxiv.org/abs/2610.07162) · [OpenReview](https://openreview.net/forum?id=9DHaThtxOm) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137558) · [Workshop](https://mlxor-2026.github.io/)

WRAP trains deep hedging policies against an adversary that both reweights historical paths and perturbs them, to handle changing markets. It derives a tractable first-order attack from a distributionally robust formulation. Experiments on Heston and affine diffusion models show the largest gains under nonstationarity.

### 45. Initialization Locking in Neural Heston Calibration: A Validation Hierarchy for Learned Inverse Maps

- **Authors:** Jesús Gaarví-Gualda
- **Track:** Workshop: AI for Stochastic Dynamics (poster)
- **Time:** Fri 11 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Room C3.2
- **Links:** [OpenReview](https://openreview.net/forum?id=zLfRg9W3Ro) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137519) · [Workshop](https://eethanshi.github.io/stochastic-dynamics-2026/)

Shows that a neural Heston calibrator can lock to its starting guess, with initialization explaining over 99.99% of the variation in the result. A surrogate that is accurate on one contract had 85% relative error across the full option surface. Proposes a four-level validation hierarchy for learned calibration.

### 46. Latent Neural Stochastic Volterra Equations via Markovian Memory Factors

- **Authors:** Marc Pritsch, Georgia Koppe
- **Track:** Workshop: AI for Stochastic Dynamics (poster)
- **Time:** Fri 11 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Room C3.2
- **Links:** [OpenReview](https://openreview.net/forum?id=CxPMsxzlxy) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137519) · [Workshop](https://eethanshi.github.io/stochastic-dynamics-2026/)

Extends latent neural SDEs to systems with memory, using mixtures of Ornstein-Uhlenbeck processes to approximate Volterra kernels. The augmented state stays Markovian, so standard variational inference applies. Tests include rough Heston variance dynamics, where explicit memory improves temporal dependence.

### 47. Directionally Correct Views in Portfolio Optimization

- **Authors:** Ojas Kumar, Sreejit Dey, Sarvesh Ravichandran Iyer, Sandeep Juneja
- **Track:** Workshop: MLxOR: Machine Learning and Operations Research (poster)
- **Time:** Sun 13 Dec, 08:00–17:00 EST (full workshop)
- **Location:** Georgia World Congress Center, Rooms C111–112
- **Links:** [arXiv](https://arxiv.org/abs/2610.31074) · [OpenReview](https://openreview.net/forum?id=gsIFhPCqHn) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137558) · [Workshop](https://mlxor-2026.github.io/)

Studies how expert views affect portfolio allocation, inspired by the Black-Litterman framework. Even a small amount of directionally correct information can materially improve Markowitz portfolios. Once such views are included, simple Markowitz-type models perform as well as an end-to-end model.

### 48. Sparse Mean-Variance Portfolio Selection under Ellipsoidal Uncertainty

- **Authors:** Deniz Akkaya, Emre Can Yayla, Buse Şen, Mustafa Celebi Pinar
- **Track:** Workshop: MLxOR: Machine Learning and Operations Research (poster)
- **Time:** Sun 13 Dec, 08:00–17:00 EST (full workshop)
- **Location:** Georgia World Congress Center, Rooms C111–112
- **Links:** [OpenReview](https://openreview.net/forum?id=dbI5AWD4vF) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137558) · [Workshop](https://mlxor-2026.github.io/)

Combines sparsity and robustness in mean-variance portfolio selection, using an L0 penalty and an ellipsoidal uncertainty set for mean returns. A tailored branch-and-bound algorithm includes a pruning rule that discards exponentially many portfolios in one step. Tested on real market data against a conic programming solver.

### 49. Scenario Augmentation for Rare Financial Events via Multimodal Latent Diffusion

- **Authors:** Mahdi Arab Loodaricheh, Anita Raja, Indranil SenGupta
- **Track:** Workshop: MLxOR: Machine Learning and Operations Research (poster)
- **Time:** Sun 13 Dec, 08:00–17:00 EST (full workshop)
- **Location:** Georgia World Congress Center, Rooms C111–112
- **Links:** [arXiv](https://arxiv.org/abs/2611.07282) · [OpenReview](https://openreview.net/forum?id=AJ6vf2JJ1R) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137558) · [Workshop](https://mlxor-2026.github.io/)

Generates synthetic examples of rare market stress, defined by Conditional Value-at-Risk, with a diffusion model over tabular, image and return-sequence representations. On US technology equities, a classifier trained with real and generated samples reaches an AUC of 0.953 to 0.960, above real-only and tabular-generator baselines.

### 50. Validation-Selected Post-Hoc Calibration of Joint Crash Risk in Multi-Asset Scenario Generators

- **Authors:** Yanhui Ren, Ximan Sun, Zhiyuan Julian Su
- **Track:** Workshop: MLxOR: Machine Learning and Operations Research (poster)
- **Time:** Sun 13 Dec, 08:00–17:00 EST (full workshop)
- **Location:** Georgia World Congress Center, Rooms C111–112
- **Links:** [OpenReview](https://openreview.net/forum?id=zZoFPFMF99) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137558) · [Workshop](https://mlxor-2026.github.io/)

Corrects multi-asset scenario generators that misrepresent joint crashes, using a small flow model whose strength is chosen on validation data. For a deliberately misspecified generator, the joint-crash gap falls by about 17% on industry and sector panels. The results do not establish general gains in portfolio decisions.

### 51. SynQubi: An Agentic Framework for Trustworthy Quantum–Classical Financial Decision-Making with Generative Tail-Risk Scenarios

- **Authors:** Chevin Jeon
- **Track:** Workshop: SaTQuML: Secure and Trustworthy Quantum Machine Learning (poster)
- **Time:** Sat 12 Dec, 08:00–17:00 EST (full workshop)
- **Location:** Georgia World Congress Center, Room C206
- **Links:** [OpenReview](https://openreview.net/forum?id=Yly2NRfQYK) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137566) · [Workshop](https://satquml.github.io/)

An agentic framework that isolates and audits quantum components in financial decisions, covering credit-spread tail scenarios and portfolio optimization. The quantum optimizer matches classical solution quality on non-degenerate instances but meets budget constraints in only about half of samples. No quantum advantage is claimed.

## Alpha Research, Trading Agents and Evaluation

### 52. Alpha-R1: Alpha Screening with LLM Reasoning via Reinforcement Learning

- **Authors:** Zuoyou Jiang, Li Zhao, Rui Sun, Ruohan Sun, Zhongjian Li, Jing Li, Daxin Jiang, Zuo Bai, Cheng Hua
- **Track:** Workshop: SLM-Agents: SLMs for Agentic Systems (poster)
- **Time:** Sun 13 Dec, 08:30–18:30 CET (full workshop)
- **Location:** Palais des Congrès de Paris, Room 352B; posters in Hall Neuilly
- **Links:** [arXiv](https://arxiv.org/abs/2512.23515) · [OpenReview](https://openreview.net/forum?id=lFmJjzXGz9) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137633)

An 8B-parameter language model that screens alpha factors by matching each factor's economic rationale to a description of the current market. Trained with GRPO, using realized portfolio returns as the main reward. In a 12-month out-of-sample test with a bounded candidate pool, it reports annualized returns of 47.87% (Sharpe 1.62) on the S&P 500 and 40.57% (Sharpe 2.23) on the CSI 300.

### 53. Do LLM Alpha-Mining Leaderboards Survive Search-Adjusted Sharpe Stress Tests?

- **Authors:** Makar Ulesov, Stoyan Ganchev, Omar Ibrahim
- **Track:** Workshop: AI for Meta-Science (poster)
- **Time:** Sun 13 Dec, 08:30–18:30 CET (full workshop)
- **Location:** Palais des Congrès de Paris, Room 342B; posters in Hall Passy
- **Links:** [OpenReview](https://openreview.net/forum?id=o6QzcmfNLP) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137613)

Examines whether reported Sharpe ratios in LLM alpha-mining work survive adjustment for the number of strategies tried. Of 13 source families, 10 give evidence on trial counts but only 1 applies a multiple-testing correction. Under the stated assumptions, 6 of 7 top results stop passing after six or fewer assumed trials.

### 54. QuantCortex: Auditing Financial ML Backtests with Evaluation Contracts and Executable Checks

- **Authors:** Jimmy Chan, Kevin Lee
- **Track:** Workshop: Can We Trust AI Evaluation? (poster)
- **Time:** Sat 12 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Rooms C2.2–C2.3
- **Links:** [arXiv](https://arxiv.org/abs/2611.39297) · [OpenReview](https://openreview.net/forum?id=Yjm9wkbzMb) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137525) · [Workshop](https://tai-eval.github.io)

Shows how accounting choices in backtests affect model comparisons when prices and decisions are the same. Crediting a new position with returns from before execution can reverse strategy rankings. Cash income, trading costs and random seeds also influence the results.

### 55. RetailAgent: Structured Adverse Timing in Self-Conditioned Multimodal LLM Trading Agents

- **Authors:** Yupeng Zhang, Liuyuan Jiang, Hongyi Huang, Bingheng Li, Lisha Chen
- **Track:** Workshop: Interpreting Agent Behavior
- **Time:** Sat 12 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Rooms C3.4–C3.5
- **Links:** [arXiv](https://arxiv.org/abs/2608.28399) · [OpenReview](https://openreview.net/forum?id=JcjjZDwBUv) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137495) · [Workshop](https://iab-agents.github.io/)

Studies LLM agents that repeatedly choose to hold or exit a stock from anonymized intraday prices. After adjusting for exposure, the agents show persistent negative timing across models, horizons and input types. Feeding their own memories back into decisions makes their behavior more persistent.

### 56. FORESIGHT-9: Prospective and Process-Aware Evaluation of Adaptive Trading Agents

- **Authors:** Xiangxin Luo, Chengtian Hong, Haohua Li, Yongyi Xie
- **Track:** Workshop: Evaluation of Interactive Agents (poster)
- **Time:** Sun 13 Dec, 08:00–17:00 EST (full workshop)
- **Location:** Georgia World Congress Center, Rooms C208–C209
- **Links:** [arXiv](https://arxiv.org/abs/2608.29372) · [OpenReview](https://openreview.net/forum?id=rFyBkU8cq6) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137581) · [Workshop](https://eval-interactive-agents-workshop.github.io/)

A forward-looking benchmark for adaptive trading agents, built from nine hypothetical market scenarios that branch from July 2026. A fixed equal-weight portfolio outperforms 31 of 36 agent runs. Process records reveal failures hidden by returns, such as a collapsed factor library in one high-return run.

### 57. Style Is Not Selection Skill: Style-Proof Evaluation of LLM Trading Agents

- **Authors:** Not yet public
- **Track:** Workshop: EconML: Economics for Machine Learning
- **Time:** Sat 12 Dec, 08:00–17:00 EST (full workshop)
- **Location:** Georgia World Congress Center, Room C102 (Auditorium)
- **Links:** [OpenReview](https://openreview.net/forum?id=3KgEnh6SPK) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137561) · [Workshop](https://econml26-workshop.github.io/)

Separates trading style from stock-selection skill when evaluating LLM trading agents around earnings announcements. At a stated 5% level, a standard test gives false positives of up to 17.1% for no-skill agents, while the proposed matched test stays near 5%. None of eight real comparisons shows detectable selection skill at the available power.

### 58. Composition-Matched Randomization Inference for Auditing Generative-AI Decision Policies

- **Authors:** Mingyang Chen, Yida Xu, Huiwen Chen, Yiming Lu, Wei Jin
- **Track:** Workshop: MLxOR: Machine Learning and Operations Research (poster)
- **Time:** Sun 13 Dec, 08:00–17:00 EST (full workshop)
- **Location:** Georgia World Congress Center, Rooms C111–112
- **Links:** [OpenReview](https://openreview.net/forum?id=4tUrnNbOyu) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137558) · [Workshop](https://mlxor-2026.github.io/)

A randomization test that preserves how often and in which direction an LLM agent trades, then asks whether it chose better events than chance. Applied to eight comparisons covering up to 723 earnings announcements, it finds no significant selection skill. Moderate effects cannot be ruled out with this sample.

### 59. Why Better Models Can Create Riskier Systems: Evidence from LLM Agents in Financial Markets

- **Authors:** Jillian Ross, Eric So, Zoe De Simone, Charles Pozniak, Andrew W. Lo
- **Track:** Workshop: EconML: Economics for Machine Learning
- **Time:** Sat 12 Dec, 08:00–17:00 EST (full workshop)
- **Location:** Georgia World Congress Center, Room C102 (Auditorium)
- **Links:** [arXiv](https://arxiv.org/abs/2609.04373) · [OpenReview](https://openreview.net/forum?id=Q24dkLEEpU) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137561) · [Workshop](https://econml26-workshop.github.io/)

Finds that more capable LLMs behave more alike, which creates risk that does not diversify away. In a simulated market, greater participation by LLM traders reduces risk when their shared reasoning is accurate. When they share misinformation, the same correlation becomes a liability.

### 60. Do Reasoning-Quality Metrics Predict Better Decisions? Verifying Multi-Agent Debate Against External Market Outcomes

- **Authors:** Juli Huang, Alanood Alrassan, Deveen Harischandra, Theodore Wu, Veljko Skarich, Matthew John Hayes
- **Track:** Workshop: Who Verifies the Agents? (poster)
- **Time:** Sat 12 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Hall 5
- **Links:** [OpenReview](https://openreview.net/forum?id=b93oMTsp8O) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137488)

Tests whether reasoning-quality scores predict better portfolio decisions in multi-agent LLM debate. Across 210 simulated runs, the scores show no detectable association with financial outcomes. Debate portfolios beat an equal-weight baseline only 33% of the time.

### 61. When Repair Breaks Correct Behavior: A Property-Based Audit of Agentic Trading-Code Repair

- **Authors:** Yuchen Cao, Yifei Wang, Jacky Keung, Kehui Chen, Sifan Lin, Jingyu Zhang
- **Track:** Workshop: Who Verifies the Agents? (poster)
- **Time:** Sat 12 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Hall 5
- **Links:** [OpenReview](https://openreview.net/forum?id=NqlNYNjirO) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137488)

Audits AI agents that repair trading code by rechecking every applicable property after each patch. Conventional success on 190 tasks rises from 78.95% to 96.84% after two repairs, yet some patches break behavior that was correct. One patch fixed eight properties while breaking six others.

### 62. Decoding financial trading decisions in the wild with physiological foundation models and LLMs

- **Authors:** James Orme-Rogers, Jacek Dmochowski, Paul Sajda
- **Track:** Workshop: Foundation Models for the Brain and Body
- **Time:** Sat 12 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Hall 1
- **Links:** [OpenReview](https://openreview.net/forum?id=ZFPDrhvG7B) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137530) · [Workshop](https://brainbodyfm-workshop.github.io)

Records EEG and ECG from 18 professional day traders during live trading to detect signals just before an order. A pretrained EEG model reaches an AUROC of 0.594, above handcrafted features. Adding physiological embeddings to recent order history raises an LLM's AUROC from 0.690 to 0.774.

### 63. The Reliability Horizon: A Temporal Stress Test for Forecast Recalibration

- **Authors:** Adarsh Agrawal
- **Track:** Workshop: Foundation Models for Temporal Systems (poster)
- **Time:** Fri 11 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Room C4.5
- **Links:** [OpenReview](https://openreview.net/forum?id=emVhXV7PHf) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137514)

Proposes a protocol for deciding when recalibrating probabilistic forecasts will still help after deployment. On Polymarket and Metaculus, no loss of calibration is detected at longer horizons, while Kalshi degrades sharply and benefits from recalibration. Small ensemble gains for nine language models do not hold up on later events.

## Financial Language Models and Verification

### 64. DatedGPT: Preventing Lookahead Bias in Large Language Models with Time-Aware Pretraining

- **Authors:** Yutong Yan, Raphael Tang, Zhenyu Gao, Wenxi Jiang, Yao Lu
- **Track:** Workshop: Foundation Models for Temporal Systems (poster); also at Can We Trust AI Evaluation?
- **Time:** Fri 11 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Room C4.5
- **Links:** [arXiv](https://arxiv.org/abs/2603.11838) · [OpenReview](https://openreview.net/forum?id=VdEgoeQ82B) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137514)

Twelve 1.3B-parameter language models trained from scratch with annual data cutoffs from 2013 to 2024, to prevent look-ahead bias. On 61,290 firm-day news headlines, the instruction-tuned series reports an annualized Sharpe ratio of 3.20. The models also allow direct estimates of how much look-ahead inflates results.

### 65. LLM-Generated Investment Research Memos Need Validation

- **Authors:** Xukang Gong, Chenri Luo, Binyan Yu, Xiao-Yang Liu
- **Track:** Workshop: Can We Trust AI Evaluation? (poster)
- **Time:** Sat 12 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Rooms C2.2–C2.3
- **Links:** [arXiv](https://arxiv.org/abs/2611.04375) · [OpenReview](https://openreview.net/forum?id=WfPKRs85I3) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137525) · [Workshop](https://tai-eval.github.io)

Checks 77,272 financial claims in 1,440 investment memos written by four LLM agents, covering 30 companies over 12 quarters. Only 1.17-1.77% of claims are contradicted by official filings, yet about 37-41% of memos contain at least one such claim. Errors fall into four types: time, unit, context and concept.

### 66. FinVerify: A Verification Framework for Financial Agents

- **Authors:** Mao Guan, Qian Chen, Ge Meng, Xiao-Yang Liu
- **Track:** Workshop: Who Verifies the Agents? (poster)
- **Time:** Sat 12 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Hall 5
- **Links:** [arXiv](https://arxiv.org/abs/2611.20423) · [OpenReview](https://openreview.net/forum?id=tFW0SzT4nl) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137488)

Verifies numerical claims from financial agents with evidence-bound extraction and deterministic checks, rejecting or abstaining when a claim cannot be supported. On Agent Finance Reasoning, precision of accepted claims rises from 56.4% with an LLM judge to 76.7%. The tradeoff is more abstentions.

### 67. A Citation-Grounded Benchmark for Trustworthy Earnings Call Transcript Analysis with Large Language Models

- **Authors:** Yingzhu Zhao, Vlad Pandelea, Han Yuan, Bo Hu, Wuqiong Luo, Li Zhang, Zheng Ma
- **Track:** Workshop: ATTRIB: Data Attribution and Provenance
- **Time:** Sat 12 Dec, 08:00–17:00 AEDT (full workshop)
- **Location:** ICC Sydney, Room C4.1
- **Links:** [arXiv](https://arxiv.org/abs/2610.00969) · [OpenReview](https://openreview.net/forum?id=ubdNQHSlOb) · [NeurIPS](https://neurips.cc/virtual/2026/workshop/137524) · [Workshop](https://attrib-workshop.cc/)

Introduces a benchmark for analysis of earnings call transcripts with citations, built from the top 100 S&P 500 constituents. Grounding is assessed through numeric evidence, without expert annotation. LLMs perform well on grounding but are weaker on correctness and struggle when evidence is insufficient.
