# StudyAI — Ryze Hacks 2026

**Uma IA que ensina a pensar, e que qualquer aluno consegue usar.**

> **Demo online:** https://studyai-umber.vercel.app
> **Tracks:** AI in Education · Accessible Education · Student Wellbeing & Productivity

![Ryze Hacks 2026](docs/assets/banner.png)

StudyAI é uma plataforma de estudo em português de Portugal para alunos do 7.º ao 12.º ano. O assistente **não dá só a resposta**: guia o aluno passo a passo até ele resolver sozinho. Tudo o resto do estudo (resumos, tarefas, calendário, foco, CV) vive no mesmo sítio — e agora é **acessível a alunos com dislexia, baixa visão, dificuldade em escrever ou ansiedade**.

---

## O problema

Um aluno usa o caderno, o grupo da turma, o Google, o YouTube e uma app de tarefas. A informação está espalhada e, quando a matéria aperta, a pergunta é sempre a mesma: **por onde começo?** Explicações privadas custam 10 a 25 € por hora, e as ferramentas de IA generalistas dão a resposta final sem ensinar — e raramente pensam em alunos com necessidades diferentes.

## O que construímos para o Ryze Hacks

| Novo no hackathon | Track | O que faz |
| --- | --- | --- |
| **Menu de Acessibilidade** (botão em todas as páginas) | Accessible Education | Texto até 125%, tipo de letra *Atkinson Hyperlegible* (desenhada para dislexia e baixa visão), espaçamento amplo, **alto contraste** (claro e escuro), animações reduzidas. Respeita `prefers-reduced-motion`. Guardado no dispositivo. |
| **Ouvir em voz alta** | Accessible Education | Cada resposta da IA e cada resumo podem ser lidos em voz alta, com voz pt-PT quando existe. Uma leitura de cada vez, com botão de parar. |
| **Ditado por voz** | Accessible Education | O aluno dita a pergunta ao assistente (pt-PT) em vez de escrever. |
| **"Explica mais simples"** | AI in Education | Um clique pede à IA para reexplicar com frases curtas, exemplo concreto e uma pergunta de verificação. |
| **Respiração guiada 4-4-6** | Wellbeing & Productivity | Nas pausas do Pomodoro, 1 minuto de respiração guiada (inspira 4 s, segura 4 s, expira 6 s). |
| Correção de segurança | — | O limite de tamanho dos dados passou a valer também *depois* da fusão de sessões no servidor. |

Tudo o novo tem testes (`tests/a11y-prefs.test.mjs`) e funciona sem chave de IA, porque é feito no browser.

## O que já existia antes do hackathon (transparência)

A StudyAI nasceu a **22 de outubro de 2026** como projeto escolar de criação de empresa, em https://github.com/pdramos/study (94 commits antes do hackathon). Já tinha: assistente de IA passo a passo, resumos, tarefas, calendário, Pomodoro, construtor de CV, contas Supabase, quotas Free/Premium e deploy no Vercel. **Este repositório é esse produto mais o trabalho feito durante o Ryze Hacks acima.** Não o apresentamos como construído do zero na semana do evento — pedimos ao júri que avalie sobretudo as funcionalidades marcadas como novas, e o produto completo que as suporta. Ver [`docs/SUBMISSION.md`](docs/SUBMISSION.md#transparência).

### Uso de IA na construção
O código foi escrito pela equipa com ajuda de assistentes de código de IA (Claude Code, entre outros). A equipa revê e consegue explicar o projeto. Em runtime, o assistente usa modelos via Groq/OpenAI no servidor.

## Como testar (para o júri)

1. Abre https://studyai-umber.vercel.app e clica no botão **Acessibilidade** (canto inferior esquerdo): experimenta "Muito legível", "Alto contraste" e "Muito grande". Funciona sem conta.
2. Cria conta (ou usa as credenciais de teste em [`docs/SUBMISSION.md`](docs/SUBMISSION.md)).
3. **Assistente IA** → "Explica-me funções quadráticas passo a passo." → carrega em 🔊 para ouvir, em **Explica mais simples**, ou no microfone para ditar a pergunta (Chrome/Edge).
4. **Resumos** → cola dois parágrafos → gera → **Ouvir o resumo**.
5. **Foco** → termina uma sessão (ou escolhe a pausa) → **Respirar 1 minuto**.

## Critérios do júri → onde ver

| Critério | Onde |
| --- | --- |
| Impacto e relevância (25) | 386 mil alunos do secundário em PT; acessibilidade para dislexia/baixa visão; alternativa gratuita às explicações |
| Execução técnica (25) | Next.js 15 + Supabase RLS; quotas atómicas no PostgreSQL; 113 testes; cabeçalhos de segurança (HSTS, anti-framing); IA no servidor sem inventar respostas |
| Inovação (20) | IA pedagógica que ensina em vez de responder + acessibilidade integrada no fluxo de estudo |
| Design e UX (15) | Sistema "Caderno", temas claro/escuro, 6 cores, WCAG: contraste ≥ 3:1 nos controlos, foco visível, skip-link |
| Apresentação (15) | Vídeo ≤ 3 min e [`docs/SUBMISSION.md`](docs/SUBMISSION.md) |

## Arquitetura

```mermaid
flowchart LR
  A[Aluno · browser] -->|Next.js App Router| B[Vercel]
  A -->|Web Speech API| A
  B -->|Auth + RLS| C[(Supabase PostgreSQL)]
  B -->|prompt pedagógico, quotas no servidor| D[Groq / OpenAI]
  C -->|consume_ai_quota · consume_summary_quota| B
```

- Preferências de acessibilidade: `lib/a11y-prefs.mjs` → atributos `data-a11y-*` no `<html>` → `app/styles/accessibility.css` e tokens de alto contraste em `tokens.css`.
- Voz: `components/ReadAloudButton.tsx` (speechSynthesis) e `components/VoiceInputButton.tsx` (SpeechRecognition), só aparecem onde o browser suporta.

## Executar localmente

```bash
npm ci
cp .env.example .env.local   # preenche as chaves
npm run dev
```

Detalhes em [`docs/SETUP.md`](docs/SETUP.md). Verificações: `npm run typecheck`, `npm test`, `npm run build`.

## Segurança e honestidade do produto

- RLS por `auth.uid()`; plano e quotas só alteráveis no servidor.
- Chaves só no servidor. Sem chave de IA, o assistente devolve erro explícito e **nunca simula respostas**.
- A IA lembra que pode errar e não apresenta exercícios gerados como exames oficiais.
- Limitações conhecidas (ex.: consentimento parental ainda não verificado): [`docs/SUBMISSION.md`](docs/SUBMISSION.md#limitações-conhecidas).

## Equipa

Pedro Ramos · Martim · Vicente

## Licença

[MIT](LICENSE)
