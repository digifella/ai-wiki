---
selected-topic: "AI & Agents"
wiki-ready: true
review-status: "approved"
lab-review-id: a58942c2f452907df2e7
suggested-topic: "Undecided"
domain: "ai-agents"
title: "Qwen4-35B-A3B on Basalt: Up to 927 tok/s Decode Locally"
date: 2026-12-11
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.8 Flash"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-12-11-xmkzoZq64fg-Qwen4-35B-A3B-on-Basalt-Up-to-927-toks-Decode-Locally"
---
## Qwen4-35B-A3B on Basalt: Up to 927 tok/s Decode Locally
**Clip title:** Qwen4-35B-A3B on Basalt: Up to 927 tok/s Decode Locally
**Author / channel:** Fahd Mirza
**URL:** https://www.youtube.com/watch?v=xmkzoZq64fg
**Credibility:** Commentary (tier 1 of 5). YouTube video from Fahd Mirza: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video discusses Basalt, a local inference engine built specifically for Nvidia Blackwell GPUs, tested using the Qwen-4-35B-A3B variant. The speaker demonstrates running Basalt locally, highlighting its hardware requirements, NVFP4 model file format, and efficient VRAM management.

Key points include:
- Basalt is designed exclusively for Nvidia Blackwell GPUs and utilizes a mixture-of-experts model approach where experts are kept on the GPU or system memory as needed.
- The model runs fully on a single Blackwell card with OpenAI- and Anthropic-compatible APIs.
- The video demonstrates a test where Basalt is given an image of a belly dancer and a prompt to generate a full HTML/JS animation of the dancer based on the reference image.
- Performance statistics show high token generation speeds (e.g., around 400+ tokens per second) and efficient VRAM usage (around 21-22 GB of VRAM), with low latency in processing large prompts.

The speaker concludes by noting that while Basalt offers impressive performance and fast decoding speeds, it requires high-end hardware (specifically Nvidia Blackwell GPUs), which can be costly. However, it provides an efficient way to run large language models with image input support locally.

### Video Description & Links
#### Description
This video tests Qwen4-35B-A3B for Basalt, on Blackwell locally.

#basalt #qwen4 

▶ LinkedIn:    / fahdmirza  
▶ YouTube:    / @fahdmirza  

0:00 Intro
0:35 What is Basalt
2:00 Serving the model
3:08 First Hermes prompt
3:20 Dashboard and tok/s
4:25 Belly dancer test
8:45 Final thoughts

▶ https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt

All rights reserved © Fahd Mirza

#### URLs
- https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt
