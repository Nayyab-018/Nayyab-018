### Hi, I'm Nayyab Faisal 👋
**Aspiring Computer Science & AI Researcher | Semiconductor Hardware-Software Co-Design & Edge-AI**

Focused on bridging physical silicon and hardware constraints with machine learning, RTL digital design, analog compute-in-memory simulation, and mathematically optimized algorithms.

🌐 **[Explore My Interactive Research & Project Portfolio →](https://share.streamlit.io/user/nayyab-018)**

---

### 🔬 Selected Research & Engineering Projects

- **1. ⚡ [WaferNet-RTL: Parameterized Verilog Hardware Accelerator for Edge Wafer Inspection](https://github.com/Nayyab-018/WaferNet-RTL)**
  - **Tech Stack:** `Verilog-2001 RTL` • `Verilator (Cycle-Accurate C++)` • `Yosys Logic Synthesis` • `Python`
  - **Engineering Impact:** Synthesizable 2-stage pipelined depthwise-separable MAC accelerator (`1–16` parallel lanes) achieving **1 window/cycle throughput** (`38.47 µs`/layer @ 100 MHz), bit-exact C++ verification across 3,844 sliding windows, and Yosys gate-level Area vs. Latency Pareto scaling (**6,374 logic cells** baseline).

- **2. 🧠 [Nano-CIM: Physics-Informed Analog Crossbar Simulator & Pre-ReLU Calibration](https://github.com/Nayyab-018/Nano-CIM)**
  - **Tech Stack:** `Zero-Dependency C++17` • `Device Physics Modeling` • `Closed-Form Affine Calibration` • `Streamlit`
  - **Engineering Impact:** Simulates differential conductance drift, thermal read noise (`300–380 K`), Stuck-At Faults (`SA0/SA1`), and `2–8 bit` ADC quantization (`40.68 TOPS/W` @ 2-bit) for 9-class WM-811K semiconductor wafer defect inspection.

- **3. 🔬 [Edge-WaferNet: Real-Time Edge-AI Semiconductor Wafer Defect Detector](https://github.com/Nayyab-018/Edge-WaferNet)**
  - **Live Interactive App:** [Launch Fab Yield Inspection Dashboard](https://edge-wafernet-6vxer4lhdgelztcp2hcpcl.streamlit.app/)
  - **Tech Stack:** `PyTorch` • `ONNX Runtime` • `C++` • `Grad-CAM` • `Streamlit`
  - **Engineering Impact:** Built an ultra-compact Depthwise-Separable CNN (**13,769 parameters | 34.03 KB**) trained on **29,519 balanced 64×64 silicon wafer maps** (WM-811K dataset) across 9 fabrication defect classes. Exported to ONNX with standalone C++ benchmarking achieving **0.0395 ms/wafer (25,296 wafers/sec)** and Grad-CAM spatial defect localization.

- **4. 🌡️ [EdgeThermal-SoC: Predictive TinyML & Verilog RTL Thermal-Power DVFS Controller](https://github.com/Nayyab-018/EdgeThermal-SoC)**
  - **Live Interactive Digital Twin:** [Launch Streamlit App](https://edgethermal-soc-kvje4f3etqmtfyq7lsv356.streamlit.app/)
  - **Tech Stack:** `C++17` • `PyTorch → TinyML (2.59 KB)` • `Verilog-2001 RTL (100 MHz)` • `Streamlit`
  - **Engineering Impact:** Combines 4-zone coupled RC thermal physics, a `2.59 KB` TinyML hotspot predictor (`0.40 µs` inference, `0.73°C` MAE), and a 100 MHz Verilog DVFS & JEDEC 2× DRAM refresh arbiter—eliminating 100% of `>85°C` thermal violations (`0 ms` vs. `2,595 ms` reactive baseline).

- **5. 🇰🇷 [K-EdgeAssist: Quantized On-Device Korean–English Technical Assistant](https://github.com/Nayyab-018/K-EdgeAssist)**
  - **Links:** **[Live App](https://k-edgeassist-bfknsapfxtdi5jef9qbjxi.streamlit.app/)** | **[Source Code](https://github.com/Nayyab-018/K-EdgeAssist)**
  - **Tech Stack:** `Python` • `CTranslate2 (INT8)` • `Whisper-tiny` • `MarianMT` • `Streamlit`
  - **Engineering Impact:** INT8-quantized on-device ASR and Korean-to-English neural translation pipeline with semiconductor domain terminology post-processing for CPU edge execution.

- **6. 🔋 [AI Smart Battery Management System (BMS) & Charging Predictor](https://github.com/Nayyab-018/AI-Smart-BMS-Charging-Predictor)**
  - **Links:** [**Source Code**](https://github.com/Nayyab-018/AI-Smart-BMS-Charging-Predictor) | [**Live App**](https://nayyab-018appio-zcbfof4ykq3fiwksgczbc3.streamlit.app/)
  - **Tech Stack:** `C++ (Arduino)` • `Python` • `scikit-learn` • `NumPy` • `Pandas` • `Streamlit`
  - **Engineering Impact:** Embedded C++ (Arduino Uno) firmware with CC-CV charging stages, 10kΩ NTC thermistor thermal throttling (`>42.0°C`), and a Random Forest Regressor trained on 4,000 physics-informed cycles.

- **7. ☀️ [Edge-AI Smart Solar Microgrid & Autonomous Load Balancer](https://github.com/Nayyab-018/edge-ai-smart-microgrid)**
  - **Links:** **[Source Code & Notebook](https://github.com/Nayyab-018/edge-ai-smart-microgrid)** | **[Live Circuit Simulation](https://wokwi.com/projects/481758745417832449)** | **[Live AI Dashboard](https://edge-ai-smart-solar-microgrid-autonomous-load-balancer-bewrkr6.streamlit.app/)**
  - **Tech Stack:** `C++ (Arduino/Wokwi)` • `Python` • `scikit-learn` • `NumPy` • `Pandas` • `Matplotlib` • `Streamlit`
  - **Engineering Impact:** Hardware-in-the-loop (HIL) cyber-physical system combining ATmega328P C++ priority load-shedding firmware with a Random Forest grid-state classifier, Arrhenius battery degradation regressor, and constrained greedy power scheduler.

- **8. 🖼️ [Deep Learning Image Classifier (PyTorch CNN)](https://github.com/Nayyab-018/PyTorch-CNN-Image-Classifier)**
  - **Links:** [**Source Code & Training Curves**](https://github.com/Nayyab-018/PyTorch-CNN-Image-Classifier)
  - **Tech Stack:** `PyTorch` • `torchvision` • `Matplotlib` • `Google Colab`
  - **Engineering Impact:** Custom CNN built in PyTorch (`Conv2d` blocks, `ReLU`, `MaxPool2d`, `Dropout`) evaluated on Fashion-MNIST using Adam and Cross-Entropy Loss.

- **9. 📐 [Algorithmic Mathematics & Complexity Optimization (Project Euler)](https://github.com/Nayyab-018/Project-Euler-Mathematical-Programming)**
  - **Links:** [**Source Code & Mathematical Proofs**](https://github.com/Nayyab-018/Project-Euler-Mathematical-Programming)
  - **Tech Stack:** `Python` • `Asymptotic Complexity Analysis` • `Number Theory & Combinatorics`
  - **Engineering Impact:** Closed-form mathematical proofs and recurrence optimizations reducing high-complexity algorithms to $O(1)$ and $O(N)$ runtime.

- **10. 🛡️ [Real-Time AI Phishing URL Threat Detector](https://github.com/Nayyab-018/AI-Phishing-Detector)**
  - **Links:** [**Live Phishing Detector App**](https://ai-phishing-detector-zmzzh98wj52ty3x2cnhlyy.streamlit.app/) | [**GitHub Repository**](https://github.com/Nayyab-018/AI-Phishing-Detector)
  - **Tech Stack:** `Python` • `scikit-learn` • `Pandas` • `Streamlit`
  - **Engineering Impact:** Domain entropy, special-character ratio, and structural URL heuristic extraction feeding a sub-second Random Forest threat classifier.

---

### 🛠️ Technical Stack
* **Languages & HDL:** Python, C++17 (Embedded/Arduino & High-Performance), Verilog-2001 RTL
* **Hardware & EDA Tooling:** Verilator, Yosys Logic Synthesis, ONNX Runtime, CTranslate2 (INT8)
* **AI & Data Science:** PyTorch, scikit-learn, Pandas, NumPy, Matplotlib, Streamlit
* **Core Focus Areas:** Semiconductor Hardware-Software Co-Design, Edge-AI / TinyML, Analog Compute-in-Memory, Cyber-Physical Systems

---

### 🏆 Verified Credentials & Certifications
* **HackerRank:** Problem Solving (Intermediate & Basic), Python (Basic)
* **IBM SkillsBuild (Credly Verified):** Cybersecurity Fundamentals, Getting Started with Generative AI, Enterprise Design Thinking Practitioner, plus coursework in AI/ML and watsonx.
