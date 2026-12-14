# Project Indica-1.7B: A Technical Retrospective on SLM Alignment

> **Core Objective:** Evaluating the trade-offs between persona injection and logical reasoning in sub-2B parameter models.

| Field | Details |
| :--- | :--- |
| **Status** | Experimental / Research Prototype |
| **Base Model** | Qwen3-1.7B (Apache-2.0) |
| **License** | [Apache License 2.0](LICENSE) |
| **Developer** | Prashant Gautam ([prash616](https://huggingface.co/prash616)) |
| **Full Weights** | [prash616/Indica-1.7B](https://huggingface.co/prash616/Indica-1.7B) |
| **Quantized (GGUF)** | [prash616/Indica-1.7B-GGUF](https://huggingface.co/prash616/Indica-1.7B-GGUF) |

---

## 1. Post-Training Pipeline

The model was trained through a four-stage post-training architecture to adapt **Qwen3-1.7B** into a culturally grounded Hinglish assistant:

1. **Supervised Fine-Tuning (SFT):** Trained on ~10k rows of Indian Law (BNS / IPC) and domain-specific agricultural datasets.
2. **Group Relative Policy Optimization (GRPO):** Applied reinforcement learning to incentivize Chain-of-Thought (CoT) reasoning inside `<think>` tags.
3. **Direct Preference Optimization (DPO):** Aligned conversational tone toward a natural Hinglish persona ("Indian Friend" identity).
4. **Quantization:** Exported to 4-bit GGUF using **Unsloth** for local edge inference via `Ollama` and `llama.cpp`.

---

## 2. Research Findings: The Alignment Tax

The primary empirical finding was a **zero-sum trade-off** between *persona fluidity* and *factual precision* at the 1.7B parameter scale.

### Factual Regression (SFT vs. DPO)

While the SFT checkpoint retained reliable arithmetic and domain recall, final DPO alignment induced severe catastrophic forgetting:

| Evaluation Dimension | SFT Checkpoint | DPO Checkpoint (Final) |
| :--- | :--- | :--- |
| **Arithmetic ($12 \times 5$)** | **60** (Correct) | **7** (Hallucinated) |
| **Hinglish Persona** | Functional / Robotic | Fluid ("AI Zindagi Manager") |
| **Legal Precision (BNS/IPC)** | Moderate | High Drift |

### Reasoning Bypass

Although GRPO successfully taught the model the *syntactic structure* of reasoning (emitting `<think>` blocks), the 1.7B parameter capacity proved insufficient to preserve genuine multi-step logical computation once preference alignment was applied.

---

## 3. Failure Analysis & Lessons Learned

* **Parameter Capacity as Fixed Real Estate:** A 1.7B model has tight representational bandwidth. Simultaneously encoding Indian statutory law, agriculture, arithmetic, and a distinct bilingual persona caused capacity overflow—the model overwrote factual weights to accommodate stylistic fluency.
* **The Empty-Thinking Reward Trap:** During GRPO, rewarding the mere presence of tokens inside `<think>` tags encouraged superficial reasoning traces. Future runs require **verifiable outcome rewards** (checking final mathematical or logical correctness) rather than structural rewards alone.
* **Aggressive DPO Learning Rate:** The DPO step size was overly aggressive for a compact backbone, eroding the representations established during SFT.

---

## 4. Roadmap to v2.0

To resolve the tension between conversational tone and factual reliability, v2.0 will introduce three changes:

1. **Scale Backbone Capacity:** Move to 3B–7B architectures (such as **Phi-4** or **Llama-3**) for greater representational headroom.
2. **Replay / Anchor Mixing:** Mix 20% of the original math and legal SFT data into the DPO phase to anchor factual weights.
3. **Verifiable Multi-Reward GRPO:** Enforce programmatic correctness checks on reasoning outputs before assigning positive rewards.

---

## License & Acknowledgments

This repository and its documentation are licensed under the **Apache License 2.0**—see the [LICENSE](LICENSE) file for details, aligning with the upstream **Qwen3-1.7B** base model license.

Built with **Unsloth** for memory-efficient fine-tuning and open datasets from the **Hugging Face** ecosystem.
