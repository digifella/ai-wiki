---
selected-topic: "Tools & Platforms"
wiki-ready: true
review-status: "approved"
lab-review-id: 63478f9f2f90cb7825a2
suggested-topic: "Tools, Platforms & Infrastructure"
domain: "tools-platforms"
title: "Fine-Tune Qwen4 35B A3B Locally On Your Own Dataset - Full Easy Guide"
date: 2026-12-12
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.8 Flash"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-12-12-3Mlwdba92R4-Fine-Tune-Qwen4-35B-A3B-Locally-On-Your-Own-Dataset---Fu"
---
## Fine-Tune Qwen4 35B A3B Locally On Your Own Dataset - Full Easy Guide
**Clip title:** Fine-Tune Qwen4 35B A3B Locally On Your Own Dataset - Full Easy Guide
**Author / channel:** Fahd Mirza
**URL:** https://www.youtube.com/watch?v=3Mlwdba92R4
**Credibility:** Commentary (tier 1 of 5). YouTube video from Fahd Mirza: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
In this video, Fahd Mirza demonstrates how to fine-tune the Qwen 35B-A3B model locally in GGUF format using Unsloth. He begins by hosting the base quantized model on an Ubuntu system via llama.cpp, noting that it consumes around 24 GB of VRAM. To test the base model's baseline knowledge, he queries it about his personal life and humorous interactions with a neighbor regarding lawn mowing and a trampoline, which the unmodified model predictably fails to answer.

To update the model's knowledge, the speaker prepares a custom dataset containing approximately 30 question-and-answer pairs formatted for chat completion. He walks through a Python training script using Unsloth, explaining that instead of a resource-heavy full fine-tune, it applies Low-Rank Adaptation (LoRA) with rank and alpha values set to 16, utilizing 8-bit Adam optimization and gradient checkpointing. This method freezes the base quantized weights and trains an adapter on top, allowing fine-tuning of a large 35-billion parameter model on standard hardware.

After running the training job across six epochs, Mirza exports the resulting LoRA adapter and re-launches the llama.cpp server with the adapter applied, observing that VRAM usage increases slightly to roughly 25.5 GB. Upon prompting the model with the same personal query, the model successfully recalls that Fahd is a Sydney-based AI creator and identifies the neighbor's trampoline habit, showing that the model integrated the new context.

Despite the successful demonstration, the speaker highlights that the model also generated fabricated details not present in the training data, such as filming through a fence with subtitles, while omitting other specifics. Mirza concludes that a tiny dataset of 30 samples is insufficient for reliable production tasks. He recommends using hundreds of clean, varied examples for serious training and advises pairing fine-tuning with retrieval-augmented generation (RAG) rather than relying exclusively on model memory for exact factual accuracy.

### Video Description & Links
#### Description
This is an easy full step-by-step guide to fine-tune Qwen4-35B-A3B on your own custom dataset locally with unsloth. 

#qwen4 #unsloth 

▶ LinkedIn:    / fahdmirza  
▶ YouTube:    / @fahdmirza  

0:00 Intro
0:40 Base model before fine-tuning
1:20 The dataset
2:25 train.py explained
2:43 Training run
7:10 Serving with the LoRA adapter
8:05 VRAM Consumption
8:40 Results
9:25 What to do for production

▶ https://huggingface.co/Qwen/Qwen4-35B-A3B

All rights reserved © Fahd Mirza

#### URLs
- https://huggingface.co/Qwen/Qwen4-35B-A3B
