# Detection of Adversarial AI Attacks & Defensive Distillation in 5G-IoT Networks 🔐
### Red Team · Blue Team · AI Security · ISB Data Science Summit 2025

> *"In an era where AI is both the sword and the shield, building trust means making it resilient."*

**🎤 Presented at ISB Data Science Summit 2025 — received strong positive feedback from industry researchers**

---

## Overview

A complete dual red team / blue team framework to simulate adversarial AI attacks on 5G-IoT systems, evaluate detection resilience, and develop defensive countermeasures. This project addresses one of the most critical emerging threats in next-generation networks: AI models that can be fooled by carefully crafted adversarial inputs.

---

## Why this matters

5G-IoT networks power smart cities, autonomous vehicles, industrial control, and healthcare systems. They're also **massive attack surfaces**:
- One compromised device can cascade across distributed networks
- Conventional firewalls fail in dynamic, heterogeneous environments
- AI-based IDS can be defeated by adversarial examples — tiny, invisible input perturbations

---

## Framework Architecture

```
5G-IoT Data → Preprocessing → Red Team Attacks → Blue Team Detection → Evaluation
                                     ↓                    ↓
                              Attack vectors        Defense mechanisms
                              generated             deployed
                                     ↓                    ↓
                              Model Evaluation ← Iterative Hardening
                                                 (Re-attack + Re-train)
                                     ↓
                              Testing + Real-world deployment readiness
```

---

## Red Team (Attack Simulation)

| Attack Type | Description |
|---|---|
| **Slice-Slip Attack** | Shifts malicious data distributions closer to benign patterns |
| **MEC-Null Attack** | Introduces subtle packet-level perturbations to evade detection |
| **FGSM Attack** | Fast Gradient Sign Method — generates evasive adversarial samples |
| **PGD Attack** | Projected Gradient Descent — stronger iterative adversarial attack |

---

## Blue Team (Detection & Defence)

| Defence Method | Description |
|---|---|
| **Deep SVDD** | Support Vector Data Description — learns compact normal traffic representation |
| **Adversarial Retraining** | Continuously re-trains on adversarial examples for robustness |
| **SHAP Explainability** | Monitors feature distribution shifts to detect novel attacks |
| **LightGBM + Deep Hybrid** | Ensemble model for robust classification under adversarial conditions |

---

## Mitigation Strategies

- **Adversarial Training** — expose models to attacks during training
- **Explainable AI (XAI)** — SHAP-based monitoring for transparency
- **Hybrid Detection** — combining classical ML + deep learning
- **Secure Protocols** — hardened communication layers
- **Continuous Red Team Testing** — ongoing evaluation cycle

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-026600?style=flat)
![SHAP](https://img.shields.io/badge/SHAP-Explainability-purple?style=flat)

---

## Conference

**ISB Data Science Summit 2025**
Poster: *"Detection of Adversarial AI Attacks and Defensive Distillation in 5G-IoT Networks"*
Authors: Keerthi K · Dr. Supriya Goel (C.R. Rao AIMSCS)
*Received strong positive feedback from industry and academic researchers*

<img width="1587" height="2245" alt="Poster-Final" src="https://github.com/user-attachments/assets/763ad46d-cc16-44bd-8880-71d68f23cfd8" />


---

*Ongoing research · Built by [Keerthi K](https://github.com/Keerthi0912K)*
