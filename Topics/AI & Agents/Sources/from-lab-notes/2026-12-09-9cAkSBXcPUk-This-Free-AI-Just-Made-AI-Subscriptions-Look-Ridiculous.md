---
selected-topic: "AI & Agents"
wiki-ready: true
review-status: "approved"
lab-review-id: 70cda5dbb258a885789a
suggested-topic: "Business & Strategy"
domain: "ai-agents"
title: "This Free AI Just Made AI Subscriptions Look Ridiculous"
date: 2026-12-09
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.8 Flash"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-12-09-9cAkSBXcPUk-This-Free-AI-Just-Made-AI-Subscriptions-Look-Ridiculous"
---
## This Free AI Just Made AI Subscriptions Look Ridiculous
**Clip title:** This Free AI Just Made AI Subscriptions Look Ridiculous
**Author / channel:** Two Minute Papers
**URL:** https://www.youtube.com/watch?v=9cAkSBXcPUk
**Credibility:** Commentary (tier 1 of 5). YouTube video from Two Minute Papers: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video discusses the release and architecture of Qwen4 35B, an open-weights Mixture-of-Experts (MoE) artificial intelligence model. The speaker highlights its impressive coding capabilities, including its ability to generate functional video games, visualizations, and complex web designs. Furthermore, the model is praised for being released under an Apache 2.0 license, which permits unrestricted commercial use, fine-tuning, and modification without subscription fees or token quotas.

A primary technical focus of the video is explaining why the model takes up approximately 44 GB of space despite being a 35-billion-parameter MoE architecture. The speaker explains that Qwen4 incorporates an extensive n-gram embedding lookup table placed near the initial layers, allowing it to rapidly retrieve common multi-word phrases. Because this lookup table handles basic memorization cheaply, the model's core expert layers can focus entirely on reasoning. Crucially, the video explains that this large lookup structure can be offloaded to an SSD drive, reducing active memory requirements so the model can run within 24 GB of GPU VRAM or on consumer systems such as a 32 GB MacBook Air.

In terms of performance, the speaker cites benchmark data indicating that Qwen4 rivals models three to four times its size on intelligence indices while maintaining low hallucination rates. However, several limitations are also addressed, such as the model's tendency to overthink reasoning steps and its inability to match frontier proprietary models like Gemini Hydrogen on intricate tasks such as complex physics simulations. The speaker concludes by advising viewers to evaluate the model on cloud platforms before committing to expensive local hardware upgrades.

### Video Description & Links
#### Description
📝 Qwen 4 35B is available here:
https://huggingface.co/Qwen/Qwen4-35B-A3B

Adam Bridges, B Shang, Carlos Galarza, Christian Ahlin, Eric Tyson, Juan Benet, Lukas Biewald, Michael Tedder, Owen Skarpness, Ryan Stankye, Shawn Becker, Steef, Taras Bobrovytsky, Tazaur Sagenclaw, Tybie Fitzhugh, Ueli Gallizzi

#### Tags
`ai`

#### URLs
- https://huggingface.co/Qwen/Qwen4-35B-A3B
