# Auditoria — Starter (Next.js + Prisma + OTP por e-mail)

MVP para rodar no **Vercel** com Postgres (Neon/Supabase) e autenticação por **código OTP** via Resend.

## Como usar

1. Clone o projeto e copie `.env.example` para `.env` ajustando os valores.
2. Instale deps e gere o client:
   ```bash
   npm ci
   npx prisma generate
   npx prisma migrate deploy
   ```
3. Rode local:
   ```bash
   npm run dev
   ```
4. Deploy no Vercel:
   - Adicione as variáveis do `.env` no painel do Vercel.
   - Configure o domínio `auditoria.seudominio.com.br`.
   - Faça o primeiro login com seu e-mail: você receberá um **OTP**.

## Próximos passos
- CRUD de templates e checklists.
- Assinatura com hash + QR (rota pública /verify).
- Perfis e RBAC por organização.
