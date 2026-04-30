# AZ-700 Study Materials — Generated with Claude

This repository contains the study materials generated during a months-long effort to prepare for and pass the **AZ-700: Designing and Implementing Microsoft Azure Networking Solutions** certification exam.

All materials were generated collaboratively using [Claude](https://claude.ai) by Anthropic. The goal of sharing this repo is to show what AI-assisted exam preparation can look like in practice — not just using AI to answer questions, but using it to build a full study system tailored to a specific exam and a specific set of weak areas.

---

## Background

The approach taken here was different from typical cert prep:

1. **Started with a week-by-week study plan** built around official Microsoft documentation links — no third-party sources to vet.
2. **Built a SKU reference cheatsheet** covering every service tier on the exam with throughput, limits, and upgrade paths.
3. **Turned the cheatsheet into a quiz** — 230 questions presented 5 at a time with explanations and further reading.
4. **Tracked progress through Microsoft practice assessments** — using each attempt to identify weak areas and generate targeted study materials.
5. **Generated topic-specific quizzes** targeting weak areas identified by the practice assessments.
6. **Built a technical corrections reference** — updated continuously when quiz content or explanations needed to be corrected against official docs.
7. **Generated exam tips and a pre-exam study plan** for the final days before the exam.

Claude made mistakes along the way — not many, but enough to matter. Every correction became part of the corrections reference so the same mistake wouldn't appear twice. That back-and-forth was itself a valuable part of the learning process.

---

## What's in This Repo

### Weekly Study Guides
| File | Description |
|------|-------------|
| `week1.html` | Week 1 study guide — core networking infrastructure |
| `week1-addendum.html` | Week 1 addendum — topics from the Jan 21 2026 skills measured update not covered in main guide |
| `week2.html` | Week 2 study guide — connectivity services |
| `week2-addendum.html` | Week 2 addendum — Always On VPN, Azure Extended Network, Azure Network Adapter, VWAN gateway scale units |
| `week3.html` | Week 3 study guide — application delivery services |
| `week3-addendum.html` | Week 3 addendum — supplemental topics |
| `week4.html` | Week 4 study guide — private access and network security |
| `week4-addendum.html` | Week 4 addendum — supplemental topics |

### Reference Materials
| File | Description |
|------|-------------|
| `az700-sku-reference.html` | SKU cheatsheet — all major service tiers with throughput, limits, features, and upgrade paths |
| `sku-cheatsheet.html` | Earlier version of the SKU cheatsheet |
| `exam-info.html` | Exam structure, domain weightings, and key facts |
| `az700-study-links.html` | Curated Microsoft Learn links organized by topic |
| `az700-study-plan.html` | 2-hour pre-exam reading plan prioritized by weak areas |
| `az700-exam-tips.html` | Exam day tips — general strategy and AZ-700-specific patterns |
| `az700-sku-audio-script.txt.pdf` | Audio script for SKU reference (text-to-speech study aid) |

### Quizzes
| File | Description |
|------|-------------|
| `az700-sku-quiz.html` | 230-question SKU quiz — 5 random questions at a time with explanations and links |
| `az700-combined-quiz.html` | Combined quiz covering all exam domains |
| `az700-exam2.html` | Full 50-question practice exam #2 |
| `az700-exam3.html` | Full 50-question practice exam #3 |
| `az700-week3-quiz-b.html` | Week 3 topic quiz (set B) |
| `az700-apr18-topics-quiz.html` | 25-question quiz based on April 18 assessment missed topics — same domains, different angles |

### Practice Assessment Reports
| File | Description |
|------|-------------|
| `az700-ms-practice-apr15.html` | April 15 Microsoft practice assessment analysis |
| `az700-ms-practice-apr18.html` | April 18 Microsoft practice assessment analysis |
| `az700-ms-practice-missed.html` | Consolidated missed questions across all practice assessments |
| `az700-apr18-quiz-report.html` | April 18 topics quiz report |
| `az700-exam2-report.html` | Practice exam #2 report |
| `az700-week3b-report.html` | Week 3 quiz B report |

---

## How to Use These Files

All files are standalone HTML — open them directly in any browser. No server, no dependencies, no internet connection required (except for the Google Fonts used for styling, which degrade gracefully if offline).

The quizzes store session state in memory only — no data is collected or transmitted anywhere.

For the best experience with the GitHub Pages index, visit the published site linked below.

---

## Notes on AI-Assisted Study

This repo is not a plug for AI as a replacement for actual study. The Microsoft Learn modules, the official documentation, and hands-on Azure portal experience are irreplaceable. What AI added here was:

- A study partner available at any hour to explain concepts, not just confirm answers
- Custom quiz generation targeted at specific weak areas, not a generic question pool
- Real-time fact-checking against official docs when something seemed off
- A corrections feedback loop that got tighter as the exam approached

The exam itself still required knowing the material. The lab section had 11 tasks in a live Azure environment — no AI in the room for that part.

---

## License

Study materials are shared for educational purposes. All Microsoft Learn content, documentation links, and Azure service information referenced within these files remains the property of Microsoft.
