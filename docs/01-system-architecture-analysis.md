# 1. System Architecture Analysis

## 1.1 Understanding the diagram

The case describes a fintech company (PT XYZ) that wants to add an online-loan feature to its mobile application.

From the diagram, I can identify these components: client/application icons, Service Worker, SOA, Core Banking System, OpenAPI 3.1, Kibana, and Jenkins. There are no visible arrows, protocols, or interface names, so I cannot confirm the exact sequence of communication from the image alone. My explanation below is based on the usual role of each component.

## 1.2 Components

| Component | My understanding |
|---|---|
| Client/mobile application | The channel used by customers to access the service and submit loan applications. The image shows several application icons, but does not identify each one. |
| Service Worker | A browser feature commonly used by web applications/PWAs for background tasks, caching, and push notifications. The diagram does not explain exactly how it is used here. |
| SOA | Service-Oriented Architecture. I understand this as the service layer that exposes business functions and helps different applications communicate without being directly dependent on each other's internal implementation. |
| Core Banking System | The bank's main system for core banking data and transactions. The diagram does not show which module or interface is used for the loan process. |
| OpenAPI 3.1 | A standard for documenting HTTP API contracts, such as endpoints, request fields, response structures, and status codes. It describes an API; it is not a running service. |
| Kibana | A tool commonly used to search and visualize application logs and operational data. It can help support teams investigate errors and monitor the system. |
| Jenkins | A CI/CD automation tool commonly used to build, test, and deploy applications. It supports the delivery process rather than handling customer transactions at runtime. |

## 1.3 How I would apply this architecture to the loan feature

For the online-loan feature, I would use the following high-level flow:

1. The customer fills in the loan application form in the mobile application.
2. The application sends the request to an API gateway over HTTPS.
3. The gateway checks authentication, applies rate limits, and forwards the request to the Loan Application API.
4. The Loan Application Service validates the request and checks whether the same submission has already been received.
5. If the request is valid, the service saves the application and a processing event in the same database transaction.
6. A background process publishes the event to a queue. A worker then handles the next steps, such as customer/KYC checks, credit assessment, or sending the application to a Loan Origination System (LOS), depending on the actual setup.
7. The relevant backend system updates the application status. The customer can check the latest status through a separate API.
8. Logs and correlation IDs help the support team trace an issue across the services. Jenkins can be used to automate build, test, and deployment activities.

I would not assume that every new loan application must go directly to Core Banking. A lending platform may use a separate LOS to manage application intake and assessment, while Core Banking may be involved later for loan booking or disbursement. This needs to be confirmed with the system owner.

## 1.4 Points to consider in the integration

- **Security:** The mobile application should not connect directly to Core Banking. Requests should go through approved APIs and services, with authentication and authorization checked on the backend.
- **Duplicate requests:** A customer may tap Submit more than once or retry after a timeout. The API should use an idempotency key so the same request does not create multiple applications.
- **Downstream failure:** If a downstream service is temporarily unavailable after the application has been saved, the application should remain recorded and the backend should retry based on an agreed policy.
- **Message handling:** A queue can help separate the initial submission from longer processing steps. Since messages may be delivered more than once, the consumer also needs duplicate protection.
- **Monitoring:** A correlation ID should be passed between services so a request can be traced. Logs should not contain access tokens or unnecessary customer information.
- **Deployment:** Automated build and deployment through Jenkins can help make releases more consistent, with testing before deployment.

## 1.5 Summary

My understanding is that the diagram combines customer-facing applications, a service layer, Core Banking, API documentation, and tools for monitoring and deployment. For the loan feature, I would keep the mobile application separate from backend systems and use an API/service layer to manage the request. I would also make sure the application is safely recorded before returning an accepted response, then continue longer processing steps in the background.

The exact systems and connection flow should be confirmed with the technical team because they are not specified in the assessment diagram.
