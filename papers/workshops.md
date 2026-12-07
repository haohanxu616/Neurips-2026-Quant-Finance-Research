# Workshop Papers

Times are local to the venue.

### 18. A Non-Adversarial World Agent for Limit Order Book Simulation: Training a Conditional Limit Order Book Generator with Signature Kernel Scores

- **Authors:** Veer Vij, Haohan Xu, Gary Kazantsev, Pawel Polak, Ajay Alva
- **Track:** Workshop: AI for Stochastic Dynamics (poster)
- **Time:** Fri 11 Dec, 10:20–11:05 and 14:10–14:55 AEDT (two poster sessions; assignment not listed)
- **Location:** ICC Sydney, Room C3.2
- **Link:** [OpenReview](https://openreview.net/forum?id=TgI15AUuo4)

Trains a conditional limit order book generator against a fixed signature kernel score in place of an adversarial critic. One configuration works across all experiments, while the adversarial baseline needed a shorter window and three stabilization losses. It matches several order-flow, price, volume and tail statistics more closely and transfers to an unseen security. Spread and order-size dispersion remain open issues.

### 19. StochLOB: Heavy-Tailed Score Matching for Robust Limit Order Book Trend Prediction

- **Authors:** Arshia Abolghasemi, Seyed Reza Tavakoli, Parsa Naderi, Nazanin Mirzaei, Behrad Jahani, Saba Yousefzadeh, Tahereh Javaheri, Mohammad Hosein Rohban, Gholamali Aminian, Ali Habibnia
- **Track:** Workshop: AI for Stochastic Dynamics (oral)
- **Time:** Fri 11 Dec, 11:40–12:00 AEDT
- **Location:** ICC Sydney, Room C3.2
- **Link:** [arXiv](https://arxiv.org/abs/2610.21081)

Replaces Gaussian noise in score-matching training with jump-Lévy or clipped alpha-stable noise, to reflect heavy-tailed order flow. Inference stays deterministic. On held-out Coinbase data, it remains competitive in normal conditions and improves several tail-window diagnostics. Includes an exploratory A-share transfer study with transaction costs and trading rules.

### 20. Alpha-R1: Alpha Screening with LLM Reasoning via Reinforcement Learning

- **Authors:** Zuoyou Jiang, Li Zhao, Rui Sun, Ruohan Sun, Zhongjian Li, Jing Li, Daxin Jiang, Zuo Bai, Cheng Hua
- **Track:** Workshop: SLM-Agents: SLMs for Agentic Systems (poster)
- **Time:** Sun 13 Dec, 08:30–18:30 CET (full workshop)
- **Location:** Palais des Congrès de Paris, Room 352B; posters in Hall Neuilly
- **Link:** [arXiv](https://arxiv.org/abs/2512.23515)

An 8B-parameter language model that screens alpha factors by matching each factor's economic rationale to a description of the current market. Trained with GRPO, using realized portfolio returns as the main reward. In a 12-month out-of-sample test with a bounded candidate pool, it reports annualized returns of 47.87% (Sharpe 1.62) on the S&P 500 and 40.57% (Sharpe 2.23) on the CSI 300.
