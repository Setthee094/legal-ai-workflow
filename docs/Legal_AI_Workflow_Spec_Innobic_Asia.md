# System Specification: Legal AI Workflow

## Innobic Asia

**Document type:** Functional / Workflow Specification  
**Source:** Provided infographic, "AI WorkFLOW: Legal AI Workflow (Innobic Asia)"  
**Status:** Draft specification derived from the source infographic

---

## 1. Overview

The Legal AI Workflow is a centralized process for receiving, analyzing, preparing, reviewing, and approving legal work requests submitted by business units.

- **Start:** A business unit submits a legal consultation request.
- **Finish:** The approved work is delivered to the requesting business unit.
- **Primary users / stakeholders:** Management / BOD, Business Development, Marketing & Sales, Procurement, Finance & HR, RA & R&D, Legal Department, and IT.

## 2. Objectives

The system is intended to:

1. Centralize legal work requests.
2. Analyze and help prevent legal risks.
3. Protect the company's interests.
4. Reduce working time and operating costs.
5. Provide real-time visibility into request status.
6. Support business decision-making.

## 3. Expected Benefits

### 3.1 Activities the AI is expected to reduce

- Repetitive work.
- Time spent searching for laws and regulations.
- Time spent reviewing contracts.
- Errors in work.
- Administrative workload.
- Cost per work item.

### 3.2 Areas the AI is expected to improve

- Work quality.
- Work efficiency.
- Risk identification and assessment.
- Organizational knowledge.
- Transparency of work tracking.
- Speed of service delivery.

## 4. Stakeholders and Roles

The infographic identifies the following stakeholder groups:

| Stakeholder | Role in the workflow |
|---|---|
| Management / BOD | Business oversight and decision-making stakeholder |
| Business Development | Requesting business unit / stakeholder |
| Marketing & Sales | Requesting business unit / stakeholder |
| Procurement | Requesting business unit / stakeholder |
| Finance & HR | Requesting business unit / stakeholder |
| RA & R&D | Requesting business unit / stakeholder |
| Legal Department | Legal review, preparation, expert review, and approval |
| IT | Technology and system stakeholder |

The infographic does not specify detailed access permissions or approval authority for each stakeholder.

## 5. Input Requirements

A legal request should capture the following information:

| No. | Input field | Description |
|---:|---|---|
| 1 | Legal Request | The legal consultation or work request |
| 2 | Requesting department / Contact person | Business unit submitting the request and its contact person |
| 3 | Legal work category | Classification of the legal work |
| 4 | Facts and key issues | Relevant facts and issues requiring attention |
| 5 | Supporting documents | Attachments such as contracts and evidence |
| 6 | Business objective | The business purpose or intended outcome |
| 7 | Project value / Impact | Financial value or potential impact of the project |
| 8 | Urgency level | Priority or urgency of the request |
| 9 | Required completion date | Requested deadline for receiving the work |

## 6. Workflow Process

The process consists of eight steps.

| Step | Process | Description |
|---:|---|---|
| 1 | Receive request and issue Case ID | Receive the legal request and assign a unique case reference. |
| 2 | Classify work and assign responsibility | Categorize the legal work and assign it to the responsible person or team. |
| 3 | Verify facts and completeness | Check the facts, key issues, and completeness of the submitted information. |
| 4 | Review relevant legal provisions | Identify and review relevant laws and regulations. |
| 5 | Review court decisions / precedents | Review relevant judicial decisions and legal precedents. |
| 6 | Analyze legal issues and assess risks | Analyze the legal issues and evaluate associated risks. |
| 7 | Prepare opinion / contract / documents | Prepare the required legal opinion, contract, or other documents. |
| 8 | Expert lawyer review and approval | Have a legal expert review and approve the work. |

### 6.1 Process flow

**Request submission → Case ID creation → Classification and assignment → Fact verification → Legal research → Precedent review → Legal analysis and risk assessment → Document preparation → Expert review and approval → Delivery**

The source infographic identifies expert review and approval before the work is delivered.

## 7. Output Requirements

The workflow may produce one or more of the following deliverables, depending on the request:

| No. | Output | Description |
|---:|---|---|
| 1 | Legal Opinion | Legal opinion or assessment |
| 2 | Legal Strategy | Recommended legal approach or course of action |
| 3 | Revised Contract | Reviewed and revised contract |
| 4 | Legal Documents | Other legal documents |
| 5 | Risk Assessment | Legal risk assessment report |
| 6 | Executive Summary | Summary prepared for management |

## 8. Risk Level

The workflow identifies four risk levels:

| Risk level | Label |
|---:|---|
| 1 | Low |
| 2 | Medium |
| 3 | High |
| 4 | Critical |

The infographic does not define scoring criteria, thresholds, escalation rules, or mandatory actions for each risk level. These should be specified separately before implementation.

## 9. Status Tracking

The workflow should allow users to track the status of each legal request.

The status sequence shown in the infographic is:

1. **Received** (รับเรื่อง)
2. **In Progress** (ดำเนินการ)
3. **Under Review** (ตรวจสอบ)
4. **Approved** (อนุมัติ)
5. **Completed** (เสร็จสิ้น)

The infographic indicates real-time status tracking as an objective. It does not specify notification channels, status-change permissions, or service-level targets.

## 10. AI Tools and Technology Components

The infographic identifies the following tools / components:

| Component | Intended function shown in the source |
|---|---|
| LLM (GPT / Claude / Gemini / MiniMax) | Language model for AI-assisted analysis and document work |
| OpenRouter | API Gateway |
| n8n | Workflow automation |
| GitHub | Source code and versioning |
| Legal Database / Private RAG | Legal information and court-decision knowledge base |
| CMS | Document and knowledge management |
| PricePerToken | Cost intelligence |

These are the tools and components named in the source infographic. Specific vendors, versions, hosting arrangements, integrations, security controls, and technical architecture are not defined in the source.

## 11. Cost Estimate

The infographic provides the following estimated cost per Legal Product:

| Cost component | Description | Estimated cost (THB) |
|---|---|---:|
| AI Token & API | Analysis / document drafting | 280 |
| Human Legal Expert | Review / legal opinion | 800 |
| Infrastructure & Database | System / database | 120 |
| **Total cost per product** |  | **1,200** |

**Calculation:** THB 280 + THB 800 + THB 120 = **THB 1,200 per product**.

The infographic labels these amounts as approximate. It does not specify the cost assumptions, billing period, tax treatment, volume tiers, or whether the estimate includes implementation and ongoing maintenance.

## 12. Functional Requirements Summary

Based on the workflow shown in the infographic, the system should support at least the following functions:

| ID | Requirement |
|---|---|
| FR-01 | Allow business units to submit legal requests. |
| FR-02 | Capture the required request information and supporting documents. |
| FR-03 | Generate or record a Case ID for each request. |
| FR-04 | Classify the legal work category. |
| FR-05 | Assign the request to a responsible person or team. |
| FR-06 | Support fact and document completeness checks. |
| FR-07 | Support searches / reviews of relevant laws and regulations. |
| FR-08 | Support reviews of relevant court decisions and precedents. |
| FR-09 | Support legal issue analysis and risk assessment. |
| FR-10 | Support preparation of legal opinions, strategies, contracts, and legal documents. |
| FR-11 | Support human legal expert review and approval. |
| FR-12 | Record and display the request status through completion. |
| FR-13 | Support preparation of an executive summary where required. |
| FR-14 | Provide a basis for estimating AI, expert-review, and infrastructure costs per product. |

## 13. Items Requiring Further Definition

The source infographic provides a high-level workflow and indicative costs. The following implementation details are not specified and require confirmation:

- Detailed definitions and examples for each legal work category.
- Required fields, formats, and validation rules for the request form.
- Case ID format and numbering rules.
- Assignment rules, workload allocation, and reassignment process.
- Legal database sources, update frequency, jurisdiction coverage, and citation requirements.
- Private RAG data sources, document ingestion, access restrictions, and knowledge-update process.
- Risk scoring methodology and escalation rules for High / Critical cases.
- Approval matrix, delegation rules, and authorized approvers.
- Version control, audit trail, and record-retention requirements.
- Confidentiality, privacy, cybersecurity, and role-based access controls.
- Notification methods and service-level targets.
- Integration requirements with existing company systems.
- Cost assumptions and the definition of one “Legal Product”.

These items are open specifications; they should not be treated as existing system capabilities until confirmed.

---

**End of specification**
