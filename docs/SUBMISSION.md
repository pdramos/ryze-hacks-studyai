# Submissão — Ryze Hacks 2026 (Devpost)

Regras oficiais: https://ryzehacks.devpost.com/rules

## ⏰ Prazo

**17 dez 2026, 23:45 PST = 18 dez 07:45 UTC** (Portugal continental: 07:45 de 18 dez · Brasil/Brasília: 04:45 de 18 dez · Dubai: 11:45). Submissões tardias **não são avaliadas**. Submete com pelo menos 2 horas de folga.

## O que só tu podes fazer (a plataforma exige a tua conta)

1. **Conta Ryze** — todos os membros precisam de uma (ryzeapp.org).
2. **Registo no site da Ryze** (botão Register na página do hackathon) → recebes o **Submission ID `RYZE-XXXXXX`**. Sem ele o projeto pode não ser avaliado.
3. **Registo no Devpost** em https://ryzehacks.devpost.com/ (Join hackathon).
4. **Vídeo** ≤ 3 min, em YouTube ou Vimeo (público ou não listado).
5. **Criar o projeto no Devpost** e colar os textos abaixo.

Elegibilidade: estudantes com 13–22 anos a 10 dez; equipa de 1 a 4; menores precisam de o encarregado de educação saber. Equipa mista compete na divisão do mais velho (Junior 13–15, High School 16–18, Undergraduate 19–22).

## Transparência

Isto é importante: as regras dizem *"Work must be started and built between the start and the deadline… the project itself must be new."*

A StudyAI foi criada a **22 out 2026**, antes do hackathon (10 dez). Por isso:

- O README e a descrição dizem **claramente** o que já existia e o que foi feito durante o evento. Não escrevemos que o produto foi construído do zero.
- Durante o evento (17 dez, ver histórico do git neste repositório) foram feitos: menu de acessibilidade, leitura em voz alta, ditado por voz, "explica mais simples", respiração guiada, correção de segurança, testes e documentação.
- **Recomendado:** enviar um email curto a **hackathon@ryzeapp.org** antes de submeter, a explicar isto e a perguntar se o projeto é elegível. Se disserem que não, é melhor saber agora do que ser desqualificado depois ("false information" e "plagiarism" são motivos de desqualificação). Modelo no fim deste ficheiro.
- Uso de IA: declarado no README (assistentes de código + modelos em runtime).

## Campos do Devpost (copiar e colar)

**Project name:** StudyAI

**Elevator pitch (≤ 200 caracteres):**
> An AI tutor that teaches instead of just answering — with built-in accessibility: dyslexia-friendly mode, read-aloud, voice input and guided breathing. For students in Portugal.

**Tracks:** AI in Education · Accessible Education · Student Wellbeing and Productivity
(Opt-in de prémios por track: escolhe **Best AI in Education** ou **Best Accessible Education** — só ganhas um prémio por projeto.)

**Submission ID:** `RYZE-______`

**Try it out / links:**
- Demo: https://studyai-umber.vercel.app
- Code: https://github.com/pdramos/ryze-hacks-studyai
- Video: `[URL]`

**Built with:** Next.js, React, TypeScript, Supabase, PostgreSQL, Groq, OpenAI API, Vercel, Web Speech API

### About the project (Devpost "story")

**Inspiration**
Studying alone is hard when nobody explains the path. Students juggle a notebook, a class group chat, Google, YouTube and a to-do app, and private tutoring costs €10–25 an hour. Generic AI tools hand over the final answer without teaching, and they rarely work for students with dyslexia, low vision or trouble writing. We wanted one place where an AI helps you *understand*, and where every student can use it.

**What it does**
StudyAI is a study platform in European Portuguese for grades 7–12. The AI assistant explains step by step and guides the student to solve it alone. Alongside it: summaries from the student's own notes, tasks, calendar, a Pomodoro focus timer and a CV builder.

*New for Ryze Hacks:*
- **Accessibility menu on every page**: text up to 125%, the Atkinson Hyperlegible typeface (designed for dyslexia and low vision), wider spacing, high contrast in light and dark mode, and reduced motion. Saved per device; respects the OS "reduce motion" setting.
- **Read aloud**: every AI answer and summary can be spoken in a Portuguese voice.
- **Voice input**: dictate your question instead of typing.
- **"Explain it simpler"**: one click and the AI re-explains with short sentences, a concrete example and a check question.
- **Guided breathing** (4-4-6) during Pomodoro breaks, for stress and focus.

**How we built it**
Next.js 15 and React 19 on Vercel; Supabase for auth and PostgreSQL with row-level security; quotas enforced atomically in PostgreSQL functions so the client cannot cheat; the AI runs server-side (Groq/OpenAI) with a pedagogical system prompt and output guards. Accessibility preferences are a small pure module (`lib/a11y-prefs.mjs`, unit-tested) that sets `data-a11y-*` attributes on `<html>`; styles use design tokens so high contrast works across the whole app. Voice uses the browser's Web Speech API, so no audio ever reaches our servers. 113 automated tests.

