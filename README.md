# Clinical Data Dashboard
### Pacienta stāsts no datiem — MI Registry Latvia 2014–2017

**Live demo:** https://speks420.github.io/clinical-data-dashboard/

An educational data analysis project built as part of a master's programme assignment at the University of Latvia. The project demonstrates how AI tools can assist in clinical data interpretation, patient story reconstruction, and care quality assessment using real anonymised patient records from the Latvian Myocardial Infarction Registry 2014–2017.

---

## What's Inside

| File | Description |
|------|-------------|
| `index.html` | Bilingual (EN/LV) landing page — start here |
| `patient_P355_dashboard_v2.html` | Full clinical dashboard for Patient P-355 (the most complex patient in the registry) |
| `patient_explorer.html` | Interactive browser for all 999 patients — filter, search, sort |
| `all_patients_data.js` | Patient data file used by the explorer (11 MB) |
| `data/Anonimyzed Patient data EN MI_2014-2017 A2.xlsx` | Original patient dataset (999 patients, 3.9 MB) |
| `data/ClassifiersA2.xlsx` | ICD-10 and ATC lookup tables (2.2 MB) |
| `data/task.pdf` | Original assignment document (Latvian) |

---

## The Assignment

The task (*Pacienta stāsts no datiem — ar AI salīdzinājumu*) required students to:

1. **Select a patient** with the richest story (most hospitalisations, visits, prescriptions)
2. **Build a chronological timeline** of key events (hospitalisations, key visits, medication changes)
3. **Decode ICD-10 and ATC codes** using the classifiers
4. **Assess the care quality** — was it logical? where are the gaps?
5. **Compare with AI** — what did AI say, where did it agree or miss clinical context?

---

## Patient P-355 — Key Facts

- **57-year-old woman**, Rīga, diagnosed March 2013
- **End-stage renal disease (CKD Stage 5)** on haemodialysis
- **679 total healthcare contacts** over 4 years (~3 per week)
- **12 hospitalisations**, 37 inpatient days
- **Subsequent MI (2015)**, arterial thromboembolism (2013), atrial fibrillation (2016)
- **€21,229 in state drug costs** (99.3% reimbursed)
- Died **27 March 2017**, aged 57, from atherosclerotic heart disease (I251)

---

## Features

- **Bilingual** — full English and Latvian toggle on all pages
- **Interactive chronological timeline** — all events plotted on a horizontal axis
- **Gantt medication chart** — all 7 drug therapy periods visualised
- **Collapsible sections** — expandable/collapsible dashboard sections
- **Animated KPI counters** — numbers count up on scroll
- **AI usage & comparison section** — structured analysis of where AI helped and where it fell short
- **Fully static** — no server, no database, works offline or directly from a local folder

---

## How to Use Locally

1. Clone or download this repository
2. Open `index.html` in any modern browser
3. No installation required — everything is self-contained

```bash
git clone https://github.com/speks420/clinical-data-dashboard.git
cd clinical-data-dashboard
# open index.html in your browser
```

---

## Try it Yourself

Download the data files from the `data/` folder and follow the task description in `task.pdf`. You can paste any patient's data into an AI tool (Claude, ChatGPT) and compare your analysis with the AI output.

**Suggested AI prompt:**
> *"I will paste a table with real anonymised data about ONE patient. Each row is one event (hospitalisation, outpatient visit, or prescription). Columns include dates, service type, primary and secondary ICD-10 diagnoses, ATC drug codes, and what the state vs. patient paid. Please: sort events chronologically, explain in plain language what the main diagnoses and medications likely are, briefly summarise the patient's story over time, and briefly comment on whether the care pathway seems logical and sufficient."*

---

## Tools & AI Models Used

- **Claude Opus 4.6** (via Cursor IDE) — planning and architecture
- **Claude Sonnet 4.6** (via Cursor IDE) — coding, deployment, and all translations
- **Chart.js** — interactive charts
- **HTML / CSS / JavaScript** — fully static, no frameworks
- **IBM Plex fonts** — typography
- **GitHub Pages** — free static hosting

> **Note:** All English ↔ Latvian translations in this project were AI-generated (Claude Sonnet 4.6), demonstrating the multilingual capabilities of modern AI tools in a real educational context.

---

## Cost & Effort

| Item | Cost |
|------|------|
| Hosting (GitHub Pages) | Free, indefinitely |
| AI token cost (planning + coding + translations) | ~€5 |
| Backend / database | None required |
| **Total time (idea → deployed project)** | **~2 hours** |

---

## Author

**Ilze Dzerele**  
Veselības vadības sistēmas — Akadēmiskais Maģistrs Māszinībās

---

## Disclaimer

All patient data is fully anonymised and contains no personally identifiable information. This project is created for academic purposes only and is not intended for clinical decision-making. Data may be freely used for educational and research purposes.
