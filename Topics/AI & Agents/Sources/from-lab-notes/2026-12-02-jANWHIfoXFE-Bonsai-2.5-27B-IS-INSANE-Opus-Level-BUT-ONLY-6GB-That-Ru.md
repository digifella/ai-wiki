---
selected-topic: "AI & Agents"
wiki-ready: true
review-status: "approved"
lab-review-id: 0561f3bdd3de21f681a9
suggested-topic: "Tools, Platforms & Infrastructure"
domain: "ai-agents"
title: "Bonsai 2.5 27B IS INSANE! Opus Level BUT ONLY 6GB & That Runs on ONE GPU! (Fully Tested)"
date: 2026-12-02
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.5 Flash-Lite"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-12-02-jANWHIfoXFE-Bonsai-2.5-27B-IS-INSANE-Opus-Level-BUT-ONLY-6GB-That-Ru"
---
## Bonsai 2.5 27B IS INSANE! Opus Level BUT ONLY 6GB & That Runs on ONE GPU! (Fully Tested)
**Clip title:** Bonsai 2.5 27B IS INSANE! Opus Level BUT ONLY 6GB & That Runs on ONE GPU! (Fully Tested)
**Author / channel:** WorldofAI
**URL:** https://www.youtube.com/watch?v=jANWHIfoXFE
**Credibility:** Commentary (tier 1 of 5). YouTube video from WorldofAI: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video discusses the release of Ternary Bonsai 2.5 27B by PrismML, a new 27 billion parameter model compressed to 5.9 GB, enabling it to run on standard consumer graphics cards. Built on Qwen 3.8 27B, the model utilizes ternary quantization where weights are represented as -1, 0, or 1, resulting in approximately 1.76 bits per weight. This compression makes the model nine times smaller than its full-precision counterpart while retaining native tool-calling capabilities, a 262k token context window, and improved performance in multi-turn tasks.

The video highlights the model's capabilities through local testing on an NVIDIA RTX 4090, demonstrating successful frontend web development tasks, SVG generation, and complex debugging. In tests involving pytest failure resolution, Ternary Bonsai 2.5 successfully reproduced, fixed, and verified bugs using 180 tool calls offline. Additionally, the model achieves impressive decoding speeds, reaching up to 204 tokens per second on an RTX 4090 and 291 tokens per second on an H100.

The speaker concludes that Ternary Bonsai 2.5 represents a significant advancement for local, private AI models. While it does not fully replace larger full-precision models for highly complex tasks, its ability to generate high-quality frontends and perform coding agent functions with a fraction of the memory footprint makes it a notable development in efficient AI deployment.

### Video Description & Links
#### Description
🚨 TERNARY BONSAI 2.5 27B IS HERE AND IT'S INSANE! PrismML just compressed Qwen 3.8 27B into a 5.9 GB ternary model that runs on a single consumer GPU, with near full-precision agentic tool calling, 75.6 on SWE-bench Verified, and a built-in draft head for blazing fast local inference. I ran it on my own RTX 4090!

🚨 Everything you're about to see, I tested locally on my own GPU. If you want to run tests like these yourself, or test models on whatever you actually use them for! → https://www.woaibench.ai/

[Must Watch]: 
QWEN 4 Preview IS INSANE! First Look at Qwen 4 Max & 27B! Greatest Open Model Ever!: https://youtu.be/LJa_k2JyFsk 
GPT-6.1 Sol IS INSANE! + OpenAI's DevDay: Dots, Pro 500, Ultrafast, Codex & More! AI NEWS: https://youtu.be/uJNP_FdlR3I 

📌 LINKS & RESOURCES 
World of AI Benchmark: https://www.woaibench.ai/ 
Whitepaper: https://github.com/PrismML-Eng/Bonsai-demo/blob/main/bonsai-2-5-27b-whitepaper.pdf 
Models: https://huggingface.co/collections/prism-ml/bonsai-25-27b GitHub (setup scripts): https://github.com/PrismML-Eng/Bonsai-demo WebGPU Demo: https://prismml-eng.github.io/Talk/ Docs: https://docs.prismml.com https://x.com/redStapler_twit/status/2125820305415524774 https://x.com/cclainstone/status/2126677496586477955 https://x.com/cclainstone/status/2126246030282813651 https://x.com/cclainstone/status/2125741466710581362 https://x.com/DogukanUrker/status/2125316772676980825 https://x.com/anvie/status/2125815555995349242 https://x.com/atasrb/status/2125561888855511203 https://x.com/pratikg/status/2125422996777324683 
Music: "Techno Fest Vibes" by Alejandro Magaña (Mixkit)

