
# Organisational Context and Interested Parties

| Document Control | Details |
|---|---|
| Document ID | SCIA-ISMS-DOC-001 |
| Document Title | Organisational Context and Interested Parties |
| Organisation | Sciatech |
| Standard | ISO/IEC 27001:2022 |
| Date Created | 30 December 2026 |
| Version | 0.1 |
| Classification | Internal |
| Document Owner | GRC Analyst |
| Approved By | CISO |
| Approval Date | Pending Approval |
| Next Review Date | 30 December 2027 (proposed) |
| ISMS Clauses Covered | 4.1 – Understanding the Organisation and its Context; 4.2 – Understanding the Needs and Expectations of Interested Parties |

## Version History

| Version | Date | Author / Owner | Description of Change | Approval |
|---|---|---|---|---|
| 0.1 | 30 December 2026 | GRC Analyst | Initial draft for the Sciatech ISO 27001:2022 portfolio project. | Pending |

## 1. Purpose

This document identifies the internal and external issues that may affect Sciatech's Information Security Management System (ISMS), and the interested parties whose needs and requirements are relevant to information security.

## 2. Organisational Context (Clause 4.1)

Sciatech is a fictional Dublin-based FinTech company providing real-time fraud-scoring services to banks and payment processors. It has approximately 40 employees and uses cloud services and third-party platforms to develop, operate and support its service.

The issues below represent an initial assessment and should be reviewed when the organisation, its technology, obligations or operating environment changes.

### 2.1 Internal Issues

| ID | Internal Issue | Description | Potential Information Security Impact |
|---|---|---|---|
| INT-01 | Limited Security Resources | A security and compliance team of approximately three people supports an organisation of around 40 employees. | Limited capacity for risk reviews, monitoring, assurance and ongoing ISMS activities. |
| INT-02 | Employee Security Awareness | Employees handle customer, transaction, technical and business information. | Phishing, accidental disclosure, insecure handling or delayed incident reporting. |
| INT-03 | Hybrid Working | Employees work from the Dublin office and remote locations. | Risks involving remote access, endpoint security, authentication and physical privacy. |
| INT-04 | Asset Management | Sciatech relies on company-managed laptops and multiple cloud and business platforms. | Incomplete asset visibility, unclear ownership or inconsistent protection. |
| INT-05 | Sensitive Information Handling | Sciatech processes transaction, device, approximate location and analyst information. | Unauthorised access, disclosure, alteration, loss or inappropriate retention. |
| INT-06 | Technology and Service Dependencies | The fraud-scoring service depends on APIs, databases, application code and analyst workflows. | Vulnerabilities, processing errors or technology failures affecting confidentiality, integrity or availability. |
| INT-07 | AI and Data Science Capability | Data science activities contribute to fraud scoring and service development. | Risks from inappropriate data use, insufficient understanding of model limitations or inadequate protection of development information. |

### 2.2 External Issues

| ID | External Issue | Description | Potential Information Security Impact |
|---|---|---|---|
| EXT-01 | Data Protection Obligations | Sciatech processes personal data on behalf of financial-sector customers and also processes employee information. | Legal, regulatory and contractual obligations concerning personal data. |
| EXT-02 | Cloud Infrastructure Dependency | Sciatech hosts its service using AWS infrastructure, with Sciatech retaining responsibility for its own configurations and activities. | Cloud outages, misconfiguration, vulnerabilities or supplier-related incidents. |
| EXT-03 | Cyber Threat Environment | The organisation may face ransomware, phishing, credential theft, API attacks and other evolving threats. | Compromise of systems, information or service availability. |
| EXT-04 | Customer Security Requirements | Banks and payment processors may impose security, assurance, audit and incident-notification requirements. | Contractual non-compliance, loss of customer confidence or business disruption. |
| EXT-05 | Third-Party Supplier Dependency | Sciatech uses services such as AWS, Microsoft, GitHub and Atlassian. | Supplier incidents, service outages or weaknesses in third-party access and configurations. |
| EXT-06 | Physical Environment | Sciatech operates from a Dublin office and supports remote working. | Fire, flooding, power loss, building access issues or other events affecting operations. |
| EXT-07 | Changes in Technology and Regulation | Technology, customer expectations and applicable legal or regulatory requirements may change. | Existing controls or processes may become inadequate or require revision. |

