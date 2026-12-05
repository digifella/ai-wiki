---
selected-topic: "AI & Agents"
wiki-ready: true
review-status: "approved"
lab-review-id: 705ab79a9a8bf9f57863
suggested-topic: "AI & Agents"
domain: "ai-agents"
title: "Nemotron Labs Image: An LLM That Draws Token by Token"
date: 2026-12-03
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.5 Flash-Lite"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-12-03-P2icDBMbn2g-Nemotron-Labs-Image-An-LLM-That-Draws-Token-by-Token"
---
## Nemotron Labs Image: An LLM That Draws Token by Token
**Clip title:** Nemotron Labs Image: An LLM That Draws Token by Token
**Author / channel:** Sam Witteveen
**URL:** https://www.youtube.com/watch?v=P2icDBMbn2g
**Credibility:** Commentary (tier 1 of 5). YouTube video from Sam Witteveen: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video discusses NVIDIA’s newly released Large Language Model (LLM) for image generation, titled **Nemotron-Labs-Image-30B-A3B**. The model utilizes a massive vocabulary of 196,560 picture tokens (16x16 pixels each) and operates as an autoregressive text-to-image generator, distinguishing itself from traditional diffusion-based image models.

Instead of the standard denoising process, the Nemotron-Labs model writes images token by token, row by row, resembling a mosaic. It builds on a 30-billion-parameter Mixture-of-Experts (MoE) architecture with 3 billion active parameters per token. The model's tokenization process is based on the 1960s mathematics of sphere packing in 24 dimensions, known as the Leech lattice. This fixed codebook eliminates the need to learn token vectors during training, making token generation reliable and consistent.

The speaker highlights the model's efficient batch processing capabilities, running on NVIDIA's advanced hardware (such as the GB300 HP ZGX Fury), allowing it to generate multiple high-resolution images in seconds. The model demonstrates high fidelity, particularly in text rendering, outperforming many traditional diffusion models in scenarios that require accurate typography.

In conclusion, the speaker emphasizes that Nemotron-Labs-Image-30B-A3B demonstrates the potential of applying autoregressive language modeling techniques directly to image generation. While not intended as a replacement for state-of-the-art diffusion models in all applications, the research showcases the versatility of LLM-based architectures for multi-modal tasks, specifically in image creation and text-to-image synthesis.

### Video Description & Links
#### Description
In this video I look at Nemotron Labs Image, NVIDIA’s new model that turns the Nemotron 3 Nano LLM into an image generator. It writes each picture one token at a time, using a codebook of 196,560 patches.

Model weights: https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B
Paper: https://huggingface.co/papers/2611.31358 (also on arXiv: https://arxiv.org/abs/2611.31358)
ComfyUI nodes: https://huggingface.co/PedroMarinhoDev/Nemotron-Labs-Image-ComfyUI
GGUF: https://huggingface.co/mradermacher/Nemotron-Labs-Image-30B-A3B-GGUF

🕵️ Interested in building LLM Agents? Fill out the form below

👨‍💻Github:
https://github.com/samwit/llm-tutorials

⏱️Time Stamps:
0:00 Intro
1:41 What NVIDIA released
2:14 A fully autoregressive model
3:08 How an LLM writes a picture
5:21 How diffusion models work
6:15 Hybrid Mamba MoE architecture
7:00 The Leech lattice codebook
8:05 Training data and GRPO
9:12 Marina Bay Sands demo
10:19 Multi-prompt batching
10:50 Travel poster text test
11:49 16 images at once
12:31 Chalkboard menu test
14:07 Final thoughts

#### Tags
`Nemotron-Labs-Image`, `Nemotron Labs Image`, `Nemotron Image`, `NVIDIA Nemotron`, `NVIDIA image model`, `NVIDIA image generation`, `Nemotron-Labs-Image-30B-A3B`, `Nemotron 3 Nano`, `Nemotron 3 Nano 30B A3B`, `autoregressive image generation`, `autoregressive image model`, `no diffusion`, `Leech lattice`, `image tokenizer`, `open weights image model`, `text to image`, `AI image generator`, `local AI image generation`, `Mamba MoE`, `mixture of experts`, `GRPO`, `vLLM`, `MLX`, `GGUF`, `ComfyUI`, `HP ZGX Fury`, `GB300`, `Hugging Face`

#### URLs
- https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B
- https://huggingface.co/papers/2611.31358
- https://arxiv.org/abs/2611.31358
- https://huggingface.co/PedroMarinhoDev/Nemotron-Labs-Image-ComfyUI
- https://huggingface.co/mradermacher/Nemotron-Labs-Image-30B-A3B-GGUF
- https://github.com/samwit/llm-tutorials
