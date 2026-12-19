<h1 align="center">Ardhanarieswarar A</h1>
<h3 align="center">Software Developer | Machine Learning Engineer (Aspiring)</h3>

<p align="center">
  Building real-time AI systems, financial market automation, and secure web applications — B.Tech Information Technology, PSG College of Technology.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ardhanarieswarar-a-6a818925a/" target="_blank">LinkedIn</a> &nbsp;|&nbsp;
  <a href="mailto:ardhanarieswarara@gmail.com">Email</a> &nbsp;|&nbsp;
  <a href="https://github.com/learn-win/Driver-Drowsy-Detection-2026" target="_blank">AI/ML Project: Driver Drowsiness Detection</a>
</p>

---

## About

- Building end-to-end Machine Learning pipelines — from raw data curation and mathematical feature engineering to custom PyTorch Transformers and quantized edge deployment
- Developing automated tracking systems for Indian stock indices (Nifty 50, Bank Nifty) with technical analysis logic, TradingView integrations, and AFL (AmiBroker Formula Language)
- Background in web application security — penetration testing, vulnerability research, and responsible disclosure (reported a confirmed Insecure Data Transport vulnerability affecting OpenAI)
- Focused on disciplined engineering: leak-free validation, honest benchmarking, reproducible documentation, and taking research prototypes all the way to real hardware

---

## Technical Skills

**Languages:** Java, Kotlin, JavaScript, Python

**Frameworks and Libraries:** Node.js, React.js, Flutter, PyTorch, OpenCV, ONNX, ONNX Runtime, scikit-learn

**Databases:** MySQL, Firebase

**Security Tools:** Burp Suite, manual penetration testing methodology

**Machine Learning & Edge AI:** Transformer encoders, multi-head self-attention, facial landmark detection (Dlib 68-point), spatiotemporal feature engineering (EAR, MAR, Head Tilt, PERCLOS), Stratified Group K-Fold validation, model quantization (ONNX), Raspberry Pi deployment

---

## AI / Machine Learning Project

### Driver Drowsiness Detection — The VBFL Pipeline (2026)
Repository: [github.com/learn-win/Driver-Drowsy-Detection-2026](https://github.com/learn-win/Driver-Drowsy-Detection-2026)  
*Research project carried out under the guidance of [Dr. Shymala Gowri Selvaganapathy](https://www.linkedin.com/in/dr-shymala-gowri-selvaganapathy-4b488b14/), Assistant Professor, PSG College of Technology.*

An end-to-end, real-time driver fatigue detection system (**VBFL** — *Video-Based Fatigue Learning*) that classifies driver alertness (`Alert` vs. `Drowsy`) from live video feeds without relying on heavy pixel-based 3D-CNNs.

**End-to-End Implementation:**
- **Dataset Curation & Quality Control:** Filtered 350+ raw YawDD dashboard videos down to a clean experimental cohort of **40 unique subjects and 171 videos** (`FemaleNoGlasses` / `MaleNoGlasses`, minimum 3 sessions per driver) and standardized frame rates to **20 FPS**
- **Mathematical Feature Engineering:** Built a frame-by-frame `dlib` 68-point facial landmark pipeline extracting four continuous fatigue indicators — **EAR** (Eye Aspect Ratio), **MAR** (Mouth Aspect Ratio), **Head Tilt**, and **PERCLOS** — grouped into **16-frame sliding windows** (`0.8 s` temporal context, `[Batch, 16, 4]`)
- **Custom Transformer Architecture:** Implemented **VBFL** in PyTorch (inspired by VBFLLFA, *IEEE T-ITS 2024*) using a trainable CSP spatial projection layer, a **2-layer, 4-head Transformer Encoder**, Global Average Pooling, and a regularized MLP classification head
- **Leak-Free Validation & Imbalance Handling:** Enforced **5-Fold Stratified Group K-Fold** grouped strictly by `subject_id` so no driver's face appears in both training and validation splits; applied training-fold-only `StandardScaler`, class-weighted `BCEWithLogitsLoss` (`pos_weight`), early stopping, and **video-level majority voting**
- **Benchmarking & Edge Deployment:** Achieved **61.40% accuracy** with **65.08% Drowsy recall** on unseen-subject splits (prioritizing fatigue sensitivity in safety-critical driving contexts), and exported/quantized the model using **ONNX** for **Raspberry Pi** edge inference

This is my primary AI/ML project — linked above and pinned on my profile for visibility.

---

## Other Projects

### College Hub (2025)
Campus collaboration platform supporting text and image posts, functioning as a department-aware social network.
- Implemented real-time one-to-one messaging using WebSockets for persistent, low-latency communication
- Built a role-based, department-specific news feed using Firebase access rules to filter relevant announcements
- Stack: Vite.js, Firebase, WebSockets

### Stocks Notifier (2024)
Cross-platform mobile app for real-time stock market monitoring.
- Delivers customizable alerts for live stock prices and index movements
- Integrates open interest data and support/resistance level tracking via market data APIs
- Stack: Flutter

### Integrated Offline Compiler (2023)
Fully offline coding environment built for low-connectivity regions, removing internet dependency for code compilation.
- Supports multi-language compilation (Java, Python, C, HTML) through a unified backend execution service
- Stack: React.js, Node.js

---

## Experience

### Selsoft Solutions — Internship Trainee, Web Security (May 2023 – June 2023)
- Conducted end-to-end security assessments on production web applications using Burp Suite (proxy interception, repeater, intruder) combined with manual penetration testing covering the OWASP Top 10
- Identified a critical authentication bypass vulnerability by manipulating session tokens and request parameters, demonstrating a path to unauthorized admin-level access
- Documented vulnerability reproduction steps and remediation guidance in formal security reports

---

## Achievements

- Responsible Disclosure: Identified and reported an Insecure Data Transport vulnerability affecting OpenAI
- CCNA Certified: Enterprise Networking, Security, and Automation

---

## GitHub Stats

View live stats: [github.com/learn-win](https://github.com/learn-win)

---

<p align="center">Contact: ardhanarieswarara@gmail.com</p>
