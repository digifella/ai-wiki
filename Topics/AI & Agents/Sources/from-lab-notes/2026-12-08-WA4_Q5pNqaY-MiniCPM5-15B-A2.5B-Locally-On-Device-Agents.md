---
selected-topic: "AI & Agents"
wiki-ready: true
review-status: "approved"
lab-review-id: 88ca4b10684eed4db520
suggested-topic: "Science, Physics & Research"
domain: "ai-agents"
title: "MiniCPM5 15B-A2.5B Locally: On-Device Agents"
date: 2026-12-08
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.8 Flash"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-12-08-WA4_Q5pNqaY-MiniCPM5-15B-A2.5B-Locally-On-Device-Agents"
---
## MiniCPM5 15B-A2.5B Locally: On-Device Agents
**Clip title:** MiniCPM5 15B-A2.5B Locally: On-Device Agents
**Author / channel:** Fahd Mirza
**URL:** https://www.youtube.com/watch?v=WA4_Q5pNqaY
**Credibility:** Commentary (tier 1 of 5). YouTube video from Fahd Mirza: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video reviews and tests MiniCPM5 (specifically MiniCPM5-15B-A2.5B), a Mixture-of-Experts (MoE) language model developed by OpenBMB. The speaker explains that the model comprises 15 billion total parameters, with only 2.5 billion activated per token, making it efficient for running locally on consumer hardware. Designed with agent workflows, tool-calling, an extended context window, and an internal "thinking" mode in mind, the model is demonstrated running locally using llama.cpp on an Nvidia GPU.

To evaluate its practical abilities, the presenter subjects the model to several technical challenges. In the first test, MiniCPM5 is deployed via a configured Hermes agent to diagnose and fix a financial calculation bug in a full-stack transit fare application called DanfoLink. The speaker highlights that while the model engaged in a lengthy thinking process, it accurately identified the rounding issue, implemented a fix using the largest-remainder method, verified the solution, and successfully balanced the ledger. However, in a second test asking the model to generate a self-contained HTML5 animation of a rotating doner kebab with procedural visual effects, the model failed, producing an abstract V-shaped graphic rather than the requested simulation.

In further assessments, the video evaluates the model's multilingual generation and general software design capabilities. When tasked with inventing lipstick brand names across dozens of global languages, the model followed the formatting instructions but exhibited weak creativity, often outputting direct translations of color words or repeating outputs across different languages. Conversely, in a subsequent coding task requiring an office meeting room booking tool in a single HTML file, MiniCPM5 produced a functional, well-structured, two-tab application with clean input forms and a timeline view.

Reviewing comparative benchmark radar charts alongside the practical tests, the presenter notes that MiniCPM5 demonstrates solid competitive metrics in math, tool usage, and coding tasks against other open models, though it falls behind competitors like Qwen and Gemma in instruction following. The speaker concludes that while MiniCPM5 shows strong potential as a lightweight local coding and debugging agent, its performance remains uneven across complex visual generation and multilingual reasoning tasks.

### Video Description & Links
#### Description
This video installs & tests OpenBMB's MiniCPM5-15B-A2.5B

#minicpm5 

▶ LinkedIn:    / fahdmirza  
▶ YouTube:    / @fahdmirza  

▶ https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B

All rights reserved © Fahd Mirza

#### URLs
- https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B
