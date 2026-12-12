---
selected-topic: "AI & Agents"
wiki-ready: true
review-status: "approved"
lab-review-id: bd1fbafe0daa596dedc8
suggested-topic: "AI & Agents"
domain: "ai-agents"
title: "Qwen4-35B-A3B Locally on CPU or 8GB VRAM in Windows and Linux"
date: 2026-12-05
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.8 Flash"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-12-05-8QLx6n5mhAk-Qwen4-35B-A3B-Locally-on-CPU-or-8GB-VRAM-in-Windows-and"
---
## Qwen4-35B-A3B Locally on CPU or 8GB VRAM in Windows and Linux
**Clip title:** Qwen4-35B-A3B Locally on CPU or 8GB VRAM in Windows and Linux
**Author / channel:** Fahd Mirza
**URL:** https://www.youtube.com/watch?v=8QLx6n5mhAk
**Credibility:** Commentary (tier 1 of 5). YouTube video from Fahd Mirza: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video demonstrates how to run the Qwen4-35B-A3B Mixture of Experts (MoE) language model locally on consumer-grade hardware across Windows and Linux environments. The presenter addresses viewer inquiries regarding running the model on CPUs or commodity GPUs with limited VRAM. Throughout the demonstration, practical deployment methods, memory requirements, and performance tradeoffs associated with various quantized versions are examined.

On Windows, the presenter showcases how to set up the model using LM Studio. Viewers are instructed to update runtime extensions through PowerShell using the command line before downloading quantized GGUF weights, specifically highlighting Unsloth’s quantizations. The speaker notes that while the model can execute entirely on a system CPU with standard RAM, response times can be impractically slow, taking several minutes for simple outputs. Offloading layers to a GPU significantly accelerates performance, allowing the model to run on hardware with under 12GB of VRAM depending on the context window configuration.

For Linux users, the video outlines running the model using both compiled llama.cpp and Ollama. The presenter walks through compiling llama.cpp from source to ensure support for the newly released architecture, demonstrating a GGUF quantization served via llama-server that consumed roughly 8GB of VRAM on an Nvidia RTX A6000 GPU. Alternatively, the host demonstrates downloading and serving the Q4_K_M quantized variant through Ollama, which occupied approximately 24GB to 25GB of VRAM during execution.

To test real-world performance, the presenter evaluates the model on complex prompts, such as generating an interactive single-file HTML/JavaScript simulation and writing regional jokes. The video concludes that while quantizations make it viable to run the large 35B-parameter model on consumer hardware, users should anticipate tradeoffs: CPU execution requires considerable patience due to extended generation times, and smaller quantizations exhibit noticeable drops in reasoning and humor quality compared to the full-precision model.

### Video Description & Links
#### Description
This video shows how to run Qwen4-35B-A3B locally on windows CPU.

#Qwen4-35B-A3B #Qwen4moe #qwen4 

▶ LinkedIn:    / fahdmirza  
▶ YouTube:    / @fahdmirza  

0:00 Qwen4 on CPU on Windows
4:27 Qwen4 on 8GB VRAM on Linux
6:33 Performance Test
7:45 Qwen4 with Ollama
9:52 Final thoughts

▶ https://huggingface.co/Qwen/Qwen4-35B-A3B

All rights reserved © Fahd Mirza

#### URLs
- https://huggingface.co/Qwen/Qwen4-35B-A3B
