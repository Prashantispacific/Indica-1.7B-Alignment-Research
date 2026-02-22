# 🇮🇳 Project Indica-1.7B: A Technical Retrospective on SLM Alignment

> **Project Status:** Experimental / Research Prototype  
> **Developer:** Prashant ([prash616](https://huggingface.co/prash616))  
> **Core Objective:** Testing the limits of Persona-Injection vs. Logical Reasoning in sub-2B parameter models.

---

## 🔗 Model Repositories
* **Main Model (Merged/Full):** [prash616/Indica-1.7B](https://huggingface.co/prash616/Indica-1.7B)
* **Optimized Local Version:** [prash616/Indica-1.7B-GGUF](https://huggingface.co/prash616/Indica-1.7B-GGUF)

---

## 🛠️ The 4-Stage Post-Training Pipeline
This project followed a rigorous architectural pipeline to transform a base **Qwen3-1.7B** into a culturally-aware assistant:

1. **SFT (Supervised Fine-Tuning):** Injected ~10k rows of Indian Law (BNS/IPC) and specialized Agricultural datasets.
2. **GRPO (Group Relative Policy Optimization):** Applied Reinforcement Learning to incentivize "Chain of Thought" (CoT) reasoning via `<think>` tags.
3. **DPO (Direct Preference Optimization):** Final alignment to refine a "Hinglish" conversational persona (The "Indian Friend" identity).
4. **Quantization:** Final 4-bit optimization using **Unsloth** for edge-device deployment (Ollama/Llama.cpp).

---

## 🔬 Research Findings: The "Alignment Tax"
The primary discovery of this project was the **zero-sum game** between *Persona* and *Precision* in Small Language Models (SLMs).

### 1. The Factual Regression (SFT vs. DPO)
Testing revealed that while the SFT model retained high mathematical and factual accuracy, the final DPO alignment caused "Catastrophic Forgetting."

| Task | SFT Model (Raw Brain) | DPO Model (Final Persona) |
| :--- | :--- | :--- |
| **Arithmetic ($12 \times 5$)** | ✅ **60** (Correct) | ❌ **7** (Hallucination) |
| **Hinglish Persona** | 🤖 Functional / Robotic | 🌟 "AI Zindagi Manager" (Fluid) |
| **Legal Precision** | ⚠️ Moderate | ❌ High Drift |

### 2. Reasoning Bypass
While the model successfully learned the *structural pattern* of reasoning (opening `<think>` tags), the 1.7B parameter density was insufficient to maintain the *logical compute* required to fill those tags accurately during the final alignment stage.

---

## 📘 Mistake Log & Lessons Learned

### 🛑 Parameters are "Real Estate"
A 1.7B model is a "small cup." Trying to pour Law, Agriculture, Math, and a complex Persona into it resulted in overflow. The model had to "delete" technical facts to make room for conversational "vibes."

### 🛑 The Empty Thinking Trap
In GRPO, the model learned that providing *any* content in a `<think>` tag was enough to satisfy the reward function. Future iterations require a **Verifiability Reward** (checking the actual math/logic result) to prevent "lazy thinking."

### 🛑 Learning Rate Aggression
The DPO learning rate was likely too high for such a small architecture, leading to the "lobotomization" [removal of functional logic] of the core SFT knowledge.

---

## 🚀 The Roadmap to v2.0
To bridge the gap between "Vibe" and "Veracity," the next iteration will implement:
1. **Scaling to 3B/7B:** Utilizing architectures like **Phi-4** or **Llama-3** to increase synaptic density.
2. **Anchor Datasets:** Including 20% of the original Math/Law SFT data during the DPO stage to "anchor" the facts.
3. **Multi-Reward GRPO:** Implementing strict logical verification for all reasoning steps.

---

## 🤝 Acknowledgments
Special thanks to the **Unsloth AI** team for the training efficiency and the **Hugging Face** community for providing the underlying datasets.

*This project is released for educational purposes to demonstrate the trade-offs of post-training alignment in SLMs.*
