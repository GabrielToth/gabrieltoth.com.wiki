# Module: Authentication

## Description

Custom authentication system using Argon2id password hashing with PostgreSQL as session database.

## Features

- Login via email/password (Argon2id)
- Login via Google OAuth
- Multiple platform linking (Twitch, YouTube, Kick, TikTok, etc.)
- Cross-platform unique identifier

## Files

- `src/lib/auth/` - Auth configuration
- `src/app/api/auth/*/route.ts` - Auth API routes

## Flow

1. User clicks "Login with Google" or enters email/password
2. Password hashed with Argon2id and verified against DB
3. HTTP-only session cookie created
4. User redirected to dashboard

## Platform Linking

After login, user can link:

- Twitch, YouTube, Kick, TikTok, Facebook, Trovo, Kwai

Each link stores:

- `platform_user_id`
- `platform_username`
- `access_token` / `refresh_token`

## Status: 🟢 IMPLEMENTED
