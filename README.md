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

The skill prefers XeLaTeX when available and suitable for the document. Tool selection adapts to the current environment.

If XeLaTeX is unavailable or unsuitable, the agent automatically selects another available PDF generation tool. LaTeX is optional.

The export process preserves Unicode text, math, figures, and tables while keeping fonts consistent and the layout readable. The agent can use suitable alternatives when preferred fonts are unavailable.

The agent inspects the rendered PDF page by page and corrects conversion or layout issues before delivery. If no suitable export method is available, it preserves usable source files and reports the limitation.

For the complete export and layout rules, see [`references/export-pdf.md`](references/export-pdf.md).

## Language

The README and repository metadata are written in English, while the core skill instructions and reference documentation are intentionally maintained in Vietnamese for easier day-to-day development, maintenance, and use.

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE) for details.