## 3. Interested Parties (Clause 4.2)

Sciatech identifies interested parties that can affect, be affected by, or have requirements relevant to its information security arrangements.

| ID | Interested Party | Needs and Expectations | Relevant Requirement or Obligation | Source / Basis |
|---|---|---|---|---|
| IP-01 | Banks and Payment Processors | Protection of customer, transaction and service information. | Apply appropriate information security measures and meet agreed security obligations. | Customer contracts and security requirements. |
| IP-02 | Banks and Payment Processors | Timely notification of qualifying security incidents. | For this fictional scenario, notify affected customers within 24 hours of becoming aware of a qualifying incident. | Fictional contractual assumption; not a universal statutory deadline. |
| IP-03 | Banks and Payment Processors | Evidence of effective information security arrangements. | Provide ISO 27001 certification or equivalent assurance when requested, subject to the customer agreement. | Fictional customer requirement / contract assumption. |
| IP-04 | Banks and Payment Processors | Appropriate handling of payment-related information. | Assess PCI DSS applicability against actual data flows, service boundaries and contractual requirements. | Applicable contractual and industry requirements, where relevant. |
| IP-05 | Customers / Data Subjects | Personal information is processed securely and appropriately. | Protect personal data and meet applicable GDPR and data-processing obligations. | GDPR and data processing agreements. Customer is generally the controller and Sciatech the processor for the relevant service data. |
| IP-06 | Employees | Protection of employment and personal information. | Protect HR, payroll and other employee information in accordance with applicable obligations. | GDPR and employment-related obligations. |
| IP-07 | Employees | Clear security responsibilities and appropriate access to systems. | Follow relevant security policies, access requirements and awareness arrangements. | Internal policies and employment arrangements. |
| IP-08 | Management / Owners | Protection of business operations, assets and reputation. | Provide oversight of information security risks and ISMS performance. | Business objectives and governance expectations. |
| IP-09 | AWS | Services are used in accordance with applicable terms and shared-responsibility arrangements. | Manage Sciatech's responsibilities for the cloud services it uses. | Supplier agreement and service documentation. |
| IP-10 | Microsoft | Secure use of email, identity and collaboration services. | Manage Sciatech-controlled accounts, configurations and access appropriately. | Supplier agreement and service documentation. |
| IP-11 | GitHub and Atlassian | Secure use of repositories, accounts and technical information. | Protect access to repositories, project information and service accounts. | Supplier agreements and service terms. |
| IP-12 | Landlord / Building Management | Compliance with relevant premises and physical access arrangements. | Follow applicable building access and premises security requirements. | Lease and premises arrangements. |
| IP-13 | Regulators and Public Authorities | Compliance with applicable legal and regulatory requirements. | Meet relevant information security, privacy and other applicable obligations. | Applicable legislation and regulatory requirements. |
| IP-14 | External Auditors / Certification Bodies | Access to relevant documented information and evidence where an audit or certification engagement applies. | Provide agreed access to relevant records and personnel. | Audit or certification arrangements, where applicable. |

## 4. Determination of Relevance to the ISMS

| Question | Sciatech's Determination |
|---|---|
| Which interested parties are relevant to the ISMS? | Customers, employees, management, relevant regulators, suppliers and other parties whose requirements affect information security. |
| Are all interested-party needs automatically ISMS requirements? | No. Sciatech determines which needs and expectations become relevant information security requirements. |
| How are relevant requirements addressed? | Through risk management, policies, procedures, controls, supplier management, contracts and monitoring. |
| How are requirements reviewed? | During planned ISMS reviews and when relevant business, legal, contractual, supplier or technology changes occur. |

## 5. Review and Maintenance

The GRC Analyst is responsible for coordinating review of this document. The CISO is the designated approver.

The document should be reviewed at least annually and when significant changes occur to Sciatech's business, technology, interested parties or applicable requirements.

## 6. Classification and Handling

This document is classified as **Internal**. It is intended for Sciatech personnel and authorised internal reviewers. It should not be published externally without approval from the document owner or an authorised approver.
