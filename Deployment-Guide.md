# Account Completion Flow - Deployment Guide

## Pre-Deployment Checklist

Before deploying to production, ensure all items are completed:

### Code Quality

- [ ] All unit tests passing (`npm run test`)
- [ ] All integration tests passing (`npm run test -- src/__tests__/integration/`)
- [ ] All property-based tests passing
- [ ] Code coverage > 80%
- [ ] No linting errors (`npm run lint`)
- [ ] No TypeScript errors (`npm run type-check`)
- [ ] Build successful (`npm run build`)

### Documentation

- [ ] API documentation updated
- [ ] Developer guide updated
- [ ] User guide updated
- [ ] README updated
- [ ] Deployment guide completed

### Security

- [ ] Security audit completed
- [ ] OWASP Top 10 vulnerabilities checked
- [ ] SQL injection prevention verified
- [ ] XSS prevention verified
- [ ] CSRF protection verified
- [ ] Rate limiting configured
- [ ] Password hashing verified (Argon2id parameters)
- [ ] Session security verified (HTTP-only, Secure, SameSite)

### Performance

- [ ] Lighthouse score > 90
- [ ] Core Web Vitals targets met
  - LCP < 2.5s
  - FID < 100ms
  - CLS < 0.1
- [ ] API response time < 500ms
- [ ] Database query time < 200ms
- [ ] Bundle size acceptable

### Database

- [ ] Migration script created
- [ ] Migration tested in staging
- [ ] Rollback plan documented
- [ ] Database backups configured
- [ ] Indexes created
- [ ] Query performance verified

### Accessibility

- [ ] WCAG 2.1 AA compliance verified
- [ ] Keyboard navigation tested
- [ ] Screen reader tested
- [ ] Color contrast verified
- [ ] Form labels verified

## Database Migration

### Create Migration

```bash
# Create migration file
npm run db:create-migration -- add_account_completion_fields
```

### Rollback Plan

```bash
# If migration fails, rollback
npm run db:rollback

# Verify rollback
npm run db:verify
```

## Staging Deployment

### 1. Deploy to Staging

```bash
npm run build

# Deploy to staging environment
npm run deploy:staging
```

### 2. Manual Testing

- [ ] Test account completion flow in English
- [ ] Test account completion flow in Portuguese
- [ ] Test account completion flow in Spanish
- [ ] Test account completion flow in German
- [ ] Test middleware redirection
- [ ] Test duplicate email prevention
- [ ] Test error handling

### 3. Security Testing

```bash
# Run security tests
npm run test:security
```

## Production Deployment

### 1. Pre-Deployment

```bash
# Check production health
curl https://gabrieltoth.com/api/health
```

### 2. Deploy Application

```bash
npm run build

# Verify deployment
curl https://gabrieltoth.com/api/health
```

### 3. Monitor Deployment

- [ ] Check error rates (should be < 0.1%)
- [ ] Check API response times (should be < 500ms)
- [ ] Check database query times (should be < 200ms)
- [ ] Monitor logs for errors

## Rollback Plan

If issues occur after deployment:

### 1. Disable Feature Flag

```bash
npm run feature-flag:disable account-completion
```

### 2. Application Rollback

```bash
npm run deploy:rollback:prod

# Verify rollback
curl https://gabrieltoth.com/api/health
```

## Feature Flags

### Toggle Feature Flag

```bash
# Enable
npm run feature-flag:enable account-completion

# Disable
npm run feature-flag:disable account-completion

# Check status
npm run feature-flag:status account-completion
```

## Troubleshooting

### Issue: Migration Failed

**Symptoms:** Database migration fails during deployment

**Solution:**

1. Check migration logs
2. Verify database connection
3. Rollback migration: `npm run db:rollback`
4. Fix migration script
5. Re-run migration: `npm run db:migrate`

### Issue: High Error Rate

**Symptoms:** Error rate > 1% after deployment

**Solution:**

1. Check error logs
2. Identify error pattern
3. Rollback if necessary: `npm run deploy:rollback:prod`
4. Fix issue and re-deploy

### Issue: Slow API Response

**Symptoms:** API response time > 500ms

**Solution:**

1. Check database query time
2. Optimize slow queries
3. Add database indexes if needed
4. Re-deploy and monitor
