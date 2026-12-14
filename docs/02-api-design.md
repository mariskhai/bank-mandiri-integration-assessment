# 2. API Design – Loan Application Submission

## 2.1 Feature selected

I selected **Loan Application Submission**. The customer can submit a personal-loan request from the mobile application and check the application status later.

For this assessment, I focus on the API contract and the integration behavior around submission. Credit scoring, final approval, agreement signing, and disbursement are outside the scope of this API.

## 2.2 Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/v1/loans/applications` | Submit a new loan application. |
| `GET` | `/api/v1/loans/applications/{applicationId}` | Check the status of an existing application. |

The API uses JSON over HTTPS. The examples use bearer-token authentication, but the actual authentication method should follow the bank's standard.

I have not included `customerId` in the POST body. The customer identity should come from the authenticated user/token and be checked by the backend. This avoids relying on an ID that could be changed by the mobile client.

## 2.3 Example request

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

The consent fields identify which version of the terms and privacy notice the customer accepted. The backend should also record the authenticated customer and the server-side acceptance time for audit purposes.

## 2.4 Successful response

I use `202 Accepted` because the request is accepted for further processing. It does not mean that the loan has been approved.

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

The response should also include a `Location` header pointing to the status endpoint. The mobile application can use the GET endpoint to check the latest status. Polling frequency should be controlled to avoid unnecessary traffic.

## 2.5 Application status

The status values below are examples. The final values should be agreed with the business and the system that owns the loan application:

`RECEIVED` → `PROCESSING` → `IN_REVIEW` → `APPROVED` / `REJECTED`

`REQUIRES_ACTION` can be used if the customer needs to provide more information. `FAILED` should be used only for a terminal failure, not for a temporary downstream outage that can still be retried.

Approval and disbursement are different steps. An approved application does not automatically mean the funds have been disbursed.

## 2.6 Idempotency

I included the `Idempotency-Key` header to handle a common situation: the customer submits an application, the server processes it, but the mobile application does not receive the response because of a timeout or connection issue. If the customer retries, the system should not create another application.

The expected behavior is:

1. The mobile application creates a unique key for one submission and sends it with the POST request.
2. The backend stores the key together with the authenticated customer, request payload hash, application ID, and result. A unique constraint should prevent two requests from creating an application with the same scoped key.
3. If the same key is received with the same request data, the backend returns the original result and does not create another application.
4. If the same key is received with different request data, the backend returns `409 Conflict`.
5. If two identical requests arrive at almost the same time, only one should create the application. The other request should receive the existing result or a documented in-progress response.
6. The key should be retained for an agreed period. The retention period depends on the business duplicate-submission window and audit requirements.

The client should reuse the same key when retrying the same submission. A new key should only be generated for a new submission. Idempotency also does not replace a business check for an already active application, if the product does not allow multiple active applications for the same customer.

## 2.7 Error handling

I use a consistent error response so the mobile application can handle errors in the same way across endpoints.

```json
{
  "error": {
    "code": "BUSINESS_RULE_VIOLATION",
    "message": "The requested tenor is not available for this product.",
    "details": [
      {
        "field": "tenorMonths",
        "issue": "Select a tenor supported by the selected product."
      }
    ],
    "correlationId": "2d5f8a10-6f1c-4c87-a3f1-4b1e5c6d7e80"
  }
}
```

| HTTP status | Example error code | When it is used |
|---|---|---|
| `400` | `VALIDATION_ERROR` | Invalid JSON, missing required field, or wrong data type. |
| `401` | `UNAUTHORIZED` | Token is missing, expired, or invalid. |
| `403` | `FORBIDDEN` | User is authenticated but is not allowed to perform the action. |
| `404` | `APPLICATION_NOT_FOUND` | Application does not exist or is not accessible to the user. |
| `409` | `IDEMPOTENCY_KEY_REUSED` | Same idempotency key is sent with different request data, or there is a conflicting active application. |
| `422` | `BUSINESS_RULE_VIOLATION` | Request format is valid, but the amount, tenor, product, or consent does not meet a business rule. |
| `429` | `RATE_LIMITED` | Too many requests. The response should include `Retry-After` where possible. |
| `500` | `INTERNAL_ERROR` | Unexpected server error. If the client retries, it must use the same idempotency key. |
| `503` | `SERVICE_UNAVAILABLE` | The API cannot safely save and accept a new application at that time. Include `Retry-After` where possible. |

One important point for this design: if the application has already been saved but a downstream system is temporarily unavailable, I would not return `503` for the original submission. The application has been accepted and should remain in a processing status while the backend retries or reconciles the downstream step. `503` is for a situation where the API cannot safely accept and persist the request in the first place.

The API should not return stack traces, database details, internal hostnames, or sensitive customer information in an error message.

## 2.8 Validation rules

- `productCode` must refer to an active loan product.
- `requestedAmount` must be greater than zero and within the product's configured limit.
- `currency` is set to `IDR` for this example.
- `tenorMonths` must be one of the tenors allowed for the selected product. The actual allowed values should be configured on the backend.
- `purpose` is required and must follow the agreed length/content rules.
- The consent versions must match the applicable terms and privacy notice presented to the customer.
- Customer eligibility, KYC, credit, and fraud checks must be performed by the relevant backend services. The API should not trust a result sent by the mobile application.

## 2.9 Integration flow and failure handling

For this API, I propose using a transactional outbox so the application record and the event that triggers further processing are saved together.

1. The API validates the request and checks the idempotency key.
2. The application record and an outbox event are saved in one database transaction.
3. After the transaction is committed, an outbox publisher sends the event to a message queue.
4. A worker consumes the event and calls the required services through the integration layer, for example customer/KYC, credit assessment, or LOS.
5. The worker updates the application status based on the result.
6. If a temporary error occurs, the worker retries with a limit and backoff. Messages that continue to fail should be moved to a dead-letter queue for investigation.

The outbox helps avoid a situation where the application is saved but the event is lost because publishing to the queue failed. The worker must also handle duplicate messages safely, because message delivery can happen more than once.

Core Banking should only be called at the stage where its function is needed. For example, the actual architecture may use LOS for application processing and call Core Banking later for booking or disbursement. This depends on the bank's system design and needs confirmation.

## 2.10 Security and operational considerations

- Use HTTPS and the bank's approved authentication standard.
- Check that the authenticated customer can access the application on both POST and GET operations.
- Do not expose internal service endpoints or credentials to the mobile application.
- Encrypt sensitive data and avoid putting access tokens or unnecessary personal data in logs.
- Pass the correlation ID through the gateway, application service, queue, worker, and downstream services.
- Use bounded retries for temporary errors. Do not repeatedly retry validation or business-rule errors.
- Monitor failed messages and provide a way to investigate and replay them safely.

## 2.11 Assumptions to confirm

Before implementation, I would confirm which system owns the loan application record, whether an LOS is available, when Core Banking is involved, the supported loan products and limits, the required consent evidence, the final status values, and the expected authentication, security, and performance standards.

This is my proposed API design for the assessment. It is not an official Bank Mandiri API specification.
