---
selected-topic: "Tools & Platforms"
wiki-ready: true
review-status: "approved"
lab-review-id: 528e85bd4b7c4c63af46
suggested-topic: "AI & Agents"
domain: "tools-platforms"
title: "I Tested IBM’s Free Docling V2 Models on 110 Pages"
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
  - "lab-notes/2026-12-09-8YHbaulLXAM-I-Tested-IBMs-Free-Docling-V2-Models-on-110-Pages"
---
## I Tested IBM’s Free Docling V2 Models on 110 Pages
**Clip title:** I Tested IBM’s Free Docling V2 Models on 110 Pages
**Author / channel:** Sam Witteveen
**URL:** https://www.youtube.com/watch?v=8YHbaulLXAM
**Credibility:** Commentary (tier 1 of 5). YouTube video from Sam Witteveen: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video addresses the persistent failure modes of document extraction in Retrieval-Augmented Generation (RAG) pipelines, where traditional plain-text extractors lose layout context, scramble headers, and destroy table structures. The speaker demonstrates how this loss of information causes RAG systems to confidently retrieve incorrect context and answer queries inaccurately. To resolve this bottleneck, the presenter introduces IBM’s release of Granite Docling V2, a pair of open-source, Apache 2.0-licensed vision-language models engineered to convert raw document images directly into structured, machine-readable representations in a single pass.

Tracing the evolution of the project from IBM Research's earlier multi-model pipelines to SmolDocling, the speaker details how Granite Docling V2 replaces fragmented OCR and layout tools with a unified architecture. IBM released two main open-weight variants: a flagship 2B model (2.2 billion parameters) and a lightweight 500M model (0.54 billion parameters). Both models natively output DocLang—a standardized, XML-like markup format backed by an industry working group within the Linux Foundation. The presenter highlights performance optimizations, noting that both models leverage multi-token prediction heads for speculative decoding, while the 500M version incorporates a lightweight density router to dynamically allocate vision tokens based on whether a page section is sparse or dense.

Through side-by-side tests and benchmark evaluations on suites like olmOCR-bench and DP-Bench, the speaker showcases significant gains over earlier versions, particularly in parsing aligned LaTeX equations, handwritten tables, cropped figures, and non-Latin scripts across twelve languages. The speaker concludes that the 500M model serves as the practical sweet spot for enterprise ingestion due to its balance of near-flagship accuracy and high throughput (processing up to 18.5 pages per second on an H100 GPU). The video recommends deploying the 500M model as the default parser for large archives while reserving the larger 2B model to handle degraded scans or complex edge cases.

### Video Description & Links
#### Description
IBM just released two new Granite Docling models (2B and 500M) that turn a page image into a structured document. In the video I look at what’s new, then test both against the old Granite Docling on equations, handwriting, pictures and my own 110-page benchmark, to see whether the small one is good enough for your RAG pipeline.

Granite Docling V2 2B: https://huggingface.co/ibm-granite/granite-docling-v2-2b
Granite Docling V2 500M: https://huggingface.co/ibm-granite/granite-docling-v2-500m
Demo Space: https://huggingface.co/spaces/ibm-granite/granite-docling-v2-playground
Granite Docling collection: https://huggingface.co/collections/ibm-granite/granite-docling-682b8c766a565487bcb3ca00
IBM blog on Hugging Face: https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
Tech report: https://arxiv.org/abs/2611.37727
Docling (GitHub): https://github.com/docling-project/docling
Docling docs: https://docling-project.github.io/docling/

🕵️ Interested in building LLM Agents? Fill out the form below

👨‍💻Github:
https://github.com/samwit/llm-tutorials

⏱️Time Stamps:
0:00 Intro
1:05 IBM’s Granite Docling V2
3:57 Two models: 2B and 500M
5:20 IBM’s benchmark numbers
5:50 Why the 500M is the interesting
6:40 Tile router and multi-token prediction
10:00 Demo: three models side by side
13:22 My own benchmark
14:54 Should you switch?
15:40 Takeaways

#### Tags
`granite docling`, `docling`, `granite docling v2`, `ibm granite docling`, `docling tutorial`, `docling rag`, `ibm granite`, `document parsing`, `document parsing for rag`, `pdf to markdown`, `pdf to markdown python`, `ocr model`, `best ocr model`, `local ocr model`, `rag tables`, `pdf table extraction`, `vision language model`, `doclang`, `granite docling 2b`, `granite docling 500m`, `docling python`, `document ai`, `open source ocr`, `hugging face`, `vllm`, `olmocr`, `handwriting ocr`

#### URLs
- https://huggingface.co/ibm-granite/granite-docling-v2-2b
- https://huggingface.co/ibm-granite/granite-docling-v2-500m
- https://huggingface.co/spaces/ibm-granite/granite-docling-v2-playground
- https://huggingface.co/collections/ibm-granite/granite-docling-682b8c766a565487bcb3ca00
- https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
- https://arxiv.org/abs/2611.37727
- https://github.com/docling-project/docling
- https://docling-project.github.io/docling/
- https://github.com/samwit/llm-tutorials
