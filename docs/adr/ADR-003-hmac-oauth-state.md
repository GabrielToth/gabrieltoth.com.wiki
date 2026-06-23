# ADR-003: Replace Redis with HMAC-Signed State for OAuth State

- **Status**: Accepted
- **Date**: 2026-06-22
- **Author**: Agent (automated refactor)

## Context

OAuth 2.0 flows require a `state` parameter to prevent CSRF attacks. The standard pattern is:

1. Generate a random `state` value
2. Store it in Redis with a TTL
3. Send it in the OAuth redirect URL
4. Verify it matches when the user returns from the OAuth provider

The project originally stored OAuth state in Redis via `@upstash/redis`. However:

1. **Latency**: The Instagram OAuth callback route reads state from Redis — each OAuth flow requires at least 2 Redis round-trips.
2. **Cost**: Upstash Redis on the free plan has limited requests per day. OAuth flows are bursty and could hit limits.
3. **Complexity**: The callback route had to handle Redis connection errors separately from OAuth errors.
4. **Sessions table exists**: The project already has a `sessions` table — but putting OAuth state there would add write amplification.

## Decision

Replace Redis-based OAuth state with **HMAC-signed state tokens**.

The mechanism:

1. Generate a random nonce + embed the OAuth provider name + user identifier
2. Sign the payload with `HMAC-SHA256` using `TOKEN_ENCRYPTION_KEY`
3. Encode as base64url-safe — this is the `state` parameter
4. In the callback route, verify the HMAC signature and extract the payload
5. No server-side storage needed — the state is self-contained

Files changed:

| File | Change |
|------|--------|
| `src/lib/oauth/state-signer.ts` | Created — provides `signState()` and `verifyState()` |
| `src/app/api/youtube/link/start/route.ts` | Uses `state-signer.ts` instead of Redis |
| `src/app/api/youtube/link/start/route.test.ts` | Redis mock removed, state-signer mock added |
| `src/app/api/youtube/link/callback/route.ts` | Uses `state-signer.ts` instead of Redis |
| `src/app/api/oauth/callback/instagram/route.ts` | Uses `state-signer.ts` instead of Redis |

All YouTube + Instagram OAuth flows now use HMAC-signed state.

## Consequences

- **Positive**: Zero Redis dependency for OAuth flows — works even if Redis is down.
- **Positive**: Lower latency (no network round-trip to verify state).
- **Positive**: No rate limit concerns for OAuth.
- **Positive**: Easier to test — mock a single function instead of a Redis connection.
- **Negative**: State cannot be revoked server-side (only expires via TTL embedded in the token).
- **Risks**: `TOKEN_ENCRYPTION_KEY` must be kept secret — anyone with the key can forge valid state tokens.

## Related

- [[API-Auth]]
- [[ADR-001]]
