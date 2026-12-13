<div align="center">

<img src="assets/banner.png" alt="Sales Calls to Call-back List" width="100%">

<br>

<img src="https://img.shields.io/badge/Microsoft%20Fabric-0F6CBD" alt="Microsoft Fabric"> <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Speech%20to%20text-555555" alt="Speech to text"> <img src="https://img.shields.io/badge/LLM%20%2B%20code%20checks-7A4FBF" alt="LLM"> <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?logo=delta&logoColor=white" alt="Delta Lake">

<sub>Case study 06 of 06 · Worked on this · by <a href="https://github.com/Data2Subhash">Subhash B</a></sub>

</div>

---

## The problem

> Sales talks to learners on the phone every day, and nobody had time to listen to the recordings.

## What I built

1. Three times a day it picks up new calls and transcribes them.
2. Fills a fixed form for each call.
3. Sends results to a web app with a list of learners to call back.
4. Then checks who actually paid within 7 days.

## Architecture

<p align="center"><img src="assets/architecture.png" alt="Architecture sketch of Sales Calls to Call-back List" width="100%"></p>

<details>
<summary><b>Text version of the flow</b></summary>

```mermaid
flowchart LR
  C[New call recordings] -->|3x a day| STT[Speech to text]
  STT --> LLM[LLM fills a fixed form] --> CHK{Code checks every value}
  CHK --> APP[Web app: call-back list]
  APP --> PAY[7-day check: who paid]
```

</details>

## Key decisions

| Decision | Why |
|:---|:---|
| **Status table** | One row per call and step makes reruns safe and avoids paying twice for transcription. |
| **Split stereo calls** | Speakers are exact on stereo calls. Mono calls are marked as estimated. |
| **Model extracts, code decides** | Every value is checked against allowed options. Labels that matter are rules. |

## What I learned

> 💡 An LLM step is only trustworthy when code checks its output. The rules, not the model, make the final call.

## Read the full case study

📄 [Two-page case study (PDF)](case-study.pdf)

---

### About this repo

This pipeline runs in production at work, so **the code and data stay private**. This repo shares the design: the problem, the architecture, the decisions and what I learned. Details are simplified and no company data is shown.

**More pipelines:** [Checkout Recovery Pipeline](https://github.com/Data2Subhash/checkout-recovery-pipeline) · [Learner Lakehouse](https://github.com/Data2Subhash/learner-lakehouse) · [Hourly Payments Pipeline](https://github.com/Data2Subhash/hourly-payments-pipeline) · [Ad Spend: Meta + Google](https://github.com/Data2Subhash/ad-spend-meta-google) · [Website Visits to Email Queue](https://github.com/Data2Subhash/ga4-email-queue)

<div align="center">

<br>

<a href="https://www.linkedin.com/in/subhash-bala/"><img src="https://img.shields.io/badge/LinkedIn-Subhash%20B-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/Data2Subhash"><img src="https://img.shields.io/badge/GitHub-Data2Subhash-181717?logo=github&logoColor=white" alt="GitHub"></a>

<sub>Write-up and diagrams © 2026 Subhash B</sub>

</div>
