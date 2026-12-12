---
selected-topic: "Biology & Life Sciences"
wiki-ready: true
review-status: "approved"
lab-review-id: 7b13896934e4fd9faf77
suggested-topic: "AI & Agents"
domain: "biology-life-sciences"
title: "MedGemma 2 and CellGemma: What You Need To Know About Google's New Models"
date: 2026-12-12
source_type: youtube_summary
provider: "Google"
api: "Gemini 3.8 Flash"
modes: "Summary"
credibility_tier: 1
credibility_label: "Commentary"
type: "source-summary"
group: ""
aliases:
  - "lab-notes/2026-12-12-oNjNri09nhg-MedGemma-2-and-CellGemma-What-You-Need-To-Know-About-Goo"
---
## MedGemma 2 and CellGemma: What You Need To Know About Google's New Models
**Clip title:** MedGemma 2 and CellGemma: What You Need To Know About Google's New Models
**Author / channel:** AI with Surya
**URL:** https://www.youtube.com/watch?v=oNjNri09nhg
**Credibility:** Commentary (tier 1 of 5). YouTube video from AI with Surya: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video provides an overview of two open-source healthcare AI models released by Google: MedGemma 2 and CellGemma. The speaker explains that while MedGemma 2 is built by Google Research for developers creating clinical applications, CellGemma was developed by Google DeepMind to assist in cellular biology and pre-clinical drug discovery. Both models are presented as open, free-to-use tools intended to run locally on standard hardware, helping researchers and institutions maintain privacy without relying on paid cloud APIs.

According to the speaker, MedGemma 2 is tailored to streamline healthcare workflows. It is capable of searching standardized electronic health records (FHIR), generating executable code to compute clinical risk scores, and grounding answers strictly within specific hospital guidelines. The speaker highlights that MedGemma 2's adherence to hospital rulebooks improved from 13.1% in the previous version to 94.8%. The model is offered in a 26-billion-parameter Mixture-of-Experts version for hospital servers and a lightweight 4-billion-parameter version that can operate offline on mobile phones or laptops. However, the speaker stresses that MedGemma 2 is strictly a development foundation rather than an autonomous medical diagnostician, requiring qualified clinicians to verify all outputs.

CellGemma is presented as a 4.5-billion-parameter biological foundation model that predicts how individual human cells alter gene expression in response to chemical compounds, immune signals, and CRISPR edits. The video claims the model allows researchers to virtually screen thousands of drug candidates on a single workstation GPU before investing in lab experiments. To demonstrate its utility, the speaker describes a test in which CellGemma virtually evaluated roughly 15,000 compounds to identify a drug that induced thyroid cancer cells to display target markers, which subsequently enabled CAR-T immune cells to destroy them in a laboratory setting. Google emphasizes that CellGemma serves as a proof-of-concept research tool rather than an approved therapeutic solution.

In conclusion, the speaker notes that MedGemma 2 is best suited for engineers designing clinical software and operational health tools, while CellGemma offers practical value for oncology and pharmacology researchers seeking to accelerate wet-lab testing. Both models are available for download on Hugging Face and compatible platforms for local deployment.

### Video Description & Links
#### Description
Google just released two open health AI models in the same week. MedGemma 2 is built for health app developers: it can look up patient records, work out medical scores with code, and answer from a hospital's own guidelines, and its small version runs offline on a phone. CellGemma, from Google DeepMind, predicts how human cells respond to drugs and gene edits, so researchers can screen thousands of options on one GPU before they go to the lab. In this video I walk through what each one does, the numbers, Google's real lab test, and who should actually care.

Links:
MedGemma 2 launch post: https://blog.google/innovation-and-ai/technology/health/medgemma-2/
MedGemma 2 technical post: https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/
MedGemma 2 on Hugging Face: https://huggingface.co/collections/google/medgemma-2
CellGemma launch post: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
CellGemma model card: https://huggingface.co/google/cellgemma-e4b
CellGemma free demo: https://huggingface.co/spaces/google/cellgemma

Chapters:
1:12 What MedGemma 2 is
1:43 Job 1: looking up patient records
1:58 Job 2: working out medical scores
2:35 Two sizes, and the offline one
3:13 MedGemma 2 numbers
3:55 Job 3: answers from the rule book
4:28 Who can use MedGemma 2
5:01 What CellGemma is
5:42 Why testing drugs is so slow
6:10 Small enough for one GPU
6:28 Is CellGemma any good?
6:51 The real lab test
7:38 The catch
8:02 Which one should you try?

Footage: Google and Google DeepMind (launch videos and the CellGemma lab clip). Benchmarks: MedGemma 2 model card and Google DeepMind's CellGemma post.

All opinions are my own and do not belong to my employer.

#MedGemma #CellGemma #GoogleAI

#### Tags
`AI drug discovery`, `AI in healthcare`, `CellGemma`, `Gemma 4`, `Google CellGemma`, `Google DeepMind`, `Google MedGemma`, `MedGemma 2`, `ai discovery`, `ai drug dev`, `ai drug discovery`, `ai medicine`, `cancer research AI`, `cellgemma`, `cellgemma ai`, `deepmind`, `drug research`, `gemma ai`, `google ai`, `health AI`, `llm healthcare`, `medgemma`, `medical AI`, `medical ai`, `open model`, `pharma ai`

#### URLs
- https://blog.google/innovation-and-ai/technology/health/medgemma-2/
- https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/
- https://huggingface.co/collections/google/medgemma-2
- https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- https://huggingface.co/google/cellgemma-e4b
- https://huggingface.co/spaces/google/cellgemma
