# PSY 3753 — Introduction to Industrial-Organizational Psychology

Public syllabus hosting for PSY 3753 (Introduction to I-O Psychology), an online
undergraduate course in the Department of Psychology, The University of Oklahoma.
Instructor: JeongJin Kim, Ph.D.

Student-facing page: https://psy3753.jeongjinkim.com/

## Structure

- `index.html` — root landing page listing offerings
- `robots.txt` — keeps the site out of search results
- `s27/` — Spring 2027 offering (PSY 3753-996), same layout as `f26/`
- `f26/` — Fall 2026 offering
  - `index.html` — the syllabus itself, a self-contained bundled page
  - `syllabus.pdf` — same syllabus as a PDF (stable URL; superseded versions live in git history)

Unlike the psy6703 repo, `f26/index.html` here is not a wrapper around the PDF.
It is the bundled HTML syllabus, which unpacks its own fonts and assets at
runtime. The PDF sits alongside it for students who want a file to keep.

## Where the syllabus is authored

This repo hosts published exports only. The syllabus is authored in the course
folder:

    Dropbox/OU/Teaching/03. F26/F26_PSY 3753-995 - Intro to I-O Psychology/Syllabus/

`PSY 3753-995 Syllabus (Fall 2026).html` and its matching `.pdf` are the
published pair.

## Updating the syllabus

1. Produce new `.html` and `.pdf` exports into the Syllabus folder, keeping the names.
2. Run `update-syllabus psy3753` locally (Fall 2026), or `update-syllabus psy3753 s27` (Spring 2027; source folder `Dropbox/OU/Teaching/04. S27/S27_PSY 3753-996 - Intro to I-O Psychology/Syllabus/`).

The script copies both exports into `f26/`, re-applies the noindex tags to the
HTML, commits, and pushes. GitHub Pages redeploys automatically; the student URL
never changes.

## Search visibility

The syllabus is publicly reachable by URL but kept out of search results by
`robots.txt` plus a `noindex` meta tag. Because the bundled page replaces the
whole document at runtime, the tag is re-asserted by a small script after the
swap; `update-syllabus` re-applies both on every publish.
