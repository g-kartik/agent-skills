---
name: resume-reorder-bullets
description: Reorders resume bullets and subsections to match a job description. Use when the user wants to tailor their resume for a specific role by surfacing the most relevant bullets first.
---

## Setup

Read `config.md` from this skill's directory to get `RESUME_PATH`.

If `config.md` is missing or `RESUME_PATH` is not set, tell the user:
> "No resume path configured. Edit `config.md` in the skill directory and set RESUME_PATH to your resume file."
Then stop.

## Steps

1. Validate that the user provided a JD file path as an argument. If not, tell the user and stop.
2. Read the JD file.
3. Read the resume file at `RESUME_PATH`.
4. Analyze the JD: identify the top priorities (e.g. cloud infra, backend performance, security, data platform).
5. Produce the reordering recommendation below.

## Output Format

Print two sections — nothing else.

### Recommended Order

List subsections ranked by JD relevance. Within each subsection, list bullets ranked by relevance. Use only the first 5–6 words of each bullet to identify it:

```
== Recommended Order ==

1. Cloud and Infrastructure
   1. Cut new-region deployment...
   2. Introduced data-sovereign...
   3. Built async Lambda pipeline...
   4. Cut developer onboarding...

2. Performance and Backend
   1. Drove annotation write latency...
   2. Centralized multi-model creation...

3. Data Platform
   ...

4. Security and Auth
   ...
```

### Summary

3–5 sentences explaining the ranking decisions: why the leading subsection leads, which subsections were deprioritized and why, and any notable intra-subsection reordering.

```
== Summary ==
...
```

## Rules

- Do not edit any bullet text.
- Do not add or remove bullets.
- Do not write any files.
- Output only the two sections above — no preamble, no explanation outside them.
