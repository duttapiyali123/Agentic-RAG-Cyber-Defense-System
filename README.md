# 🛡️ AI-Powered Network Intrusion Detection & Security Analyst

## 📝 Project Overview
This project acts as an automated, AI-driven cybersecurity analyst. It combines traditional Machine Learning for high-speed anomaly detection with Large Language Models (LLMs) to automatically generate human-readable security incident reports. 

When a malicious network packet is detected, the system doesn't just block it—it explains *why* it is dangerous (e.g., a DDoS or Brute Force attack) and recommends immediate mitigation strategies.

## 🚀 Key Features
* **Real-Time Threat Detection:** Utilizes a Random Forest classifier (via `scikit-learn`) to inspect network traffic features and flag potential intrusions.
* **AI Security Explanations:** Leverages open-source LLMs (via Hugging Face `transformers` and `langchain`) to analyze the threat context and explain the attack vector in plain English.
* **Automated Incident Reporting:** Generates a structured `AI SECURITY INCIDENT REPORT` containing the detection result, threat analysis, and recommended firewall/network actions.
* **Interactive Web Dashboard:** Includes a user-friendly UI built with `Gradio`, allowing users to input network sample indices and instantly view the AI's security analysis.

## 🛠️ Technology Stack
* **Machine Learning:** `scikit-learn`, `pandas`, `numpy`
* **Generative AI & LLMs:** `transformers`, `langchain`, `sentence-transformers`
* **Vector Search / RAG:** `faiss-cpu`
* **Web Interface:** `gradio`
* **Hardware Acceleration:** `accelerate` (for optimized local GPU inference)
