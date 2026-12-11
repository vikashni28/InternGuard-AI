# InternGuard AI – AI-Powered Recruitment Fraud Detection System

## About the Project

InternGuard AI is an AI-powered recruitment fraud detection system designed to help job seekers identify potentially fraudulent job offers and internship opportunities.

Users can paste recruitment messages or upload screenshots of job offers. The system analyzes the available information and provides a risk assessment to help users make safer career decisions.

## Problem Statement

**Track 01 – AI for Trust & Security**  
**PS 01: Intelligent Detection of Fraudulent Job & Internship Opportunities**

Fake recruitment messages and fraudulent internship offers can deceive job seekers through unrealistic salaries, fake company identities, suspicious links, and requests for registration fees or personal information.

InternGuard AI aims to identify these warning signs and make recruitment safety easier and more accessible.

## Key Features

- **Job Offer Analysis:** Analyze pasted job descriptions and recruiter messages.
- **Screenshot Analysis:** Upload job-offer screenshots for text extraction and analysis.
- **Risk Score:** Receive a risk score from 0–100.
- **Risk Classification:** Offers are classified as Legitimate, Suspicious, or Fraudulent.
- **Information Completeness Score:** Evaluate the availability of important recruitment details.
- **Fraud Indicators:** Highlight suspicious patterns and warning signs.
- **Safety Recommendations:** Provide guidance based on the analysis.
- **Downloadable Report:** Download the analysis report.

## Technology and AI Workflow

1. Recruitment messages and screenshots are submitted for analysis.
2. Text is extracted from uploaded screenshots.
3. Recruitment information and potential fraud indicators are analyzed.
4. The system generates a risk assessment and recommendations.
5. Results are presented through the InternGuard AI interface.

## Dataset Development

The project uses the `job_scam_detection_samples` dataset.

- Original dataset: 2,500 examples.
- Expanded dataset: 19,950 examples.
- Dataset expansion was performed using Adaptive Data.

## Model Training

The expanded dataset was used for an instruction-tuning experiment.

- Base model: Qwen3.5-2B
- Training method: LoRA Supervised Fine-Tuning (SFT)
- Epochs: 3
- Learning rate: 1e-5
- LoRA rank: 32
- LoRA alpha: 64

### Evaluation Results

| Evaluation | Base Model | Adapted Model |
|---|---:|---:|
| Project Dataset Win Rate | 46% | 54% |
| General Evaluation Win Rate | 55% | 45% |

The adapted model improved the project-dataset win rate by 8 percentage points. General evaluation performance decreased by 10 percentage points, so further evaluation and improvement are needed.

*These figures represent evaluation win rates, not classification accuracy.*

## Risk Classification

| Risk Score | Risk Level |
|---|---|
| 0–29 | Low |
| 30–69 | Medium |
| 70–100 | High |

## Working Demo

[Try InternGuard AI](https://my-app-9bwk6x.adaptionlabs.app)

## Dataset Repository

The expanded recruitment fraud dataset is available in this repository:

`InternGuard-expanded-dataset.jsonl`

The dataset is stored using Git Large File Storage (Git LFS).

## Project Repository

[InternGuard AI – GitHub](https://github.com/vikashni28/InternGuard-AI)

## Future Improvements

- Improve detection of sophisticated recruitment scams.
- Reduce false positives and false negatives.
- Improve screenshot text extraction.
- Further evaluate and refine the adapted model.
- Integrate and validate the trained model within the application.

## Disclaimer

InternGuard AI is an assistance tool for identifying potential recruitment fraud. Its results are risk assessments, not definitive verification of a company or job offer. Users should independently verify recruiters and employers before sharing personal information or making payments.

---

**InternGuard AI – Helping job seekers identify recruitment fraud and make safer career decisions.**
