# StudyAI — Ryze Hacks 2026

**A tua IA para estudar, organizar e construir o teu futuro.**

> Submissão da equipa StudyAI ao **Ryze Hacks 2026**.
> **Demo online:** https://studyai-umber.vercel.app

StudyAI é uma plataforma de estudo em português de Portugal para alunos do 7.º ao 12.º ano. Em vez de dar só a resposta final, o assistente de IA **guia o aluno passo a passo** até ele resolver sozinho — e tudo o resto do estudo (resumos, tarefas, calendário, Pomodoro, CV) vive no mesmo sítio.

![Ryze Hacks 2026](docs/assets/banner.png)

---

## O problema

Um aluno usa o caderno, o grupo da turma, o Google, o YouTube e uma app de tarefas. A informação existe, mas está espalhada, e quando a matéria aperta a pergunta é sempre a mesma: **por onde começo?** Explicações privadas custam 10 a 25 € por hora.

## A solução

| Módulo | O que faz |
| --- | --- |
| Assistente de IA | Explica passo a passo, em pt-PT, com perguntas que levam ao raciocínio |
| Resumos | Gera resumos a partir dos apontamentos do aluno |
| Tarefas e calendário | Organiza prazos e mostra o que fazer hoje |
| Pomodoro | Sessões de foco com estatísticas |
| Construtor de CV | CV editável, exportável em `.txt` e PDF |
| Contas | Login, sincronização, quotas Free/Premium no servidor |

## Como testar (para o júri)

1. Abre https://studyai-umber.vercel.app
2. Cria conta com email (ou usa as credenciais de teste em [`docs/SUBMISSION.md`](docs/SUBMISSION.md)).
3. Experimenta **Assistente IA**: *"Explica-me funções quadráticas passo a passo."*
4. Experimenta **Resumos**: cola dois parágrafos e gera.
5. Volta ao **Dashboard** para ver tarefas e progresso.

## Stack

Next.js 15 · React 19 · TypeScript · Supabase (Auth + PostgreSQL + RLS) · Groq / OpenAI · Vercel

## Executar localmente

```bash
npm ci
cp .env.example .env.local   # preenche as chaves
npm run dev
```

Abre `http://localhost:3000`. Detalhes de Supabase e IA em [`docs/SETUP.md`](docs/SETUP.md).

```bash
npm run typecheck
npm test
npm run build
```

## Segurança e honestidade do produto

- RLS por `auth.uid()` em todas as tabelas de utilizador.
- Plano e quotas verificados no servidor (`consume_ai_quota`, `consume_summary_quota`); o cliente não os altera.
- Chaves só no servidor. Sem chave de IA, o assistente devolve erro explícito e **nunca simula respostas**.
- Limitações conhecidas: ver [`docs/SUBMISSION.md`](docs/SUBMISSION.md#limitações-conhecidas).

## Equipa

Pedro Ramos · Martim · Vicente

## Relação com o repositório original

Este repositório é o snapshot da StudyAI preparado para o Ryze Hacks 2026. O projeto original e o seu histórico estão em https://github.com/pdramos/study. O site publicado é o mesmo.

## Licença

[MIT](LICENSE)
