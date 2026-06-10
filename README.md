# AI Resume Screener Tool — CLAUDE.md

## Project Overview

**Project:** AI Resume Screener Tool for Indian HR Consultants
**Owner:** Sandy (DigiSutra Solutions)
**Goal:** A single-file HTML tool that helps Indian HR consultants and recruitment agencies score multiple resumes against a job description automatically.

---

## Tech Stack

- Single HTML file (`index.html`) with embedded CSS and JavaScript
- No external libraries except optional CDN-based fonts and PDF.js (for PDF parsing)
- No backend, no API calls — all logic runs in the browser
- Must work when opened directly in Chrome, Edge, or Safari

---

## Feature Build Order

1. Two textareas: Job Description (left) and Resumes separated by `---` (right)
2. Score Resumes button
3. Smart parsing per resume: Name, Email, Phone, Years of Experience, Skills, Current Company, Education
4. Scoring algorithm (0–100):
   - 60 points — skill overlap with JD
   - 25 points — experience range match
   - 15 points — location match
5. Results sorted high-to-low with tier badges:
   - **Strong Match** — 80+
   - **Maybe** — 50–79
   - **Skip** — below 50
6. Expandable detail view per resume showing matched and missing skills
7. Export Shortlist as CSV
8. Professional UI: blue-purple gradient header, card layout, responsive design
9. PDF file upload support using PDF.js (added in Prompt 5)

---

## Scoring Rules

> **Do not change the scoring weights without explicit instruction from Sandy.**

| Category | Weight |
|---|---|
| Skill overlap with JD | 60 pts |
| Experience range match | 25 pts |
| Location match | 15 pts |

---

## Indian Context Rules

All sample data, placeholders, and examples must reflect Indian recruitment scenarios:

- **Names:** Karan Malhotra, Divya Nair, Siddharth Joshi, Meghna Iyer, Tanveer Shaikh (and similar)
- **Companies:** Swiggy, Meesho, CRED, BrowserStack, Freshworks, Ola, Nykaa, Groww (and similar Indian companies)
- **Cities:** Bengaluru, Noida, Gurgaon, Kolkata, Jaipur, Bhubaneswar, Chandigarh (Indian cities only)
- **Salary/Package:** Indian Rupees, LPA notation (e.g., 18 LPA)
- **Education:** IIM, XLRI, Symbiosis, Manipal University, SRM Institute, Amity University (Indian institutions)

---

## Code Standards

- Production-clean code: well-commented, clearly sectioned, easy to modify
- All UI text in English (HR consultants prefer English UI)
- Do not use any external API
- All sample and placeholder data must be realistic Indian recruitment scenarios
