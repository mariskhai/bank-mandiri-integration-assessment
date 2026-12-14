# 2. API Design: Loan Application

I chose loan application submission. The customer sends an application from the app and can check its status later. Credit scoring, contract signing, and disbursement are not covered by this API.

## Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/v1/loans/applications` | Submit a new application |
| `GET` | `/api/v1/loans/applications/{applicationId}` | Check the status |

JSON over HTTPS with a bearer token. The final authentication method should follow the bank's standard.

## Sample request

```http
POST /api/v1/loans/applications HTTP/1.1
Authorization: Bearer <access-token>
Content-Type: application/json
Idempotency-Key: 7c9b3a6e-3d11-4db5-a1f8-2a6f4d8b1001
X-Correlation-ID: 2d5f8a10-6f1c-4c87-a3f1-4b1e5c6d7e80
```

```json
{
  "productCode": "PERSONAL_LOAN",
  "requestedAmount": 10000000,
  "currency": "IDR",
  "tenorMonths": 12,
  "purpose": "Home renovation",
  "consent": {
    "termsVersion": "2026-01",
    "privacyNoticeVersion": "2026-01"
  }
}
```

I left out `customerId` on purpose. The customer is identified from the token, so it can't be changed from the app side. `consent` records which version of the terms and privacy notice was accepted.

## Sample response

I use `202 Accepted` because the application is only accepted for processing, not approved yet.

```json
{
  "applicationId": "LN-2026-000123",
  "status": "RECEIVED",
  "submittedAt": "2026-12-14T06:00:00Z",
  "statusUrl": "/api/v1/loans/applications/LN-2026-000123",
  "message": "Loan application received and queued for processing.",
  "correlationId": "2d5f8a10-6f1c-4c87-a3f1-4b1e5c6d7e80"
}
```

Proposed statuses: `RECEIVED`, `PROCESSING`, `IN_REVIEW`, then `APPROVED` or `REJECTED`. There is also `REQUIRES_ACTION` when the customer needs to add information, and `FAILED` for errors that can't be retried. Approved doesn't mean the money has been sent.

## Idempotency

Say the server receives an application, but the customer's connection drops before the response arrives. When they retry, we shouldn't end up with two applications.

- The app reuses the same key when retrying.
- Same key and same data: the server returns the earlier result.
- Same key but different data: the server rejects it with `409 Conflict`.
- A unique constraint in the database covers two requests arriving at once.

## Errors

```json
{
  "error": {
    "code": "BUSINESS_RULE_VIOLATION",
    "message": "The requested tenor is not available for this product.",
    "details": [
      { "field": "tenorMonths", "issue": "Select a tenor supported by the selected product." }
    ],
    "correlationId": "2d5f8a10-6f1c-4c87-a3f1-4b1e5c6d7e80"
  }
}
```

| HTTP status | When it's used |
|---|---|
| `400` | Broken JSON, missing field, or wrong data type |
| `401` | Token missing, invalid, or expired |
| `403` | No permission |
| `404` | Application not found |
| `409` | Idempotency key reused with different data, or there is already an active application |
| `422` | Valid format but breaks a product rule, such as an unavailable tenor |
| `429` | Too many requests |
| `500` | Unexpected server error |
| `503` | The server can't accept and save the application right now |

If the application is already saved but another system is down, the response is still `202`, not `503`, and processing is retried in the background. Error messages never show stack traces or internal details.

## Validation

- The loan product must be active.
- The amount must be above zero and within the product limit.
- The tenor must be one the product offers.
- Consent versions must match what was shown to the customer.
- KYC, credit, and fraud checks happen in the backend. We don't trust results sent by the app.

## Background processing

1. The API validates the request and checks the idempotency key.
2. The application and an outbox event are saved in one transaction.
3. A publisher sends the event to a message queue.
4. A worker calls the related services (KYC, credit assessment, or LOS) and updates the status.
5. Temporary failures are retried with a delay. Messages that keep failing go to a dead-letter queue.

The outbox makes sure the event isn't lost if the queue has a problem right after the data is saved.

## To confirm

Before building this, I would confirm which system owns the application data, whether there is an LOS, when Core Banking is used, the product list and limits, and the authentication and security standards.
