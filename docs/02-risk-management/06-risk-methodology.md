# Sciatech — Information Security Risk Assessment and Treatment Methodology

## Document Control

| Field              | Details                                                        |
| ------------------ | -------------------------------------------------------------- |
| Document ID        | SCIA-ISMS-DOC-005                                              |
| Document Title     | Information Security Risk Assessment and Treatment Methodology |
| Version            | 1.0 – First Draft                                              |
| Document Owner     | GRC Analyst                                                    |
| Approval Authority | CISO                                                           |
| Classification     | Internal                                                       |
| Review Frequency   | Annually or following significant changes                      |

## 1. Purpose (Clause 6.1.2 and 6.1.3)

This methodology establishes how Sciatech identifies, assesses, evaluates, treats and monitors information security risks.

It provides a consistent approach to understanding potential threats to information assets, evaluating their likelihood and impact, and determining appropriate treatment measures.

The methodology supports the organisation's Information Security Management System (ISMS) in accordance with ISO/IEC 27001:2022.

## 2. Scope (Clause 6.1.2)

This methodology applies to information assets, systems, processes, employees, technologies and third-party services within the defined ISMS scope.

The asset inventory serves as the primary reference for identifying assets that require risk assessment.

## 3. Roles and Responsibilities (Clause 5.3 and 6.1.2)

| Role           | Responsibility                                                                                                                                                                          |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CISO           | Oversees the information security risk management process and reviews significant risks.                                                                                                |
| GRC Analyst    | Coordinates risk assessments, identifies and documents risks, maintains the risk register and monitors treatment progress.                                                              |
| Risk Owners    | Department-level subject matter experts responsible for assessing risks within their areas, proposing and implementing appropriate treatment measures, and monitoring associated risks. |
| Top Management | Reviews significant risks and provides approval for risk acceptance where required.                                                                                                     |

## 4. Risk Identification (Clause 6.1.2)

Information security risks are identified by considering:

- Internal and external issues identified under Clause 4 of ISO/IEC 27001.
- Requirements and expectations of interested parties, including customer and contractual requirements.
- Information assets recorded in the asset inventory.
- Potential threats and vulnerabilities affecting information assets.
- Changes to organisational processes, technology and business operations.
- Previous security incidents and identified weaknesses.

## 5. Risk Analysis and Assessment (Clause 6.1.2)

Sciatech evaluates identified risks by considering their likelihood of occurrence and potential impact.

A 5 × 5 risk assessment matrix is used to determine the risk score.

### 5.1 Likelihood Criteria

| Score | Rating         | Description                                                  |
| ----- | -------------- | ------------------------------------------------------------ |
| 1     | Rare           | Highly unlikely to occur.                                    |
| 2     | Unlikely       | Could occur, but is not expected under normal circumstances. |
| 3     | Possible       | May occur under certain circumstances.                       |
| 4     | Likely         | Expected to occur in certain circumstances.                  |
| 5     | Almost Certain | Expected to occur frequently or in most circumstances.       |

### 5.2 Impact Criteria

| Score | Rating     | Description                                                                                                                |
| ----- | ---------- | -------------------------------------------------------------------------------------------------------------------------- |
| 1     | Negligible | Minimal impact on business operations or information security.                                                             |
| 2     | Minor      | Limited disruption with minimal consequences.                                                                              |
| 3     | Moderate   | Noticeable disruption or impact requiring management attention.                                                            |
| 4     | Major      | Significant disruption, financial loss or compromise of sensitive information.                                             |
| 5     | Severe     | Critical business disruption, substantial financial or reputational damage, or serious compromise of information security. |

Impact assessments should consider confidentiality, integrity and availability, as well as relevant legal, contractual, financial and reputational consequences.

### 5.3 Risk Calculation

Risk scores are calculated using:

**Risk Score = Likelihood × Impact**

The resulting score determines the risk classification.

### 5.4 Risk Classification

| Risk Score | Classification |
| ---------- | -------------- |
| 1–4        | Low            |
| 5–9        | Medium         |
| 10–16      | High           |
| 17–25      | Critical       |

### 5.5 Inherent and Residual Risk

Sciatech distinguishes between inherent and residual risk when assessing information security risks.

- **Inherent Risk:** The level of risk identified before considering the effect of controls selected for risk treatment.
- **Residual Risk:** The level of risk remaining after the selected risk treatment measures and controls have been implemented.

