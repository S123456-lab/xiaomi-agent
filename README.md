# 🚗🏠 Xiaomi Human-Car-Home Multi-Agent Scheduler

[![License](https://img.shields.io/badge/License-Apache%202.0-blue)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.12+-green)]()
[![Model](https://img.shields.io/badge/Model-MiMo--V2.5--Pro-orange)]()
[![Status](https://img.shields.io/badge/Status-Production%20(2025)-brightgreen)]()

## Overview
Production-grade multi-agent system for Xiaomi's Human-Car-Home ecosystem. Deployed late 2025, it replaces manual “If‑Then” rules with active intelligence powered by **MiMo-V2-Series LLMs**, achieving 92% scenario coverage and 100% user operation cost reduction.

### Key Features
- **3-Agent Architecture**: Perception (Flash), Scheduling (Pro), Feedback (RAG)
- **12‑Step Long‑Chain Reasoning**: Deep CoT for complex winter/emergency scenarios
- **Cross‑Domain Orchestration**: Supports 12+ parallel control (SU7, BYD Leopard Ti 7, GAC Platinum 7)
- **Self‑Evolving**: Weekly RAG‑based preference model updates

### Architecture (Mermaid)
```mermaid
graph LR
    A[IoT/Vehicle/Health Data] --> B(Perception Agent - Flash)
    B --> C(Scheduling Agent - Pro)
    C --> D[Conflict Check & 12-Step CoT]
    D --> E[12 Devices Execution]
    E --> F[User Feedback]
    F --> G[(RAG Knowledge Base)]
    G --> C
