# Arquitetura — gabrieltoth.com

## Stack (produção)

| Camada | Serviço | Plano |
|--------|---------|-------|
| Frontend + API Routes | [Vercel](https://vercel.com) | Hobby |
| DNS / CDN / WAF | [Cloudflare](https://cloudflare.com) | Free |
| Banco | [Supabase](https://supabase.com) | Free |
| E-mail transacional | [Resend](https://resend.com) | Free |
| Rate limiting (cache) | [Upstash Redis](https://upstash.com) | Free (opcional) |
| OAuth | Google Cloud Console | — |

Não usamos AWS, GCP, Azure, Lambda, ElastiCache nem SMTP próprio.

## Repositório

```
src/app/          → Next.js App Router (páginas + API routes)
src/lib/          → Lógica compartilhada (auth, db, supabase, youtube, config, posting, queue, etc.)
src/components/   → UI React
src/middleware/    → Next.js middleware (auth, CSRF, security headers)
docker/           → Postgres local (dev/testes)
scripts/          → Utilitários (schema docs, PSI extract, cleanup)
```

O subsistema de **auth** é o maior módulo (~50+ arquivos) em `src/lib/auth/` e `src/lib/middleware/`.

## Ambientes

| Ambiente | Arquivo local | Onde configurar na nuvem |
|----------|---------------|---------------------------|
| Desenvolvimento | `.env.local` (copiar de `.env.local.example`) | — |
| Vitest | `.env.test` (committed) | — |
| Espelho produção | `.env.production` (não commitar) | **Vercel → Settings → Environment Variables** |
| Docker local | `.env.docker` (opcional) | — |

O Next.js **não** carrega `.env.production` no `npm run dev`. Na Vercel, as variáveis vêm do painel, não do arquivo no disco.

## Autenticação

Auth é 100% custom — **sem Supabase Auth, NextAuth, Auth0 ou qualquer provedor terceiro**.

### Sistema de senhas

- **Somente Argon2id** (`src/lib/auth/password-security/argon2id-hasher.ts`)
- Senhas são "peppered" (concatenadas com `PEPPER_SECRET` antes do hash)
- Salt criptográfico único por hash (prevenção rainbow table)
- Comparação constant-time via `argon2.verify()` (nativa da lib)

### Sessões

- Sessão armazenada em cookie HTTP-only chamado `session`
- `SameSite=Strict`, `Secure` (produção), sem `path` restritivo
- Duração: 24h padrão, 30d com `rememberMe`
- Validada contra tabela `sessions` no PostgreSQL em toda request
- Server-side: `getServerSession(request)` de `src/lib/auth/get-server-session.ts`

### CSRF

- Tokens CSRF obrigatórios em toda mutation (POST/PUT/DELETE)
- **One-time use**: token é invalidado e regenerado após cada mutation bem-sucedida
- Armazenamento: in-memory Map keyed por session token, expira em 24h
- Validação: `crypto.timingSafeEqual()` (constant-time)
- Middleware: `src/lib/middleware/api-csrf-middleware.ts`
- Headers aceitos: `x-csrf-token` ou campo `csrfToken` no body
- Endpoint: `GET /api/auth/csrf` para obter token

### Rate limiting

- Implementação: `@upstash/ratelimit` com sliding window
- Fallback: allow-all se Upstash Redis não estiver configurado
- Limites por IP:
  - Auth: 5 requisições / 15 minutos
  - Rotas Phase H (settings, channels): 5 requisições / 15 minutos
  - Register: 3 / hora
  - Contact: 3 / hora
- Cache: Upstash Redis REST API (não requer Redis local)

### Admin client (Supabase)

- `getAdminClient()` em `src/lib/supabase/server.ts` — singleton que usa `SUPABASE_SERVICE_ROLE_KEY`
- Usado por todas as rotas de auth e operações internas
- Não exposto ao cliente (apenas server-side)

## Senhas

- **Somente Argon2id** (`src/lib/auth/password-security/argon2id-hasher.ts`)
- Only Argon2id is used; contas antigas devem ser recriadas após `scripts/cleanup-supabase.ts --confirm`

## E-mail

- **Resend** para contato e auth
- Variáveis: `RESEND_API_KEY`, `RESEND_FROM_EMAIL`, `RESEND_FROM_NAME`
- `SMTP_*` não é usado pelo código

## Docker local

```bash
docker compose -f docker/docker-compose.yml up -d postgres
```
