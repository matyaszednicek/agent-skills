---
name: cb-sentry-logging
description: This skill should be used when the user asks to "log to sentry", "add error logging", "add sentry context", "handle errors", "report errors", mentions "BackyardLogger", mentions "FrontyardLogger", "logToSentry", "error monitoring", or when implementing error handling that involves third-party error tracking. Provides Crowdberry-specific best practices for Sentry error logging.
version: 1.0.0
---

# Sentry Error Logging Best Practices

## Overview

This skill provides guidelines for logging errors to Sentry in the Crowdberry backyard application using `BackyardLogger.logToSentry()` and `FrontyardLogger.logToSentry()`.

## When to Log to Sentry

### Use `logToSentry` (errors) for:

- Critical payment/financial processing failures
- Database operation failures that affect business logic
- Authentication/security failures after successful verification
- Third-party API failures that are non-recoverable
- Cron job failures
- Data integrity issues

### Use `logToSentry` with `level: 'warning'` for:

- Transient third-party API failures with retry/fallback logic
- Non-critical operations that continue despite failure (e.g., cleanup, audit logs)
- Data anomalies that don't block the main flow (e.g., field mismatches)
- Edge cases that are logged for visibility but handled gracefully

### Use `logToConsoleOnly` instead for:

- Client validation errors (invalid request body/query)
- Expected authentication failures (401/403 from middleware)
- Bot/scanner traffic
- Rate limiting triggers

## Error Levels

```typescript
// Default - error level (most common)
BackyardLogger.logToSentry(new Error("Failed to process payment."));

// Warning - for non-critical issues
BackyardLogger.logToSentry(new Error("Failed to update audit log."), {
  level: "warning",
});

// Fatal - for critical system failures
BackyardLogger.logToSentry(new Error("Failed to store payment transaction."), {
  level: "fatal",
});
```

## Adding Context

Always add relevant context using the `extra` field to help debug issues:

```typescript
BackyardLogger.logToSentry(new Error("Failed to process investment."), {
  extra: {
    investmentId,
    dealId,
    transactionId,
  },
});
```

### Safe Identifiers to Include

These can be safely sent to Sentry (used for lookups in internal systems):

- `transactionId`
- `investmentId`
- `dealId`
- `envelopeId` (DocuSign)
- `sessionId` (IDV)
- `amlScreeningId`
- `contractType`
- `contactId`

### NEVER Send to Sentry (PII/Sensitive Data)

- JWT tokens (contain IBANs, names, account details)
- Full webhook request bodies
- IBANs, account numbers
- Names, birthnumbers, addresses
- Email addresses
- Phone numbers
- Any Bank iD data
- Credit card details
- Authentication credentials

## Error Wrapper Classes

### ErrorWithExtra

Use when you need to attach structured data to an error:

```typescript
import { ErrorWithExtra } from "~/util/errors";

BackyardLogger.logToSentry(
  new ErrorWithExtra("Contract mismatch detected.", {
    expectedStage: "Signed",
    actualStage: investment.stage,
  })
);
```

### ZodProcessedError

Use for Zod validation failures:

```typescript
import { ZodProcessedError } from "~/util/errors";

const parsed = schema.safeParse(data);
if (!parsed.success) {
  BackyardLogger.logToSentry(
    new ZodProcessedError("Invalid payload.", parsed.error)
  );
}
```

### fromSupabaseError

Convert Supabase errors to a loggable format:

```typescript
import { fromSupabaseError } from "@cb/serveryard/src/supabase/errors";

if (result.error) {
  BackyardLogger.logToSentry(fromSupabaseError(result));
}
```

## Common Patterns

### Payment Transaction Processing

```typescript
// Safe - only log the transaction ID
const transactionId = transaction.transactionId;

if (processError instanceof Error) {
  BackyardLogger.logToSentry(
    new Error("Failed to process payment transaction.", {
      cause: processError,
    }),
    { extra: { transactionId } }
  );
}
```

### Webhook Handlers

```typescript
// Parse a safe identifier from the body BEFORE logging
const transactionId =
  transactionSimpleSchema.safeParse(body).data?.transactionId;

BackyardLogger.logToSentry(new Error("Webhook processing failed."), {
  extra: { transactionId },
});
```

### Contract Events

```typescript
BackyardLogger.logToSentry(new Error("Failed to handle contract event."), {
  extra: {
    envelopeId,
    investmentId,
    eventType,
  },
});
```

### IDV Sessions

```typescript
BackyardLogger.logToSentry(new Error("Failed to retrieve IDV status."), {
  extra: { sessionId },
  level: "warning", // Transient failure with fallback
});
```

## Anti-Patterns

### Don't log full request bodies

```typescript
// BAD - contains sensitive data
BackyardLogger.logToSentry(new Error("Failed."), {
  extra: { body: JSON.stringify(requestBody) },
});

// GOOD - extract safe identifier
const transactionId = parseTransactionId(requestBody);
BackyardLogger.logToSentry(new Error("Failed."), {
  extra: { transactionId },
});
```

### Don't log JWT tokens

```typescript
// BAD - JWT contains IBANs, names, etc.
BackyardLogger.logToSentry(new Error("JWT verification failed."), {
  extra: { token: fingerprint },
});

// GOOD - no extra context needed for auth failures
BackyardLogger.logToSentry(new Error("JWT verification failed."));
```

### Don't log client validation errors to Sentry

```typescript
// BAD - creates noise from invalid client requests
BackyardLogger.logToSentry(new Error("Invalid request body."));

// GOOD - use console only
BackyardLogger.logToConsoleOnly("Invalid request body received.");
```

## Checklist Before Adding logToSentry

1. Is this a real error or expected behavior?
2. Can it be handled/retried? If so, consider `level: 'warning'`
3. Does the `extra` context contain any PII?
4. Am I logging a full body/token instead of safe identifiers?
5. Is this a client error that should use `logToConsoleOnly` instead?
