---
selected-topic: "AI & Agents"
wiki-ready: true
review-status: "approved"
lab-review-id: 65ebefa48d6829f5a168
suggested-topic: "AI & Agents"
domain: "ai-agents"
title: "14 Ways to Run Qwen 4 35B: I Found the Best One for You"
date: 2026-12-10
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.8 Flash"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-12-10-eopp-C9NP78-14-Ways-to-Run-Qwen-4-35B-I-Found-the-Best-One-for-You"
---
## 14 Ways to Run Qwen 4 35B: I Found the Best One for You
**Clip title:** 14 Ways to Run Qwen 4 35B: I Found the Best One for You
**Author / channel:** RepoChad
**URL:** https://www.youtube.com/watch?v=eopp-C9NP78
**Credibility:** Commentary (tier 1 of 5). YouTube video from RepoChad: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video evaluates various local inference engines for running the Qwen4-35B-A3B language model, demonstrating how engine selection significantly impacts token generation and prefill speeds across different hardware setups. The speaker outlines four main architectural factors that differentiate these engines: speculative drafting mechanisms (such as Qwen’s built-in Multi-Token Prediction head versus the third-party DFlash2), supported numeric formats (notably native NVFP4 on Nvidia Blackwell cards), memory offloading efficiency when models exceed VRAM, and the ability to batch concurrent requests. 

According to benchmarks presented in the video, popular everyday tools like Ollama and default LM Studio configurations trailed behind more specialized setups. While Ollama offers ease of use and stability, the speaker notes it lagged in updates and defaulted to slower generation rates. LM Studio matched standalone llama.cpp performance only after manually forcing full GPU offloading to counteract a memory estimation bug. Meanwhile, engines utilizing aggressive CPU/RAM offloading, such as Strata and its forks (Polystrata, RustingStrata), delivered substantial speedups on 8–16 GB GPUs. For single Nvidia RTX 50-series cards, the video highlights Basalt as the fastest performer due to its integration of native NVFP4 and DFlash2 drafting, though it is strictly limited to Blackwell architecture.

For multi-GPU rigs and agentic workloads processing numerous concurrent sub-requests, the speaker reports that server-oriented frameworks like vLLM and SGLang outperformed standard single-request runners, excelling particularly at prompt prefill speeds and deep context handling. Outside Nvidia hardware, the video benchmarks platform-specific engines, finding Splash and oMLX to be the top choices for Apple Silicon Macs, and Gufo and Radiance to offer major advantages on AMD hardware like the Strix Halo and Radeon cards compared to standard ROCm or Vulkan implementations of llama.cpp.

In conclusion, the speaker provides specific recommendations tailored to hardware: LM Studio or Unsloth Desktop for standard desktop users; Strata for 8–16 GB cards; Basalt for RTX 50 series; llama.cpp or Ninfer for single 24 GB cards; vLLM for multi-GPU systems; Splash for modern Macs; and Gufo or Radiance for AMD systems. Viewers are advised to test actual response accuracy alongside speed—especially when using speculative drafters or experimental quantization—and to archive previous installers before updating, as rapid software releases have occasionally introduced performance regressions.

### Video Description & Links
#### Description
Qwen 4 35B A3B runs in more than twenty engines, and on the same machine with the same file, the engine alone can take you from 40 to 250 tokens a second. But there's no single fastest one: the winner flips with your card, how many requests you run at once, and how long your prompts are. Here's every engine worth your time, with real numbers, what each one does best, where each one causes problems, and which one to install on your machine.

THE PICKS
• Just want it working (Windows / Linux): LM Studio with GPU offload pushed to max, or Unsloth Desktop
• One RTX 50 card: Basalt
• 8–16 GB RTX 20 / 30 / 40: Strata, PolyStrata or RustingStrata with Unsloth GGUFs, tail skip off
• 24 GB RTX 3090 / 4090: llama.cpp nightly while it fits; Strata at long context; NInfer fork on a 4090
• Two cards, agents with subagents, or serving people: vLLM (two 16 GB RTX 50s on Linux: capy flash)
• Mac M3+: Splash (standalone or inside LM Studio). Older Mac or Sequoia: oMLX
• Strix Halo: Gufo via Lemonade (one user), llama.cpp ROCm (many requests). R9700: Radiance. 7900 XTX: llama.cpp ROCm up to 128K, Strata past it
• Any hardware, fewest surprises: mainline llama.cpp

THE NUMBERS (owner reports unless marked; model files often differ between engines)
• Same machine, same 4-bit file: LM Studio 40 · Unsloth Desktop 80 · Strata 130 tok/s (Basalt 250 on a tuned build)
• RTX 5070 Ti Laptop 12 GB: Ollama 24 → 52 tuned · Strata 93–144 · Basalt 214–257
• LM Studio default loads 23 of 41 layers: ~22 tok/s → 116–135 with all layers on the card
• RTX 3060 12 GB, same file, 128K: Strata 92 vs llama.cpp 59 tok/s, 4× faster prompt reading
• RTX 5070 Ti 16 GB coding agent: llama.cpp 80 · Strata 150 · Basalt 240
• RTX 5090, Basalt vs Strata: ~540 tok/s flat to 1M vs 375 → 326
• Basalt release notes, RTX 5090: 1,099 (JSON + DFlash2) · 531 conversation · 410 prose · 312 drafter off
• Two RTX 3090s, 100-turn agent replay: vLLM 18 min · ExLlamaV3 25 · llama.cpp 42
• RTX 4090: NInfer fork 378 vs Strata 309 tok/s
• Strix Halo: Gufo 80 · llama.cpp ROCm 42 / Vulkan 45 · vLLM 16; at 32 requests llama.cpp ROCm 122 total
• llama.cpp 8-bit cache fix (7 Dec, nightly b13077+): within ~2% of 16-bit on an RTX 3090 at 64K

