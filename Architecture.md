# Arquitetura — gabrieltoth.com

## Stack (produção)

| Camada | Serviço | Plano |
|--------|---------|--------|
| Frontend + API Routes | [Vercel](https://vercel.com) | Hobby |
| DNS / CDN / WAF | [Cloudflare](https://cloudflare.com) | Free |
| Banco | [Supabase](https://supabase.com) | Free |
| E-mail transacional | [Resend](https://resend.com) | Free |
| OAuth | Google Cloud Console | — |

Não usamos AWS, GCP, Azure, Lambda, ElastiCache nem SMTP próprio.

## Repositório

```
src/app/          → Next.js App Router (páginas + API routes)
src/lib/          → Lógica compartilhada (auth, db, youtube, config)
src/components/   → UI React
docker/           → Postgres local (dev/testes)
scripts/          → Utilitários (cleanup Supabase, secrets)
```

## Ambientes

| Ambiente | Arquivo local | Onde configurar na nuvem |
|----------|---------------|---------------------------|
| Desenvolvimento | `.env.local` (copiar de `.env.local.example`) | — |
| Vitest | `.env.test` (committed) | — |
| Espelho produção | `.env.production` (não commitar) | **Vercel → Settings → Environment Variables** |
| Docker local | `.env.docker` (opcional) | — |

O Next.js **não** carrega `.env.production` no `npm run dev`. Na Vercel, as variáveis vêm do painel, não do arquivo no disco.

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
