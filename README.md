# 📘 Crypto-LLM-3B Models — Fine tuning Pipelines & Model Export Documentation

This directory contains all notebooks used for fine-tuning, quantized training, evaluation, and model export for multiple LLMs (LLaMA & Qwen families).  
Each notebook independently demonstrates a complete workflow from dataset loading → model preparation → LoRA/QLoRA training → evaluation → saving & publishing.

Final model release (GGUF format) is available on Hugging Face:

### 🏆 Final Model — Crypto-Llama-3B-GGUF  
🔗 https://huggingface.co/Vaibhav7625/Crypto-Llama-3B-GGUF  
Base Model: **LLaMA-3.2-3B-Instruct**  

---

## 📂 Directory Overview

```
CRYPTO_LLAMA_3B_PIPELINE/
│
├── LLAMA_LORA.ipynb
├── LLAMA_8-bit_LORA.ipynb
│
├── QWEN_LORA.ipynb
├── QWEN_8-bit_LORA.ipynb
├── QWEN_8-bit_LORA_RESULTS.ipynb
│
└── Model_Saving.ipynb
```

---

# 🚀 What Each Notebook Does

### 1️⃣ **LLAMA_LORA.ipynb**  
Finetunes LLaMA models using standard **LoRA** (full precision).  
Ideal when GPU memory is sufficient for stable high-quality training.

---

### 2️⃣ **LLAMA_8-bit_LORA.ipynb**  
Provides **LoRA-style 8-bit** finetuning for LLaMA.  
Designed for low-VRAM GPUs such as T4, A10, 3060/3070/4090, and Colab environments.

---

### 3️⃣ **QWEN_LORA.ipynb**  
Standard LoRA pipeline for Qwen models.  
Useful for controlled high-precision experiments.

---

### 4️⃣ **QWEN_8-bit_LORA.ipynb**  
QLoRA pipeline for Qwen using **8-bit quantization**.  
Optimized for consumer GPUs with limited memory.

---

### 5️⃣ **QWEN_8-bit_LORA_RESULTS.ipynb**  
Evaluation notebook to analyze QLoRA-trained Qwen outputs:
- Load trained adapters  
- Merge weights (optional)  
- Test inference  
- Compare before/after finetuning  

---

### 6️⃣ **Model_Saving.ipynb**  
Handles all export & publishing tasks:
- Save LoRA adapters  
- Merge LoRA + base model  
- Export full model  
- Upload to Hugging Face  

This notebook produced the final model to convert to GGUF.

---

# 🧩 Key Features Across All Notebooks

- Multi-model support: **LLaMA** & **Qwen**
- **Fp16** LoRA & 8-bit **LoRA** training
- Low-VRAM compatible
- Full pipeline: **Training → Evaluation → Saving → HF Publishing**
- Clean, modular notebook structure
- Export-ready for **HuggingFace**, **llama.cpp**
- Compatible with instruction, chat, or custom datasets

---