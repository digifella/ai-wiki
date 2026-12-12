---
selected-topic: "AI & Agents"
wiki-ready: true
review-status: "approved"
lab-review-id: 6ed9728e055a394086c3
suggested-topic: "AI & Agents"
domain: "ai-agents"
title: "Unlimited SVG - OCR Learns to Draw"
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
  - "lab-notes/2026-12-07-Fz2aDazr-B4-Unlimited-SVG---OCR-Learns-to-Draw"
---
## Unlimited SVG - OCR Learns to Draw
**Clip title:** Unlimited SVG - OCR Learns to Draw
**Author / channel:** Sam Witteveen
**URL:** https://www.youtube.com/watch?v=Fz2aDazr-B4
**Credibility:** Commentary (tier 1 of 5). YouTube video from Sam Witteveen: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video focuses on Unlimited SVG, an open-weights model developed by Baidu’s ERNIE team designed to convert images into structured, layered, and fully editable SVG code. Released under an MIT license, the model features 3.3 billion total parameters with approximately 0.57 billion active parameters per token in an efficient Mixture-of-Experts (MoE) architecture. The presenter highlights that unlike traditional pixel tracers, the model recognizes distinct objects, outlines, and text, outputting real vector elements and editable strings that can be run on local consumer GPUs.

Under the hood, the presenter explains that Unlimited SVG borrows key architectural principles from DeepSeek-OCR. It uses a vision encoder (DeepEncoder) to compress a padded 2048x2048 pixel image into just 1,024 vision tokens while retaining high-fidelity details, including tiny lines and numerical labels. These tokens are then decoded by the sparse MoE model into thousands of SVG code tokens. The speaker notes that this lightweight input-to-output pipeline allows the model to produce long vector files rapidly and inexpensively compared to large proprietary frontier models.

Through a series of local tests, the speaker demonstrates that the model performs best on clean geometric graphics, such as floor plans, CAD drawings, charts, and simple logos. In technical documents, labels are preserved as editable text objects rather than raw vectors, making quick edits straightforward. However, the speaker notes several limitations: photo conversions yield a stylized or painted aesthetic rather than photorealism, and occasional syntax quirks like duplicate element IDs can affect rendering in strict SVG viewers. To achieve the best results on diagrams and CAD sheets, the presenter recommends low sampling temperatures between 0.0 and 0.3, cropping the padded borders, and serving the model with vLLM.

Ultimately, the video frames Unlimited SVG as an example of a broader breakthrough in vision-to-code generation. The presenter emphasizes that using high-compression visual tokens paired with compact, specialized decoders could extend well beyond SVG vectorization to tasks like converting screenshots into web code, parsing diagrams into structured JSON, or helping autonomous robots convert camera feeds into geometric maps for navigation.

### Video Description & Links
#### Description
Baidu’s Unlimited SVG turns images into editable SVG code. An OCR model built on DeepSeek OCR, tested on CAD drawings, floor plans and photos.

Unlimited SVG (Hugging Face): https://huggingface.co/baidu/Unlimited-SVG
Code (GitHub): https://github.com/baidu/Unlimited-SVG
Case gallery: https://unlimited-svg.github.io/case/
Demo (HF Space): https://huggingface.co/spaces/baidu/Unlimited-SVG

🕵️ Interested in building LLM Agents? Fill out the form below

👨‍💻Github:
https://github.com/samwit/llm-tutorials

⏱️Time Stamps:
0:00 Intro: A CAD drawing redrawn as SVG
0:31 Unlimited SVG: Baidu’s open model
0:43 Built on DeepSeek OCR
3:22 How it works
5:12 My test harness
5:34 Baidu’s gallery
6:01 Edit the text, no redrawing
6:13 CAD drawings
6:25 Limits and three practical tips
7:18 What it’s really for
8:30 Wrap-up

#### Tags
`unlimited svg`, `baidu unlimited svg`, `image to svg`, `image to svg ai`, `image to vector`, `ai svg generator`, `editable svg`, `deepseek ocr`, `deepseek-ocr`, `baidu ernie`, `ernie unlimited svg`, `svg ai model`, `open source svg model`, `raster to vector`, `png to svg`, `cad to svg`, `floor plan to svg`, `vision language model`, `mixture of experts`, `local ai model`, `hugging face`, `sam witteveen`, `deepseek encoder`

#### URLs
- https://huggingface.co/baidu/Unlimited-SVG
- https://github.com/baidu/Unlimited-SVG
- https://unlimited-svg.github.io/case/
- https://huggingface.co/spaces/baidu/Unlimited-SVG
- https://github.com/samwit/llm-tutorials
