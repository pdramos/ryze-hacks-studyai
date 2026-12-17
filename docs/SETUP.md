# Configuração

## Supabase
1. Cria um projeto em supabase.com.
2. Preenche em `.env.local`: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY` (só servidor).
3. Executa `supabase/migrations/202610220001_studyai_initial_schema.sql` no SQL Editor.
4. Em Authentication → URL Configuration, adiciona `http://localhost:3000/auth/callback` e o teu domínio `/auth/callback`.

## IA
```bash
AI_PROVIDER=groq
GROQ_API_KEY=a_tua_chave
AI_MODEL=openai/gpt-oss-20b
```
Reinicia o servidor. Sem chave, o assistente devolve erro explícito.

## Planos
```bash
npm run set-plan -- email@exemplo.pt premium
```

## Vercel
Importa o repositório, define as mesmas variáveis em Production e `NEXT_PUBLIC_APP_URL`. Confirma `/api/status`.
