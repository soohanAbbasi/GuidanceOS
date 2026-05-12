# GuidanceOS: Offline-First Career Intelligence System

**Gemma 4 Good Hackathon — Kaggle x Google DeepMind 2026**  
**Track:** Future of Education and Digital Equity  
**Author:** Soohan Abbasi

---

## Problem Statement

Millions of job seekers in low-connectivity and underserved regions lack access to quality career guidance. Existing platforms require constant internet connectivity, making them inaccessible to students and professionals in rural areas and resource-constrained environments.

## Solution

GuidanceOS is a fully offline AI-powered career intelligence system built on Gemma 4. Users paste their resume, select a target role, and receive a complete career analysis — running entirely on-device with no internet connection required at inference time.

---

## System Architecture

```
User Input (Resume + Target Role)
        |
        v
Gemma 4 e4b-it (4-bit quantized, T4 GPU)
        |
        |-- Agent 1: Skills Analyzer
        |-- Agent 2: Career Path Advisor
        |-- Agent 3: Learning Plan Designer
        |-- Agent 4: Resume and ATS Analyst
        |
        v
TF-IDF Search Index (Local, Offline)
        |
        |-- 123,849 LinkedIn Job Postings
        |-- 6,645 Coursera Courses
        |
        v
Gradio Web Interface
```

---

## Features

- **Skills Extraction** — Identifies technical skills, soft skills, experience level, and career domains from raw resume text
- **Career Path Recommendations** — Suggests three concrete career routes with salary ranges and skill gap analysis
- **3-Month Learning Plan** — Builds a structured learning roadmap tailored to current skills and target role
- **ATS Resume Analysis** — Scores resume against ATS criteria and suggests missing keywords and improvements
- **Job Matching** — Returns top matching jobs from 123,849 LinkedIn postings using TF-IDF cosine similarity
- **Course Recommendations** — Returns top matching courses from 6,645 Coursera courses
- **Fully Offline** — No API calls at inference time. Runs entirely on local GPU.

---

## Tech Stack

| Component | Technology |
|---|---|
| Language Model | Gemma 4 e4b-it (Google DeepMind) |
| Quantization | BitsAndBytes 4-bit (NF4) |
| Agent Framework | Sequential prompt chaining |
| Job/Course Search | TF-IDF + Cosine Similarity (Scikit-learn) |
| UI | Gradio |
| Platform | Kaggle (2x Tesla T4 GPU) |
| Jobs Dataset | LinkedIn Job Postings (123,849 records) |
| Courses Dataset | Coursera Courses 2024 (6,645 records) |

---

## Datasets

- **LinkedIn Job Postings:** [arshkon/linkedin-job-postings](https://www.kaggle.com/datasets/arshkon/linkedin-job-postings)
- **Coursera Courses 2024:** [azraimohamad/coursera-courses-2024](https://www.kaggle.com/datasets/azraimohamad/coursera-courses-2024)

---

## How to Run

### On Kaggle (Recommended)

1. Open the Kaggle notebook linked in this repository
2. Add the following datasets to the notebook:
   - `arshkon/linkedin-job-postings`
   - `azraimohamad/coursera-courses-2024`
3. Add the Gemma 4 model: `google/gemma-4/transformers/gemma-4-e4b-it`
4. Set accelerator to GPU T4 x2
5. Run all cells in order
6. Open the Gradio public URL printed in the last cell

### Local Setup

```bash
git clone https://github.com/soohanAbbasi/GuidanceOS.git
cd GuidanceOS
pip install -r requirements.txt
```

> Note: Local setup requires a GPU with at least 10 GB VRAM and the Gemma 4 model weights downloaded separately.

---

## Project Structure

```
GuidanceOS/
├── guidanceos-gemma4-clean.ipynb   # Main Kaggle notebook
├── requirements.txt                 # Python dependencies
├── README.md                        # Project documentation
└── assets/
    └── architecture.png             # System architecture diagram
```

---

## Why Gemma 4

Gemma 4 e4b-it was selected because:

- Open weights allow full local deployment with no API dependency
- The 4-bit quantized model fits within 9 GB of VRAM on a single T4 GPU
- Instruction-tuned variant produces structured outputs without fine-tuning
- Apache 2.0 license allows unrestricted use and modification
- Designed for edge and resource-constrained environments — directly aligned with this project's goal

---

## Impact

GuidanceOS targets the Digital Equity and Future of Education tracks. A student in a rural classroom, a displaced worker in a low-connectivity region, or a job seeker without access to expensive career coaching can run this system on modest hardware and receive personalized, actionable career guidance at no cost.

---

## Competition

[Gemma 4 Good Hackathon](https://www.kaggle.com/competitions/gemma-4-good-hackathon) — Kaggle x Google DeepMind 2026
