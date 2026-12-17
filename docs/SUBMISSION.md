# Ryze Hacks 2026 — submission notes

Official rules: https://ryzehacks.devpost.com/rules

## Project facts

- **Project:** StudyAI — an AI tutor with built-in accessibility, for students in grades 7–12
- **Track:** Accessible Education
- **Live demo:** https://studyai-umber.vercel.app (click **Try without an account**)
- **Code:** https://github.com/pdramos/ryze-hacks-studyai (MIT)
- **Demo video:** https://youtu.be/C21EgFOntpc (≤ 3 minutes)
- **Built with:** Next.js, React, TypeScript, Supabase, PostgreSQL, Groq, OpenAI API, Vercel, Web Speech API

## Transparency

The rules say the project must be new and built during the event. StudyAI is not: it started on **22 October 2026** as a school project, before the hackathon (10 December).

- This README and the Devpost story state clearly what existed and what was built during the event. We do not claim the product was built from scratch.
- **Existed before:** step-by-step AI assistant, summaries, tasks, planner, Pomodoro timer, CV builder, Supabase accounts and RLS, Free/Premium quotas, Vercel deployment. History: [github.com/pdramos/study](https://github.com/pdramos/study), 97 commits dated 22 Oct – 9 Nov 2026.
- **Built during Ryze Hacks (17 Dec 2026)** — commits in this repository:
  - `c72783a`: accessibility menu (text size, Atkinson Hyperlegible, spacing, high contrast, reduced motion), read aloud, voice input, "Explain it simpler", guided breathing, state-size security fix, `Permissions-Policy` microphone fix, 9 new tests.
  - `93f7de4`, `05d60cd`: "Try without an account" (anonymous guest sessions) and accessibility button placement.
  - `02a92f1`: the whole interface, legal pages, metadata and AI tutor replies translated to English (the Portuguese version stays at the `pt-version` tag).
- AI use is disclosed in the README: AI coding assistants wrote and refactored code under the team's review, and the product calls Groq/OpenAI models at runtime.

## Known limitations

- Sign-up asks for confirmation of parental authorisation for minors but **does not verify age or parental consent**.
- `/privacy` and `/terms` are drafts with fields still to be completed.
- Premium is activated manually; there are no payments.
- Without Supabase and an AI key the app does not work fully. There is no demo mode by design: we never simulate AI answers.
- Guest sessions have smaller limits (5 AI questions per day, 3 summaries per month) than a free account (10 and 12), but a visitor can open several guest sessions, so a determined user could still spend the shared AI budget. The Groq free tier (30 requests/minute, 1,000/day) can run out with many testers.
- Voice input works only in browsers that support SpeechRecognition (Chrome, Edge, Safari); the button is hidden elsewhere.
- Interface and AI replies are in English; the AI keeps Portuguese curriculum terms (e.g. "exame nacional") with an English explanation.

## Demo video outline (≤ 3:00)

| Time | Screen | Message |
| --- | --- | --- |
| 0:00–0:10 | Title | The problem: three hours of studying, nothing learned — harder with dyslexia |
| 0:10–0:30 | Landing | What StudyAI is, and that anyone can try it without an account |
| 0:30–0:50 | Accessibility menu | Readable typeface, high contrast (light and dark), bigger text, wider spacing, reduced motion |
| 0:50–1:10 | Assistant | Step-by-step answer, read aloud, "Explain it simpler", voice input |
| 1:10–1:20 | Summaries | Notes → summary with key concepts and review questions → listen |
| 1:20–1:30 | Focus | Pomodoro break with guided breathing |
| 1:30–1:45 | Stack | Next.js, Supabase RLS, server-side AI, 116 tests; what was built during the event |
