# Submissão — Ryze Hacks 2026

> Campos entre `[[ ]]` dependem das regras oficiais do hackathon e ainda têm de ser confirmados.

## Dados rápidos

| Campo | Valor |
| --- | --- |
| Nome do projeto | StudyAI |
| Tagline (≤ 80 car.) | A tua IA para estudar, organizar e construir o teu futuro. |
| Demo | https://studyai-umber.vercel.app |
| Código | `[[URL do novo repositório]]` |
| Vídeo | `[[URL do vídeo]]` |
| Equipa | Pedro Ramos, Martim, Vicente |
| Categoria / desafio | `[[a confirmar]]` |
| Plataforma de submissão | `[[Devpost / outra]]` |
| Prazo | `[[data e hora, com fuso]]` |
| Credenciais de teste | `[[criar conta de teste dedicada; NÃO usar contas reais]]` |

## Descrição curta (~280 caracteres)

StudyAI é uma plataforma de estudo em português de Portugal para o 7.º ao 12.º ano. O assistente de IA explica passo a passo em vez de dar só a resposta, e junta resumos, tarefas, calendário, Pomodoro e construtor de CV num só espaço.

## Descrição longa

### Inspiração
Estudar sozinho é difícil quando ninguém explica o caminho. Os alunos usam cinco ferramentas diferentes e, quando a matéria aperta, não sabem por onde começar. Explicações privadas custam 10 a 25 € por hora.

### O que faz
- **Assistente de IA** que guia o raciocínio passo a passo, em pt-PT, e lembra que as respostas podem conter erros.
- **Resumos** gerados a partir dos apontamentos do aluno.
- **Tarefas, calendário e Pomodoro** com estatísticas semanais.
- **Construtor de CV** a partir de dados introduzidos pelo aluno.
- **Contas** com sincronização e quotas Free/Premium impostas no servidor.

### Como foi construído
Next.js 15 + React 19 + TypeScript no Vercel. Supabase para autenticação e PostgreSQL com RLS por utilizador. As quotas diárias/mensais são consumidas de forma atómica em funções PostgreSQL. A IA corre no servidor via Groq (ou OpenAI); sem chave configurada, devolve erro explícito e nunca inventa respostas. 19 ficheiros de testes cobrem planos, quotas, formatação de respostas, tarefas, CV e temporizador.

### Desafios
- Fazer a IA ensinar em vez de responder: prompt pedagógico e verificações do formato das respostas (`tests/study-prompt.test.mjs`, `tests/answer-guards.test.mjs`).
- Impedir abuso de quotas: contagem no servidor, não no cliente.
- Privacidade de menores: exportação e eliminação de conta; fluxo de consentimento parental ainda por fazer.

### Do que nos orgulhamos
Produto publicado e funcional, feito por três estudantes, com segurança de dados tratada desde o início.

### O que aprendemos
Product-market fit para estudantes passa por confiança: transparência sobre erros da IA e sobre limites do produto.

### Próximos passos
Análise de PDFs e imagens, flashcards, quizzes, simuladores de exames nacionais, consentimento parental, checkout Premium.

## Limitações conhecidas

(Dizer isto ao júri é melhor do que ser descoberto.)

- O registo pede confirmação de autorização para menores, mas **não verifica idade nem autorização parental**.
- `/privacy` e `/terms` são minutas com campos por preencher.
- O Premium é ativado manualmente; não há pagamentos.
- Sem Supabase e sem chave de IA configuradas, a app não tem modo de demonstração.
- Os limites do nível gratuito da Groq (30 pedidos/min, 1 000/dia) podem afetar uma avaliação com muitos juízes em simultâneo.

## Checklist final

**Antes de submeter**
- [ ] Regras oficiais lidas e `[[campos]]` acima preenchidos
- [ ] Repositório público com este README, LICENSE e sem segredos (`git log -p | grep -i key`)
- [ ] https://studyai-umber.vercel.app abre e `/api/status` mostra `accountConfigured` e `quotaEnforced` a `true`
- [ ] Chave Groq com quota suficiente para o período de avaliação
- [ ] Conta de teste criada e a funcionar (confirmação de email já feita)
- [ ] Vídeo gravado, ≤ `[[limite]]` min, público/não listado
- [ ] 3 a 5 screenshots em `docs/assets/`
- [ ] `npm run typecheck && npm test && npm run build` passam
- [ ] Todos os membros da equipa adicionados na plataforma

**No dia**
- [ ] Submeter com pelo menos 2 h de folga antes do prazo
- [ ] Abrir a página da submissão em janela anónima para confirmar que está visível
- [ ] Guardar o comprovativo / email de confirmação

## Guião do vídeo (≈ 2 min)

| Tempo | Ecrã | Narração |
| --- | --- | --- |
| 0:00–0:15 | Título + dashboard | "Quantas vezes estudaste três horas e sentiste que não aprendeste nada? O problema é falta de método." |
| 0:15–0:35 | Landing page | "StudyAI junta assistente, resumos, tarefas, calendário e Pomodoro. Em português de Portugal, para o 7.º ao 12.º ano." |
| 0:35–1:10 | Assistente IA: funções quadráticas | "A IA não dá a resposta final: guia o raciocínio com perguntas até o aluno resolver sozinho." |
| 1:10–1:30 | Resumos | "Colamos os apontamentos e geramos o resumo." |
| 1:30–1:45 | Tarefas, calendário, Pomodoro | "E tudo o que é organização vive no mesmo sítio." |
| 1:45–2:00 | Slide: stack + equipa + URL | "Next.js, Supabase, Groq. Feito por três estudantes. Experimenta em studyai-umber.vercel.app." |
