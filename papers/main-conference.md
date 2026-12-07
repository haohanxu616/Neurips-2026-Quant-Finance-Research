# Main Conference Papers

All 17 papers are posters. Times are local to the venue.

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
- **Links:** [PDF](../pdfs/02-AlphaPROBE.pdf) · [arXiv](https://arxiv.org/abs/2602.11917) · [OpenReview](https://openreview.net/forum?id=jnNAuSXHv2) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150234) · [Code](https://github.com/gta0804/AlphaPROBE)

Treats the alpha pool as a directed acyclic graph, with factors as nodes and evolution steps as edges. A Bayesian retriever picks promising seed factors, and a generator uses each factor's full ancestry to propose non-redundant improvements. Tested on Chinese and US equities against 8 baselines, with gains in accuracy, return stability and training efficiency.

### 03. AlphaPareto: Formulaic Alpha Discovery with LLM-Guided Multi-Objective Reinforcement Learning

- **Authors:** Yingbo Zhao, Zeyu Yang, Zhoufan Zhu
- **Track:** Main Conference
- **Time:** Tue 8 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2613
- **Links:** [PDF](../pdfs/03-AlphaPareto.pdf) · [arXiv](https://arxiv.org/abs/2609.34188) · [OpenReview](https://openreview.net/forum?id=H8C7jHFbSI) · [NeurIPS](https://neurips.cc/virtual/2026/poster/153971)

Addresses two problems in reinforcement learning for alpha discovery: rewards that shift as the pool grows, and single-objective optimization. The state includes an LLM encoding of the current pool. The reward is a vector covering predictive power, temporal stability, perturbation robustness and diversity, optimized with Pareto regularization.

### 04. Retrieval-Augmented Diffusion Modeling for Stochastic Discount Factor Portfolios

- **Authors:** Kelvin J.L. Koa, XinYang Li, Ke-Wei Huang
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2604
- **Links:** [PDF](../pdfs/04-RADAR.pdf) · [arXiv](https://arxiv.org/abs/2609.35086) · [OpenReview](https://openreview.net/forum?id=Dk8yYYJtw0) · [NeurIPS](https://neurips.cc/virtual/2026/poster/154413)

RADAR builds stochastic discount factor portfolios with a diffusion model conditioned on similar historical regimes. Retrieved regimes define state-dependent noise in place of the usual isotropic Gaussian assumption, and the model denoises combined price and news representations. Reports state-of-the-art results on key risk-adjusted metrics.

### 05. A Set-Sequence Model for Time Series

- **Authors:** Elliot Epstein, Apaar Sadhwani, Kay Giesecke
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 10:00–13:00 EST
- **Location:** Georgia World Congress Center, Hall C1, board A1003
- **Links:** [PDF](../pdfs/05-Set-Sequence.pdf) · [arXiv](https://arxiv.org/abs/2505.11243) · [OpenReview](https://openreview.net/forum?id=y1ZoyGsVuL) · [NeurIPS](https://neurips.cc/virtual/2026/poster/148413)

Models an unordered, changing set of time series, such as a stock basket or loan pool. A permutation-invariant Set module summarizes the cross-section, then a Transformer, SSM or RNN models each unit given its own history and that summary. Cost is linear in the number of units. Improves Sharpe ratio in equity portfolios and AUC in loan risk prediction.

### 06. Learning-Augmented Online Portfolio Selection: Optimal Robustness-Consistency Tradeoffs

- **Authors:** Ziliang Zhang, Tianming Zhao, Albert Zomaya
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S1400
- **Links:** [OpenReview](https://openreview.net/forum?id=fRxSvIiNAR) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150779)

Studies online portfolio selection with possibly unreliable predictions. In frictionless markets, it characterizes the optimal tradeoff between robustness to bad advice and gains from perfect advice. With any positive transaction cost, it proves that no policy robust relative to the geometric mean can also be maximally consistent. A cost-aware greedy rule remains Pareto-optimal.

## Financial World Models, Stochastic Dynamics and Risk Generation

### 07. Towards Financial World Modeling

- **Authors:** Humzah Merchant, Alec Guthrie, Simon Mahns, Randall Balestriero, Bradford Levy
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2519
- **Links:** [PDF](../pdfs/07-Market-1T.pdf) · [arXiv](https://arxiv.org/abs/2610.09048) · [OpenReview](https://openreview.net/forum?id=OEokq7iASc) · [NeurIPS](https://neurips.cc/virtual/2026/poster/153065)

Introduces Market-1T, a dataset of nearly one trillion US equity observations at 1 Hz from 2008 to 2025, with an evaluation protocol for financial representations. Compares 18 encoder-training strategies and finds that encoders with similar predictive scores can organize market state very differently.

### 08. Neural Fractional Stochastic Differential Equations

- **Authors:** Yongxin Yang, Timothy Hospedales
- **Track:** Main Conference
- **Time:** Thu 10 Dec, 15:00–17:00 CET
- **Location:** Palais des Congrès de Paris, Poster Hall, board P190
- **Links:** [OpenReview](https://openreview.net/forum?id=jqQXTnJOCO) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150228) · [Code](https://github.com/qmfin/NeuralFSDE)

Combines long memory and randomness in one model: a Caputo fractional SDE with neural drift, neural diffusion and a learnable fractional order. A discrete adjoint method cuts training memory from quadratic to linear in the number of time steps. On S&P 500 options, implied volatility error is lower than for rough Bergomi, rough Heston, path-dependent volatility and Neural SDE models.

### 09. Neural Slack Variables for Shape Constraints

- **Authors:** Ruben Wiedemann, Antoine Jacquier, Lukas Gonon
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 15:00–17:00 CET
- **Location:** Palais des Congrès de Paris, Poster Hall, board P156
- **Links:** [PDF](../pdfs/09-Neural-Slack.pdf) · [arXiv](https://arxiv.org/abs/2606.13803) · [OpenReview](https://openreview.net/forum?id=hWUODLVAFM) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150516)

Enforces shape constraints such as monotonicity and convexity by training an auxiliary network as a positive regression target for the constrained quantity. This reduces the drift back into violation seen with penalty and primal-dual methods. On implied volatility surfaces, it preserves no-arbitrage constraints more reliably in both generation and calibration.

### 10. Neural Galerkin Normalizing Flows for Bayesian Inference of Diffusions with Inaccessible Boundaries

- **Authors:** Riccardo Saporiti, Fabio Nobile
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 15:00–17:00 CET
- **Location:** Palais des Congrès de Paris, Poster Hall, board P233
- **Links:** [arXiv](https://arxiv.org/abs/2606.04324) · [OpenReview](https://openreview.net/forum?id=7Qy5PJB1Db) · [NeurIPS](https://neurips.cc/virtual/2026/poster/155213)

Learns transition densities of diffusion processes offline by solving the Fokker-Planck equation with normalizing flows. MCMC parameter inference then avoids repeated PDE solves or diffusion bridge simulation. Targets processes whose diffusion vanishes at inaccessible boundaries. Experiments on the Heston and SVCEV models show accurate posteriors at lower online cost.

### 11. Generating Financial Time Series by Matching Random Convolutional Features

- **Authors:** Konrad Mueller, Nikita Zozoulenko, Ben Wood, Thomas Cass, Lukas Gonon
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 11:00–13:00 CET
- **Location:** Palais des Congrès de Paris, Poster Hall, board P191
- **Links:** [PDF](../pdfs/11-SOCK.pdf) · [arXiv](https://arxiv.org/abs/2606.05138) · [OpenReview](https://openreview.net/forum?id=tLVW1Y9hBz) · [NeurIPS](https://neurips.cc/virtual/2026/poster/149033)

Trains generators by matching random convolutional features, avoiding a discriminator that can memorize a single historical path. The proposed SOCK feature map is fully differentiable, unlike Rocket and Hydra. It outperforms signature and diffusion baselines on most metrics across small-sample financial datasets.

### 12. TailDiff: Tail-Guided Diffusion for Risk-Sensitive Generation

- **Authors:** Shuning Zhao, Patrick Wong, Leran Zhang, Patrick Wong, Xiaolin Hu
- **Track:** Main Conference
- **Time:** Tue 8 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2707
- **Links:** [OpenReview](https://openreview.net/forum?id=YTXAbIxk6x) · [NeurIPS](https://neurips.cc/virtual/2026/poster/151735)

Steers a pretrained diffusion model toward accurate tails at inference time, with no retraining. A tail scoring rule gives a differentiable objective for quantities such as Value-at-Risk and Expected Shortfall. The theory shows that the loss identifies the intended tail law. Improves tail metrics on a financial risk benchmark while preserving the bulk of the distribution.

## Options, Prediction Markets and Market Microstructure

### 13. LiveOption: Evaluating LLM Agents in Structured Option Trading with Nonlinear Payoffs

- **Authors:** Haochen Luo, Yifan Li, Binh Minh An, Xiaolong Luo, Zhengzhao Lai, Yuan Zhang, Chen Liu
- **Track:** Evaluations and Datasets
- **Time:** Tue 8 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2807
- **Links:** [PDF](../pdfs/13-LiveOption.pdf) · [arXiv](https://arxiv.org/abs/2609.33470) · [OpenReview](https://openreview.net/forum?id=Hq0yW7Gvva) · [NeurIPS](https://neurips.cc/virtual/2026/poster/139572) · [Project](https://liveoption.github.io/)

An evaluation environment for LLM and reinforcement learning agents trading options under realistic execution and capital constraints. Tasks cover portfolio overlays, open-ended strategy construction, earnings events and 0DTE intraday trading. Metrics cover action validity, decision quality, risk and outcomes. Current agents often fail to build valid strategies or handle nonlinear payoffs.

### 14. When do prophets profit in prediction markets?

- **Authors:** Anri Gu, Nicole Kagan, Alec Sun, Jibang Wu, Haifeng Xu
- **Track:** Main Conference
- **Time:** Thu 10 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S1403
- **Links:** [arXiv](https://arxiv.org/abs/2607.06166) · [OpenReview](https://openreview.net/forum?id=jx8WQWUych) · [NeurIPS](https://neurips.cc/virtual/2026/poster/150204)

Connects forecast accuracy to trading profit in prediction markets that run on central limit order books. For any strictly proper scoring rule, it derives a betting strategy with positive expected profit whenever the forecaster beats the market under that rule and liquidity is sufficient. The strategy is unique up to rescaling and payoff-irrelevant shifts. Includes a month-long live pilot on Kalshi.

### 15. StakeBench: Evaluating Language Understanding Grounded in Market Commitment

- **Authors:** Yunhua Pei, Jingyu Hu, Yiwei Shi, Hongnan Ma, Weiru Liu, John Cartlidge
- **Track:** Evaluations and Datasets
- **Time:** Tue 8 Dec, 10:00–13:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2109
- **Links:** [arXiv](https://arxiv.org/abs/2605.26074) · [OpenReview](https://openreview.net/forum?id=FWuX7Tx9gK) · [NeurIPS](https://neurips.cc/virtual/2026/poster/139611)

Replaces human sentiment labels with observed market behavior. Links 560,876 comments from 2,261 resolved Polymarket and Manifold markets to positions, trades and odds. Across 15 LLMs, Directed Accuracy on position side is only 0.506 to 0.599, and no model consistently beats a naive odds-direction baseline. Larger models and finance tuning do not help.

### 16. Market Regime Council for Dynamic Credit Assignment in Multi-Agent LLM Decision Systems

- **Authors:** Yunhua Pei, Zerui Ge, Jin Zheng, John Cartlidge
- **Track:** Main Conference
- **Time:** Wed 9 Dec, 17:00–20:00 AEDT
- **Location:** ICC Sydney, Halls 1–4, board S2901
- **Links:** [arXiv](https://arxiv.org/abs/2605.24490) · [OpenReview](https://openreview.net/forum?id=xuhyMmn0D0) · [NeurIPS](https://neurips.cc/virtual/2026/poster/148428)

Allocates credit among specialist LLM agents in portfolio management using exact Shapley values over agent coalitions. A Bayesian mixture stabilizes early periods, and regime multipliers adjust each agent's authority. In a backtest over 1,037 trading days and 13 crypto assets, it reports a Sharpe ratio of 1.51 and a cumulative return of 440.1%.

### 17. How Much Must a Private Mempool Hide? Exact Leakage Thresholds for Sandwich Attacks

- **Authors:** Tingyi Lin, Jiazhuo Li, Ruoran Lai
- **Track:** Main Conference
- **Time:** Not listed
- **Location:** Not listed
- **Links:** [PDF](../pdfs/17-Private-Mempool.pdf) · [arXiv](https://arxiv.org/abs/2609.31379) · [OpenReview](https://openreview.net/forum?id=yuiJS0iLhX) · [NeurIPS](https://neurips.cc/virtual/2026/poster/148297)

Asks how much trade information a private mempool can leak before sandwich attacks become profitable on a fee-free constant-product market maker. Guaranteed profit depends only on the smallest trade size consistent with the leak, not the upper bound. Hiding direction prevents a single first leg from front-running both sides, but post-trade arbitrage can survive even perfect pre-trade hiding.
