# ADR-001: Replace Supabase Auth with Custom Argon2id Authentication

- **Status**: Accepted
- **Date**: 2026-06-22
- **Author**: Agent (automated refactor)

## Context

The project originally used `@supabase/ssr` and the Supabase Auth JavaScript API (`supabase.auth.signInWithPassword()`, `supabase.auth.resetPasswordForEmail()`, etc.) for all authentication flows including login, registration, password reset, and session management.

This approach had several problems:

1. **Free plan limitation**: Supabase Auth on the free plan has strict rate limits and lacks advanced features like personalized password policies.
2. **Lock-in**: Switching to a different Postgres provider would require rewriting all auth code.
3. **LGPD compliance**: Brazilian LGPD (Lei Geral de Proteção de Dados) requires granular control over password storage algorithms. Supabase Auth abstracts this away — we cannot guarantee Argon2id is used.
4. **Dependency surface**: `@supabase/ssr` added complexity for cookie-based session management that duplicated what we could do with simpler JWT tokens.

## Decision

Replace all Supabase Auth calls with custom authentication built on:

1. **Argon2id** password hashing via the `argon2` npm package
2. **Custom users table** in `public.users` with `password_hash` (nullable for OAuth users)
3. **Session tokens** stored in a `sessions` table (not Supabase's private auth schema)
4. **Password reset tokens** in a `password_reset_tokens` table (not Supabase's built-in flow)
5. **Direct Postgres queries** via `pg` package for all auth operations

The following files were rewritten:

| File | What changed |
|------|-------------|
| `src/lib/auth/unified-auth.ts` | Rewritten entirely — no `supabase.auth.*` calls |
| `src/app/[locale]/login/login-form.tsx` | Uses `fetch("/api/auth/login")` instead of Supabase client |
| `src/app/[locale]/reset-password/page.tsx` | Passes `searchParams.token` to form |
| `src/app/[locale]/reset-password/reset-password-form.tsx` | Uses `fetch()` instead of Supabase client |
| `src/app/api/auth/forgot-password/route.ts` | Custom token in `password_reset_tokens` table |
| `src/lib/middleware.ts` | Rewritten to `validateSession()` instead of Supabase middleware |
| `src/lib/supabase/client.ts`, `server.ts` | Simplified — direct `@supabase/supabase-js`, no `@supabase/ssr` |

## Consequences

- **Positive**: Full control over password hashing (Argon2id verified), no Supabase Auth rate limits, easier to switch Postgres providers, reduced dependency count.
- **Positive**: LGPD compliance is now verifiable in code.
- **Negative**: We lost Supabase's built-in session management (Magic Links, PKCE flow, social login buttons). Social login (Google, Facebook) is handled separately via OAuth flow.
- **Negative**: About 20 source files and 3 test files had to be rewritten.
- **Risks**: Session invalidation, token rotation, and brute-force protection are now our responsibility.

## Related

- [[Architecture]]
- [[API-Auth]]
