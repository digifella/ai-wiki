---
selected-topic: "AI & Agents"
wiki-ready: true
review-status: "approved"
lab-review-id: e6e427653e572a750bce
suggested-topic: "AI & Agents"
domain: "ai-agents"
title: "SenseNova Loop-9B: The In-Between Looped Model"
date: 2026-11-30
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.5 Flash-Lite"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-11-30-UauJ9ELI0xQ-SenseNova-Loop-9B-The-In-Between-Looped-Model"
---
## SenseNova Loop-9B: The In-Between Looped Model
**Clip title:** SenseNova Loop-9B: The In-Between Looped Model
**Author / channel:** Sam Witteveen
**URL:** https://www.youtube.com/watch?v=UauJ9ELI0xQ
**Credibility:** Commentary (tier 1 of 5). YouTube video from Sam Witteveen: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video introduces **SenseNova Loop-9B**, a new "in-between" looped model from SenseTime, positioned between NVIDIA's Dory 4B and Thinking Machines' Inkling 2 Mini. The speaker explores the model's architecture, memory footprint, training origins, and performance compared to existing models.

### Key Points Discussed:
* **Model Characteristics & Size:** SenseNova Loop-9B is a dense ~9B parameter model that requires about 6GB of memory (for the 4-bit version plus KV cache) and can run comfortably on a 12GB GPU.
* **Architecture & Looping:** The model uses a looped architecture, executing 24 middle layers twice (layers 4-27), resulting in 56 layer runs per token. It incorporates Manifold-Constrained Hyper-Connections (mHC), a technique adapted from DeepSeek to stabilize hidden-state streams across loops. Unlike other models, its loop count is fixed at two and cannot be adjusted by the user.
* **Origins & Training:** The speaker reveals through GitHub discussions that SenseNova Loop-9B was not trained from scratch; rather, its training was initialized from post-trained **Qwen3.5-9B** weights and then retrofitted with a loop and mHC.
* **Performance & Benchmarks:** SenseTime claims the model is competitive with Qwen3.8-27B across several benchmarks. However, the speaker's tests show that while SenseNova Loop-9B performs well on certain tasks, it occasionally gets stuck in repetitive loops on complex prompts (like web development tasks) and is outperformed by Inkling at multiple loops or Qwen3.5-9B in terms of efficiency and avoiding repetitive outputs.
* **Hardware Compatibility:** The model's 4-bit quantization makes it accessible for users with smaller 8GB to 16GB GPUs, addressing a real demand for looped models on modest hardware.

### Conclusions & Takeaways:
SenseNova Loop-9B is an impressive proof of concept showing that loops can be retrofitted onto existing dense models like Qwen3.5-9B, enabling strong performance on smaller hardware footprints. While it is not a direct "killer" of larger models like Qwen3.8-27B, it offers a compelling alternative for users with limited GPU resources, provided they use the appropriate tooling (such as llama.cpp forks) once full support is merged.

### Video Description & Links
#### Description
In this video I look at SenseNova Loop-9B which fits in nicely between NVIDIA's Dory 4B and the previous Inkling 2 Mini from Thinking Machines

HF: https://huggingface.co/sensenova/SenseNova-Loop-9B
GitHub: https://github.com/OpenSenseNova/SenseNova-Loop

🕵️ Interested in building LLM Agents? Fill out the form below

👨‍💻Github:
https://github.com/samwit/llm-tutorials

⏱️Time Stamps:
00:00 Intro: SenseNova Loop-9B
01:52 SenseTime’s claim and the Qwen3.5-9B base
02:32 Apache 2.0, 256K context
03:05 Preview vs final release benchmarks
03:41 Official AWQ and GGUF
04:20 Dory vs Loop-9B vs Inkling 2 Mini
05:12 Memory: quants and VRAM
06:29 How the loop works
07:51 Manifold-constrained Hyper-connections
11:59 SenseTime’s benchmarks vs Qwen3.8-27B
12:45 Who is this model for?
14:08 What this means for looped models
15:14 Demo
18:39 Verdict
19:06 Wrap-up

#### Tags
`SenseNova Loop-9B`, `SenseNova`, `SenseTime`, `looped model`, `looped transformer`, `looped LLM`, `latent reasoning`, `mHC`, `manifold constrained hyper connections`, `Qwen3.5-9B`, `Qwen 3.5 9B`, `Qwen3.8-27B`, `NVIDIA Dory`, `Nemotron Labs Dory`, `Inkling 2 Mini`, `Thinking Machines`, `local LLM`, `open source LLM`, `Apache 2.0`, `GGUF`, `AWQ`, `llama.cpp`, `9B model`, `small LLM`, `run LLM locally`, `AI model review`

#### URLs
- https://huggingface.co/sensenova/SenseNova-Loop-9B
- https://github.com/OpenSenseNova/SenseNova-Loop
- https://github.com/samwit/llm-tutorials
