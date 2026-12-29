
# Information Security Management System (ISMS) Scope

| Document Control | Details |
|---|---|
| Document ID | SCIA-ISMS-DOC-002 |
| Document Title | Information Security Management System (ISMS) Scope |
| Organisation | Sciatech |
| Standard | ISO/IEC 27001:2022 |
| Date Created | 30 December 2026 |
| Version | 0.1 |
| Classification | Internal |
| Document Owner | GRC Analyst |
| Approved By | CISO |
| Approval Date | Pending Approval |
| Next Review Date | 30 December 2027 (proposed) |
| ISMS Clauses Covered | 4.3 – Determining the Scope of the Information Security Management System |

## Version History

| Version | Date | Author / Owner | Description of Change | Approval |
|---|---|---|---|---|
| 0.1 | 30 December 2026 | GRC Analyst | Initial draft scope for the Sciatech ISO 27001:2022 portfolio project. | Pending |

## 1. Purpose

This document defines the proposed boundaries and applicability of Sciatech's ISMS, including the activities, people, information, technology, locations and external dependencies covered by the scope.

## 2. Scope Statement

The Information Security Management System (ISMS) of Sciatech covers the development, operation, maintenance and support of its real-time fraud-scoring service provided to banks and payment processors.

The scope includes the people, processes, information and technology involved in delivering and supporting this service, including transaction data processing, fraud scoring, analyst review, customer integrations and supporting business operations.

The ISMS applies to relevant Sciatech employees working from the Dublin office and remote locations, as well as the systems, infrastructure, applications and third-party services used to deliver and support the service.

## 3. Scope Boundaries

| Area | Included Within the ISMS Scope | Details |
|---|---|---|
| People | Employees and teams involved in the service and its support. | Leadership, engineering, data science, fraud analysts, security and compliance, sales and customer support, and relevant HR and finance activities. |
| Information | Information processed, created, stored or used to support the service and business. | Transaction data, device and approximate location data, fraud rules, analyst records, source code, operational logs and relevant employee information. |
| Applications | Applications and tools used to develop, operate and support the fraud-scoring service. | APIs, databases, scoring components, analyst dashboard and supporting development tools. |
| Infrastructure | Sciatech-managed infrastructure and configurations, including cloud-hosted environments. | AWS-hosted environments, network components, security configurations and supporting services. |
| Endpoints | Company-managed devices used for business activities. | Laptops, encryption, endpoint protection and device access arrangements. |
| Identity and Collaboration | Services used to authenticate, communicate and collaborate. | Microsoft services, Outlook, Teams and relevant identity and access arrangements. |
| Development and Project Tools | Tools used to develop and maintain the service. | GitHub repositories and Atlassian Jira. |
| Locations | Dublin office and relevant remote-working environments. | Physical security at the office and security requirements for remote access and company-managed devices. |
| Suppliers | Third-party services that support in-scope activities. | AWS, Microsoft, GitHub, Atlassian and other relevant providers. |

## 4. External Dependencies and Interfaces

The following services and systems support or interact with Sciatech's in-scope activities. Their inclusion as dependencies does not mean Sciatech owns or directly controls the supplier's entire environment.

| External Dependency / Interface | Relationship with Sciatech | ISMS Consideration |
|---|---|---|
| AWS | Provides cloud hosting infrastructure for the fraud-scoring service. | Cloud configuration, access, resilience, supplier assurance and shared-responsibility arrangements. |
| Microsoft | Provides email, identity and collaboration services. | Sciatech-controlled accounts, access, configuration and supplier oversight. |
| GitHub | Hosts source code repositories and supports development workflows. | Repository permissions, protection of source code, authentication and secure development practices. |
| Atlassian Jira | Supports project and ticket management. | Access controls and protection of technical and operational information. |
| Bank Customer Systems | Send transaction information to Sciatech and receive fraud-scoring results. | Secure interfaces, API authentication, data transfer and agreed customer responsibilities. |
| SMS Provider | Supports staff alerts where used. | Supplier assessment and protection of information included in alerts. |

## 5. Exclusions and Boundaries

| Area Considered | Determination | Reason / Treatment |
|---|---|---|
| Bank-owned internal systems | Outside Sciatech's direct operational control. | They remain relevant external interfaces and dependencies where they connect to the Sciatech service. |
| AWS physical data centres | Not directly operated or controlled by Sciatech. | AWS manages the underlying facilities; Sciatech considers relevant supplier assurance and shared-responsibility obligations. |
| Other customer-owned infrastructure | Outside Sciatech's direct operational control. | Relevant integration and information-transfer risks remain within the ISMS risk assessment. |
| Employees' personal home environments | Not wholly controlled by Sciatech. | Sciatech defines and applies relevant remote-working, device and access security requirements within its control. |

**Current exclusion decision:** No formal exclusions from the defined ISMS scope have been identified at this stage.

The external systems and environments listed above are boundaries or dependencies, not exclusions of Sciatech's own responsibilities for secure service delivery.

## 6. Scope Review

| Review Trigger | Example |
|---|---|
| New Services or Products | Sciatech introduces a new service or materially changes the fraud-scoring service. |
| Technology Changes | Significant changes to hosting, applications, networks, identity services or development platforms. |
| Organisational Changes | New locations, departments, business activities or material changes to responsibilities. |
| Legal or Contractual Changes | New or amended customer, supplier, regulatory or data-protection requirements. |
| Security Changes | Significant incidents, new threats or changes to the organisation's risk profile. |

## 7. Approval and Maintenance

The GRC Analyst is responsible for maintaining this scope document and coordinating reviews. The CISO is the designated approver.

The scope should be reviewed at least annually and whenever significant changes could affect the ISMS boundaries or applicability.

## 8. Classification and Handling

This document is classified as **Internal**. It is intended for Sciatech personnel and authorised internal reviewers. External sharing, including with customers or auditors, requires approval from the document owner or an authorised approver.