Both assessments consider likelihood and impact using the established risk scoring criteria.

Residual risks are reassessed following the implementation of treatment measures to determine whether further action is required or whether the remaining risk can be accepted.

## 6. Risk Evaluation and Acceptance Criteria (Clause 6.1.2 and 6.1.3)

Identified risks are evaluated against Sciatech's established risk classification and acceptance criteria to determine whether further treatment or escalation is required.

| Risk Level | Acceptance Criteria                                                                                                                                                                                                          |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Low        | May be accepted with documented justification and approval from the appropriate risk owner. Reviewed annually.                                                                                                               |
| Medium     | May be accepted with documented rationale and appropriate approval. Requires periodic review, at least every six months.                                                                                                     |
| High       | Requires formal escalation and treatment. Temporary acceptance may be considered with a documented business justification, management approval and defined time limit. Treatment activities should continue where necessary. |
| Critical   | Cannot be accepted under normal circumstances. Requires immediate treatment, risk avoidance or suspension of the affected activity.                                                                                          |

All accepted risks must have an assigned risk owner and documented acceptance.

Where a risk remains above the acceptable threshold, further treatment or escalation is required.

## 7. Risk Treatment (Clause 6.1.3)

Following risk evaluation, Sciatech selects an appropriate treatment approach based on the risk level, business requirements and available options.

The commonly used risk treatment approaches are:

| Treatment | Description                                                                                          |
| --------- | ---------------------------------------------------------------------------------------------------- |
| Avoid     | Discontinue or change the activity responsible for the risk.                                         |
| Modify    | Implement controls to reduce the likelihood or impact of the risk.                                   |
| Share     | Share aspects of the risk with another party, such as through contractual arrangements or insurance. |
| Retain    | Accept the risk based on established acceptance criteria.                                            |

These approaches are informed by recognised risk management guidance, including ISO 31000.

### 7.1 Control Selection (Clause 6.1.3)

Appropriate information security controls are selected based on the results of the risk assessment and treatment process.

Sciatech refers to Annex A of ISO/IEC 27001:2022 when identifying relevant controls and considers whether additional controls are necessary to address identified risks.

Selected controls are recorded against the relevant risks in the Risk Register.

### 7.2 Risk Treatment Plan (Clause 6.1.3)

For risks requiring treatment, the respective risk owners are responsible for proposing and implementing appropriate treatment measures in coordination with the GRC Analyst.

The Risk Treatment Plan records:

- Identified risk and selected treatment approach.
- Proposed control measures and actions.
- Assigned responsibilities.
- Target implementation dates.
- Treatment progress and implementation status.
- Expected residual risk.

Following implementation, the effectiveness of the controls is evaluated and the residual risk is reassessed.

## 8. Risk Assessment Process (Clause 6.1.2 and 6.1.3)

Sciatech follows the process below for information security risk assessment and treatment:

1. Establish the context by considering organisational issues and interested-party requirements.
2. Identify relevant information assets using the asset inventory.
3. Identify potential risks, threats, vulnerabilities and risk scenarios.
4. Analyse identified risks by assessing likelihood and impact.
5. Evaluate risk scores against the established acceptance criteria.
6. Select appropriate risk treatment options.
7. Develop and implement the Risk Treatment Plan.
8. Reassess residual risks and obtain the appropriate acceptance and approval.
9. Monitor and review risks and treatment effectiveness.

## 9. Risk Monitoring and Review (Clause 8.2 and 9.1)

Sciatech conducts a comprehensive information security risk assessment annually.

Additional assessments or reviews are performed when significant changes occur, including:

- Introduction of new technologies, systems or infrastructure.
- Changes to organisational structure or business processes.
- New regulatory, legal or contractual requirements.
- Significant changes to information assets or third-party arrangements.
- Occurrence of security incidents.
- Identification of new threats or vulnerabilities.

Risk owners are responsible for monitoring risks within their respective areas, while the GRC Analyst coordinates reviews and maintains the risk register.

## 10. Documentation and Records (Clause 7.5 and 6.1.2–6.1.3)

The following records are maintained as evidence of the risk assessment and treatment process:

- Asset Inventory.
- Information Security Risk Register.
- Risk Treatment Plan.
- Risk Acceptance Records, where applicable.
- Risk Review and Assessment Records.

These records are maintained as part of the ISMS and updated when relevant changes occur.