CHAPTERS
0:00 Which Qwen 4 engine should you run?
1:39 What makes one engine faster
3:20 Reading the big numbers
4:17 Ollama
5:53 LM Studio and Unsloth Desktop
7:50 llama.cpp
9:19 Strata, PolyStrata, RustingStrata
11:39 Basalt (RTX 50 cards)
13:41 vLLM and SGLang
15:48 capy flash and NInfer
16:42 Macs: Splash and oMLX
17:54 AMD: Gufo, Radiance, 7900 XTX
19:14 Keeping your speed
19:54 Which engine for your machine
21:29 The bigger picture

SOURCES (checked 9 Dec 2026)
Basalt v0.7.0 notes: https://github.com/jesdga95/basalt/releases/tag/v0.7.0
Strata 0.2.29: https://github.com/Niko1221/Strata/releases/tag/v0.2.29
llama.cpp 8-bit cache fix: https://github.com/ggml-org/llama.cpp/pull/33682
llama.cpp DFlash2 PR: https://github.com/ggml-org/llama.cpp/pull/33695
LM Studio offload issue: https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2703
Ollama Qwen 4: https://ollama.com/library/qwen4/tags
vLLM Qwen 4 recipe: https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B
SGLang Qwen 4 cookbook: https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B
Unsloth Qwen 4 + MTP update: https://unsloth.ai/docs/models/qwen4
Splash: https://github.com/incoai/splash
oMLX 0.8.6rc1: https://github.com/jundot/omlx/releases/tag/v0.8.6rc1
capy flash: https://github.com/ValerioDolci/capy-flash
Gufo: https://github.com/gufo-org/gufo/releases/tag/v0.41.0
AMD Lemonade: https://github.com/lemonade-sdk/lemonade/releases/tag/v2026.50.10
Radiance: https://codeberg.org/StillDeadcode/radiance
Strix Halo engine benchmark: https://github.com/nabe2030/qwen4-35b-a3b-gufo_ryzen-ai-max-395
Two-3090 vLLM vs llama.cpp: https://doug.sh/posts/qwen4-vllm-llamacpp-rtx-3090/
Basalt vs Strata, RTX 5090: https://www.mykolaaleksandrov.dev/posts/2026/12/qwen4-basalt-vs-strata/
DGX Spark llama.cpp vs vLLM: https://gpuwerk.com/blog/qwen4-35b-a3b-dgx-spark/
Four ways on a 96 GB card: https://lukaszgawenda.com/benchmarks/results/qwen4-35b-a3b/

📌 Speeds are owners' reports on their own machines, and engines often ran different model files, so read them as ranges. Engines are updating daily: keep the previous installer before you update, and check your answers, not only your speed.

WATCH NEXT
Stop Looking for Qwen 4 35B Quants: https://youtu.be/YOKiEg61svk
Every Way to Make Qwen 4 35B A3B Faster: https://youtu.be/B7PYUpaOjJs
Everything You Need to Know About Looped Qwen 4: https://youtu.be/El7YRX-d_e4

Members get member-only videos and priority replies in the comments.

💬 Which engine are you running, on which card, and how many tokens a second are you getting?

#Qwen4 #LocalAI #LocalLLaMA

#### Tags
`qwen 4`, `qwen4`, `qwen 4 35b a3b`, `qwen 4 ollama`, `qwen 4 lm studio`, `qwen 4 llama.cpp`, `qwen 4 vllm`, `basalt`, `strata`, `splash mlx`, `omlx`, `gufo`, `lemonade amd`, `best llm inference engine`, `fastest local llm`, `ollama vs llama.cpp`, `local llm`, `local ai`, `repochad`

#### URLs
- https://github.com/jesdga95/basalt/releases/tag/v0.7.0
- https://github.com/Niko1221/Strata/releases/tag/v0.2.29
- https://github.com/ggml-org/llama.cpp/pull/33682
- https://github.com/ggml-org/llama.cpp/pull/33695
- https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2703
- https://ollama.com/library/qwen4/tags
- https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B
- https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B
- https://unsloth.ai/docs/models/qwen4
- https://github.com/incoai/splash
- https://github.com/jundot/omlx/releases/tag/v0.8.6rc1
- https://github.com/ValerioDolci/capy-flash
- https://github.com/gufo-org/gufo/releases/tag/v0.41.0
- https://github.com/lemonade-sdk/lemonade/releases/tag/v2026.50.10
- https://codeberg.org/StillDeadcode/radiance
- https://github.com/nabe2030/qwen4-35b-a3b-gufo_ryzen-ai-max-395
- https://doug.sh/posts/qwen4-vllm-llamacpp-rtx-3090/
- https://www.mykolaaleksandrov.dev/posts/2026/12/qwen4-basalt-vs-strata/
- https://gpuwerk.com/blog/qwen4-35b-a3b-dgx-spark/
- https://lukaszgawenda.com/benchmarks/results/qwen4-35b-a3b/
- https://youtu.be/YOKiEg61svk
- https://youtu.be/B7PYUpaOjJs
- https://youtu.be/El7YRX-d_e4
