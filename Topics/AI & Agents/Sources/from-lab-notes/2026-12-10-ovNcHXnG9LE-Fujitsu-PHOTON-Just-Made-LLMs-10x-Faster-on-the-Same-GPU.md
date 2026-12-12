---
selected-topic: "AI & Agents"
wiki-ready: true
review-status: "approved"
lab-review-id: 1ee5c6786c78ca86fe02
suggested-topic: "AI & Agents"
domain: "ai-agents"
title: "Fujitsu PHOTON Just Made LLMs 10x Faster on the Same GPUs"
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
  - "lab-notes/2026-12-10-ovNcHXnG9LE-Fujitsu-PHOTON-Just-Made-LLMs-10x-Faster-on-the-Same-GPU"
---
## Fujitsu PHOTON Just Made LLMs 10x Faster on the Same GPUs
**Clip title:** Fujitsu PHOTON Just Made LLMs 10x Faster on the Same GPUs
**Author / channel:** Morgans Code
**URL:** https://www.youtube.com/watch?v=ovNcHXnG9LE
**Credibility:** Commentary (tier 1 of 5). YouTube video from Morgans Code: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
According to the video, Fujitsu announced a method capable of accelerating existing open-source AI models by roughly ten times on standard GPUs without sacrificing accuracy. The narrator explains that this performance boost does not stem from new hardware, but rather from mitigating the memory bottleneck caused by the key-value (KV) cache. In standard large language models, the KV cache must store and reload context for every preceding token at each step, consuming massive amounts of GPU memory—particularly on long inputs—and leaving processing cores waiting on data transfers rather than performing computations.

To solve this, the speaker examines the research paper behind the method, known as PHOTON. Instead of retaining every token in full resolution, the system uses a hierarchical summarization technique that the narrator compares to taking high-level notes. By summarizing tokens into compressed groups and generating tokens across groups simultaneously rather than one by one, the architecture significantly reduces memory usage and speeds up text generation. However, the speaker highlights that the original research paper showed moderate accuracy drops on small models up to 1.2 billion parameters, contrasting with Fujitsu's claims that large, converted models maintained full accuracy without publicly releasing the benchmark data.

The video further details the specific benchmark conditions behind Fujitsu's reported speedups, which involved a four-GPU server processing one-million-token contexts where 90% of the data was already cached. The narrator clarifies that this ~10x improvement reflects batch throughput in heavy, agent-style coding workflows rather than individual response latency, and that the speed gains diminish on shorter contexts. The speaker notes that Fujitsu is not alone in tackling this problem, pointing out that models from Qwen and DeepSeek also implement techniques like 4-bit quantization and architectural adjustments to radically shrink the KV cache.

In conclusion, the speaker argues that the AI research race is increasingly pivoting away from simply increasing model parameter sizes toward drastically reducing memory footprints. While an independent developer replicated a 6.4x speedup using the open paper on consumer hardware, the narrator cautions that Fujitsu has not yet released model weights or public test results. Ultimately, the speaker concludes that the real test will be whether real-world model quality holds up once these converted architectures are made available for outside benchmarking.

### Video Description & Links
#### Description
Fujitsu PHOTON claims to make existing open AI models about 10x faster on the same GPUs, and its own PHOTON 35B beat Google's Gemma 4 on 21 of 26 tests in Fujitsu's measurements.

Where does the speed come from, what did the paper give up, and does it hold at the input lengths you actually use?

Chapters
0:00 Fujitsu PHOTON's 10x Speed Claim
0:47 Why Long Inputs Slow LLMs Down
2:04 How PHOTON Folds Tokens Into Notes
3:19 What the PHOTON Paper Gave Up
4:18 Converting Open Models to PHOTON
6:34 PHOTON 35B vs Gemma 4
7:34 Qwen 4 and DeepSeek Shrink the Same Memory
8:29 Is the 10x Real? A Community Rebuild

