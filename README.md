### Hi, I'm Nayyab Faisal 👋
**Aspiring Computer Science & AI Researcher | Cyber-Physical Systems & Algorithmic Optimization**

Focused on bridging physical hardware constraints with machine learning, interpretable AI systems, embedded firmware, and mathematically optimized algorithms.

🌐 **[Explore My Interactive Research & Project Portfolio →](https://share.streamlit.io/user/nayyab-018)**

---

### 🔬 Selected Research & Engineering Projects

- ** 0. 🌡️ EdgeThermal-SoC: Predictive TinyML & Verilog RTL Thermal-Power DVFS Controller
- **Live Interactive Digital Twin:** [Launch Streamlit App](https://edgethermal-soc-kvje4f3etqmtfyq7lsv356.streamlit.app/) | **Source Code:** [GitHub Repo](https://github.com/Nayyab-018/EdgeThermal-SoC)
- **Architecture:** 4-Zone Coupled RC Thermal Physics (`C++17`) + 2.59 KB TinyML Hotspot Predictor (`0.40 µs` inference, `0.73°C` MAE) + Synthesizable 100 MHz `Verilog-2001` RTL DVFS & JEDEC 2× DRAM Refresh Arbiter.
- **Impact:** Eliminates 100% of >85°C thermal violations (`0 ms` vs `2,595 ms` reactive baseline) and prevents frame-rate oscillation in 3D-stacked DRAM & mobile SoCs.

- **1. 🔬 [Edge-WaferNet: Real-Time Edge-AI Semiconductor Wafer Defect Detector](https://github.com/Nayyab-018/Edge-WaferNet)**
  - **Live Interactive App:** [Launch Fab Yield Inspection Dashboard](https://edge-wafernet-6vxer4lhdgelztcp2hcpcl.streamlit.app/)
  - **Tech Stack:** `PyTorch` • `ONNX Runtime` • `C++` • `Grad-CAM` • `Streamlit`
  - **Engineering Impact:** Built an ultra-compact Depthwise-Separable CNN (**13,769 parameters | 34.03 KB**) trained on **29,519 balanced 64×64 silicon wafer maps** (WM-811K dataset) across 9 fabrication defect classes. Exported to ONNX with standalone C++ benchmarking achieving **0.0395 ms/wafer (25,296 wafers/sec)** and Grad-CAM spatial defect localization.


* **2. K-EdgeAssist: Quantized On-Device Korean–English Technical Assistant**
  - *Methodology:* INT8-quantized CTranslate2 `Whisper-tiny` ASR paired with a `MarianMT` Korean-to-English transformer and semiconductor domain terminology post-processing for CPU edge execution.
  - *Tech Stack:* Python, CTranslate2 (INT8), PyTorch, Transformers, Streamlit
  - *Links:* **[Live App](https://k-edgeassist-bfknsapfxtdi5jef9qbjxi.streamlit.app/)** | **[Source Code](https://github.com/Nayyab-018/K-EdgeAssist)**

* **3. AI Smart Battery Management System (BMS) & Charging Predictor**
  * *Methodology:* Embedded C++ (Arduino Uno) firmware with CC-CV charging stages, 10kΩ NTC thermistor thermal throttling (>42.0°C), and a Random Forest Regressor trained on 4,000 physics-informed cycles.
  * *Tech Stack:* `C++ (Arduino)`, `Python`, `scikit-learn`, `NumPy`, `Pandas`, `Streamlit`
  * *Links:* [**Source Code**](https://github.com/Nayyab-018/AI-Smart-BMS-Charging-Predictor) | [**Live App**](https://nayyab-018appio-zcbfof4ykq3fiwksgczbc3.streamlit.app/)

- **4. Edge-AI Smart Solar Microgrid & Autonomous Load Balancer**
  - *Methodology:* Hardware-in-the-loop (HIL) cyber-physical system combining ATmega328P C++ priority load-shedding firmware with a Random Forest grid-state classifier, Arrhenius battery degradation regressor, and constrained greedy power scheduler.
  - *Tech Stack:* C++ (Arduino/Wokwi), Python, scikit-learn, NumPy, Pandas, Matplotlib, Streamlit
  - *Links:* **[Source Code & Notebook](https://github.com/Nayyab-018/edge-ai-smart-microgrid)** | **[Live Circuit Simulation](https://wokwi.com/projects/481758745417832449)**  | **[Live AI Dashboard](https://edge-ai-smart-solar-microgrid-autonomous-load-balancer-bewrkr6.streamlit.app/)**

* **5. Deep Learning Image Classifier (PyTorch CNN)**
  * *Methodology:* Custom CNN built in PyTorch (Conv2d blocks, ReLU, MaxPool2d, Dropout) evaluated on the Fashion-MNIST dataset using Adam and Cross-Entropy Loss.
  * *Tech Stack:* `PyTorch`, `torchvision`, `Matplotlib`, `Google Colab`
  * *Links:* [**Source Code & Training Curves**](https://github.com/Nayyab-018/PyTorch-CNN-Image-Classifier)

* **6. Algorithmic Mathematics & Complexity Optimization (Project Euler)**
  * *Methodology:* Closed-form mathematical proofs and recurrence optimizations reducing high-complexity algorithms to $O(1)$ and $O(N)$ runtime.
  * *Tech Stack:* `Python`, Asymptotic Complexity Analysis, Number Theory & Combinatorics
  * *Links:* [**Source Code & Mathematical Proofs**](https://github.com/Nayyab-018/Project-Euler-Mathematical-Programming)

* **7. Real-Time AI Phishing URL Threat Detector**
  * *Methodology:* Domain entropy, special-character ratio, and structural URL heuristic extraction feeding a sub-second Random Forest threat classifier.
  * *Tech Stack:* `Python`, `scikit-learn`, `Pandas`, `Streamlit`
  * *Links:* [**Live Phishing Detector App**](https://ai-phishing-detector-zmzzh98wj52ty3x2cnhlyy.streamlit.app/) | [**GitHub Repository**](https://github.com/Nayyab-018/AI-Phishing-Detector)

---

### 🛠️ Technical Stack
* **Programming Languages:** Python, C++ (Embedded/Arduino)
* **AI & Data Science:** PyTorch, scikit-learn, Pandas, NumPy, Matplotlib, Streamlit
* **Core Focus Areas:** Machine Learning, Deep Learning (CNNs), Cyber-Physical Systems, Algorithmic Optimization

---

### 🏆 Verified Credentials & Certifications
* **HackerRank:** Problem Solving (Intermediate & Basic), Python (Basic)
* **IBM SkillsBuild (Credly Verified):** Cybersecurity Fundamentals, Getting Started with Generative AI, Enterprise Design Thinking Practitioner, plus coursework in AI/ML and watsonx.
