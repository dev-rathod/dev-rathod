# Hi, I'm Dev Rathod

### Builder | Innovator | Changemaker

**B.E. Computer Engineering, UC Davis (June 2026)** | Dean's List | Ex-Intern @ Bigwig Technologies

I build systems at the intersection of **machine learning and real hardware** — transformer-based perception models running at 50 FPS on autonomous vehicles, interrupt-driven firmware on microcontrollers, LLM research and tooling, and serverless cloud pipelines that tie it all together.

- Recent graduate, U.S. citizen, open to full-time roles in applied ML/CV, embedded systems, and software engineering
- Interests: perception systems, embedded ML, real-time inference optimization, LLM systems and research
- Reach me: [LinkedIn](https://www.linkedin.com/in/rathoddev/) | dev-rathod@hotmail.com

---

## Featured Projects

### [Eco-Cars Depth Estimation](https://github.com/dev-rathod/Eco-Cars-Depth-Estimation-2026) — Monocular Depth for Autonomous Vehicles
Senior design project with UC Davis EcoCAR. Built **DirectCalibNet**, a residual MLP calibration network converting scale-agnostic monocular depth into accurate metric depth — **35.9% lower RMSE, 48.6% lower AbsRel, 40.1% higher delta-1** vs. the Depth Anything V2 KITTI baseline, evaluated on **211M+ pixels** across 70 unseen driving segments.
- 350GB+ data pipeline on the **Waymo Open Dataset**: ~70,000 synchronized camera–LiDAR frame pairs with projected ground truth
- **TensorRT-accelerated inference to ~50 FPS** on RTX 3090 (>2x PyTorch) for real-time AV deployment

`PyTorch` `TensorRT` `Computer Vision` `Waymo Open Dataset` `LiDAR`

### [Where to Inject: Collaborative Filtering Depth in LLM Rankers](https://github.com/dev-rathod/ECS172)
A controlled five-way study of where collaborative filtering signals are best injected into LLM-based recommenders (MovieLens-1M, LLaMA-3.2-1B). Designed a **mid-layer hidden-state injection** method that adds projected SASRec embeddings into intermediate transformer layers via PyTorch forward hooks — no LLM weights modified — with the injection layer selected through **XAI attribution analysis** (Integrated Gradients, layer-wise conductance, ALTI+) instead of hyperparameter search.
- Outperformed all baselines on both backbones: **HR@1 of 0.382** frozen (+19% over input-level soft tokens, ~2.9x over text-only zero-shot) and **0.482** after LoRA fine-tuning
- Attribution analysis correctly predicted the optimal-layer shift (L13 to L10) between frozen and fine-tuned models, validated by a full L6–L15 ablation sweep

`PyTorch` `LLMs` `LoRA` `Recommender Systems` `Explainable AI`

### [SQLChange](https://github.com/FahimIslam731/SQLChange) — LLM-Powered SQL Analysis Tool
An LLM-powered system that detects semantic query changes, predicts deployment risk, and estimates performance impact of SQL modifications before production rollout. Combines AST-based structural analysis with LLM reasoning.
- **LangGraph stateful pipeline** with conditional routing and a **sqlglot-based mutation engine** generating validated SQL transformations across JOIN, filter, and aggregation operations
- Provider-agnostic LLM layer (Anthropic / OpenAI / Ollama) with cross-table dependency analysis detecting high-risk JOIN removals; evaluated on 300 stratified mutation pairs from the Gretel text-to-SQL benchmark

`LangGraph` `LangChain` `sqlglot` `LLM Integration` `Python`

### [Gunrock Guide](https://github.com/dev-rathod/GunrockGuide) — Embedded-to-Cloud Indoor Navigation
An embedded navigation device helping students find their way around UC Davis buildings. CC3200 firmware (GPS, IR remote input, OLED display over SPI/UART/I2C with ISR-driven design) talks to a serverless AWS backend (Lambda, IoT Core, S3, SNS) that computes shortest paths with Dijkstra's algorithm and emails users a rendered route map.

`Embedded C` `CC3200` `AWS Lambda` `IoT Core` `Dijkstra's`

### [MyVCS](https://github.com/dev-rathod/MyVCS) — A Git-Inspired Version Control System
A CLI-based version control system built from scratch, with client–server communication over WebSockets, server-side JSON storage for commits/branches/repo state, and real-time updates during pull operations.

`Python` `WebSockets` `Systems Design`

### [aiDent](https://github.com/dev-rathod/aiDent) — ML-Powered Dental Diagnosis
End-to-end web platform that detects dental diseases from X-ray images using ML models trained on a custom dataset — helping patients, insurers, and orthodontists validate diagnoses in seconds.

`Machine Learning` `Computer Vision` `Full-Stack`

### Other things I've built
- **[Synopta](https://github.com/arnavakula/hackdavis25)** (HackDavis 2025) — Real-time AI surgical assistant using Cerebras inference + Llama 3.1, analyzing endoscopic video at ~40 FPS with voice-interactive guidance
- **[Plant Disease Classification](https://github.com/j22038/ecs-170)** — CNN pipeline achieving ~97% accuracy across 10 tomato-leaf disease categories, with Optuna tuning and AMP training on A100s
- **Sound Following Robot** ([demo video](https://www.youtube.com/watch?v=pfINRJuy6cA)) — Real-time audio localization in C++ on TI-RSLK, beating the prior department record by 60%

---

## Tech Stack

**Languages:** Python | C | C++ | Bash | Java

**ML & Perception:** PyTorch | TensorFlow | TensorRT | OpenCV | Optuna | Transformers | LoRA | CNNs | LangGraph | LangChain | Mixed-Precision Training (AMP)

**Embedded & Hardware:** Embedded C | MSP432 | CC3200 | ESP32 | Arduino | Raspberry Pi | Jetson Nano | SPI / UART / I2C | ISR design | KiCad

**Cloud & Backend:** AWS (Lambda, IoT Core, S3, SNS) | REST APIs | Serverless architecture | Real-time data pipelines

---

## Experience

**Bigwig Technologies** — Pune, India
- **R&D Engineering Intern** (2025): High-speed frequency measurement circuit (>100 MHz) cutting MCU latency from 80ms to 60us; firmware optimization improving sampling precision by 71%
- **Software Engineering Intern** (2024): Time-series forecasting for irrigation cycles; C++ data extraction tooling for 100k+ datapoints
- **R&D Engineer, Assistant** (2021–22): Automated testing infrastructure for 500+ IoT controllers deployed at Bengaluru Airport T2, improving manufacturing throughput by 59%

---

<div align="center">

![Dev's GitHub stats](https://github-readme-stats.vercel.app/api?username=dev-rathod&show_icons=true&theme=tokyonight&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=dev-rathod&layout=compact&theme=tokyonight&hide_border=true)

</div>