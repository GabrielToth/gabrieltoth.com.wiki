# Module: Authentication

## Description

Custom authentication system using Argon2id password hashing with PostgreSQL as session database. No third-party auth provider (Supabase Auth, NextAuth, Auth0) is used — every component is custom-built.

## Features

- Login via email/password (Argon2id with pepper)
- Login via Google OAuth
- Multi-step registration flow with email verification
- HTTP-only session cookies (`session` cookie name)
- CSRF protection on all state-changing endpoints (one-time token with `crypto.timingSafeEqual()`)
- Rate limiting via `@upstash/ratelimit` sliding window (falls back to allow-all if Upstash unavailable)
- Session validation on every request
- Password security: Argon2id (memory-hard, ASIC/GPU resistant), peppered before hashing
- Audit logging to `audit_logs` table
- Multiple platform linking (Twitch, YouTube, TikTok, Facebook, Twitter, LinkedIn, Kick, Instagram)
- Service role key consolidation via `getAdminClient()` singleton

## Files

- `src/lib/auth/session.ts` - Session creation, validation, removal
- `src/lib/auth/get-server-session.ts` - Server-side session retrieval wrapper for API routes
- `src/lib/auth/csrf.ts` - CSRF token generation and validation
- `src/lib/auth/csrf-validator.ts` - CSRF token constant-time comparison
- `src/lib/auth/rate-limit.ts` / `src/lib/rate-limit.ts` - `rateLimitByKey()` with Upstash sliding window
- `src/lib/auth/password-security/` - Argon2id hashing, pepper, salt generation, input validation
- `src/lib/auth/audit-logging.ts` - Authentication event logging
- `src/lib/auth/unified-auth.ts` - Unified sign-in logic (email/password + OAuth)
- `src/lib/auth/registration-session.ts` - Multi-step registration state management
- `src/lib/auth/oauth/` - OAuth state signer, provider configs
- `src/lib/supabase/server.ts` - `getAdminClient()` singleton for service role key access
- `src/lib/middleware/csrf-protection.ts` - In-memory CSRF token store with 24h expiry
- `src/lib/middleware/api-csrf-middleware.ts` - CSRF validation + regeneration for API routes
- `src/middleware/auth-middleware.ts` - Next.js middleware for protected route redirect
- `src/app/api/auth/*/route.ts` - Auth API routes (login, register, logout, callback, etc.)

## Flow

### Email/Password Login

1. User enters email and password
2. Rate limit check (5 attempts / 15 min sliding window)
3. CSRF token validated (`x-csrf-token` header or body field)
4. Password hashed with Argon2id (with pepper) and verified against DB
5. Session cookie created (HTTP-only, Secure, SameSite=Strict)
6. CSRF token regenerated (one-time use)
7. Audit log written
8. User redirected to dashboard

### Registration

1. User enters email and password
2. Rate limit check + CSRF validation
3. Validated and hashed with Argon2id
4. User record created (email_verified = false)
5. Verification email sent via Resend
6. User clicks email link to verify
7. Account completion flow (name, phone, etc.)

### Google OAuth

1. Frontend initiates Google OAuth via Google Identity Services
2. Google returns authorization code
3. Backend exchanges code for ID token
4. Google token validated against Google servers
5. Existing user looked up by email, or new user created
6. Session cookie created
7. Redirected to account completion (if new) or dashboard (if existing)

## Platform Linking

After login, user can link:

- YouTube, Facebook, Instagram, Twitter, LinkedIn, Twitch, TikTok, Kick

Each link stores:

- `platform_user_id`
- `platform_username`
- `access_token` / `refresh_token` (encrypted)

## Session Management

- Session ID stored in HTTP-only cookie named `session`
- Duration: 24 hours (default) or 30 days (rememberMe)
- Validated against `sessions` table in PostgreSQL on every request
- Expired sessions are cleaned up automatically

## CSRF Protection

- All POST, PUT, DELETE endpoints require a valid CSRF token
- Tokens are one-time use: regenerated after every successful mutation
- In-memory Map keyed by session token, 24-hour expiry
- Constant-time comparison via `crypto.timingSafeEqual()`
- CSRF middleware checks `x-csrf-token` header or `csrfToken` body field

## Rate Limiting

- Auth endpoints: 5 req/15min sliding window (login, password reset)
- All Phase H routes (user settings, channels): 5 req/15min sliding window
- Register: 3 req/hour
- Email check: 10 req/min
- Verification email: 3 req/hour
- Implementation: `@upstash/ratelimit` (sliding window) with allow-all fallback

## Database

- `sessions` table: session_id, user_id, expires_at
- `users` table: email, password_hash (Argon2id), name, email_verified, google_id, etc.
- `email_verification_tokens` table: single-use tokens with 24h expiry
- `audit_logs` table: all auth events logged
- `csrf_tokens` table: CSRF token storage (in-memory map, not DB)
- All auth routes use `getAdminClient()` from `src/lib/supabase/server.ts` for service role access

## Configuration

Key environment variables:

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | PostgreSQL connection string |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key (server-side only) |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth secret |
| `RESEND_API_KEY` | Transactional email delivery |
| `PEPPER_SECRET` | Argon2id pepper for password hashing |
| `UPSTASH_REDIS_REST_URL` | Optional: Upstash Redis for rate limiting |
| `UPSTASH_REDIS_REST_TOKEN` | Optional: Upstash Redis token |

## Status: 🟢 IMPLEMENTED
