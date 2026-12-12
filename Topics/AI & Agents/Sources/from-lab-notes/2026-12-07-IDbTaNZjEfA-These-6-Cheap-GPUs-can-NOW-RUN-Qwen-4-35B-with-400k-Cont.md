---
selected-topic: "AI & Agents"
wiki-ready: true
review-status: "approved"
lab-review-id: 0fa7c53e0694d790175b
suggested-topic: "AI & Agents"
domain: "ai-agents"
title: "These 6 Cheap GPUs can NOW RUN Qwen 4 35B with 400k+ Context!"
date: 2026-12-07
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.8 Flash"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-12-07-IDbTaNZjEfA-These-6-Cheap-GPUs-can-NOW-RUN-Qwen-4-35B-with-400k-Cont"
---
## These 6 Cheap GPUs can NOW RUN Qwen 4 35B with 400k+ Context!
**Clip title:** These 6 Cheap GPUs can NOW RUN Qwen 4 35B with 400k+ Context!
**Author / channel:** Weights & Wonders
**URL:** https://www.youtube.com/watch?v=IDbTaNZjEfA
**Credibility:** Commentary (tier 1 of 5). YouTube video from Weights & Wonders: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video examines whether budget and older graphics cards—ranging from a $125 GTX 1660 Super to an RTX 5060—can effectively run modern large language models locally. Specifically, the presenter benchmarks the 4-bit quantized Qwen 4-35B-A3B model, a 35-billion-parameter Mixture-of-Experts (MoE) architecture. The speaker explains that MoE models make local execution feasible on low-VRAM cards because only a fraction of the parameters (roughly 3 billion) are active per token. By placing the model’s dense attention layers and the most frequently used experts in GPU VRAM while offloading the remaining experts and supplementary tables to system RAM or SSD storage, lower-end hardware can process models that would otherwise exceed their memory capacity.

To test six graphics cards (GTX 1660 Super, GTX 1080 Ti, RTX 4060, RTX 3070, RTX 3060 12GB, and RTX 5060), the presenter evaluates generation output speed, prompt processing throughput, and maximum viable context window sizes using both llama.cpp and the Strata inference engine. Across all tested hardware, the presenter reports that Strata substantially outperformed llama.cpp by 1.3 to 2.3 times in generation speeds. Even the lowest-cost card, the GTX 1660 Super, achieved around 30 tokens per second under Strata, while the RTX 5060 topped the benchmark at approximately 104 tokens per second when paired with an Intel Core i9 processor and speculative decoding via the MTP (Multi-Token Prediction) head.

The video also emphasizes the critical role of system RAM and KV cache quantization when working with large context windows. Reducing the KV cache from 16-bit to 8-bit provided significant prompt-processing boosts (between 20% and 37% on RTX cards) and drastically reduced generation slowdowns on systems with limited memory. While the 12GB RTX 3060 was able to reach the model's full context limit of over one million tokens due to its larger VRAM and testing on a 120GB RAM system, the presenter notes that pushing context windows beyond 500,000 tokens on 32GB RAM machines leads to severe memory bottlenecks and extreme processing delays.

In conclusion, the presenter advises viewers on how to choose a card based on their specific budget and workflow needs. Viewers already owning any of the tested cards are encouraged to keep them and utilize Strata with at least 32GB of system RAM. For those looking to purchase, the presenter highlights the GTX 1660 Super as the cheapest entry point, the GTX 1080 Ti as the best value per dollar, and the RTX 3060 12GB or RTX 5060 for users requiring fast prompt ingestion for coding agents or exceptionally large context handling.

### Video Description & Links
#### Description
For local AI, nobody cared about a 125 dollar GTX 1660 Super or a 183 dollar GTX 1080 Ti. The models worth running did not fit on cards like these. Qwen 4 35B-A3B changes that, because most of this model does not have to sit on the graphics card. So I tested six small cards with it, from 6 GB to 12 GB of VRAM.

In this video you will see why a small card can run a 35B model at all, and then every card on two inference engines, llama.cpp and Strata: the output speed, the prompt processing and the largest context window it can hold, out of the box and after tuning. At the end there is one table for all six cards, and which one fits which kind of use.

The cards: GTX 1660 Super 6 GB · GTX 1080 Ti 11 GB · RTX 4060 8 GB · RTX 3070 8 GB · RTX 3060 12 GB · RTX 5060 8 GB. The model: Qwen 4 35B-A3B, the 4-bit GGUF from Unsloth. Prices are used prices from the start of December 2026.

Projects in this video: Qwen 4 35B-A3B (huggingface.co/Qwen/Qwen4-35B-A3B) · Unsloth's GGUF files (huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) · llama.cpp (github.com/ggml-org/llama.cpp) · Strata (github.com/Niko1221/Strata). The benchmark chart is Qwen's own.

Chapters:
0:00 The cards no one cared about
2:02 Why a small card can run this model
4:05 How I tested them
6:38 GTX 1660 Super, 6 GB
8:49 GTX 1080 Ti, 11 GB
11:39 RTX 4060, 8 GB
13:16 RTX 3070, 8 GB
15:22 RTX 3060, 12 GB
17:46 RTX 5060, 8 GB
19:43 The final table
21:03 So, which one is for you?

Music by Lee Rosevere, licensed under CC BY. "Bigger Questions" and "Cloudloop" from Music For Podcasts 6 and "Decompress" from Music For Podcasts 5 (CC BY 4.0); "Places Unseen" from Music For Podcasts 2 (CC BY 3.0), which samples Chris Zabriskie (CC BY). Source: Internet Archive.
Narration uses an AI voice.

#LocalAI #LocalLLM #Qwen4 #GPU #RTX3060

#### Tags
`ai`, `local ai`, `local llm`, `llm`, `artificial intelligence`, `machine learning`, `gpu`, `nvidia`, `qwen`, `qwen 4`, `qwen4`, `qwen 4 35b a3b`, `gtx 1660 super`, `gtx 1080 ti`, `rtx 4060`, `rtx 3070`, `rtx 3060`, `rtx 5060`, `8gb vram`, `12gb vram`, `budget gpu`, `used gpu`, `llama.cpp`, `strata`, `unsloth`, `gguf`, `mixture of experts`, `moe`, `mtp`, `context window`, `kv cache`, `vram`, `ai hardware`, `local ai setup`, `homelab`, `open source ai`, `gpu benchmark`, `inference`, `rtx`, `gtx`, `rtx 5060 ti`, `ai news`, `local ai for coding`, `local ai agent setup`
