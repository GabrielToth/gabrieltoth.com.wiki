# Testing Guide

## Overview

This guide outlines the testing strategy for the gabrieltoth.com project, including unit tests, integration tests, and E2E tests.

## Test Structure

```
src/
├── __tests__/
│   ├── components/
│   ├── integration/
│   └── security/
└── ...

tests/
└── (Playwright E2E tests)
```

## Unit Tests

### Purpose

Test individual components and functions in isolation.

### Tools

- Vitest
- React Testing Library
- Jest DOM

### Running Tests

```bash
npm run test:unit                   # Run all unit tests
npm run test:unit -- --watch        # Watch mode
npm run test:coverage               # Generate coverage report
```

### Best Practices

- Test behavior, not implementation
- Use semantic queries (getByRole, getByLabelText)
- Test accessibility features
- Mock external dependencies
- Keep tests focused and isolated

## Integration Tests

### Purpose

Test how multiple components work together.

### Tools

- Vitest
- React Testing Library

### Running Tests

```bash
npm run test -- src/__tests__/integration/
```

### Best Practices

- Test complete user workflows
- Mock API responses
- Test error scenarios
- Verify data flow between components

## E2E Tests

### Purpose

Test complete user journeys from start to finish.

### Tools

- Playwright
- Chromium, Firefox, WebKit

### Running Tests

```bash
npm run test:e2e                    # Run all E2E tests
npm run test:e2e:headed             # Run with browser UI
npm run test:e2e:report             # View HTML report
```

### Best Practices

- Test complete user journeys
- Use realistic data
- Test error scenarios
- Test across browsers

## Accessibility Tests

Ensure WCAG 2.1 AA compliance.

### Tools

- axe-core
- React Testing Library
- Playwright

## Test Coverage

### Current Highlights

- Property-based tests for password hashing (salt uniqueness, Argon2id)
- Security attack matrix tests for all API routes
- Integration tests for auth flows, OAuth, credits
- Unit tests for validation, session management, CSRF

### Generate Coverage Report

```bash
npm run test:coverage
```

## Running the Full Suite

```bash
npm run test:all    # type-check → lint → format:check → spell-check → test
```

## Debugging Tests

```bash
npm run test:unit -- --inspect-brk
npm run test:e2e -- --debug
```

## Common Issues

### Tests Timing Out

- Increase timeout: `test.setTimeout(10000)`
- Check for infinite loops
- Verify API mocks are working

### Tests Failing Intermittently

- Check for race conditions
- Use `waitFor` for async operations
- Verify test isolation

## Resources

- [Vitest Documentation](https://vitest.dev/)
- [React Testing Library](https://testing-library.com/react)
- [Playwright Documentation](https://playwright.dev/)
