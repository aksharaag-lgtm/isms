# Sciatech company profile

Fictional company created for portfolio project.

## At a glance

| Item          | Detail                                                             |
| ------------- | ------------------------------------------------------------------ |
| Business      | Real-time fraud scoring for payments                               |
| Founded       | 2024                                                               |
| Location      | Dublin, Ireland, hybrid working                                    |
| Staff         | 40                                                                 |
| Customers     | Banks and payment processors                                       |
| Why ISO 27001 | Customers expect independent assurance before and during contracts |

## What Sciatech does

Banks and payment processors send Sciatech transaction details through an API. Sciatech analyses these details using fraud detection rules, device information and available transaction history. The service assigns each transaction a risk classification: low, medium or high.

The classification determines the recommended action. Sciatech provides fraud scoring and decision support; the customer retains responsibility for payment processing and final payment authorisation.

| Risk tier | Example indicators | Action |
|---|---|---|
| Low | No significant indicators of suspicious activity | Low-risk result returned to the customer, subject to its own checks |
| Medium | Unusual transaction amount or other indicators requiring additional verification | Customer is asked to perform additional verification |
| High | Multiple suspicious indicators, such as a new device combined with unusual location or transaction behaviour | Case sent to a Sciatech fraud analyst for review; outcome returned within the agreed service timeframe |

Sciatech does not handle or transfer customer funds.

## Data flow

1. A customer’s system sends transaction details through an API.
2. The scoring service applies fraud rules and payment history.
3. High-risk cases go to an analyst queue.
4. The result returns to the customer and is logged.

## Data handled

| Data                       | Examples                                      | Classification |
| -------------------------- | --------------------------------------------- | -------------- |
| Transaction data           | Amount, time, merchant, card or account token | Confidential   |
| Device and location data   | Device ID, IP address, approximate location   | Confidential   |
| Fraud rules                | Thresholds and conditions                     | Restricted     |
| Analyst decisions and logs | Outcome, reason, timestamp                    | Confidential   |
| Staff data                 | HR and payroll records                        | Confidential   |

Sciatech does not store full card numbers.

## Technology

| Area                      | Tool                               |
| ------------------------- | ---------------------------------- |
| Hosting                   | AWS, Ireland region                |
| Code                      | GitHub                             |
| Email and sign-in         | Outlook                            |
| Communication and tickets | MS Teams and Jira                  |
| Devices                   | Company-managed, encrypted laptops |

## Organisation

| Team                            | People |
| ------------------------------- | ------ |
| Leadership                      | 3      |
| Engineering and platform        | 15     |
| Data science                    | 5      |
| Fraud analysts, covering shifts | 9      |
| Security and compliance         | 3      |
| Sales and customer support      | 3      |
| HR and finance                  | 2      |

## Suppliers

- AWS for hosting
- Outlook for email and sign-in
- GitHub for source code
- MS Teams for communication
- Atlassian for tickets
- An SMS provider for staff alerts

## Legal and contractual obligations

- GDPR: Sciatech generally processes transaction data on customers’ behalf, and is responsible for its own staff data.
- DORA: financial customers pass requirements to their technology suppliers through contracts.
- Customer contracts: uptime, incident notification and audit rights.

## ISMS scope

The development, operation and support of Sciatech’s fraud scoring service, including analyst review, by staff working in Dublin and remotely.
