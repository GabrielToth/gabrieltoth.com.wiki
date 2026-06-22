# Account Completion Flow - Developer Guide

## Overview

This guide provides technical documentation for developers working on the Account Completion Flow feature. It covers architecture, implementation details, and best practices.

## Architecture

### System Components

The Account Completion Flow consists of five main components:

1. **OAuth Callback Handler** - Detects incomplete accounts and generates temporary tokens
2. **Middleware** - Intercepts requests and redirects incomplete accounts to the completion flow
3. **Account Completion UI** - Multi-step form for completing account data
4. **API Endpoint** - Processes and persists account completion data
5. **Database Schema** - Tracks account completion status and new user fields

### Data Flow

```
OAuth Callback
    ↓
[User has password_hash?]
    ├─ YES → Create session → Redirect to dashboard
    └─ NO → Generate temp token → Return requiresPassword: true
                ↓
        Frontend redirects to /[locale]/auth/complete-account
                ↓
        Middleware validates temp token
                ↓
        Account Completion UI loads
                ↓
        User completes form (3 steps)
                ↓
        POST /api/auth/complete-account
                ↓
        API validates and persists data
                ↓
        Create session → Redirect to dashboard
```

## File Structure

```
src/
├── app/
│   ├── api/
│   │   └── auth/
│   │       ├── complete-account/
│   │       │   ├── route.ts          # API endpoint
│   │       │   └── route.test.ts     # API tests
│   │       └── oauth/
│   │           └── callback/
│   │               └── route.ts      # OAuth callback handler
│   └── [locale]/
│       └── auth/
│           └── complete-account/
│               ├── page.tsx          # Main page
│               ├── complete-account-form.tsx
│               ├── steps/
│               │   ├── step-1-prefilled.tsx
│               │   ├── step-2-new-fields.tsx
│               │   └── step-3-verification.tsx
│               ├── components/
│               │   ├── progress-indicator.tsx
│               │   ├── field-editor.tsx
│               │   ├── password-strength.tsx
│               │   └── data-summary.tsx
│               └── hooks/
│                   └── useAccountCompletion.ts
├── lib/
│   └── auth/
│       ├── account-completion-validation.ts
│       ├── account-completion-validation.test.ts
│       ├── account-completion.property.test.ts
│       ├── temp-token.ts
│       ├── temp-token.test.ts
│       ├── user.ts
│       ├── user.test.ts
│       ├── session.ts
│       ├── session.test.ts
│       ├── audit-logging.ts
│       ├── audit-logging.test.ts
│       ├── error-handling.ts
│       ├── error-handling.test.ts
│       └── middleware/
│           ├── account-completion.ts
│           └── account-completion.test.ts
├── middleware.ts                      # Main middleware
└── __tests__/
    └── integration/
        ├── account-completion-e2e.test.ts
        ├── account-completion-middleware.test.ts
        ├── account-completion-duplicate-email.test.ts
        └── account-completion-multilingual.test.ts
```

## Key Modules

### Temporary Token Module (`src/lib/auth/temp-token.ts`)

Handles generation and validation of temporary tokens.

**Functions:**

- `generateTempToken(payload)` - Generates a new temporary token
- `validateTempToken(token)` - Validates and decodes a temporary token

### Validation Module (`src/lib/auth/account-completion-validation.ts`)

Validates all account completion data.

**Functions:**

- `validatePassword(password)` - Validates password strength
- `validatePhoneNumber(phone)` - Validates phone number format
- `validateBirthDate(birthDate)` - Validates birth date and age
- `validateEmail(email)` - Validates email format
- `validateAccountCompletionData(data)` - Validates all fields

### User Module (`src/lib/auth/user.ts`)

Handles user database operations.

**Functions:**

- `getUserByEmail(email)` - Gets user by email
- `updateUserAccountCompletion(oauthId, data)` - Updates user with completion data
- `markAccountInProgress(userId)` - Marks account as in progress
- `markAccountCompleted(userId)` - Marks account as completed

### Session Module (`src/lib/auth/session.ts`)

Handles session creation and management.

**Functions:**

- `createSession(userId)` - Creates a new session
- `getSession(sessionId)` - Gets session by ID
- `invalidateSession(sessionId)` - Invalidates a session

### Audit Logging Module (`src/lib/auth/audit-logging.ts`)

Logs all account completion events.

**Functions:**

- `logAuditEvent(action, email, ip, data, userId)` - Logs an audit event

## Database Schema

### Users Table

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) NOT NULL UNIQUE,
  password_hash VARCHAR(255),
  oauth_provider VARCHAR(20),
  oauth_id VARCHAR(255),
  name VARCHAR(255) NOT NULL,
  picture TEXT,
  phone_number VARCHAR(20),
  birth_date DATE,
  account_completion_status VARCHAR(20) DEFAULT 'pending',
  account_completed_at TIMESTAMP,
  email_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_account_completion_status ON users(account_completion_status);
CREATE INDEX idx_email ON users(email);
CREATE INDEX idx_oauth_id ON users(oauth_id);
```

## Testing

### Unit Tests

Unit tests are located in `src/lib/auth/*.test.ts` files.

### Integration Tests

Integration tests are located in `src/__tests__/integration/account-completion-*.test.ts` files.

### Property-Based Tests

Property-based tests are located in `src/lib/auth/*.property.test.ts` files.

## Running Tests

```bash
npm run test
npm run test:coverage
```

## Security Best Practices

### Password Security

- Hash passwords using Argon2id
- Never log or store passwords in plain text
- Validate password strength on both client and server

### Session Security

- Use HTTP-only cookies
- Set Secure flag for HTTPS
- Set SameSite=Strict to prevent CSRF
- Expire sessions after 30 days

### Data Validation

- Validate all inputs on both client and server
- Sanitize HTML to prevent XSS
- Use parameterized queries to prevent SQL injection

### Rate Limiting

- Limit to 5 requests per hour per IP
- Limit to 10 requests per hour per email
- Return 429 status code when limit exceeded
