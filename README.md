# resume-creator

A Claude skill that generates ATS-optimized, tailored job application materials — resume, cover letter, and cold email — from a job description. Built for personal use with strict no-hallucination rules.

---

## What it does

Paste a job description and get:

| Command | Output |
|---|---|
| `resume-creator` | Tailored LaTeX resume compiled to PDF |
| `resume-creator-cover` | Resume PDF + 150-word cover letter PDF |
| `resume-creator-email` | Resume PDF + cold email to recruiter/hiring manager |
| `resume-creator-all` | All three |

No command? Just paste the JD — defaults to `resume-creator`.

---

## Scoring

Before building anything, the skill scores the JD against the candidate profile:

```
Experience  [████████░░]  78/100
Skills      [██████████]  91/100
Job Match   [████████░░]  82/100
```

- If **Job Match < 70**, missing skills are listed
- Scores are honest — gaps are flagged, never papered over

---

## Commands

| Command | Effect |
|---|---|
| `/caveman` | Short mode — score card + files only, no explanations |
| `/graphify` | Visual mode — renders scores and skills as inline charts |
| `/normal` | Returns to default verbosity |

---

## Structure

```
resume-creator/
├── SKILL.md                  # Skill brain — modes, rules, LaTeX template, scoring
└── references/
    └── base-resume.md        # Candidate profile — single source of truth
```

---

## How it works

1. Reads `base-resume.md` — the candidate's full profile (projects, skills, metrics, experience)
2. Analyzes the JD for required/preferred skills, role level, culture signals
3. Scores Experience, Skills, and Job Match out of 100
4. Reorders and reframes projects and skills to match the JD — same facts, different emphasis
5. Builds a LaTeX resume, compiles to PDF (two passes for proper bookmarks), fixes any line overflow
6. Optionally generates a cover letter PDF via ReportLab and a cold email via Claude's compose tool

---

## ATS Rules (enforced)

- Single-column LaTeX — no tables or multi-column that break parsers
- `\pdfgentounicode=1` for machine-readable output
- Standard section headers only
- All metrics bolded
- No em dashes
- Overflow detection and auto-fix on every compile

---

## Honesty Rules (never broken)

- Nothing is fabricated — every skill, project, and metric must exist in `base-resume.md`
- Gaps are reported in the score card, not hidden
- If a JD requires something the candidate lacks, it is listed as missing — not added to the resume
- Exception: if the candidate confirms real experience with a tool in the conversation, it can be added with honest framing

---

## Customizing for your own use

To adapt this skill for yourself:

1. Edit `references/base-resume.md` with your own profile — projects, skills, experience, metrics, contact info
2. Update the key differentiators section in `SKILL.md` to reflect your strongest signals
3. Repackage using the Claude skill-creator tool or zip the folder manually into a `.skill` file
4. Install via Claude.ai → Settings → Skills

---

## Installation

1. Download `resume-creator.skill`
2. Go to **Claude.ai → Settings → Skills**
3. Upload the `.skill` file
4. In any Claude conversation, paste a JD and type `resume-creator`

---

## Tech stack

- **Resume:** LaTeX compiled with `pdflatex`
- **Cover letter:** Python ReportLab
- **Cold email:** Claude `message_compose_v1` tool
- **Charts (`/graphify`):** Claude `show_widget` inline SVG/React
- **Packaging:** Claude skill-creator packaging script

---

## License

MIT — fork it, adapt it, make it yours.
