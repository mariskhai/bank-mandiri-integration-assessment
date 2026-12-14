# 1. About the Diagram

## Overview

PT XYZ wants to add an online loan feature to their mobile app. In the diagram I can see three Spring-based services, a Service Worker, SOA, a Core Banking System, OpenAPI 3.1, Kibana, and Jenkins.

There are no arrows between them, so I can't tell the exact order of communication from the picture alone. My explanation is based on what each component is usually used for.

## Components

| Component | How I read it |
|---|---|
| Spring services (box on the left) | Three pairs of the Spring logo and a circular-arrows icon. I read these as backend services, for example Spring Boot microservices. The picture doesn't show whether they are three different services or three instances of one, and the arrows icon has no label. |
| Service Worker | A backend worker for tasks that run in the background, so the customer doesn't have to wait for long processes. The same term means something else in web apps (PWA), so I would confirm this. |
| SOA | A service layer that connects systems, so one application doesn't need to know the internals of another. |
| Core Banking System | The bank's main system for banking data and transactions. |
| OpenAPI 3.1 | A standard for documenting APIs: endpoints, requests, responses, and status codes. |
| Kibana | Used to search and monitor logs, which helps when tracing errors. |
| Jenkins | Automates build, test, and deployment. |

## Applying it to the loan feature

The mobile app isn't drawn in the diagram, but the case mentions it. This is the flow I would use:

1. The customer fills in the loan form in the app.
2. The app sends the data to an API gateway over HTTPS.
3. The gateway checks the login, limits the request rate, and forwards the request to the loan application API (a Spring service).
4. The API validates the data and checks that the same application hasn't already been submitted.
5. The application and a "needs processing" event are saved in one database transaction.
6. The event goes to a queue, and a worker continues from there, for example KYC, credit assessment, or sending it to a Loan Origination System (LOS).
7. The status is updated, and the customer can check it through a status API.

I don't assume every application goes straight to Core Banking. It may be processed in an LOS first, with Core Banking used later for booking or disbursement. I would confirm this with the system owner.

## Things to watch out for

- The mobile app should never connect directly to Core Banking.
- A customer might tap Submit twice, so we need an idempotency key.
- If another system is down, a saved application must be kept and processed again later.
- The worker must handle the same message twice without problems.
- Each request carries a correlation ID so it's easy to trace. Tokens and unnecessary personal data stay out of the logs.
