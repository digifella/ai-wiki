---
selected-topic: "Tools & Platforms"
wiki-ready: true
review-status: "approved"
lab-review-id: 1fc2175281fbf3b58b11
suggested-topic: "Tools, Platforms & Infrastructure"
domain: "tools-platforms"
title: "Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare"
date: 2026-11-29
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.5 Flash-Lite"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-11-29-cYcYfM9Mvwo-Why-Cloudflare-Became-a-Neolab-Michelle-Chen-Cloudflare"
---
## Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare
**Clip title:** Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare
**Author / channel:** AI Engineer
**URL:** https://www.youtube.com/watch?v=cYcYfM9Mvwo
**Credibility:** Commentary (tier 1 of 5). YouTube video from AI Engineer: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
In this video, Michelle Chen traces Cloudflare's evolution from a Content Delivery Network (CDN) into what she terms a "neolab" — a platform designed for the AI age. Originally focused on edge delivery, Cloudflare expanded its capabilities over the years by introducing compute primitives (like Workers in 2017, Durable Objects, and Containers) and storage solutions (KV, R2, D1) to support full-stack applications at the edge. When the generative AI boom occurred, Cloudflare integrated GPUs into its network via Workers AI, anticipating a future of smaller, more distributed models, though the industry ultimately moved toward larger, trillion-parameter models which Cloudflare also adapted to host.

Chen discusses Cloudflare's shift toward supporting autonomous agents by introducing System One models—specifically models named "Clef" for decision-making and "Clairic" for data extraction. These models provide a fast, cost-effective alternative to large language models (LLMs) for tasks that do not require complex reasoning, significantly reducing token usage and latency. A live demonstration showcased how combining System One models with LLMs in an agent workflow for CI triage achieves faster and cheaper results compared to relying solely on giant LLMs. Chen concludes by emphasizing the importance of adaptability in the fast-changing AI landscape and encourages developers to leverage these new paradigms for agent-based applications.

### Video Description & Links
#### Description
Cloudflare bet early that AI models would get smaller and network latency would matter. Instead models grew to trillions of parameters, so Cloudflare pivoted to serving them. Then System 1 decision models arrived, and Cloudflare trained its own over a weekend and shipped four models in three weeks. Michelle Chen, group PM for Workers AI, tells that story and demos Clef and Cleric alongside an LLM on a CI triage task: about 2x faster, 72% cheaper and 94% fewer tokens, with the same answer.

Speaker info:
- https://www.cloudflare.com

Timestamps:
0:00 - Why Cloudflare became a neolab
1:42 - From CDN to edge infrastructure
2:27 - Workers and compute primitives
3:12 - Storage for full-stack apps
3:57 - Workers AI bets on small models
4:42 - Models got bigger instead
6:12 - Serving trillion-parameter models
7:42 - Waiting for the east wind
8:27 - System 1 models arrive
9:57 - Training Clef in 48 hours
11:27 - Cleric, the extraction model
13:46 - Demo: triaging a CI failure
16:46 - 2x faster, 72% cheaper, 94% fewer tokens
17:31 - What people are building
18:16 - Go onwards

#### Tags
`ai`, `ai engineer`, `ai engineering`, `software development`, `tech`, `startups`, `software architecture`, `machine learning`

#### URLs
- https://www.cloudflare.com