In today's video, we're taking a look at PrismML's brand new Ternary Bonsai 2.5 27B, a 27 billion parameter model where every weight is -1, 0 or +1, squeezed into just 5.9 GB so it runs on a single consumer graphics card!

It nearly matches full-precision Qwen 3.8 on agentic tool calling (77.2 vs 77.7), jumps from 51.2 to 90.5 on AppWorld, and hits 204 tokens per second on an RTX 4090 with its built-in draft head.

I ran it on my own RTX 4090 with frontend tests, a GPU landing page, a React + GSAP site, a dashboard, an SVG, a Minecraft-style voxel world and a zombie shooter, plus PrismML's official demos and community tests from an RTX 3060 to a Mac mini.

Could a 6 GB model be the future of private, local AI coding? Let's break it down!

💬 What do you think? Would you run a 27B model locally on your own GPU? Let me know in the comments!

0:00 - Intro
1:18 - What Is Ternary Bonsai?
2:22 - Benchmarks
3:18 - Official Demos
5:45 - Speed Tests
7:30 - How To Run It
8:15 - My RTX 4090 Tests
11:36 - Minecraft & Zombie Games
13:32 - Community Tests
15:52 - Verdict
16:25 - Outro

#TernaryBonsai #PrismML #Bonsai #LocalAI #OpenSourceAI #Qwen #LLM #AICoding #RTX4090 #worldofai

Tags
Ternary Bonsai 2.5,Ternary Bonsai 2.5 27B,Bonsai 2.5,PrismML,PrismML Bonsai,ternary model,1.58 bit model,1-bit LLM,ternary LLM,Qwen 3.8 27B,local AI,local LLM,run AI locally,RTX 4090 AI,llama.cpp,GGUF,MLX,small AI model,best local model,open source AI,open weight models,AI coding,agentic coding,SWE-bench,AppWorld,multi-token prediction,speculative decoding,Claude Haiku 5.5,Inkling 2 Mini,AI news,AI models 2026,World of AI

#### Tags
`local llm`, `qwen 3.8 27b`, `local ai`, `qwen 4 27b`, `gemma 5`, `Ternary Bonsai 2.5`, `Ternary Bonsai 2.5 27B`, `Bonsai 2.5`, `PrismML`, `PrismML Bonsai`, `ternary model`, `1.58 bit model`, `1-bit LLM`, `ternary LLM`, `Qwen 3.8 27B`, `local AI`, `local LLM`, `run AI locally`, `RTX 4090 AI`, `llama.cpp`, `GGUF`, `MLX`, `small AI model`, `best local model`, `open source AI`, `open weight models`, `AI coding`, `agentic coding`, `SWE-bench`, `Inkling 2 Mini`, `AI news`, `AI models 2026`, `World of AI`, `bonsai 2.5 27b`, `best local ai`

#### URLs
- https://www.woaibench.ai/
- https://youtu.be/LJa_k2JyFsk
- https://youtu.be/uJNP_FdlR3I
- https://github.com/PrismML-Eng/Bonsai-demo/blob/main/bonsai-2-5-27b-whitepaper.pdf
- https://huggingface.co/collections/prism-ml/bonsai-25-27b
- https://github.com/PrismML-Eng/Bonsai-demo
- https://prismml-eng.github.io/Talk/
- https://docs.prismml.com
- https://x.com/redStapler_twit/status/2125820305415524774
- https://x.com/cclainstone/status/2126677496586477955
- https://x.com/cclainstone/status/2126246030282813651
- https://x.com/cclainstone/status/2125741466710581362
- https://x.com/DogukanUrker/status/2125316772676980825
- https://x.com/anvie/status/2125815555995349242
- https://x.com/atasrb/status/2125561888855511203
- https://x.com/pratikg/status/2125422996777324683
