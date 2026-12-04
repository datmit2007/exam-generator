# Exam Generator

A reusable AI agent skill for generating, reviewing, revising, and exporting reference exams from course materials.

Exam Generator provides a structured workflow for creating midterm exams, final exams, and standalone practice exams across different subjects and assessment formats. The skill uses the provided course materials to determine scope, structure, content, and course-specific difficulty rather than relying on a fixed exam template.

## What This Skill Does

Exam Generator supports four main tasks:

- **Generate** — create a midterm, final, or practice exam and its context from the provided course materials.
- **Review** — solve the exam independently and assess correctness, scope, difficulty, structure, answer quality, and consistency.
- **Revise** — correct verified issues and finalize the answers while preserving the intended structure and difficulty profile.
- **Export** — convert a finalized Markdown exam into a formatted PDF without changing its academic content.

## Supported Inputs

The skill can work with:

- Markdown or plain-text files **(preferred when available to reduce processing overhead and resource usage)**
- PDFs
- Images
- Lecture notes and course materials
- Exercises and question banks
- Previous or reference exams

Multiple source types can be used together when needed.

## Workflow

One request to create an exam runs `Generate → Review → Revise → Export PDF` by default. The parent agent generates the exam and coordinates the workflow. For long source materials, it may delegate source analysis or drafting to supporting agents.

Generate writes the question-only `exam.md` and the shared specification `exam-context.md` with the agreed requirements, sources, calibrated difficulty scale, and target profile. For exams with multiple-choice options, Generate extracts them into the intermediate `exam-options.md`. An independent Reviewer records a blind review of those options in `review-blind.md` before reading the exam or source materials, then solves the exam and records its answers and findings in `review.md`. A separate Reviser checks the findings, corrects the exam, finalizes the answers in the requested format, and exports `exam.pdf` from the finalized `exam-final.md`. Each of these two agents starts with a fresh context and receives only the instructions and inputs needed for its task.

You can also request any stage on its own when its inputs are available.

## Difficulty Levels

Exam difficulty is specified using a five-level scale:

| Level | General meaning |
| --- | --- |
| **1** | Baseline or reference difficulty |
| **2** | Slightly more demanding |
| **3** | Clearly more demanding |
| **4** | High difficulty with substantial multi-step reasoning |
| **5** | Maximum discrimination within the defined course scope |

The scale is recalibrated for every course and source set. A level therefore describes the difficulty profile of the current exam rather than an absolute difficulty shared across different subjects.

When a reference exam is available, Level 1 is calibrated against that exam. When no reference exam is available, Level 1 represents the expected baseline of the requested assessment or practice set based on the available course materials, scope, and conditions.

See [`references/generate.md`](references/generate.md) for the full calibration rules.

## Usage

Example prompts:

**Full workflow**

> Generate a level 3 practice exam with 25 multiple-choice questions from the attached materials.

**Generate only**

> Only draft the level 3 practice exam in Markdown.

**Review**

> Review the exam.

**Revise**

> Revise the exam.

**Export**

> Export the exam to PDF.

## Repository Structure

```text
exam-generator/
├── README.md
├── LICENSE
├── SKILL.md                 # Main skill instructions and workflow routing
└── references/
    ├── sources.md           # Source selection and scope rules
    ├── generate.md          # Exam generation and difficulty calibration
    ├── review.md            # Review and validation
    ├── revise.md            # Revision workflow
    └── export-pdf.md        # PDF rendering and layout
```

## PDF Export

PDF export preferably uses **LuaLaTeX** or **XeLaTeX** for reliable Unicode, mathematical typesetting, font handling, figures, tables, and page layout.

The original development environment uses **TeX Live 2026** installed at:

```text
D:\texlive\2026
```

This location is treated as a preferred local setup, not as a required installation path.

If it is unavailable, the skill will attempt to use an existing `lualatex` or `xelatex` installation available through the system environment, or another compatible TeX Live or MiKTeX installation.

When no suitable TeX engine is available, another existing document/PDF renderer may be used only if it can preserve the required Unicode text, mathematics, fonts, figures, tables, and layout with comparable fidelity.

The skill should not silently install additional software. If no suitable renderer is available, it should preserve the usable source and intermediate files and report that PDF export could not be completed.

For the complete export and layout rules, see [`references/export-pdf.md`](references/export-pdf.md).

## Language

The README and repository metadata are written in English, while the core skill instructions and reference documentation are intentionally maintained in Vietnamese for easier day-to-day development, maintenance, and use.

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE) for details.