Key numbers
• The speed comes from memory, not math: the KV cache. Laguna needs about 48 KB per token at 16-bit, about 50 GB for one 1M-token session (our arithmetic)
• PHOTON packs every 4 tokens into a summary and every 4 summaries into one note
• Paper (1.2B model, about 2,000-token inputs): about 11x less memory per request, 40x+ more output; HellaSwag 45.7 → 40.7, SciQ 81.5 → 69.3
• Converted models (Fujitsu's test, ~1M tokens, 4 GPUs, 90% cached): Laguna 11.4x, Inkling 2 Small 9.3x
• Speedup by input length (Laguna): 262K → 5.2x, 524K → 9.2x, 1M → 11.4x
• Kozuchi PHOTON 35B vs Gemma 4 26B: 56.5% vs 37.6% average over 26 tests, up to 8.3x faster (Fujitsu's measurements, conditions not given)
• Community rebuild (PHOTON Rebuilt, one RTX 5090, Inkling 2 Mini, 20K tokens): 6.4x faster to finish, about 90% less KV memory, two quick checks, no benchmark

Notes
Every Fujitsu PHOTON speed and score here is Fujitsu's own test or the paper's. "10x" means more total output from the same server across many requests, not one answer arriving 10x sooner. No weights, code or release date have been published; Fujitsu is running customer trials. I ran none of these models myself.

Would you trade some accuracy for 10x more long-context throughput? Tell me in the comments.

Sources
Fujitsu press release (Dec 4, 2026): https://global.fujitsu/en-global/pr/news/2026/12/04-02
Same release (English, ACN Newswire): https://en.acnnewswire.com/press-release/english/112085/
Japanese release, speedup chart: https://global.fujitsu/ja-JP/pr/news/2026/12/04-02
PHOTON paper (arXiv 2512.20687): https://arxiv.org/abs/2512.20687
ACL 2026: https://aclanthology.org/2026.acl-long.1778/
Laguna S 2.1 (Poolside): https://huggingface.co/poolside/Laguna-S-2.1
Inkling 2 Small (Thinking Machines Lab): https://thinkingmachines.ai/model-card/inkling-2-small/
Qwen 4 (Qwen): https://huggingface.co/blog/qwen4
DeepSeek V4: https://arxiv.org/abs/2606.19348
PHOTON Rebuilt (community): https://github.com/kiyo2010/Fujitsu-Kozuchi-PHOTON-Rebuilt-Ver
PHOTON Rebuilt results: https://note.com/kiyo_shin/n/n65182286adea
Fugaku, TOP500 #1 (2020): https://info.archives.global.fujitsu/global/about/resources/news/press-releases/2020/0622-01.html

Voice and synthesis
Narration synthesized from a reference recording of speaker 9017 in the Hi-Fi Multi-Speaker English TTS Dataset (Bakhturina, Lavrukhin, Ginsburg and Zhang; audio from LibriVox), licensed CC BY 4.0: https://www.openslr.org/109/ · https://creativecommons.org/licenses/by/4.0/

#FujitsuPHOTON #LocalAI #LLM #Gemma4 #AI

#### Tags
`AI news`, `AI coding`, `AI coding agents`, `coding with AI`, `AI developer tools`, `AI models`, `LLMs`, `local AI`, `local LLMs`, `open source AI`, `open weight models`, `DeepSeek`, `Claude`, `ChatGPT`, `Qwen`, `Gemini`, `AI benchmarks`, `AI model comparisons`, `software engineering`, `developer productivity`, `coding tutorials`, `AI tools`, `LM Studio`, `Ollama`, `llama.cpp`, `AI APIs`, `agentic coding`, `AI programming`

#### URLs
- https://global.fujitsu/en-global/pr/news/2026/12/04-02
- https://en.acnnewswire.com/press-release/english/112085/
- https://global.fujitsu/ja-JP/pr/news/2026/12/04-02
- https://arxiv.org/abs/2512.20687
- https://aclanthology.org/2026.acl-long.1778/
- https://huggingface.co/poolside/Laguna-S-2.1
- https://thinkingmachines.ai/model-card/inkling-2-small/
- https://huggingface.co/blog/qwen4
- https://arxiv.org/abs/2606.19348
- https://github.com/kiyo2010/Fujitsu-Kozuchi-PHOTON-Rebuilt-Ver
- https://note.com/kiyo_shin/n/n65182286adea
- https://info.archives.global.fujitsu/global/about/resources/news/press-releases/2020/0622-01.html
- https://www.openslr.org/109/
- https://creativecommons.org/licenses/by/4.0/