**Challenges**
Making the AI teach instead of answer; making high contrast work across a token-based design system in light and dark; and finding that our own security headers blocked the microphone (`Permissions-Policy`), which we fixed to same-origin only.

**Accomplishments that we're proud of**
A live product used by real students' workflows, built by three students, where accessibility is part of the study flow rather than an afterthought.

**What we learned**
Trust matters most: the assistant never fakes answers when it is offline, always says it can be wrong, and respects privacy for minors.

**What's next**
PDF and image analysis, flashcards and quizzes, national-exam simulators, verified parental consent, more languages for migrant students, and a checkout for Premium.

**Disclosure (add to the description)**
> StudyAI started on 22 Oct 2026 as a school project, before this hackathon. The accessibility menu, read-aloud, voice input, "explain simpler" and guided breathing were built during Ryze Hacks, on top of the existing product. We used AI coding assistants (Claude Code, among others) and understand and can explain the project.

## Limitações conhecidas

- O registo pede confirmação de autorização para menores, mas **não verifica idade nem autorização parental**.
- `/privacy` e `/terms` são minutas com campos por preencher.
- O Premium é ativado manualmente; não há pagamentos.
- Sem Supabase e sem chave de IA a app não funciona na totalidade (não há modo de demonstração por decisão de produto: nunca simulamos respostas).
- O nível gratuito da Groq (30 pedidos/min, 1 000/dia) pode esgotar com muitos juízes: confirma a chave antes de submeter.
- Ditado por voz: só em Chrome/Edge/Safari; o botão não aparece onde o browser não o suporta.

## Checklist final

**Já feito neste repositório**
- [x] Código, README, LICENSE, testes (113 passam), build ok
- [x] Funcionalidades novas + transparência sobre o que já existia
- [x] Texto do Devpost (acima)

**Falta fazer (tu)**
- [ ] **Publicar a versão nova no site** (ver passo no fim do chat: ligar o projeto Vercel a este repositório ou fazer push para `pdramos/study`)
- [ ] Confirmar que https://studyai-umber.vercel.app mostra o botão **Acessibilidade** e `/api/status` tem `accountConfigured` e `quotaEnforced` a `true`
- [ ] Criar **conta de teste** para o júri e pôr as credenciais no campo "Testing instructions" do Devpost (não no repositório)
- [ ] Conferir que a chave Groq tem quota para a semana de avaliação (18–23 dez)
- [ ] Gravar o vídeo ≤ 3 min (guião abaixo) e carregar no YouTube/Vimeo
- [ ] Tirar 3–5 screenshots (landing, menu de acessibilidade aberto, assistente a ler em voz alta, resumo, foco com respiração) para a galeria do Devpost
- [ ] Todos com conta Ryze; Submission ID colado
- [ ] Email a hackathon@ryzeapp.org sobre a elegibilidade (recomendado)
- [ ] Submeter, abrir a página em janela anónima e guardar o email de confirmação

## Guião do vídeo (≤ 3:00, em português com legendas em inglês, ou o contrário)

| Tempo | Ecrã | Narração |
| --- | --- | --- |
| 0:00–0:15 | Landing | "Quantas vezes estudaste três horas e sentiste que não aprendeste nada? E se tens dislexia, ainda é mais difícil." |
| 0:15–0:35 | Landing → botão Acessibilidade | "A StudyAI é uma plataforma de estudo com IA para o 7.º ao 12.º ano. E é acessível desde o primeiro clique." |
| 0:35–1:00 | Menu: Muito legível, Alto contraste, Muito grande | "Letra desenhada para dislexia, alto contraste, texto maior. Tudo guardado no dispositivo." |
| 1:00–1:50 | Assistente: funções quadráticas | "A IA não dá a resposta final: guia o raciocínio. Ouvimos a resposta em voz alta. Se não percebi, 'Explica mais simples'. E em vez de escrever, posso ditar a pergunta." |
| 1:50–2:15 | Resumos → Ouvir o resumo | "Cola os apontamentos, gera o resumo e ouve-o." |
| 2:15–2:35 | Foco → pausa → Respirar | "Nas pausas do Pomodoro, um minuto de respiração guiada para baixar o stress." |
| 2:35–3:00 | Slide: stack, equipa, URL | "Next.js, Supabase, 113 testes. Feito por três estudantes. Experimenta em studyai-umber.vercel.app." |

Dica: grava em 1080p; mostra o ecrã a funcionar, sem slides longos. Ensaia uma vez.

## Modelo de email para hackathon@ryzeapp.org

> Subject: Eligibility question — StudyAI (Submission ID RYZE-XXXXXX)
>
> Hello Ryze team, we are a team of three students registered for Ryze Hacks 2026. Our project, StudyAI, started on 22 Oct 2026 as a school project, before the event. During Ryze Hacks we built new features on top of it (accessibility menu, read-aloud, voice input, "explain simpler" and guided breathing) and we state this clearly in our submission. Could you confirm that our project is eligible, or tell us if you would prefer us to submit only the new features? Repository: https://github.com/pdramos/ryze-hacks-studyai. Thank you!
