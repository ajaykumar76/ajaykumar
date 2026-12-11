# Ajay Kumar S.
### Cybersecurity Analyst | Security Engineering | AI Security & Governance

Cybersecurity professional with experience in vulnerability assessment, web application security testing, infrastructure penetration testing, SOC monitoring and incident investigation. Currently pursuing an MSc in IT Management & Cybersecurity at GBS Malta while developing independent projects in security engineering, AI security and information security governance.

This portfolio distinguishes professional experience from independent experiments, educational simulations and software under development. Project results are reported with their evaluation context and limitations.

---

## Professional experience

**Associate Security Analyst — digiALERT Solutions**  
*February 2022 – June 2024*

- Performed vulnerability assessment and penetration testing activities.
- Conducted web application and infrastructure security testing.
- Supported SOC monitoring and incident investigation.
- Worked on SOX-related vulnerability assessment and security control testing activities.

## Featured product

### ITHRAVEX — Cybersecurity Detection Platform

An independently developed cybersecurity product currently under local development. The initial implemented capability is URL phishing detection through a FastAPI backend and a Next.js interface.

**Current engineering scope**
- URL detection API with a versioned machine-learning pipeline and configurable decision threshold.
- Model input validation and explicit response disclaimers.
- Scan-record persistence with model and dataset provenance fields being added to support traceability.
- Frontend URL-scanning workflow and backend health monitoring.

**Current status and limitations**
- Active development; not presented as a production-ready or publicly available service.
- Detection scores are model outputs, not calibrated probabilities or guarantees that a URL is safe.
- Performance claims must be tied to the documented dataset, test split and evaluation methodology.
- Authentication, persistence, deployment, security hardening and operational validation remain part of the development work.

Source code is not linked here because a public ITHRAVEX repository has not yet been verified.

---

## Featured projects

### AI Security & Governance Lab
Controlled experiments covering prompt-injection testing, Garak-based local LLM assessment, threat modelling, secure MCP development and synthetic smart-contract source analysis.

[View repository](https://github.com/ajaykumar76/ai-security-governance-lab)

### CIC-IDS2017 Honest Evaluation
Examines how random train/test splits can inflate intrusion-detection metrics compared with more time-aware and attack-family-aware evaluation. Documents dataset limitations and feature-ablation findings.

[View repository](https://github.com/ajaykumar76/cic-ids2017-honest-eval)

### Human-in-the-Loop SIEM Alert Triage
A Wazuh and local-LLM experiment with deterministic guardrails and analyst approval. Evaluation uses a small synthetic alert set; the reported results are not evidence of production detection performance.

[View repository](https://github.com/ajaykumar76/wazuh-triage-agent-with-guardrails-and-evaluation)

### HDFS Log Anomaly Detection
Compares event-count anomaly detection with an LSTM-based sequence approach on HDFS logs. The README explicitly documents test-set threshold tuning, which makes the reported tuned results optimistic.

[View repository](https://github.com/ajaykumar76/hdfs-log-anomaly-detection)

### Simulated ISO/IEC 27001 ISMS Portfolio
A fictional healthcare SaaS case study covering draft ISMS scope, asset inventory, risk records, Statement of Applicability preparation, evidence planning and simulated audit/CAPA documentation. It is not a real client engagement or operational ISMS.

[View repository](https://github.com/ajaykumar76/simulated-iso-27001-isms-portfolio)

### AI Phishing & Spam Detection
An experimental project with separate email-spam and URL-phishing classification tasks. Spam classification is not represented as phishing-email detection; model performance must be interpreted using the dataset and evaluation details.

[View repository](https://github.com/ajaykumar76/ai-phishing-detector)

## Technical areas

| Area | Tools and topics |
|---|---|
| Security testing | Nessus, Burp Suite, vulnerability assessment, web application testing |
| Security operations | Splunk, IBM QRadar, SentinelOne, alert monitoring and investigation |
| Engineering | Python, FastAPI, SQL, REST APIs, Docker, Next.js |
| AI security | Prompt-injection testing, LLM security evaluation, MCP security experiments |
| Governance and risk | ISO/IEC 27001, ISO/IEC 42001 concepts, NIST AI RMF |

## Education

- **MSc IT Management & Cybersecurity** — GBS Malta *(in progress; expected 2027)*
- **BSc Information Technology** — The American College, affiliated with Madurai Kamaraj University *(2022)*

## Certifications

- ISO/IEC 42001:2023 Lead Auditor
- ISO/IEC 27001 Lead Auditor

## Portfolio integrity

- Professional experience is separated from independent project work.
- Simulated ISMS and AI governance records are educational case studies, not real audits or client implementations.
- Proposed controls, draft records and simulated test outcomes are not described as implemented or independently verified.
- Model metrics are dataset- and methodology-specific. They are not guarantees of real-world detection performance.
- Products under local development are not presented as publicly available or production-ready services.

## Connect

- [GitHub repositories](https://github.com/ajaykumar76?tab=repositories)
