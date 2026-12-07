# Workshop Papers

Times are local to the venue. LOBERT was presented at a NeurIPS 2025 workshop and is included as related work.

### 18. A Non-Adversarial World Agent for Limit Order Book Simulation: Training a Conditional Limit Order Book Generator with Signature Kernel Scores

- **Authors:** Veer Vij, Haohan Xu, Gary Kazantsev, Pawel Polak, Ajay Alva
- **Track:** Workshop: AI for Stochastic Dynamics (poster)
- **Time:** Fri 11 Dec, 10:20–11:05 and 14:10–14:55 AEDT (two poster sessions; assignment not listed)
- **Location:** ICC Sydney, Room C3.2
- **Links:** [OpenReview](https://openreview.net/forum?id=TgI15AUuo4) · [Workshop](https://eethanshi.github.io/stochastic-dynamics-2026/)

Trains a conditional limit order book generator against a fixed signature kernel score in place of an adversarial critic. One configuration works across all experiments, while the adversarial baseline needed a shorter window and three stabilization losses. It matches several order-flow, price, volume and tail statistics more closely and transfers to an unseen security. Spread and order-size dispersion remain open issues.

### 19. StochLOB: Heavy-Tailed Score Matching for Robust Limit Order Book Trend Prediction

- **Authors:** Arshia Abolghasemi, Seyed Reza Tavakoli, Parsa Naderi, Nazanin Mirzaei, Behrad Jahani, Saba Yousefzadeh, Tahereh Javaheri, Mohammad Hosein Rohban, Gholamali Aminian, Ali Habibnia
- **Track:** Workshop: AI for Stochastic Dynamics (oral)
- **Time:** Fri 11 Dec, 11:40–12:00 AEDT
- **Location:** ICC Sydney, Room C3.2
- **Links:** [arXiv](https://arxiv.org/abs/2610.21081) · [OpenReview](https://openreview.net/forum?id=V5TaLvZ5Nn) · [Code](https://github.com/ArshiAbolghasemi/Penny) · [Workshop](https://eethanshi.github.io/stochastic-dynamics-2026/)

Replaces Gaussian noise in score-matching training with jump-Lévy or clipped alpha-stable noise, to reflect heavy-tailed order flow. Inference stays deterministic. On held-out Coinbase data, it remains competitive in normal conditions and improves several tail-window diagnostics. Includes an exploratory A-share transfer study with transaction costs and trading rules.

### 20. LOBERT: Generative AI Foundation Model for Limit Order Book Messages

- **Authors:** Eljas Linna, Kęstutis Baltakys, Alexandros Iosifidis, Juho Kanniainen
- **Track:** Workshop: Generative AI in Finance, NeurIPS 2025 (poster)
- **Time:** Past event (NeurIPS 2025)
- **Location:** —
- **Links:** [PDF](../pdfs/20-LOBERT.pdf) · [arXiv](https://arxiv.org/abs/2511.12563) · [OpenReview](https://openreview.net/forum?id=2nDHY6gAlp)

An encoder-only foundation model for limit order book messages, based on BERT. Each multi-dimensional message becomes one token, with continuous representations of price, volume and time. Reports leading results on mid-price movement and next-message prediction with a shorter context than earlier methods.

### 21. Alpha-R1: Alpha Screening with LLM Reasoning via Reinforcement Learning

- **Authors:** Zuoyou Jiang, Li Zhao, Rui Sun, Ruohan Sun, Zhongjian Li, Jing Li, Daxin Jiang, Zuo Bai, Cheng Hua
- **Track:** Workshop: SLM-Agents: SLMs for Agentic Systems (poster)
- **Time:** Sun 13 Dec, 08:30–18:30 CET (full workshop)
- **Location:** Palais des Congrès de Paris, Room 352B; posters in Hall Neuilly
- **Links:** [arXiv](https://arxiv.org/abs/2512.23515) · [OpenReview](https://openreview.net/forum?id=lFmJjzXGz9) · [Workshop](https://neurips.cc/virtual/2026/workshop/137633)

An 8B-parameter language model that screens alpha factors by matching each factor's economic rationale to a description of the current market. Trained with GRPO, using realized portfolio returns as the main reward. In a 12-month out-of-sample test with a bounded candidate pool, it reports annualized returns of 47.87% (Sharpe 1.62) on the S&P 500 and 40.57% (Sharpe 2.23) on the CSI 300.
