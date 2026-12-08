# Main Conference Papers

All 30 papers are posters. Times are local to the venue.

## Alpha Mining, Asset Pricing and Portfolio Optimization

### 01. Stable Alpha: Adversarial Invariant Representation Learning for Nonlinear Asset Pricing under Temporal Distribution Shifts

- **Authors:** Xiaokang Wang, Zihe Liu, Xinghan Qin, Qinxuan Zhang, Xiushuo Hu, Jidong Yuan, Zihao Yin
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2518
- **Links:** [OpenReview](https://openreview.net/forum?id=NZHuWIlAUx) · [NeurIPS](https://neurips.cc/virtual/2026/poster/153143) · [Code](https://github.com/ZiheLiu1007/Neurips2026-CASH)

CASH learns asset pricing factors that stay stable across market regimes. An adversary tries to exploit spurious, regime-specific correlations, and the model learns to discard them. The resulting representation feeds a conditional factor model with dynamic exposures. It outperforms baselines in out-of-sample return prediction on stock data from several markets.

### 02. AlphaPROBE: Alpha Mining via Principled Retrieval and On-graph Biased Evolution

- **Authors:** Taian Guo, Haiyang Shen, Junyu Luo, Binqi Chen, Hongjun Ding, Jinsheng Huang, Luchen Liu, Yun Ma, Ming Zhang
- **Track:** Main Conference
- **Time:** Thu 10 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2316
- **Links:** [arXiv](https://arxiv.org/abs/2602.11917) · [OpenReview](https://openreview.net/forum?id=jnNAuSXHv2) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150234) · [Code](https://github.com/gta0804/AlphaPROBE)

Treats the alpha pool as a directed acyclic graph, with factors as nodes and evolution steps as edges. A Bayesian retriever picks promising seed factors, and a generator uses each factor's full ancestry to propose non-redundant improvements. Tested on Chinese and US equities against 8 baselines, with gains in accuracy, return stability and training efficiency.

### 03. AlphaPareto: Formulaic Alpha Discovery with LLM-Guided Multi-Objective Reinforcement Learning

- **Authors:** Yingbo Zhao, Zeyu Yang, Zhoufan Zhu
- **Track:** Main Conference
- **Time:** Tue 8 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2613
- **Links:** [arXiv](https://arxiv.org/abs/2609.34188) · [OpenReview](https://openreview.net/forum?id=H8C7jHFbSI) · [NeurIPS](https://neurips.cc/virtual/2026/poster/153971)

Addresses two problems in reinforcement learning for alpha discovery: rewards that shift as the pool grows, and single-objective optimization. The state includes an LLM encoding of the current pool. The reward is a vector covering predictive power, temporal stability, perturbation robustness and diversity, optimized with Pareto regularization.

### 04. Retrieval-Augmented Diffusion Modeling for Stochastic Discount Factor Portfolios

- **Authors:** Kelvin J.L. Koa, XinYang Li, Ke-Wei Huang
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2604
- **Links:** [arXiv](https://arxiv.org/abs/2609.35086) · [OpenReview](https://openreview.net/forum?id=Dk8yYYJtw0) · [NeurIPS](https://neurips.cc/virtual/2026/poster/154413)

RADAR builds stochastic discount factor portfolios with a diffusion model conditioned on similar historical regimes. Retrieved regimes define state-dependent noise in place of the usual isotropic Gaussian assumption, and the model denoises combined price and news representations. Reports state-of-the-art results on key risk-adjusted metrics.

### 05. A Set-Sequence Model for Time Series

- **Authors:** Elliot Epstein, Apaar Sadhwani, Kay Giesecke
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 10:00–13:00 EST
- **Location:** Georgia World Congress Center, Hall C1, board A1003
- **Links:** [arXiv](https://arxiv.org/abs/2505.11243) · [OpenReview](https://openreview.net/forum?id=y1ZoyGsVuL) · [NeurIPS](https://neurips.cc/virtual/2026/poster/148413)

Models an unordered, changing set of time series, such as a stock basket or loan pool. A permutation-invariant Set module summarizes the cross-section, then a Transformer, SSM or RNN models each unit given its own history and that summary. Cost is linear in the number of units. Improves Sharpe ratio in equity portfolios and AUC in loan risk prediction.

### 06. Learning-Augmented Online Portfolio Selection: Optimal Robustness-Consistency Tradeoffs

- **Authors:** Ziliang Zhang, Tianming Zhao, Albert Zomaya
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S1400
- **Links:** [OpenReview](https://openreview.net/forum?id=fRxSvIiNAR) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150779)

Studies online portfolio selection with possibly unreliable predictions. In frictionless markets, it characterizes the optimal tradeoff between robustness to bad advice and gains from perfect advice. With any positive transaction cost, it proves that no policy robust relative to the geometric mean can also be maximally consistent. A cost-aware greedy rule remains Pareto-optimal.

### 07. Hermes: A Multi-Scale Spatial-Temporal Hypergraph Network for Stock Time Series Forecasting

- **Authors:** Xiangfei Qiu, Liu Yang, Xiangyu Xu, Hanyin Cheng, Xingjian Wu, Rongjia Wu, Zhigang Zhang, Ding Tu, Chenjuan Guo, Bin Yang, Christian S. Jensen, Jilin Hu
- **Track:** Main Conference
- **Time:** Tue 8 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2619
- **Links:** [arXiv](https://arxiv.org/abs/2509.23668) · [OpenReview](https://openreview.net/forum?id=nMUDgtUWOF) · [NeurIPS](https://neurips.cc/virtual/2026/poster/149780)

Forecasts stock time series with a hypergraph network built on industry relationships. A moving aggregation module captures lead-lag effects between industries, and cross-scale message passing combines information from different time scales. It outperforms existing methods on several real-world stock datasets.

### 08. Soft-Radial Projection for Constrained End-to-End Learning

- **Authors:** Philipp Schneider, Daniel Kuhn
- **Track:** Main Conference
- **Time:** Tue 8 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S1700
- **Links:** [arXiv](https://arxiv.org/abs/2602.03461) · [OpenReview](https://openreview.net/forum?id=flhcgCEqDM) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150736)

A differentiable layer that keeps neural network outputs strictly inside a convex feasible set, such as portfolio constraints, without the gradient saturation caused by projecting onto the boundary. Universal approximation guarantees are preserved. Results are particularly favorable in portfolio optimization, with much lower inference latency than differentiable optimization layers.

## Financial World Models, Stochastic Dynamics and Risk Generation

### 09. Towards Financial World Modeling

- **Authors:** Humzah Merchant, Alec Guthrie, Simon Mahns, Randall Balestriero, Bradford Levy
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2519
- **Links:** [arXiv](https://arxiv.org/abs/2610.09048) · [OpenReview](https://openreview.net/forum?id=OEokq7iASc) · [NeurIPS](https://neurips.cc/virtual/2026/poster/153065)

Introduces Market-1T, a dataset of nearly one trillion US equity observations at 1 Hz from 2008 to 2025, with an evaluation protocol for financial representations. Compares 18 encoder-training strategies and finds that encoders with similar predictive scores can organize market state very differently.

### 10. Neural Fractional Stochastic Differential Equations

- **Authors:** Yongxin Yang, Timothy Hospedales
- **Track:** Main Conference
- **Time:** Thu 10 Dec, 15:00–17:00 CET
- **Location:** Palais des Congrès de Paris, Poster Hall, board P190
- **Links:** [OpenReview](https://openreview.net/forum?id=jqQXTnJOCO) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150228) · [Code](https://github.com/qmfin/NeuralFSDE)

Combines long memory and randomness in one model: a Caputo fractional SDE with neural drift, neural diffusion and a learnable fractional order. A discrete adjoint method cuts training memory from quadratic to linear in the number of time steps. On S&P 500 options, implied volatility error is lower than for rough Bergomi, rough Heston, path-dependent volatility and Neural SDE models.

### 11. Neural Slack Variables for Shape Constraints

- **Authors:** Ruben Wiedemann, Antoine Jacquier, Lukas Gonon
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 15:00–17:00 CET
- **Location:** Palais des Congrès de Paris, Poster Hall, board P156
- **Links:** [arXiv](https://arxiv.org/abs/2606.13803) · [OpenReview](https://openreview.net/forum?id=hWUODLVAFM) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150516)

Enforces shape constraints such as monotonicity and convexity by training an auxiliary network as a positive regression target for the constrained quantity. This reduces the drift back into violation seen with penalty and primal-dual methods. On implied volatility surfaces, it preserves no-arbitrage constraints more reliably in both generation and calibration.

### 12. Neural Galerkin Normalizing Flows for Bayesian Inference of Diffusions with Inaccessible Boundaries

- **Authors:** Riccardo Saporiti, Fabio Nobile
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 15:00–17:00 CET
- **Location:** Palais des Congrès de Paris, Poster Hall, board P233
- **Links:** [arXiv](https://arxiv.org/abs/2606.04324) · [OpenReview](https://openreview.net/forum?id=7Qy5PJB1Db) · [NeurIPS](https://neurips.cc/virtual/2026/poster/155213)

Learns transition densities of diffusion processes offline by solving the Fokker-Planck equation with normalizing flows. MCMC parameter inference then avoids repeated PDE solves or diffusion bridge simulation. Targets processes whose diffusion vanishes at inaccessible boundaries. Experiments on the Heston and SVCEV models show accurate posteriors at lower online cost.

### 13. Generating Financial Time Series by Matching Random Convolutional Features

- **Authors:** Konrad Mueller, Nikita Zozoulenko, Ben Wood, Thomas Cass, Lukas Gonon
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 11:00–13:00 CET
- **Location:** Palais des Congrès de Paris, Poster Hall, board P191
- **Links:** [arXiv](https://arxiv.org/abs/2606.05138) · [OpenReview](https://openreview.net/forum?id=tLVW1Y9hBz) · [NeurIPS](https://neurips.cc/virtual/2026/poster/149033)

Trains generators by matching random convolutional features, avoiding a discriminator that can memorize a single historical path. The proposed SOCK feature map is fully differentiable, unlike Rocket and Hydra. It outperforms signature and diffusion baselines on most metrics across small-sample financial datasets.

### 14. TailDiff: Tail-Guided Diffusion for Risk-Sensitive Generation

- **Authors:** Shuning Zhao, Patrick Wong, Leran Zhang, Patrick Wong, Xiaolin Hu
- **Track:** Main Conference
- **Time:** Tue 8 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2707
- **Links:** [OpenReview](https://openreview.net/forum?id=YTXAbIxk6x) · [NeurIPS](https://neurips.cc/virtual/2026/poster/151735)

Steers a pretrained diffusion model toward accurate tails at inference time, with no retraining. A tail scoring rule gives a differentiable objective for quantities such as Value-at-Risk and Expected Shortfall. The theory shows that the loss identifies the intended tail law. Improves tail metrics on a financial risk benchmark while preserving the bulk of the distribution.

### 15. CVaR Deep Optimal Stopping

- **Authors:** Yechan Jeong, Youngjoon Hong
- **Track:** Main Conference
- **Time:** Thu 10 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S1510
- **Links:** [arXiv](https://arxiv.org/abs/2611.11332) · [OpenReview](https://openreview.net/forum?id=MFjT1ZaVMp) · [NeurIPS](https://neurips.cc/virtual/2026/poster/153309)

Develops a method for optimal stopping that maximizes the Conditional Value-at-Risk of the stopped reward, with option exercise as a key application. It avoids state augmentation, uses a pathwise gradient estimator, and needs no auxiliary critic. Across 24 Bermudan max-call configurations, it achieves the highest mean CVaR and shortest training time among the tested CVaR baselines.

### 16. Probabilistic Signature Inversion: Learning Conditional Distributions from Truncated Signatures

- **Authors:** Junoh Kang, Kiseop Lee, Bohyung Han
- **Track:** Main Conference
- **Time:** Tue 8 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S200
- **Links:** [arXiv](https://arxiv.org/abs/2606.15332) · [OpenReview](https://openreview.net/forum?id=m3mr581T1G) · [NeurIPS](https://neurips.cc/virtual/2026/poster/149940) · [Code](https://github.com/Junoh-Kang/ProbSigInv)

Recovers paths from truncated signatures by learning a conditional distribution with flow matching, since the truncated map has no unique inverse. The reconstruction error is derived for log-GBM, drifted fractional Brownian motion and Ornstein-Uhlenbeck processes. Also demonstrated on financial data.

### 17. Archimedean Copula Inference via Taylor-Mode AD

- **Authors:** Cambridge Yang, Dongdong Li
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S302
- **Links:** [arXiv](https://arxiv.org/abs/2605.23134) · [OpenReview](https://openreview.net/forum?id=JHPRlItZ0c) · [NeurIPS](https://neurips.cc/virtual/2026/poster/153718)

Presents acopula, a JAX framework that computes exact likelihoods and gradients for nested Archimedean copulas, including neural generators and censored data. Applications include an 11-sector hierarchical dependence model of S&P 500 daily returns in 98 dimensions.

## Options, Prediction Markets and Market Microstructure

### 18. LiveOption: Evaluating LLM Agents in Structured Option Trading with Nonlinear Payoffs

- **Authors:** Haochen Luo, Yifan Li, Binh Minh An, Xiaolong Luo, Zhengzhao Lai, Yuan Zhang, Chen Liu
- **Track:** Evaluations and Datasets
- **Time:** Tue 8 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2807
- **Links:** [arXiv](https://arxiv.org/abs/2609.33470) · [OpenReview](https://openreview.net/forum?id=Hq0yW7Gvva) · [NeurIPS](https://neurips.cc/virtual/2026/poster/139572) · [Project](https://liveoption.github.io/)

An evaluation environment for LLM and reinforcement learning agents trading options under realistic execution and capital constraints. Tasks cover portfolio overlays, open-ended strategy construction, earnings events and 0DTE intraday trading. Metrics cover action validity, decision quality, risk and outcomes. Current agents often fail to build valid strategies or handle nonlinear payoffs.

### 19. When do prophets profit in prediction markets?

- **Authors:** Anri Gu, Nicole Kagan, Alec Sun, Jibang Wu, Haifeng Xu
- **Track:** Main Conference
- **Time:** Thu 10 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S1403
- **Links:** [arXiv](https://arxiv.org/abs/2607.06166) · [OpenReview](https://openreview.net/forum?id=jx8WQWUych) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150204)

Connects forecast accuracy to trading profit in prediction markets that run on central limit order books. For any strictly proper scoring rule, it derives a betting strategy with positive expected profit whenever the forecaster beats the market under that rule and liquidity is sufficient. The strategy is unique up to rescaling and payoff-irrelevant shifts. Includes a month-long live pilot on Kalshi.

### 20. StakeBench: Evaluating Language Understanding Grounded in Market Commitment

- **Authors:** Yunhua Pei, Jingyu Hu, Yiwei Shi, Hongnan Ma, Weiru Liu, John Cartlidge
- **Track:** Evaluations and Datasets
- **Time:** Tue 8 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2109
- **Links:** [arXiv](https://arxiv.org/abs/2605.26074) · [OpenReview](https://openreview.net/forum?id=FWuX7Tx9gK) · [NeurIPS](https://neurips.cc/virtual/2026/poster/139611)

Replaces human sentiment labels with observed market behavior. Links 560,876 comments from 2,261 resolved Polymarket and Manifold markets to positions, trades and odds. Across 15 LLMs, Directed Accuracy on position side is only 0.506 to 0.599, and no model consistently beats a naive odds-direction baseline. Larger models and finance tuning do not help.

### 21. Market Regime Council for Dynamic Credit Assignment in Multi-Agent LLM Decision Systems

- **Authors:** Yunhua Pei, Zerui Ge, Jin Zheng, John Cartlidge
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2901
- **Links:** [arXiv](https://arxiv.org/abs/2605.24490) · [OpenReview](https://openreview.net/forum?id=xuhyMmn0D0) · [NeurIPS](https://neurips.cc/virtual/2026/poster/148428)

Allocates credit among specialist LLM agents in portfolio management using exact Shapley values over agent coalitions. A Bayesian mixture stabilizes early periods, and regime multipliers adjust each agent's authority. In a backtest over 1,037 trading days and 13 crypto assets, it reports a Sharpe ratio of 1.51 and a cumulative return of 440.1%.

### 22. How Much Must a Private Mempool Hide? Exact Leakage Thresholds for Sandwich Attacks

- **Authors:** Tingyi Lin, Jiazhuo Li, Ruoran Lai
- **Track:** Main Conference
- **Time:** Not listed
- **Location:** Not listed
- **Links:** [arXiv](https://arxiv.org/abs/2609.31379) · [OpenReview](https://openreview.net/forum?id=yuiJS0iLhX) · [NeurIPS](https://neurips.cc/virtual/2026/poster/148297)

Asks how much trade information a private mempool can leak before sandwich attacks become profitable on a fee-free constant-product market maker. Guaranteed profit depends only on the smallest trade size consistent with the leak, not the upper bound. Hiding direction prevents a single first leg from front-running both sides, but post-trade arbitrage can survive even perfect pre-trade hiding.

### 23. ExoRoute: Reliability-Weighted Integration of Temporally Aligned Exogenous Text for Dynamic Graphs

- **Authors:** Liangzu Liu, Mengzhe Ruan, Yinjun Wu, Guanjun Wang, Yang Liu
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2612
- **Links:** [OpenReview](https://openreview.net/forum?id=hi0wCR0EYw) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150490)

Adds time-aligned news and regulatory text to temporal graph networks for financial interaction data. Only documents available at each event time are used, weighted by relevance, reliability and recency. It improves six backbone models on three cryptocurrency graph datasets under strict temporal splits.

## Financial Language Models, Benchmarks and Data

### 24. Scaling Point-in-Time Language Models: Economic Evaluation of Embeddings

- **Authors:** Bryan Kelly, Semyon Malamud, Johannes Schwab, Teng A Xu
- **Track:** Evaluations and Datasets
- **Time:** Tue 8 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2206
- **Links:** [arXiv](https://arxiv.org/abs/2607.11889) · [OpenReview](https://openreview.net/forum?id=c7yKlceZYq) · [NeurIPS](https://neurips.cc/virtual/2026/poster/139251) · [Code](https://github.com/DjoFE2021/Point-In-Time-LLM)

Trains language models of up to 4 billion parameters only on text available up to each year from 2013 to 2024, which removes look-ahead bias from backtests. Portfolios built from these embeddings achieve positive out-of-sample Sharpe ratios, close to those of models trained on the full sample.

### 25. TEMPO: Temporal Enforcement via Mode-Separated Policy Optimization for Trustworthy LLM Backtesting

- **Authors:** Zeyu Zhang, Bradly Stadie
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 16:30–19:30 EST
- **Location:** Georgia World Congress Center, Hall C1, board A1213
- **Links:** [arXiv](https://arxiv.org/abs/2605.18843) · [OpenReview](https://openreview.net/forum?id=uBLxMX8IFP) · [NeurIPS](https://neurips.cc/virtual/2026/poster/148926)

Trains language models to use only information available before a given cutoff date when they are backtested on historical events. A two-mode reward removes leakage first, then optimizes task performance. Leakage falls from 2-13% to 0.6-3.7% across three prediction tasks, including stock ranking.

### 26. The SEC Filings Dataset: Reconstructing U.S. Corporate and Financial Disclosures into Layout-Faithful and Token-Efficient Pretraining Data

- **Authors:** Nick Bettencourt, Xiaowei Ding, Kay Giesecke
- **Track:** Main Conference
- **Time:** Thu 10 Dec, 15:00–17:00 CET
- **Location:** Palais des Congrès de Paris, Poster Hall, board P319
- **Links:** [arXiv](https://arxiv.org/abs/2606.18192) · [OpenReview](https://openreview.net/forum?id=a7IEj5MRk0) · [NeurIPS](https://neurips.cc/virtual/2026/poster/151510)

An open reconstruction of SEC EDGAR filings as layout-faithful text for financial language modeling. The first release contains 152 billion tokens, drawn from a corpus of 18.4 million filings. Includes two benchmarks: numerical forecasting from filings and transcription of complex financial tables.

### 27. FinReasoning: A Hierarchical Benchmark for Reliable Financial Research Reporting

- **Authors:** Yiyun Zhu, Yidong Jiang, Ziwen Xu, Yinsheng Yao, Dawei Cheng, Jinru Ding, Jie Xu
- **Track:** Evaluations and Datasets
- **Time:** Wed 9 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S405
- **Links:** [arXiv](https://arxiv.org/abs/2603.19254) · [OpenReview](https://openreview.net/forum?id=TusKbhDbmk) · [NeurIPS](https://neurips.cc/virtual/2026/poster/139378) · [Code](https://github.com/TongjiFinLab/FinReasoning)

A benchmark for financial research reporting that separates semantic consistency, data alignment and deep insight. A 12-indicator rubric scores core analytical skills. Closed-source models perform strongly overall, while finance-specific models produce moderate insights but lack basic auditing skills.

### 28. BankerToolBench: Evaluating AI Agents in End-to-End Investment Banking Workflows

- **Authors:** Elaine Lau, Markus Dücker, Ronak Chaudhary, Hui Wen Goh, Rosemary Wei, Vaibhav Kumar, Saed Qunbar, Guram Gogia, Yi Liu, Scott Millslagle, Nasim Borazjanizadeh, Ulyana Tkachenko, Samuel Eshun Danquah, Collin Schweiker, Vijay Karumathil, Asrith Devalaraju, Andrew P Martin, Varsha Sandadi, Haemi Nam, Punit Arani, Ray Epps, Abdullah Arif, Sahil Bhaiwala, Curtis Northcutt, Skyler Wang, Anish Athalye, Jonas Mueller, Francisco Guzmán
- **Track:** Evaluations and Datasets
- **Time:** Wed 9 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S416
- **Links:** [arXiv](https://arxiv.org/abs/2604.11304) · [OpenReview](https://openreview.net/forum?id=lPjj0sxRGD) · [NeurIPS](https://neurips.cc/virtual/2026/poster/139094)

Tests AI agents on end-to-end investment banking tasks, including Excel models, pitch decks and reports. Developed with 502 investment bankers and scored against more than 100 rubric criteria. The best of 9 models fails nearly half of the criteria, and bankers rated none of its outputs client-ready.

### 29. FinMTM: A Multi-Turn Multimodal Benchmark for Financial Reasoning and Agent Evaluation

- **Authors:** Chenxi Zhang, Ziliang Gan, Liyun Zhu, Youwei Pang, Qing Zhang, Rongjunchen Zhang
- **Track:** Evaluations and Datasets
- **Time:** Wed 9 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S3711
- **Links:** [arXiv](https://arxiv.org/abs/2602.03130) · [OpenReview](https://openreview.net/forum?id=DtHVW0wUAr) · [NeurIPS](https://neurips.cc/virtual/2026/poster/139640)

A bilingual Chinese and English benchmark of 11,133 financial question-answer pairs based on candlestick charts, statistical plots and report figures. Covers choice questions, multi-turn dialogue and agent tasks. Tests on 22 vision-language models show limits in fine-grained perception, long-context reasoning and agent workflows.

### 30. MBABench: Evaluating LLM Agents on End-to-End Spreadsheet Tasks in Finance

- **Authors:** Thomson Yen, Julian Poeltl, Harshith S Gear, Yilin Meng, Joshua Fan, Adam Shen, Yili Liu, Ali Bauyrzhan, Siri Du, Haoyang Liu, C. Guetta, Hongseok Namkoong
- **Track:** Evaluations and Datasets
- **Time:** Thu 10 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S420
- **Links:** [arXiv](https://arxiv.org/abs/2605.22664) · [OpenReview](https://openreview.net/forum?id=HI4PcfnlXQ) · [NeurIPS](https://neurips.cc/virtual/2026/poster/139577)

Evaluates agents that build complete financial spreadsheets, such as models and scenario analyses, on accuracy, formulas and format. Across more than 18 agents, even the strongest often miss basic professional standards, and performance drops beyond a few chained calculations.
