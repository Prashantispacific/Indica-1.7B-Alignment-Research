# Project Indica-1.7B: A Technical Retrospective on SLM Alignment

> **Goal:** Test how adding a Hinglish personality affects math and factual accuracy in a small language model (under 2 billion parameters).

| Field | Details |
| :--- | :--- |
| **Status** | Experimental / Research Prototype |
| **Base Model** | Qwen3-1.7B (Apache-2.0) |
| **License** | [Apache License 2.0](LICENSE) |
| **Developer** | Prashant Gautam ([prash616](https://huggingface.co/prash616)) |
| **Full Weights** | [prash616/Indica-1.7B](https://huggingface.co/prash616/Indica-1.7B) |
| **Quantized (GGUF)** | [prash616/Indica-1.7B-GGUF](https://huggingface.co/prash616/Indica-1.7B-GGUF) |

---

## 1. Training Pipeline

The model went through four training steps to turn **Qwen3-1.7B** into a culturally aware Hinglish assistant:

1. **Supervised Fine-Tuning (SFT):** Trained on ~10,000 rows of Indian law (BNS / IPC) and farming data.
2. **Group Relative Policy Optimization (GRPO):** Used reinforcement learning to reward step-by-step thinking inside `<think>` tags.
3. **Direct Preference Optimization (DPO):** Tuned the tone so the model speaks in a natural Hinglish style ("Indian Friend" persona).
4. **Quantization:** Compressed the model to 4-bit GGUF using **Unsloth** so it runs locally on `Ollama` and `llama.cpp`.

---

## 2. Key Finding: The Alignment Tax

The main finding is a clear trade-off at the 1.7B size: making the model sound more natural and conversational hurt its factual and math accuracy.

### Accuracy Drop (SFT vs. DPO)

The SFT version answered math and domain questions well, but the final DPO step made it forget much of what it had learned:

| Test Area | After SFT | After DPO (Final) |
| :--- | :--- | :--- |
| **Math ($12 \times 5$)** | **60** (Correct) | **7** (Wrong) |
| **Hinglish Tone** | Basic / Robotic | Natural ("AI Zindagi Manager") |
| **Indian Law (BNS / IPC)** | Decent | Frequent mistakes |

### Hollow Reasoning

GRPO taught the model to open `<think>` blocks, so the format looked right. However, after DPO, the 1.7B model did not have enough capacity left to do real step-by-step logic inside those tags.

---

## 3. What Went Wrong & Lessons Learned

* **Limited Model Size:** A 1.7B model has very little memory space. Trying to pack Indian law, agriculture, math, and a Hinglish persona into one small model caused crowding—the model overwrote facts to make room for speaking style.
* **Rewarding Format Over Accuracy:** During GRPO, the reward function gave points just for writing text inside `<think>` tags. Future runs need rewards that check whether the final math or logic answer is actually right.
* **DPO Learning Rate Was Too High:** The DPO step size was too large for a small model, wiping out a lot of the knowledge gained during SFT.

---

## 4. Plan for v2.0

To keep both a natural Hinglish tone and accurate answers, v2.0 will make three changes:

1. **Use a Larger Base Model:** Move to a 3B–7B model (such as **Phi-4** or **Llama-3**) for more learning capacity.
2. **Mix SFT Data into DPO:** Include 20% of the original math and law SFT examples during DPO so the model does not forget facts.
3. **Check Final Answers in GRPO:** Reward the model only when its reasoning leads to a verified correct answer.

---

## License & Acknowledgments

This repository and its documentation are licensed under the **Apache License 2.0**—see the [LICENSE](LICENSE) file for details, matching the upstream **Qwen3-1.7B** base model license.

Built with **Unsloth** for fast fine-tuning and open datasets from **Hugging Face**.
