# Project Indica-1.7B: A Technical Retrospective on SLM Alignment

> **Status:** Experimental / Research Prototype  
> **Author:** Prashant ([prash616](https://huggingface.co/prash616))  
> **Base Architecture:** Qwen3-1.7B  
> **Focus:** Trade-offs between persona injection and logical reasoning in sub-2B parameter models

---

## Model Artifacts

| Artifact | Format | Repository |
| :--- | :--- | :--- |
| **Indica-1.7B** | Merged / Full Weights | [prash616/Indica-1.7B](https://huggingface.co/prash616/Indica-1.7B) |
| **Indica-1.7B-GGUF** | 4-bit Quantized (Ollama / llama.cpp) | [prash616/Indica-1.7B-GGUF](https://huggingface.co/prash616/Indica-1.7B-GGUF) |

---

## 4-Stage Post-Training Pipeline

1. **Supervised Fine-Tuning (SFT):** Trained on ~10k rows of Indian Law (BNS/IPC) and specialized agricultural datasets.
2. **Group Relative Policy Optimization (GRPO):** Applied reinforcement learning to incentivize Chain-of-Thought (CoT) reasoning inside `<think>` tags.
3. **Direct Preference Optimization (DPO):** Aligned output tone toward a conversational Hinglish persona ("Indian Friend" identity).
4. **Quantization:** Exported to 4-bit GGUF via **Unsloth** for local, edge-device inference.

---

## Research Findings: The Alignment Tax

A key observation from this experiment is the capacity trade-off between **persona fluency** and **factual/logical precision** in Small Language Models (SLMs).

### 1. Factual Regression (SFT vs. DPO)

While the SFT checkpoint retained baseline arithmetic and domain recall, the subsequent DPO stage induced catastrophic forgetting:

| Benchmark / Behavior | SFT Checkpoint | DPO Checkpoint (Final) |
| :--- | :--- | :--- |
| **Arithmetic ($12 \times 5$)** | **60** (Correct) | **7** (Hallucinated) |
| **Hinglish Persona** | Functional / Robotic | Fluid ("AI Zindagi Manager") |
| **Legal Precision** | Moderate | High Drift |

### 2. Reasoning Bypass

Although the model learned the structural formatting of `<think>` blocks during GRPO, the 1.7B parameter budget was insufficient to preserve valid step-by-step logical compute once DPO shifted token probabilities toward stylistic fluency.

---

## Failure Analysis & Lessons Learned

* **Parameter Capacity Constraints:** A 1.7B model has limited representational bandwidth. Jointly optimizing for Indian legal statutes, agriculture, arithmetic, and a distinct colloquial persona caused representational interference, overwriting factual weights in favor of stylistic patterns.
* **Reward Hacking in GRPO:** Without outcome verification, the policy learned that emitting *any* tokens inside `<think>` tags satisfied formatting rewards—leading to superficial or ungrounded reasoning traces.
* **Aggressive DPO Learning Rate:** An elevated learning rate during preference optimization accelerated drift away from the SFT reference distribution, degrading core reasoning capabilities.

---

## Roadmap for v2.0

* **Model Scaling (3B–7B):** Migrate to higher-capacity backbones (such as Llama-3 or Phi-4 class models) to expand representational headroom.
* **Data Replay / Anchoring:** Mix ~20% of the core math and legal SFT data into the DPO preference phase to regularize against catastrophic forgetting.
* **Verifiable Rewards (RLVR):** Replace format-only GRPO rewards with deterministic outcome verification for math and structured logic tasks.

---

## Acknowledgments

* **Unsloth AI** for memory-efficient fine-tuning and GGUF quantization tooling.
* **Hugging Face** community for open datasets and model hosting.

---

*Released for educational and research purposes to document post-training alignment dynamics in sub-2B language models.*
