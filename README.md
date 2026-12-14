# GCSE Science Mock Analysis Tools

Two single-file browser tools for turning a question-level mock exam export into department-level decisions and individual student reports. No install, no server, no data leaves the browser.

**Live demo:** https://samrharvey-a11y.github.io/ScienceTools/

| Tool | Who it's for | What it does |
|---|---|---|
| [Department Dashboard](department-dashboard.html) | Head of department, SLT | Cohort overview, filters by class / tier / subject / topic / command word / question, topic × command word heat grid, action centre (CPD focus, per-class reteaching, student watchlists), trends between two mocks, printable SLT summary and one-page class action sheets, guided walkthroughs |
| [Student Report Generator](report-generator.html) | Class teachers, parents' evening | One-page A4 report per student per subject: peer comparison against the same target grade, topic × skill snapshot banded against the student's own target, knowledge areas and question styles to practise. Exports one PDF per class in a ZIP |

## Demo data

Both tools load the same 300 fictional students (10 classes, set by ability) from a fixed seed.

The papers follow the **real structure of AQA GCSE Combined Science: Trilogy Higher Paper 2** (8464/B/2H, 8464/C/2H, 8464/P/2H). Every question part's marks, command word and topic matches the published papers:

- **Current mock:** June 2023 Biology 2H, Chemistry 2H and Physics 2H (70 marks each)
- **Previous mock:** June 2022 Biology 2H, Chemistry 2H and Physics 2H (70 marks each)

So the distributions look like a real paper rather than an even spread. For example, in June 2023 Physics, Forces carries 46 of the 70 marks and Magnetism only 7. Across the three subjects Explain, Describe, Determine and Calculate dominate, and there's a long tail of one-off command words (Balance, Define, Plan, Write).

Question stems that aren't a command word are normalised to the nearest AQA command word: tick-box questions become **Choose**, "What is meant by…" becomes **Define**, and short "What/Which/Where…" recall becomes **Give** or **Name**. Each part also carries a summarised skill (Recall, Understand, Apply, Judge, Maths, Graphs) based on its command word and assessment objective.

Names, grades, targets, interventions and scores are randomly generated. Item scores are modelled so demand rises through each paper, AO3 and extended-response parts are harder, and each student has their own skill profile.

The AQA papers themselves are not reproduced; only their structure (marks, command words and topics per part) is used.

### Sample CSVs

`sample-data/` holds the same demo cohort as CSV files, so you can try the upload path:

- `mock-2-current.csv` → load as the main file in the dashboard
- `mock-1-previous.csv` → load as the previous mock to unlock **Trends over time**

## CSV format

One row per student × question part.

**Required:** Student Name, Class, Target grade, Distance from next grade, Broad topic, Command word, Max score, Student score

**Optional:** Grade, Combined grade, Combined distance, Broad question number, Individual question number, Specific Knowledge, Summarised command word, Tier, Entry type, Subject, Paper, Disadvantaged, SEN, Intervention

Combined Science grades use the double-grade format (e.g. `6-5`).

## Known simplifications in the demo

- Every student sits the Higher Combined Science paper, including Foundation-tier and Separate Science students. In a real export, Foundation students would sit the 2F papers and Separate Science students the 100-mark 8461/8462/8463 papers.
- "Distance from next grade" is generated, not calculated from real grade boundaries.

## Tech

Plain HTML, CSS and JavaScript in one file per tool. Libraries load from cdnjs: Chart.js, PapaParse, html2canvas, jsPDF and JSZip.
