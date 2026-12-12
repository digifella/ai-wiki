---
selected-topic: "Health & Wellbeing"
wiki-ready: true
review-status: "approved"
lab-review-id: 6e0778127652f81e8562
suggested-topic: "Health & Wellbeing"
domain: "health-wellbeing"
title: "Google MedGemma 2 (26B MoE and E4B) Medical AI Models Thoroughly Tested!"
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
  - "lab-notes/2026-12-10-1A5ksixNQRM-Google-MedGemma-2-26B-MoE-and-E4B-Medical-AI-Models-Thor"
---
## Google MedGemma 2 (26B MoE and E4B) Medical AI Models Thoroughly Tested!
**Clip title:** Google MedGemma 2 (26B MoE and E4B) Medical AI Models Thoroughly Tested!
**Author / channel:** AI WITH Rithesh
**URL:** https://www.youtube.com/watch?v=1A5ksixNQRM
**Credibility:** Commentary (tier 1 of 5). YouTube video from AI WITH Rithesh: not edited or peer reviewed, so its claims are the speaker's own. Summary written by Gemini.

### Summary
The video documents an independent evaluation of Google's open-source medical AI model, MedGemma 2, tested locally on a 24GB MacBook Air using llama.cpp. The speaker compares two model sizes: a 26-billion-parameter Mixture-of-Experts (26B MoE) model quantized to 3-bit and a smaller 4-billion-parameter version (E4B) quantized to 8-bit. The evaluation focuses on assessing whether these models can perform medical imaging classification and act as clinical agent tools interacting with simulated patient health records.

In the first test phase, the speaker tested both models across 159 medical scans spanning eight tasks, including chest X-rays, colon tissue slides, brain MRIs, and diabetic retinopathy eye scans. The speaker reports that the larger 26B model achieved an overall accuracy of 57%, successfully identifying all pneumonia cases and flagging all eye scan patients requiring specialist referral. In contrast, the smaller E4B model achieved 43% accuracy, misclassified 7 out of 10 pneumonia scans as normal, and occasionally fell into repetitive generation loops. 

The speaker next evaluated the models' tool-use capabilities using a simulated electronic health record (EHR) database containing 20 fictional patient files and 12 clinical tasks embedded with safety traps. In the initial unguided trial, both models failed critical safety checks; neither verified lab records before placing an unsafe potassium order for a hyperkalemic patient, and both missed penicillin allergies when retrieving medication lists. However, when the speaker introduced seven explicit safety rules into the system prompt—such as mandating lab checks and allergy screenings—the 26B model's passing rate rose from 7 to 10 out of 12 tasks, while the E4B improved from 5 to 7.

The speaker concludes that while running a multimodal medical AI locally and offline shows remarkable promise, the models present serious safety risks when left unconstrained. The video emphasizes that MedGemma 2 relies heavily on system prompt safeguards, cannot replace clinical judgment, and requires licensed clinicians to verify every output and decision before any real-world application.

### Video Description & Links
#### Description
I tested Google's MedGemma 2 (26B MoE and E4B) locally on a MacBook Air M5 with 24GB RAM, using llama.cpp and quantized GGUF models.
On 159 medical images with known answers, the 26B model scored 57% and E4B 43%. 26B got 20/20 pneumonia X-rays and caught every diabetic eye patient who needed a referral.
Then I built a fake hospital with 20 fictional patients and 12 patient-record tasks to test MedGemma 2's new tool calling (SQL, Python, guidelines, orders).
With a basic prompt, both models placed an unsafe potassium order and missed a penicillin allergy. With 7 safety rules added, 26B went from 7/12 to 10/12 and E4B from 5/12 to 7/12.
Small test, compressed models and made-up patients, so test it on your own data. MedGemma 2 is not a medical device and needs clinician oversight.

Sources:
- Google Research blog: https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/
- Google blog: https://blog.google/innovation-and-ai/technology/health/medgemma-2/
- MedGemma get started: https://developers.google.com/health-ai-developer-foundations/medgemma/get-started
- Model card / GGUF (E4B): https://huggingface.co/unsloth/medgemma-2-E4B-it-GGUF
- GGUF (26B MoE): https://huggingface.co/unsloth/medgemma-2-26B-A4B-it-GGUF
- llama.cpp: https://github.com/ggml-org/llama.cpp
- Pediatric chest X-ray pneumonia (Kermany et al., CC BY 4.0): https://huggingface.co/datasets/hf-vision/chest-xray-pneumonia
- NIH ChestX-ray14 (CC0): https://huggingface.co/datasets/timm/nih-chest-xray-14
- NCT-CRC-HE colon tissue (Kather et al., CC BY 4.0): https://huggingface.co/datasets/1aurent/NCT-CRC-HE
- PathVQA (MIT): https://huggingface.co/datasets/flaviagiammarino/path-vqa
- HAM10000 dermoscopy (CC BY-NC 4.0): https://huggingface.co/datasets/marmal88/skin_cancer
- APTOS 2019 diabetic retinopathy: https://huggingface.co/datasets/bumbledeep/aptos
- Brain Tumor MRI (Nickparvar, CC0): https://huggingface.co/datasets/BJyotibrat/Masoud-Nickparvar-Brain-Tumor-MRI-Dataset
- VQA-RAD (CC0): https://huggingface.co/datasets/flaviagiammarino/vqa-rad
- Sinsky et al., Allocation of Physician Time in Ambulatory Practice, Ann Intern Med 2016: https://pubmed.ncbi.nlm.nih.gov/27595430/

#### Tags
`Macbook Air M5`

#### URLs
- https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/
- https://blog.google/innovation-and-ai/technology/health/medgemma-2/
- https://developers.google.com/health-ai-developer-foundations/medgemma/get-started
- https://huggingface.co/unsloth/medgemma-2-E4B-it-GGUF
- https://huggingface.co/unsloth/medgemma-2-26B-A4B-it-GGUF
- https://github.com/ggml-org/llama.cpp
- https://huggingface.co/datasets/hf-vision/chest-xray-pneumonia
- https://huggingface.co/datasets/timm/nih-chest-xray-14
- https://huggingface.co/datasets/1aurent/NCT-CRC-HE
- https://huggingface.co/datasets/flaviagiammarino/path-vqa
- https://huggingface.co/datasets/marmal88/skin_cancer
- https://huggingface.co/datasets/bumbledeep/aptos
- https://huggingface.co/datasets/BJyotibrat/Masoud-Nickparvar-Brain-Tumor-MRI-Dataset
- https://huggingface.co/datasets/flaviagiammarino/vqa-rad
- https://pubmed.ncbi.nlm.nih.gov/27595430/
