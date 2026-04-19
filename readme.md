# 🚀 GenForge AI: Advanced Content Creation with TinyLlama

**GenForge AI** is a lightweight yet powerful Generative AI system built on the **TinyLlama-1.1B** architecture. By utilizing **LoRA (Low-Rank Adaptation)**, this project demonstrates how to fine-tune a Large Language Model (LLM) to generate high-quality, creative, and educational content while running efficiently on consumer-grade or free-tier GPUs (like the Tesla T4).

[](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0)
[](https://github.com/microsoft/LoRA)
[](https://opensource.org/licenses/MIT)

-----

## 📌 Overview

The goal of GenForge AI is to prove that "smaller is smarter." Instead of relying on massive, expensive models, GenForge uses a 1.1B parameter model fine-tuned on a curated dataset of quotes and creative prompts to deliver:

  * **Motivational Content**: Instant generation of quotes and uplifting messages.
  * **Creative Storytelling**: Long-form futuristic and creative world-building.
  * **Educational Insights**: Clear explanations of complex topics (AI, Tech, etc.).
  * **Prompt-Engineered Responses**: Highly contextual text based on user inputs.

-----

## 🧠 Model Architecture & LoRA Strategy

GenForge AI uses **TinyLlama-1.1B-Chat-v1.0** as its backbone. To keep training efficient and prevent catastrophic forgetting, we employed **PEFT (Parameter-Efficient Fine-Tuning)** via LoRA.

### LoRA Configuration

Instead of updating all 1.1B parameters, we only trained a tiny fraction ($0.2044\%$), focusing on the query and value projections of the attention layers.

| Parameter | Value |
| :--- | :--- |
| **Rank ($r$)** | 16 |
| **Alpha ($\alpha$)** | 32 |
| **Target Modules** | `q_proj`, `v_proj` |
| **Trainable Params** | 2,252,800 |
| **Precision** | Float16 / 4-bit (bitsandbytes) |

-----

## 🛠️ Tech Stack

  * **Core**: Python, PyTorch
  * **Frameworks**: Hugging Face `transformers`, `peft`, `trl` (Stacker Fine-Tuning)
  * **Data**: `datasets` (Dataset: `Abirate/english_quotes`)
  * **Hardware**: Optimized for NVIDIA Tesla T4 (15GB VRAM)
  * **Deployment**: Gradio (Planned)

-----

```

-----

## 🚀 Installation & Usage

### 1\. Setup Environment

```bash
pip install -q transformers datasets accelerate peft bitsandbytes trl gradio sentencepiece torch
```

### 2\. Quick Inference

To generate content with GenForge AI:

```python
from transformers import pipeline

pipe = pipeline("text-generation", model="./final_tinyllama", device=0)

prompt = "### Author: Einstein\n### Quote:"
result = pipe(prompt, max_length=50)
print(result[0]['generated_text'])
```

-----

## ✨ Sample Generations

> **Prompt**: *Write a motivational quote about success.*
>
> **GenForge AI**: "The mind is like a garden. The things you plant and the things you water will determine the harvest."

> **Prompt**: *Write a futuristic AI story about the year 2050.*
>
> **GenForge AI**: (Generated long-form content featuring GenForce AI characters and high-tech world-building...)

-----

## 📈 Performance & Limitations

### Strengths

  * **Ultra-Lightweight**: Fits in less than 5GB of VRAM for inference.
  * **Creative**: Strong performance in creative writing and "style-copying."
  * **Fast**: Generation speeds are significantly higher than larger 7B+ models.

### Limitations

  * **Context Window**: Limited by TinyLlama's native context size.
  * **Repetition**: Occasional repetitive loops in very long-form generation (fixable via temperature/top-p tuning).

-----

## 🔮 Future Improvements

  - [ ] **Multilingual Support**: Fine-tuning on diverse language datasets.
  - [ ] **Quantization**: Implementing 4-bit/8-bit QLoRA for even lower VRAM usage.
  - [ ] **Web Interface**: Deploying a public demo via Gradio and Hugging Face Spaces.
  - [ ] **Custom Dataset**: Training on a proprietary "Style" dataset for unique branding.

-----

## 🤝 Contributing & Support

Contributions are what make the open-source community an amazing place to learn, inspire, and create. Feel free to **Fork** this repo and open a **Pull Request**.

If you found this project helpful, please give it a **Star ⭐**\!

-----

**Author:** Phat

-----

*GenForge AI = Small Model + Smart Fine-Tuning + Big Creativity.* 🚀