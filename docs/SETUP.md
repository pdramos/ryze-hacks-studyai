# Setup

## Supabase
1. Create a project at supabase.com.
2. Fill in `.env.local`: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY` (server only).
3. Run **every file in `supabase/migrations/`, in filename order**, in the SQL Editor (or `supabase db push`). Skipping the later ones is unsafe: `202610290001_tighten_table_grants.sql` stops signed-in users from editing their own plan, and `202610290002_refund_quota.sql` adds the quota refund functions the API calls.
4. In Authentication → URL Configuration, add `http://localhost:3000/auth/callback` and your domain's `/auth/callback`.
5. In Authentication → Sign In / Providers, turn on **Allow anonymous sign-ins**. The "Try without an account" button needs it.

## AI
```bash
AI_PROVIDER=groq
GROQ_API_KEY=your_key
AI_MODEL=openai/gpt-oss-120b
```
Restart the server. Without a key the assistant returns an explicit error.

## Plans
```bash
npm run set-plan -- email@example.com premium
```

## Vercel
Import the repository, set the same variables in Production plus `NEXT_PUBLIC_APP_URL`, and check `/api/status`.
