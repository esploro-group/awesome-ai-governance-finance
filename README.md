# Awesome AI Governance in Finance [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of rules, frameworks, open-source tools and research for governing AI systems and AI agents in financial services.

Banks, insurers, asset managers and payment firms now use AI to score credit, flag fraud, answer customers and, increasingly, act on their behalf through AI agents. Regulators expect these firms to know what their AI does, to check it before and after it goes live, to keep records, and to be able to explain and stop it. This list collects the public material that helps with that: what the regulators have published, the frameworks firms map their controls to, open-source software that puts those controls into practice, and the research behind it.

You do not need to be an engineer to use this list. Regulation and framework entries are readable documents. Tooling entries are software projects that a technical team, or an AI coding assistant working with you, can install and try.

Entries are listed alphabetically within each section. Regulation entries carry a jurisdiction tag: `INTL` (international bodies), `EU`, `UK`, `US`, `AU`, `CA`, `HK`, `IN`, `KR`, `NZ` and `SG`. Nothing here is legal advice; always read the primary source.

## Contents

- [Regulation and supervisory guidance](#regulation-and-supervisory-guidance)
  - [International](#international)
  - [European Union](#european-union)
  - [United Kingdom](#united-kingdom)
  - [United States](#united-states)
  - [Asia-Pacific and Canada](#asia-pacific-and-canada)
- [Frameworks and standards](#frameworks-and-standards)
- [Open-source tooling](#open-source-tooling)
  - [Guardrails and runtime controls](#guardrails-and-runtime-controls)
  - [Policy as code and compliance checks](#policy-as-code-and-compliance-checks)
  - [Audit trails and observability](#audit-trails-and-observability)
  - [Model risk, fairness and explainability](#model-risk-fairness-and-explainability)
  - [Evaluation and red teaming](#evaluation-and-red-teaming)
- [Research, benchmarks and datasets](#research-benchmarks-and-datasets)
  - [Papers](#papers)
  - [Benchmarks and datasets](#benchmarks-and-datasets)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [Licence](#licence)

## Regulation and supervisory guidance

Laws, rules and supervisory publications that apply to, or set expectations for, AI used by financial firms.

### International

- [BCBS - Digitalisation of finance](https://www.bis.org/publications/digitalisation-finance) - `INTL` Basel Committee report (May 2024) on the risks that AI, machine learning and other digital technologies create for banks and bank supervisors.
- [BIS Annual Economic Report 2024, Chapter III - Artificial intelligence and the economy](https://www.bis.org/publications/aer-2024/artificial-intelligence-economy-implications-central-banks) - `INTL` Bank for International Settlements chapter on what AI means for central banks, financial stability and supervision.
- [FSB - Monitoring Adoption of Artificial Intelligence and Related Vulnerabilities in the Financial Sector](https://www.fsb.org/2025/10/monitoring-adoption-of-artificial-intelligence-and-related-vulnerabilities-in-the-financial-sector/) - `INTL` Financial Stability Board report (October 2025) on indicators supervisors can use to track AI adoption and related risks.
- [FSB - The Financial Stability Implications of Artificial Intelligence](https://www.fsb.org/2024/11/the-financial-stability-implications-of-artificial-intelligence/) - `INTL` Financial Stability Board report (November 2024) covering third-party concentration, model risk, cyber risk and market correlation from AI use.
- [FSI Insights No 63 - Regulating AI in the financial sector](https://www.bis.org/publications/fsi-insight-63-regulating-ai-financial-sector-recent-developments-and-main-challenges) - `INTL` BIS Financial Stability Institute paper (December 2024) comparing how financial authorities are applying existing rules and new AI rules.

### European Union

- [Digital Operational Resilience Act (DORA), Regulation (EU) 2022/2554](https://eur-lex.europa.eu/eli/reg/2022/2554/oj) - `EU` Regulation on ICT risk management, incident reporting, resilience testing and third-party ICT risk for financial entities, including AI services they rely on.
- [EIOPA - Opinion on Artificial Intelligence governance and risk management](https://www.eiopa.europa.eu/publications/opinion-artificial-intelligence-governance-and-risk-management_en) - `EU` Insurance supervisor's opinion (August 2025) on how existing insurance rules apply to AI systems that are not high-risk under the AI Act.
- [ESMA - Guidance to firms using artificial intelligence in investment services](https://www.esma.europa.eu/press-news/esma-news/esma-provides-guidance-firms-using-artificial-intelligence-investment-services) - `EU` Public statement (May 2024) on how MiFID II organisational and conduct requirements apply when investment firms use AI.
- [EU AI Act, Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) - `EU` Horizontal AI law that classes creditworthiness assessment and life and health insurance pricing of individuals as high-risk uses.
- [EU AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/en) - `EU` European Commission information platform with guidance, timelines and questions and answers on applying the AI Act.
- [General-Purpose AI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai) - `EU` Voluntary code on transparency, copyright and safety obligations for providers of general-purpose AI models under the AI Act.

### United Kingdom

- [Bank of England - Financial Stability in Focus: Artificial intelligence in the financial system](https://www.bankofengland.co.uk/financial-stability-in-focus/2025/april-2025) - `UK` Financial Policy Committee assessment (April 2025) of how AI could affect UK financial stability.
- [Bank of England and FCA - Artificial intelligence in UK financial services 2024](https://www.bankofengland.co.uk/report/2024/artificial-intelligence-in-uk-financial-services-2024) - `UK` Survey results on how UK financial firms use AI, which use cases they run and which risks and constraints they report.
- [DP5/22 - Artificial Intelligence and Machine Learning](https://www.bankofengland.co.uk/prudential-regulation/publication/2022/october/artificial-intelligence) - `UK` Joint Bank of England, PRA and FCA discussion paper on how existing rules apply to AI in financial services.
- [FCA - AI and the FCA: our approach](https://www.fca.org.uk/firms/innovation/ai-approach) - `UK` FCA page setting out how it applies its existing principles-based rules to firms' use of AI.
- [FCA - AI Lab](https://www.fca.org.uk/firms/innovation/ai-lab) - `UK` FCA programme of AI testing, sprints and engagement with firms building AI services.
- [FCA - Artificial Intelligence (AI) update](https://www.fca.org.uk/publications/corporate-documents/artificial-intelligence-ai-update-further-governments-response-ai-white-paper) - `UK` FCA statement (April 2024) mapping the UK government's five AI principles to existing FCA rules.
- [PRA SS1/23 - Model risk management principles for banks](https://www.bankofengland.co.uk/prudential-regulation/publication/2023/may/model-risk-management-principles-for-banks-ss) - `UK` Supervisory statement setting five model risk principles for banks, applying to AI and machine learning models.

### United States

- [CFPB Circular 2022-03 - Adverse action notices and complex algorithms](https://www.consumerfinance.gov/compliance/circulars/circular-2022-03-adverse-action-notification-requirements-in-connection-with-credit-decisions-based-on-complex-algorithms/) - `US` States that lenders must give specific reasons for credit denials even when the decision comes from a complex model.
- [CFPB Circular 2023-03 - Adverse action notices and sample forms](https://www.consumerfinance.gov/compliance/circulars/circular-2023-03-adverse-action-notification-requirements-and-the-proper-use-of-the-cfpbs-sample-forms-provided-in-regulation-b/) - `US` States that creditors using AI models cannot rely on sample reason checklists if the reasons given are not the actual ones.
- [Federal Reserve SR 26-2 - Revised Guidance on Model Risk Management](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm) - `US` Interagency model risk guidance (April 2026) from the Federal Reserve, OCC and FDIC that supersedes SR 11-7 with a risk-based approach.
- [FINRA Regulatory Notice 24-09](https://www.finra.org/rules-guidance/notices/24-09) - `US` Reminds broker-dealers that existing FINRA rules apply when they use generative AI and large language models.
- [NAIC Model Bulletin on the Use of Artificial Intelligence Systems by Insurers](https://content.naic.org/sites/default/files/inline-files/2023-12-4%20Model%20Bulletin_Adopted_0.pdf) - `US` Model bulletin (December 2023), adopted by many state insurance regulators, requiring a written AI governance programme.
- [OCC Bulletin 2026-13 - Model Risk Management: Revised Guidance](https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html) - `US` OCC issuance of the revised interagency model risk guidance, rescinding OCC Bulletin 2011-12.
- [US Treasury - Uses, Opportunities, and Risks of Artificial Intelligence in Financial Services](https://home.treasury.gov/news/press-releases/jy2760) - `US` Report (December 2024) summarising responses to Treasury's request for information on AI in financial services.

### Asia-Pacific and Canada

- [APRA - Letter to Industry on Artificial Intelligence (AI)](https://www.apra.gov.au/news-and-publications/apra-letter-industry-artificial-intelligence-ai) - `AU` Prudential regulator's letter (April 2026) to all APRA-regulated entities setting out common weaknesses and expectations for AI governance, risk management and operational resilience.
- [ASIC 26-092MR - Open letter to AFS licensees and market participants](https://download.asic.gov.au/media/xhrf1w0e/26-092mr-open-letter-to-afs-licensees-and-market-participants.pdf) - `AU` Letter (May 2026) telling licensees and their boards to strengthen cyber resilience now as frontier AI models increase the speed and scale of cyber threats.
- [ASIC REP 798 - Beware the gap: Governance arrangements in the face of AI innovation](https://www.asic.gov.au/regulatory-resources/find-a-document/reports/rep-798-beware-the-gap-governance-arrangements-in-the-face-of-ai-innovation/) - `AU` Review of how Australian financial services and credit licensees govern their AI use.
- [FSC - AI Guidelines in the Financial Sector (2026 update)](https://www.fsc.go.kr/eng/pr010101/87140) - `KR` Financial Services Commission release (June 2026) on updated self-regulatory guidelines with seven principles for AI use by all financial companies, effective 22 June 2026.
- [FSC - Verification System for AI-driven Credit Scoring Model and AI Security Guideline](https://www.fsc.go.kr/eng/pr010101/79824) - `KR` Financial Services Commission release (April 2023) on verifying credit bureaus' AI credit scoring models and on a security guideline for developing AI models and chatbots.
- [HKMA - Consumer Protection in respect of Use of Generative Artificial Intelligence](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/20241107-1-EN) - `HK` Circular (August 2024) extending HKMA consumer protection principles to customer-facing generative AI, including opt-out and human intervention.
- [MAS - Artificial Intelligence Model Risk Management](https://www.mas.gov.sg/publications/monographs-or-information-paper/2024/artificial-intelligence-model-risk-management) - `SG` Information paper (December 2024) describing good practices observed at banks for AI and generative AI model risk.
- [MAS - FEAT Principles](https://www.mas.gov.sg/publications/monographs-or-information-paper/2018/feat) - `SG` Principles on fairness, ethics, accountability and transparency in the use of AI and data analytics by financial firms.
- [MAS - Guidelines on Artificial Intelligence Risk Management for Financial Institutions](https://www.mas.gov.sg/regulation/guidelines/guidelines-on-artificial-intelligence-risk-management-for-financial-institutions) - `SG` Final guidelines (October 2026) on AI governance, inventories, materiality assessment and lifecycle controls, including for AI agents.
- [MAS - Project MindForge](https://www.mas.gov.sg/schemes-and-initiatives/project-mindforge) - `SG` MAS and industry consortium developing a risk framework for generative AI in financial services.
- [MAS - Veritas Initiative](https://www.mas.gov.sg/schemes-and-initiatives/veritas) - `SG` Industry consortium that built assessment methodologies for applying the FEAT principles.
- [MSIT - Basic Act on AI passed at the National Assembly](https://www.msit.go.kr/eng/bbs/view.do?sCode=eng&mId=4&mPid=2&bbsSeqNo=42&nttSeqNo=1071) - `KR` Ministry of Science and ICT release on the passage (December 2024) of Korea's AI Basic Act, which sets a national AI governance framework and was set to take effect in January 2026.
- [OPC - Artificial Intelligence and the Information Privacy Principles](https://www.privacy.org.nz/resources-and-learning/a-z-topics/ai/) - `NZ` Privacy Commissioner guidance (September 2023) on applying the Privacy Act 2020 to AI tools, including privacy impact assessments and human review before acting on AI outputs.
- [OPC - Generative Artificial Intelligence](https://www.privacy.org.nz/resources-and-learning/a-z-topics/ai/generative-artificial-intelligence/) - `NZ` Privacy Commissioner's expectations (June 2023 update) for agencies considering or using generative AI tools.
- [OSFI Guideline E-23 - Model Risk Management (2027)](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/guideline-e-23-model-risk-management-2027) - `CA` Model risk guideline covering AI and machine learning models at federally regulated institutions, effective May 2027.
- [RBI - FREE-AI Committee Report](https://www.rbi.org.in/Scripts/PublicationReportDetails.aspx?UrlPage=&ID=1306) - `IN` Reserve Bank of India committee report setting out a Framework for Responsible and Ethical Enablement of AI in the financial sector.

## Frameworks and standards

Control catalogues, risk taxonomies and standards that firms map their AI controls to.

- [CoSAI Secure Design Patterns for Agentic Systems](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems) - Coalition for Secure AI workstream publishing threat models and secure design patterns for AI agents.
- [CSA AI Controls Matrix](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix) - Cloud Security Alliance catalogue of 243 control objectives across 18 domains for AI systems, free to download.
- [FINOS AI Governance Framework](https://air-governance-framework.finos.org/) - Open, financial-industry framework of AI risks and mitigations, with mappings to the EU AI Act, NIST and ISO standards.
- [ISO/IEC 42001:2023](https://www.iso.org/standard/42001) - International standard for an AI management system that organisations can be certified against (paywalled).
- [MITRE ATLAS](https://atlas.mitre.org/) - Knowledge base of adversary tactics, techniques and case studies against AI systems.
- [NIST AI 100-2 E2025 - Adversarial Machine Learning](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) - Taxonomy and terminology of attacks on and mitigations for predictive and generative AI systems.
- [NIST AI 600-1 - Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) - Companion to the NIST AI RMF listing risks specific to generative AI and suggested actions.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) - Voluntary framework organised around the Govern, Map, Measure and Manage functions.
- [OWASP AI Exchange](https://owaspai.org/) - Open guide to AI security threats and controls that feeds into international standards work.
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) - List of the main security risks specific to autonomous AI agents.
- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/) - List of the main security risks in applications built on large language models, such as prompt injection and data leakage.

## Open-source tooling

Software that puts governance controls into practice. Each entry is an open-source repository.

### Guardrails and runtime controls

- [Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit) - Policy enforcement, agent identity and execution sandboxing for autonomous AI agents.
- [closegate](https://github.com/esploro-group/closegate) - Policy gate for finance AI agents with segregation of duties, materiality rules, human sign-off and an append-only audit log (maintained by the list authors).
- [Guardrails](https://github.com/guardrails-ai/guardrails) - Python framework for validating large language model inputs and outputs against configurable checks.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - Library for adding programmable safety and security rails to LLM and agent applications.
- [Presidio](https://github.com/data-privacy-stack/presidio) - Framework for detecting and redacting personal data in text, images and structured data.
- [PurpleLlama](https://github.com/meta-llama/PurpleLlama) - Meta's collection of safety tools, including the Llama Guard classifiers, Prompt Guard and LlamaFirewall.

### Policy as code and compliance checks

- [carveout](https://github.com/esploro-group/carveout) - Fail-closed regulation checks that quote hash-pinned provisions, with optional certificates checked by the Lean 4 kernel (maintained by the list authors).
- [Cedar](https://github.com/cedar-policy/cedar) - Policy language and evaluation engine for fine-grained authorisation decisions.
- [FINOS AI Governance Framework MCP Server](https://github.com/finos/aigf-mcp-server) - Model Context Protocol server that gives AI assistants access to the FINOS AI Governance Framework's risks and mitigations.
- [Gemara](https://github.com/gemaraproj/gemara) - Machine-readable data model linking compliance requirements to technical evidence for automated risk assessment.
- [Open Policy Agent](https://github.com/open-policy-agent/opa) - General-purpose policy engine that evaluates decisions written in the Rego language.

### Audit trails and observability

- [Langfuse](https://github.com/langfuse/langfuse) - Open-source platform for tracing, evaluating and reviewing LLM and agent applications.
- [MLflow](https://github.com/mlflow/mlflow) - Platform for tracking experiments, registering models and tracing and evaluating LLM and agent applications.
- [model-transparency](https://github.com/sigstore/model-transparency) - Sigstore tooling for signing and verifying machine learning models to protect the model supply chain.
- [NeoMundi Evidence Gateway](https://github.com/neomundi-io/neomundi-evidence-gateway) - Verifier, specification and conformance corpus for checking the integrity and signatures of AI evidence archives issued by NeoMundi's hosted service (maintained by NeoMundi).
- [OpenLineage](https://github.com/OpenLineage/OpenLineage) - Open standard for collecting data lineage metadata from data pipelines.
- [OpenLLMetry](https://github.com/traceloop/openllmetry) - OpenTelemetry-based instrumentation that records LLM calls, prompts and responses as traces.
- [OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai) - Standard attribute names for recording generative AI and agent activity in telemetry.
- [regulog](https://github.com/esploro-group/regulog) - Compliance check adapters for agent frameworks with an audit trail and proof records that can be checked again later (maintained by the list authors).
- [regulus](https://github.com/esploro-group/regulus) - Audit trail, retention, kill switch and model-risk tiering for agents built on Google ADK (maintained by the list authors).

### Model risk, fairness and explainability

- [AI Explainability 360](https://github.com/Trusted-AI/AIX360) - Toolkit of algorithms for explaining data and machine learning model decisions.
- [AI Fairness 360](https://github.com/Trusted-AI/AIF360) - Fairness metrics and bias mitigation algorithms for datasets and models.
- [AI Verify](https://github.com/aiverify-foundation/aiverify) - Testing toolkit from the AI Verify Foundation for fairness, explainability and robustness of AI models.
- [autoxgb](https://github.com/esploro-group/autoxgb) - XGBoost model building for financial tabular data with walk-forward validation, SHAP explanations and model cards (maintained by the list authors).
- [Evidently](https://github.com/evidentlyai/evidently) - Library for evaluating, testing and monitoring data drift and model quality in production.
- [Fairlearn](https://github.com/fairlearn/fairlearn) - Python package for assessing and mitigating unfairness in machine learning models.
- [InterpretML](https://github.com/interpretml/interpret) - Package for training interpretable glass-box models and explaining black-box models.
- [Responsible AI Toolbox](https://github.com/microsoft/responsible-ai-toolbox) - Dashboards and libraries for error analysis, fairness assessment and model interpretability.
- [SHAP](https://github.com/shap/shap) - Library that explains individual model predictions using Shapley values.
- [Veritas Toolkit](https://github.com/mas-veritas2/veritastool) - Python toolkit for fairness and transparency assessment following the MAS Veritas methodology (last updated 2023).

### Evaluation and red teaming

- [Adversarial Robustness Toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox) - Library for testing models against evasion, poisoning, extraction and inference attacks.
- [agentest](https://github.com/srpadmanabhuni/agentest) - Pytest plugin that checks recorded AI agent traces and tool calls offline, including privacy checks.
- [DeepEval](https://github.com/confident-ai/deepeval) - Framework for writing unit-test-style evaluations of LLM outputs and agents.
- [Dioptra](https://github.com/usnistgov/dioptra) - NIST test platform for characterising the trustworthiness of AI models.
- [garak](https://github.com/NVIDIA/garak) - Scanner that probes LLMs for vulnerabilities such as prompt injection, data leakage and jailbreaks.
- [Giskard](https://github.com/Giskard-AI/giskard-oss) - Library for testing LLM agents and ML models for quality, security and bias issues.
- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) - Framework for LLM evaluations developed by the UK AI Security Institute.
- [Moonshot](https://github.com/aiverify-foundation/moonshot) - AI Verify Foundation tool for benchmarking and red-teaming LLM applications.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Command-line tool for testing prompts, agents and retrieval pipelines, including red-team scans, in CI.
- [PyRIT](https://github.com/microsoft/PyRIT) - Microsoft framework for automated red teaming of generative AI systems.
- [regllm](https://github.com/esploro-group/regllm) - Builds cited training and test data from financial regulation text for fine-tuning services, with a deterministic grader that scores model answers on citations, grounding in the source text and Yes/No verdicts (maintained by the list authors).
- [serum](https://github.com/agentskillspro/serum) - Command-line tool that ranks LLMs on domain test batteries, including finance and legal ones, and fails CI on behaviour regressions, with signed scorecards and an offline mode (maintained by the list authors' affiliates).
- [Spellwarden](https://github.com/spellwarden-ai/spellwarden) - Command-line scanner that checks agent skills, MCP server configurations and agent cards for security issues before an agent loads them (maintained by Spellwarden).

## Research, benchmarks and datasets

### Papers

- [AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents](https://arxiv.org/abs/2410.09024) - Benchmark of harmful multi-step agent tasks used to test whether agents refuse misuse.
- [CyberSecEval 2: A Wide-Ranging Cybersecurity Evaluation Suite for Large Language Models](https://arxiv.org/abs/2404.13161) - Benchmark suite measuring LLM security risks, including prompt injection and code interpreter abuse.
- [Datasheets for Datasets](https://arxiv.org/abs/1803.09010) - Proposes standard documentation describing how a dataset was created, composed and intended to be used.
- [Large Language Models in Finance: A Survey](https://arxiv.org/abs/2311.10723) - Survey of LLM applications in finance with a decision framework for adoption.
- [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993) - Proposes short documents reporting a model's intended use, performance and evaluation across groups.
- [TrustLLM: Trustworthiness in Large Language Models](https://arxiv.org/abs/2401.05561) - Benchmark and study of LLM truthfulness, safety, fairness, robustness, privacy and machine ethics.

### Benchmarks and datasets

- [FinanceBench](https://github.com/patronus-ai/financebench) - Open sample of question-answer pairs over public company filings for testing LLM accuracy on financial questions.
- [FinBen](https://github.com/The-FinAI/FinBen) - Benchmark of financial tasks for evaluating large language models, including risk management tasks.
- [Folktables](https://github.com/socialfoundations/folktables) - Python package that builds fairness benchmark datasets, including income prediction tasks, from US Census data.
- [Statlog (German Credit Data)](https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data) - Classic credit risk dataset often used to test fairness and explainability methods.

## Related lists

- [Awesome AI Governance](https://github.com/agentrust-io/awesome-ai-governance) - Tools, frameworks and standards for AI agent governance, safety and compliance.
- [Awesome AI in Finance](https://github.com/georgezouq/awesome-ai-in-finance) - LLMs, deep learning strategies and tools for financial markets.
- [Awesome Artificial Intelligence Regulation](https://github.com/EthicalML/awesome-artificial-intelligence-regulation) - AI guidelines, principles, codes of ethics, standards and regulation.
- [Awesome Machine Learning Interpretability](https://github.com/jphall663/awesome-machine-learning-interpretability) - Responsible machine learning resources, including interpretability and fairness tools.
- [Awesome Responsible AI](https://github.com/AthenaCore/AwesomeResponsibleAI) - Research, frameworks, regulations, tools and standards for responsible and trustworthy AI.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first: one entry per pull request, alphabetical order, one factual sentence, and every link must pass the link check.

## Licence

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). The linked works keep their own licences.
