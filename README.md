# StudyAI — Ryze Hacks 2026

**An AI tutor that teaches you to think, and that every student can use.**

> **Live demo:** https://studyai-umber.vercel.app — click **Try without an account** (no email, no password)
> **Track:** Accessible Education (also touches AI in Education and Student Wellbeing & Productivity)

![Ryze Hacks 2026](docs/assets/banner.png)

StudyAI is a study platform for students in grades 7–12. Its AI assistant does **not just hand over the answer**: it guides the student step by step until they can solve it alone. Summaries, tasks, a planner, a focus timer and a CV builder live in the same place — and it is now **usable by students with dyslexia, low vision, difficulty writing or study anxiety**.

---

## The problem

A student juggles a notebook, a class group chat, Google, YouTube and a to-do app. Information is scattered, and when the material gets hard the question is always the same: *where do I start?* Private tutoring costs €10–25 an hour, and general-purpose AI tools give the final answer without teaching it — and rarely think about students with different needs.

## Try it in 30 seconds (for judges)

1. Open https://studyai-umber.vercel.app and click **Try without an account**. You enter instantly as a guest (anonymous session, guest limits: 5 AI questions per day and 3 summaries per month; a free account gets 10 and 12).
2. Click the **Accessibility** button (bottom-right, on every page, also before entering): try "Very readable", "High contrast" and "Extra large".
3. **Assistant** → ask *"Explain quadratic functions step by step."* → press 🔊 to hear the answer, **Explain it simpler** to re-explain, or the microphone to dictate a question (Chrome/Edge).
4. **Summaries** → paste two paragraphs of notes → **Create summary** → **Read the summary aloud**.
5. **Focus** → start a session; during the break, the guided breathing exercise appears.

## What we built for Ryze Hacks

| New during the hackathon | Track | What it does |
| --- | --- | --- |
| **Accessibility menu** (button on every page) | Accessible Education | Text up to 125%, *Atkinson Hyperlegible* typeface (designed for dyslexia and low vision), wide spacing, **high contrast** (light and dark), reduced motion. Respects `prefers-reduced-motion`. Saved on the device. |
| **Read aloud** | Accessible Education | Every AI answer and every summary can be read aloud. One reading at a time, with a stop button. |
| **Voice input** | Accessible Education | Dictate your question to the assistant instead of typing. |
| **"Explain it simpler"** | AI in Education | One click asks the AI to re-explain with short sentences, a concrete example and a check question. |
| **Guided breathing 4-4-6** | Wellbeing & Productivity | During Pomodoro breaks, a one-minute exercise (in 4 s, hold 4 s, out 6 s). |
| **Try without an account** | Accessible Education | Anonymous guest sessions so anyone can try the product with no email or password. |
| **Fully English interface and tutor replies** | — | The whole UI, legal pages and AI answers are in English. The Portuguese version is kept at the [`pt-version`](https://github.com/pdramos/ryze-hacks-studyai/tree/pt-version) tag. |
| Security fix | — | The data-size limit now also applies *after* merging focus sessions on the server. Microphone allowed for same-origin only in `Permissions-Policy`. |

The accessibility logic is a small pure module with unit tests (`lib/a11y-prefs.mjs`, `tests/a11y-prefs.test.mjs`).

## Transparency: what existed before the hackathon

StudyAI started on **22 October 2026** as a school entrepreneurship project, in [github.com/pdramos/study](https://github.com/pdramos/study) (97 commits before the event). It already had: the step-by-step AI assistant, summaries, tasks, planner, Pomodoro timer, CV builder, Supabase accounts, Free/Premium quotas and the Vercel deployment. **This repository is that product plus the work listed above, done during Ryze Hacks.** We are not presenting the whole product as built in event week — we ask judges to weigh the features marked new, and the full product that supports them.

Commits made during the event (17 Dec 2026), in this repository: `c72783a` (accessibility, read aloud, voice input, "explain simpler", breathing, security fix), `93f7de4` and `05d60cd` (guest sign-in, button placement), `02a92f1` (English interface and AI replies). Details: [`docs/SUBMISSION.md`](docs/SUBMISSION.md).

### AI use
The code was written by the team with the help of AI coding assistants (Claude Code, among others); the team reviews it and can explain the project. At runtime, the assistant calls models through Groq/OpenAI on the server.

## Judging criteria → where to look

| Criterion | Where |
| --- | --- |
| Impact (25) | Accessibility for dyslexia and low vision built into the study flow; a free alternative to private tutoring; guest mode removes sign-up friction |
| Technical (25) | Next.js 15 + Supabase RLS; atomic quotas in PostgreSQL; 116 automated tests; security headers (HSTS, anti-framing); server-side AI that never fakes answers |
| Innovation (20) | A pedagogical AI that teaches instead of answering, with accessibility part of the study flow |
| Design & UX (15) | "Notebook" design system, light/dark themes, 6 colours, WCAG-minded: ≥ 3:1 control contrast, visible focus, skip link |
| Presentation (15) | ≤ 3-minute demo video and [`docs/SUBMISSION.md`](docs/SUBMISSION.md) |

## Architecture

```mermaid
flowchart LR
  A[Student · browser] -->|Next.js App Router| B[Vercel]
  A -->|Web Speech API| A
  B -->|Auth + RLS| C[(Supabase PostgreSQL)]
  B -->|pedagogical prompt, server-side quotas| D[Groq / OpenAI]
  C -->|consume_ai_quota · consume_summary_quota| B
```

- Accessibility preferences: `lib/a11y-prefs.mjs` → `data-a11y-*` attributes on `<html>` → `app/styles/accessibility.css` and high-contrast tokens in `tokens.css`.
- Voice: `components/ReadAloudButton.tsx` (speechSynthesis) and `components/VoiceInputButton.tsx` (SpeechRecognition); they only appear where the browser supports them.

## Run locally

```bash
npm ci
cp .env.example .env.local   # fill in your keys
npm run dev
```

Full setup (all SQL migrations, anonymous sign-ins, AI key): [`docs/SETUP.md`](docs/SETUP.md). Checks: `npm run typecheck`, `npm test`, `npm run build`.

## Security and honesty of the product

- Row-level security by `auth.uid()`; plan and quotas can only be changed on the server.
- Keys stay on the server. Without an AI key the assistant returns an explicit error and **never fakes answers**.
- The AI reminds students it can be wrong and does not present generated exercises as official exams.
- Known limitations (e.g. parental consent is not yet verified; guest sessions are limited to 5 AI questions per day, but anyone can create more guest sessions): [`docs/SUBMISSION.md`](docs/SUBMISSION.md#known-limitations).

## Team

Pedro Ramos · Martim · Vicente

## License

[MIT](LICENSE)
