# Project Documentation Index

This directory defines the documentation standard for this portfolio and links to the project evidence.

## Portfolio scope

This portfolio contains professional experience, independent software projects, controlled experiments and educational simulations. These categories are intentionally kept separate. A repository or project description is not, by itself, proof of production readiness, customer use, certification, or independent audit.

## Project register

| Project | Category | Current status | Primary evidence to maintain |
|---|---|---|---|
| ITHRAVEX | Independent product development | Active development; initial URL-detection capability implemented locally; not production-ready | Architecture, API contract, model/data provenance, tests, security review, limitations, screenshots |
| AI Security & Governance Lab | Independent experiments | Experimental lab | Prompt-injection cases, Garak configuration/output, secure MCP tests, synthetic-analysis findings |
| CIC-IDS2017 Honest Evaluation | Independent research/ML evaluation | Evaluation project | Dataset provenance, split methodology, leakage checks, metrics, confusion matrix, limitations |
| Human-in-the-Loop SIEM Alert Triage | Independent experiment | Small synthetic evaluation; not production evidence | Wazuh/LLM architecture, guardrails, synthetic alert set, evaluation protocol, analyst approval workflow |
| HDFS Log Anomaly Detection | Independent ML experiment | Comparative experiment; threshold-tuning caveat documented | Dataset description, preprocessing, split, threshold selection, baseline comparison, limitations |
| Simulated ISO/IEC 27001 ISMS — MedSecure | Educational simulation | Fictional healthcare SaaS case study | Scope, asset inventory, risk register, SoA rationale, evidence plan, simulated audit/CAPA records |
| AI Phishing & Spam Detection | Independent ML experiment | Experimental; separate spam and URL tasks | Dataset and label definitions, preprocessing, split, metrics, error analysis, limitations |
| MaltaAI-Governance | Educational governance case study | Simulated AI governance portfolio | AI system context, impact assessments, risk register, treatments, supplier records, control/evidence mapping |
| CYBERCHANGE TWIN | Independent software project | Test results previously recorded; verify current repository state before publishing claims | Architecture, graph model, test command/output, coverage if measured, known limitations |

## Documentation rules

1. State whether work is professional, independent, experimental, or simulated.
2. Record the date, software versions, dataset/source and environment for every result.
3. Include commands needed to reproduce important tests.
4. Report negative results and known limitations, not only successful outputs.
5. Never label a model score as a probability unless calibration has been evaluated.
6. Never claim an audit, certification, customer deployment, compliance status or production readiness without evidence.
7. Redact credentials, tokens, personal data, private URLs, hostnames and sensitive client information from screenshots and logs.
8. Keep raw evidence separate from interpretation. Explain what each screenshot or test output demonstrates.
9. Do not invent performance metrics, user counts, time savings or business impact.
10. Update the project status whenever implementation changes materially.

## Standard project structure

Use the template in [PROJECT-DOCUMENTATION-TEMPLATE.md](PROJECT-DOCUMENTATION-TEMPLATE.md). A project should have, where relevant:

- README and project status
- Problem statement and scope
- Architecture and data flow
- Implementation notes
- Setup and reproducibility instructions
- Testing methodology and results
- Security, privacy and risk considerations
- Limitations and future work
- Evidence directory containing diagrams, screenshots and test outputs

## Review checklist

- [ ] Project category and status are explicit.
- [ ] Claims match code and evidence.
- [ ] Setup instructions work on a clean environment.
- [ ] Test commands and results are recorded.
- [ ] Dataset and evaluation methodology are described.
- [ ] Limitations and unresolved issues are visible.
- [ ] Screenshots and logs are sanitized.
- [ ] No secrets or personal/client data are committed.
- [ ] Links point to the correct repository and files.