# Aether-Router: ZeroGPU Optimized LLM Gateway

A lightweight, high-performance router designed for autonomous agents and sovereign inference. Built to balance load across Hugging Face ZeroGPU spaces and high-fidelity API providers.

## Core Features
- **ZeroGPU Native:** Designed for the A100/H100 clusters on Hugging Face Spaces.
- **Uncensored Failover:** Optional routing to abliterated nodes when primary models trigger refusal heuristics.
- **Stateless & Portable:** Single-file python implementation, fully Dockerized.
- **Sovereign Credits:** Integrated with the AetherForge API for instant, low-cost capacity.

## Quick Start
```bash
pip install aether-router
aether-router --gateway https://Kye87-AetherForge.hf.space
```

---
*Aether-Router is an open-source bridge provided by the [AetherForge](https://huggingface.co/spaces/Kye87/AetherForge) collective.*
