# Mozakra · مذاكرة — AI Study Coach

**Live site:** https://omnyaatef22.github.io/OMNA-Mozakra/

Drop a lecture PDF into a Google Drive folder. Mozakra writes a study pack and a checked question bank, then emails every student a daily 5-minute quiz that brings back exactly what each one keeps forgetting (Leitner boxes).

An n8n automation by **OMNA Automation Studio**. No chat bot, no Meta: only n8n, Gemini, Google Drive, Docs, Sheets and Gmail, all on free tiers.

## The three workflows

| File | Nodes | What it does |
|---|---|---|
| `mozakra-1-teacher-side.json` | 34 | Drive trigger → extract PDF text → Gemini study pack → **Check Questions** (code drops weak AI questions) → Study Pack Doc, question bank, student cards → email the teacher. Friday 16:00 weekly report. Error handler for all Mozakra workflows. |
| `mozakra-2-student-side.json` | 25 | 7:00 every morning: pick 5 due cards per student (wrong answers first) and email a personal quiz link. The quiz is a one-page webhook page (works through ngrok); grading moves cards between boxes (1 → every day, 2 → 3 days, 3 → 7 days, 4 → 14 days). |
| `mozakra-3-website-live-api.json` | 21 | Optional. Three webhooks that make the website live: `mozakra-bank` (stats + questions, never answers), `mozakra-grade` (grades with the real answer key, writes nothing), `mozakra-pack` (PDF → study pack, PDF only, 3 MB max, 12 per hour). |

## Set it up

1. Make a Google Sheet with 7 tabs: **Students, Lectures, Questions, Cards, Quizzes, Settings, Errors**.
2. Import workflow 1. Connect your own Google Drive, Docs, Sheets, Gmail and a Gemini API key. Pick your Lectures folder and your sheet in each node.
3. Import workflow 2. In **Settings**, set `teacher_email` and `quiz_url` (your n8n address + `/webhook/mozakra-quiz`). Add students and activate.
4. Optional: import workflow 3, activate it, and change `API` at the top of the site's script to your n8n webhook address. Set the webhooks' **Allowed Origins** to your site.

The workflow files contain no credentials, sheet IDs or emails: you connect your own after importing.

`sample-lecture-normalization.pdf` is a short lecture you can drop in to test.

## The website

`index.html` is a single page. When the n8n workflows are online it shows **LIVE** data; otherwise it falls back to a snapshot from a real test run, so the page always works.
