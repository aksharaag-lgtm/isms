# Sciatech – Company Profile

*Fictional organisation created for an ISO 27001 portfolio project.*

## 1. Company Overview

| Item | Detail |
|---|---|
| Business | Real-time fraud scoring for payments |
| Founded | 2024 |
| Location | Dublin, Ireland; hybrid working |
| Employees | 40 |
| Customers | Banks and payment processors |
| Reason for ISO 27001 | Customers expect independent security assurance before and during contracts. |

## 2. Business and Services

Sciatech provides an API-based fraud scoring service to banks and payment processors. It analyses transaction details, device information and available transaction history to classify transactions as low, medium or high risk.

| Risk level | Typical action |
|---|---|
| Low | Low-risk result returned to the customer, subject to its own checks. |
| Medium | Customer is asked to perform additional verification. |
| High | Case is sent to a Sciatech fraud analyst for review. |

Sciatech provides fraud scoring and decision support. Customers retain responsibility for payment processing and final payment authorisation. Sciatech does not handle or transfer customer funds.

**Basic data flow:** Customer API → Fraud scoring service → Analyst review (high-risk cases) → Result returned and logged.

## 3. Information Handled

| Information | Examples | Classification |
|---|---|---|
| Transaction data | Amount, time, merchant, card or account token | Confidential |
| Device and location data | Device ID, IP address, approximate location | Confidential |
| Fraud rules | Detection thresholds and conditions | Restricted |
| Analyst records and logs | Decisions, reasons and timestamps | Confidential |
| Employee information | HR and payroll records | Confidential |

Sciatech does not store full card numbers.

## 4. Technology and Suppliers

| Service / Area | Technology or Supplier |
|---|---|
| Cloud hosting | AWS – Ireland region |
| Source code | GitHub |
| Email and sign-in | Outlook |
| Communication | MS Teams |
| Tickets | Jira (Atlassian) |
| Staff alerts | SMS provider |
| End-user devices | Company-managed, encrypted laptops |

## 5. Organisation

| Team | Employees |
|---|---:|
| Leadership | 3 |
| Engineering and Platform | 8 |
| Data Science | 4 |
| Fraud Operations | 8 |
| Security and Compliance | 5 |
| Sales and Customer Support | 2 |
| Human Resources | 5 |
| Finance | 3 |
| Administration | 2 |
| **Total** | **40** |

## 6. Legal and Contractual Requirements

- **GDPR:** Sciatech generally processes transaction data on behalf of customers and is responsible for its own employee data.
- **DORA:** Relevant requirements may flow down from financial-sector customers through contractual arrangements.
- **Customer contracts:** May include uptime, incident notification and audit requirements.

## 7. ISMS Scope

The development, operation and support of Sciatech's fraud scoring service, including analyst review, by employees working in Dublin and remotely.
