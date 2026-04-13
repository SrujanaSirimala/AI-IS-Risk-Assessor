# AI Information Systems Risk Assessor

An automated IT risk assessment workflow built on **n8n** that leverages an AI agent to identify, score, and log information system risks into a structured risk register. Given any IT system and scenario description, the tool produces a comprehensive risk register aligned with industry-standard frameworks such as NIST SP 800-53, ISO 27001, GDPR, PCI DSS, and HITRUST.

Built as a solo project for the **CIS 8600 — AI for Innovation Experience** course during my Master's in Information Systems.

---

## Problem Statement

IT risk assessments are time-consuming, manual processes that require deep expertise across compliance frameworks. Analysts must identify relevant risks, classify them by impact and likelihood, map appropriate controls, and maintain a risk register — all of which can take days for a single system. This project automates that process end-to-end, generating audit-ready risk registers in seconds.

## How It Works

The workflow follows a **Trigger → Reason → Act → Log** architecture:

```
Webhook (POST)
  → Set Variables (system_name, industry, scenario, timestamp)
    → AI Agent (GRC Analyst prompt + OpenAI LLM)
      → Structured Output Parser (JSON schema enforcement)
        → Split Out (individual risk items)
          → Google Sheets (append each risk to register)
```

1. **Webhook** receives a POST request containing the IT system name, industry, and scenario description.
2. **Set Variables** extracts and normalizes the input fields with a timestamp.
3. **AI Agent** acts as an experienced GRC Analyst. It is prompted with a detailed system prompt covering NIST CSF, ISO 27001, COBIT, and industry-specific regulations. The agent analyzes the system/scenario and generates 10+ risks across five dimensions: confidentiality, integrity, availability, operational, and compliance.
4. **Structured Output Parser** enforces a JSON schema on the AI output so every risk includes: Risk ID, Description, Impact, Probability, Impact Level (1–5), Probability Level (1–5), Risk Score (Impact × Likelihood), Mitigation, and Controls.
5. **Split Out** separates the array of risks into individual items for row-level logging.
6. **Google Sheets** appends each risk as a new row in the risk register spreadsheet, creating a persistent, queryable log.

## Risk Scoring Methodology

Risks are scored on a **5×5 matrix**:

| Level | Impact | Likelihood |
|-------|--------|------------|
| 1 | Negligible | Rare |
| 2 | Minor | Unlikely |
| 3 | Moderate | Possible |
| 4 | High | Likely |
| 5 | Critical | Almost Certain |

**Risk Score** = Impact Level × Probability Level (range: 1–25)

## Usage

### Prerequisites
- An [n8n](https://n8n.io/) instance (cloud or self-hosted)
- OpenAI API key (configured in n8n credentials)
- Google Sheets OAuth2 credentials (configured in n8n)

### Setup
1. Import the `AI_Information_Systems_Risk_Assessor.json` workflow file into n8n.
2. Configure your OpenAI and Google Sheets credentials in the n8n credential manager.
3. Create a Google Sheet with the following columns: `Timestamp`, `IT System`, `Industry`, `Risk ID`, `Risk Description`, `Impact`, `Probability`, `Impact Level`, `Probability Level`, `Risk Score`, `Mitigation`, `Control`.
4. Update the Google Sheets node with your sheet's document ID.
5. Activate the workflow.

### Sending a Request

Send a POST request to the webhook URL with a JSON body:

```json
{
  "system_name": "AI Loan Underwriting Engine",
  "industry": "Financial Services",
  "scenario": "A fintech company deploys an AI-powered loan underwriting engine that uses Claude API to analyze applicant documents (income statements, bank statements) stored in AWS S3, and auto-approves loans under $10,000 without human review."
}
```

The workflow returns the full risk register as JSON and simultaneously logs every risk to Google Sheets.

## Sample Output

The included `CIS_8600_Risk_Assessments.xlsx` file contains 36 assessed risks across two real-world scenarios:

| IT System | Industry | Risks Generated |
|-----------|----------|-----------------|
| AI Loan Underwriting Engine | Financial Services | 12 |
| AI Customer Support Agent | Retail | 24 |

**Risk score distribution across both assessments:**
- Critical (20–25): 7 risks
- High (15–19): 7 risks
- Medium (9–14): 18 risks
- Low (1–8): 4 risks

**Example risk from the Financial Services assessment:**

| Field | Value |
|-------|-------|
| Risk ID | R3 |
| Description | Automated no-manual-review approvals for loans under $10,000 lead to biased or discriminatory decisions violating fair lending laws (ECOA) |
| Impact Level | 5 (Critical) |
| Probability Level | 4 (Likely) |
| Risk Score | 20 |
| Mitigation | Implement model bias/fairness testing pre-deployment and continuously; add algorithmic impact assessments; human-in-the-loop for flagged/edge cases |
| Controls | ECOA, NIST AI RMF, FFIEC guidance on AI, ISO 27001 A.18, GDPR Art. 22 |

## Frameworks and Standards Referenced

The AI agent maps controls from the following frameworks depending on the industry context:

- **NIST SP 800-53** — Security and privacy controls
- **NIST CSF** — Cybersecurity Framework (Identify, Protect, Detect, Respond, Recover)
- **NIST AI RMF** — AI Risk Management Framework
- **NIST SP 800-161** — Supply chain risk management
- **ISO/IEC 27001** — Information security management
- **GDPR** — General Data Protection Regulation
- **PCI DSS** — Payment Card Industry Data Security Standard
- **HITRUST** — Health information trust framework
- **FFIEC** — Federal Financial Institutions Examination Council guidance
- **SOC 2** — Service organization controls

## Tech Stack

- **n8n** — Workflow automation platform
- **OpenAI API (GPT)** — LLM powering the AI GRC analyst agent
- **Google Sheets API** — Persistent risk register storage
- **Webhook (REST)** — Trigger interface for API-style access

## Project Structure

```
├── AI_Information_Systems_Risk_Assessor.json   # n8n workflow (importable)
├── CIS_8600_Risk_Assessments.xlsx              # Sample output — risk register
└── README.md
```

## About Me

Master's student in Information Systems with hands-on experience in IT risk advisory, including CCF mapping, IT gap assessments, and ITGC testing for SOX compliance. This project bridges that professional GRC experience with AI automation to demonstrate how large language models can accelerate risk assessment workflows while maintaining alignment with established compliance frameworks.

## License

This project is for educational and portfolio purposes.
