# PharmAutomate

> AI-powered workflow automation platform for pharmaceutical R&D, regulatory intelligence, quality operations, document intelligence, and market/tender analytics.

**PharmAutomate** is a domain-specific automation platform inspired by enterprise automation patterns such as workflow orchestration, connectors, AI agents, RPA, process intelligence, auditability, and secure governance. Unlike generic automation tools, PharmAutomate is designed specifically for pharmaceutical research, development, regulatory affairs, QA/GMP, formulation, drug intelligence, and tender analytics.

---

## Table of Contents

- [1. Vision](#1-vision)
- [2. Why PharmAutomate?](#2-why-pharmautomate)
- [3. Core Capabilities](#3-core-capabilities)
- [4. Typical Use Cases](#4-typical-use-cases)
- [5. Platform Architecture](#5-platform-architecture)
- [6. Main Modules](#6-main-modules)
- [7. Workflow Model](#7-workflow-model)
- [8. Example Workflow](#8-example-workflow)
- [9. Technology Stack](#9-technology-stack)
- [10. Suggested Repository Structure](#10-suggested-repository-structure)
- [11. Database Design](#11-database-design)
- [12. Security and Governance](#12-security-and-governance)
- [13. Observability and Audit Trail](#13-observability-and-audit-trail)
- [14. Installation](#14-installation)
- [15. Quick Start](#15-quick-start)
- [16. Roadmap](#16-roadmap)
- [17. Design Principles](#17-design-principles)
- [18. References and Architecture Inspiration](#18-references-and-architecture-inspiration)
- [19. Project Status](#19-project-status)
- [20. Footer](#20-footer)

---

## 1. Vision

PharmAutomate aims to become an automation control center for pharmaceutical organizations and R&D teams.

The platform should allow users to define, run, monitor, and improve automated workflows such as:

- Collecting data from PubChem, ChEMBL, FDA, PMDA, DrugBank, and internal databases.
- Processing PDF, DOCX, XLSX, CSV, XML, HTML, images, and OCR documents.
- Running RDKit-based molecular descriptor pipelines.
- Building QSAR, ADMET, solubility, similarity, and formulation intelligence workflows.
- Automating regulatory intelligence from SmPC, labels, EPARs, Orange Book, patents, and PMDA files.
- Monitoring GMP, QA, CAPA, deviation, SOP, and validation workflows.
- Automating tender data cleaning, normalization, pricing comparison, and dashboard generation.
- Creating AI-assisted reports with human approval before final release.

The long-term goal is:

```text
Power Automate + Copilot Studio + Logic Apps
for pharmaceutical R&D, regulatory affairs, QA, and market intelligence,
with local-first execution and optional cloud deployment.
```

---

## 2. Why PharmAutomate?

Generic workflow platforms are powerful, but they are not optimized for pharmaceutical domain workflows.

Pharmaceutical automation often requires:

- Scientific data processing.
- Chemical structure handling.
- Regulatory document extraction.
- Batch processing of large files.
- Reproducible pipelines.
- Human approval and audit trails.
- Local/offline execution for sensitive data.
- Integration with public and private pharma datasets.
- Structured outputs for R&D, regulatory, QA, and business decisions.

PharmAutomate is designed to close this gap by combining:

```text
Workflow automation
+ AI agents
+ RPA/browser automation
+ pharmaceutical connectors
+ document intelligence
+ PostgreSQL-based data foundation
+ reproducible execution logs
+ human-in-the-loop governance
```

---

## 3. Core Capabilities

### 3.1 Workflow Automation

Create reusable workflows using YAML, JSON, API calls, or a visual interface.

Supported workflow building blocks:

- Schedule trigger
- File/folder trigger
- API/webhook trigger
- Database trigger
- Manual trigger
- Email trigger
- Conditional rule
- Approval step
- Python function step
- AI agent step
- Browser automation step
- Report generation step
- Notification step

---

### 3.2 AI Agent Automation

AI agents can assist with:

- Document summarization
- Metadata extraction
- Regulatory comparison
- Scientific reasoning
- SQL generation
- Report drafting
- Data validation
- Workflow recommendation
- Error diagnosis
- Human-readable explanations

Example agents:

```text
RegulatoryAgent
RDKitAgent
TenderAnalysisAgent
QAGMPAgent
DocumentIntelligenceAgent
QSARAgent
FormulationAgent
PharmDBAgent
```

---

### 3.3 Connector Hub

PharmAutomate should support connectors for internal and external systems.

Initial connector categories:

| Category | Examples |
|---|---|
| File | Local folder, shared drive, PDF, DOCX, XLSX, CSV, XML, JSON |
| Database | PostgreSQL, SQLite, DuckDB |
| Chemistry | RDKit, PubChem, ChEMBL, DrugBank local data |
| Regulatory | FDA, Orange Book, DailyMed, PMDA, EMA, EDQM |
| Automation | Playwright, Selenium, browser task runner |
| AI | Gemini API, Azure OpenAI, Ollama, local LLM, embedding models |
| Reporting | HTML, Markdown, PDF, DOCX, Excel, dashboard |
| Notification | Email, webhook, Telegram, Zalo, Teams-like integration |

---

### 3.4 RPA and Browser Automation

Some pharma and regulatory sources do not provide clean APIs. PharmAutomate should support browser automation for:

- Searching regulatory portals.
- Downloading PDF files.
- Uploading documents for translation.
- Extracting tables from web pages.
- Monitoring changes in public databases.
- Automating repetitive form-based workflows.

Recommended engine:

```text
Playwright headless runner
```

---

### 3.5 Document Intelligence

Document intelligence is a core capability of PharmAutomate.

Supported tasks:

- OCR PDF files.
- Extract text and tables.
- Detect document type.
- Extract metadata.
- Translate documents.
- Compare versions.
- Generate structured summaries.
- Index documents into full-text search and vector search.
- Enable chat with document collections.

Target document types:

```text
SmPC
Drug label
EPAR
FDA approval package
PMDA interview form
Patent PDF
SOP
Batch record
Validation report
Certificate of analysis
Tender document
Clinical trial protocol
Scientific article
```

---

### 3.6 Human-in-the-Loop Review

For regulated environments, AI output should not be released automatically without review.

PharmAutomate should support approval stages:

```text
Draft generated → Reviewer checks → Approver approves → Final report exported
```

Approval metadata should include:

- Reviewer name
- Timestamp
- Decision
- Comment
- Version
- Evidence file
- Execution log

---

## 4. Typical Use Cases

### 4.1 Regulatory Intelligence Workflow

```text
Trigger: Every Monday 08:00
Step 1: Search PMDA/FDA/EMA sources
Step 2: Download new documents
Step 3: OCR and extract text
Step 4: Translate if needed
Step 5: Extract drug name, active ingredient, dosage form, indication, warnings
Step 6: Compare with previous version
Step 7: Generate regulatory intelligence report
Step 8: Send to reviewer
```

---

### 4.2 RDKit Descriptor Workflow

```text
Trigger: New CSV uploaded
Step 1: Validate SMILES
Step 2: Standardize molecules
Step 3: Calculate descriptors
Step 4: Filter by Lipinski / lead-like / CNS-like rules
Step 5: Save results to PostgreSQL
Step 6: Generate visualization
Step 7: Export report
```

---

### 4.3 QSAR Dataset Preparation

```text
Trigger: Manual or scheduled
Step 1: Query ChEMBL
Step 2: Clean activity data
Step 3: Convert IC50/Ki/Kd values
Step 4: Generate molecular fingerprints
Step 5: Split dataset
Step 6: Train baseline model
Step 7: Export model report
```

---

### 4.4 QA/GMP Document Monitoring

```text
Trigger: New file in QA folder
Step 1: Classify document
Step 2: Extract batch number, product, date, deviation keywords
Step 3: Check missing fields
Step 4: Generate compliance checklist
Step 5: Create CAPA/deviation draft if risk detected
Step 6: Notify QA reviewer
```

---

### 4.5 Tender Intelligence Workflow

```text
Trigger: New tender CSV/XLSX file
Step 1: Clean duplicate columns
Step 2: Normalize drug names
Step 3: Map active ingredients
Step 4: Compare prices
Step 5: Detect outliers
Step 6: Generate dashboard
Step 7: Export market intelligence report
```

---

## 5. Platform Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│                        User Interface                         │
│   Streamlit MVP | React Dashboard | Desktop Launcher | API UI  │
└───────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────┐
│                 Workflow and Agent Designer                   │
│      YAML/JSON Builder | Visual Builder | Template Library     │
└───────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────┐
│                    Orchestration Engine                       │
│ Trigger | Scheduler | Rule Engine | Queue | Retry | Approval  │
└───────────────┬───────────────────┬──────────────────────────┘
                │                   │
                ▼                   ▼
┌─────────────────────────┐ ┌──────────────────────────────────┐
│       AI Agent Layer     │ │          Connector Hub            │
│ RAG | Tools | LLM | OCR  │ │ File | DB | API | RPA | Email     │
└───────────────┬─────────┘ └───────────────┬──────────────────┘
                │                           │
                ▼                           ▼
┌──────────────────────────────────────────────────────────────┐
│                    Execution Workers                          │
│       Python Worker | RPA Worker | AI Worker | Batch Worker    │
└───────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────┐
│               Data, Logs, Storage, and Search                 │
│ PostgreSQL | File Storage | Vector DB | Queue | Audit Logs     │
└───────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────┐
│                 Monitoring and Governance                     │
│ Run History | Error Logs | Cost | SLA | Approval | Audit Trail │
└──────────────────────────────────────────────────────────────┘
```

---

## 6. Main Modules

### 6.1 Workflow Designer

Allows users to define automation workflows.

MVP mode:

- YAML editor
- JSON editor
- Template selector
- Step validation
- Dry-run preview

Future mode:

- Visual drag-and-drop builder
- Condition blocks
- Parallel branches
- Human approval blocks
- Agent blocks
- Connector blocks

---

### 6.2 Trigger Manager

Supported trigger types:

```text
manual
schedule
folder_watch
file_created
file_modified
database_event
api_webhook
email_received
queue_message
```

---

### 6.3 Task Runner

Responsible for executing workflow steps.

Required capabilities:

- Start task
- Stop task
- Retry task
- Resume task
- Mark failed
- Save output
- Save logs
- Run in background worker
- Record execution duration

---

### 6.4 Connector Manager

Each connector should expose a standard interface:

```python
class BaseConnector:
    def validate_config(self) -> bool:
        pass

    def test_connection(self) -> bool:
        pass

    def run(self, input_data: dict) -> dict:
        pass
```

---

### 6.5 Agent Manager

Each agent should have:

- Name
- Description
- Model provider
- Prompt template
- Allowed tools
- Input schema
- Output schema
- Safety rules
- Evaluation examples
- Version

Example:

```yaml
agent_name: RegulatoryAgent
description: Extracts structured regulatory intelligence from pharmaceutical documents.
model_provider: gemini_or_azure_openai
tools:
  - pdf_reader
  - ocr_engine
  - translator
  - table_extractor
  - postgres_writer
output_schema:
  drug_name: string
  active_ingredient: string
  dosage_form: string
  indication: string
  safety_warning: list
  source_file: string
```

---

### 6.6 Execution Dashboard

Dashboard should show:

- Total workflow runs
- Success rate
- Failed runs
- Running jobs
- Average duration
- Last execution time
- Error type distribution
- AI token/cost usage
- Pending approvals
- Recent outputs

---

### 6.7 Template Library

Prebuilt workflow templates:

```text
PMDA Document Intelligence
FDA Orange Book Patent Downloader
PubChem Drug Property Fetcher
ChEMBL QSAR Dataset Builder
RDKit Descriptor Batch Runner
Drug Tender Data Cleaner
QA SOP Review Assistant
Batch Record Checklist Extractor
PDF OCR Pipeline
Folder-to-FAISS Indexer
Scientific Article Summarizer
```

---

## 7. Workflow Model

A workflow is defined as a versioned automation package.

Minimum schema:

```yaml
workflow_name: string
version: string
description: string
owner: string
trigger: object
variables: object
steps: list
approval: object
outputs: object
notifications: object
```

Each step should include:

```yaml
name: string
type: string
description: string
input: object
output: object
retry: object
timeout_seconds: integer
on_success: string
on_failure: string
```

---

## 8. Example Workflow

### PMDA PDF Intelligence Workflow

```yaml
workflow_name: PMDA PDF Intelligence
version: 0.1.0
description: Download, OCR, translate, extract, and report PMDA pharmaceutical documents.
owner: regulatory_team

trigger:
  type: schedule
  cron: "0 8 * * MON"
  timezone: "Asia/Ho_Chi_Minh"

variables:
  raw_folder: "../database/PMDA/PMDA-SmPC"
  translated_folder: "../database/PMDA/PMDA-SmPC-Translated"
  output_folder: "../outputs/pmda_reports"

steps:
  - name: scan_pmda_folder
    type: file_scan
    description: Scan PMDA folder for new PDF files.
    input:
      folder: "${raw_folder}"
      extensions: [".pdf"]
    output:
      key: pdf_files
    retry:
      max_attempts: 2
      delay_seconds: 10

  - name: run_ocr
    type: ocr
    description: OCR PDF files and extract text.
    input:
      files: "${pdf_files}"
      language: "jpn+eng"
    output:
      key: ocr_texts
    retry:
      max_attempts: 3
      delay_seconds: 30

  - name: regulatory_extraction
    type: ai_agent
    description: Extract structured regulatory fields.
    input:
      agent: RegulatoryAgent
      texts: "${ocr_texts}"
    output:
      key: regulatory_records

  - name: save_to_database
    type: postgresql
    description: Save extracted metadata to PostgreSQL.
    input:
      table: pmda_documents
      records: "${regulatory_records}"
    output:
      key: db_result

  - name: generate_report
    type: report
    description: Generate HTML and Markdown reports.
    input:
      records: "${regulatory_records}"
      formats: ["html", "md"]
      output_folder: "${output_folder}"
    output:
      key: report_files

  - name: request_approval
    type: approval
    description: Send report to reviewer before release.
    input:
      reviewer_role: regulatory_reviewer
      files: "${report_files}"
    output:
      key: approval_status

  - name: notify_team
    type: notification
    description: Notify the team after approval.
    input:
      channel: email
      subject: "PMDA weekly intelligence report is ready"
      attachments: "${report_files}"
    condition: "approval_status == 'approved'"
```

---

## 9. Technology Stack

### 9.1 Recommended MVP Stack

```text
Language: Python 3.11+
Backend API: FastAPI
Frontend MVP: Streamlit
Workflow Config: YAML / JSON
Database: PostgreSQL
Queue: Redis + Celery or RQ
Scheduler: APScheduler or Celery Beat
RPA: Playwright
Chemistry: RDKit
OCR: Tesseract, PyMuPDF, pdf2image
Document Processing: python-docx, pandas, openpyxl, LibreOffice CLI
Vector Search: FAISS or Qdrant
AI Providers: Gemini API, Azure OpenAI, Ollama local models
Logging: structlog / loguru + PostgreSQL logs
Monitoring: Streamlit dashboard + optional OpenTelemetry
Packaging: local-first Python app, optional Docker later
```

### 9.2 Future Enterprise Stack

```text
Frontend: React, Next.js, or Blazor
Backend: .NET / FastAPI hybrid
Workflow Runtime: Durable Functions-inspired orchestration
Cloud Runtime: Azure Container Apps / Azure Functions
Data Lake: OneLake-like or object storage
Identity: Microsoft Entra ID-compatible SSO
Secrets: Azure Key Vault-compatible local abstraction
Monitoring: OpenTelemetry + Application Insights-compatible schema
Deployment: Docker, Kubernetes, Azure Container Apps, or local Windows service
```

---

## 10. Suggested Repository Structure

```text
PharmAutomate/
├── README.md
├── LICENSE
├── pyproject.toml
├── requirements.txt
├── .env.example
├── config/
│   ├── app.yaml
│   ├── logging.yaml
│   └── connectors.yaml
├── workflows/
│   ├── examples/
│   │   ├── pmda_pdf_intelligence.yaml
│   │   ├── rdkit_descriptor_batch.yaml
│   │   ├── chembl_qsar_dataset.yaml
│   │   └── tender_cleaning_pipeline.yaml
│   └── production/
├── agents/
│   ├── regulatory_agent.yaml
│   ├── rdkit_agent.yaml
│   ├── qa_gmp_agent.yaml
│   └── tender_agent.yaml
├── src/
│   └── pharmautomate/
│       ├── __init__.py
│       ├── main.py
│       ├── api/
│       │   ├── routes_workflows.py
│       │   ├── routes_runs.py
│       │   ├── routes_agents.py
│       │   └── routes_connectors.py
│       ├── core/
│       │   ├── workflow_engine.py
│       │   ├── scheduler.py
│       │   ├── runner.py
│       │   ├── state_manager.py
│       │   └── retry_policy.py
│       ├── connectors/
│       │   ├── base.py
│       │   ├── file_connector.py
│       │   ├── postgres_connector.py
│       │   ├── pubchem_connector.py
│       │   ├── chembl_connector.py
│       │   ├── email_connector.py
│       │   └── playwright_connector.py
│       ├── agents/
│       │   ├── base_agent.py
│       │   ├── regulatory_agent.py
│       │   ├── rdkit_agent.py
│       │   └── tender_agent.py
│       ├── document/
│       │   ├── pdf_reader.py
│       │   ├── ocr.py
│       │   ├── table_extractor.py
│       │   └── metadata_extractor.py
│       ├── chemistry/
│       │   ├── rdkit_descriptors.py
│       │   ├── standardization.py
│       │   └── filters.py
│       ├── database/
│       │   ├── models.py
│       │   ├── session.py
│       │   └── migrations/
│       ├── security/
│       │   ├── auth.py
│       │   ├── roles.py
│       │   ├── secrets.py
│       │   └── audit.py
│       ├── reports/
│       │   ├── html_report.py
│       │   ├── markdown_report.py
│       │   └── excel_report.py
│       └── utils/
│           ├── logger.py
│           ├── file_hash.py
│           └── config_loader.py
├── app/
│   ├── streamlit_app.py
│   ├── pages/
│   │   ├── 01_Workflows.py
│   │   ├── 02_Runs.py
│   │   ├── 03_Agents.py
│   │   ├── 04_Connectors.py
│   │   ├── 05_Approvals.py
│   │   └── 06_Admin.py
│   └── assets/
├── database/
│   ├── init.sql
│   └── migrations/
├── outputs/
│   ├── reports/
│   ├── logs/
│   └── exports/
├── tests/
│   ├── test_workflow_engine.py
│   ├── test_connectors.py
│   └── test_agents.py
└── scripts/
    ├── init_db.py
    ├── run_worker.py
    ├── run_scheduler.py
    └── create_demo_workflows.py
```

---

## 11. Database Design

Recommended core tables:

```sql
CREATE TABLE workspaces (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE workflows (
    id UUID PRIMARY KEY,
    workspace_id UUID REFERENCES workspaces(id),
    name TEXT NOT NULL,
    description TEXT,
    status TEXT DEFAULT 'draft',
    created_by TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE workflow_versions (
    id UUID PRIMARY KEY,
    workflow_id UUID REFERENCES workflows(id),
    version TEXT NOT NULL,
    definition_yaml TEXT NOT NULL,
    checksum TEXT,
    created_by TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE workflow_runs (
    id UUID PRIMARY KEY,
    workflow_id UUID REFERENCES workflows(id),
    workflow_version_id UUID REFERENCES workflow_versions(id),
    status TEXT NOT NULL,
    trigger_type TEXT,
    started_at TIMESTAMP,
    finished_at TIMESTAMP,
    duration_seconds NUMERIC,
    error_message TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE step_runs (
    id UUID PRIMARY KEY,
    workflow_run_id UUID REFERENCES workflow_runs(id),
    step_name TEXT NOT NULL,
    step_type TEXT NOT NULL,
    status TEXT NOT NULL,
    input_json JSONB,
    output_json JSONB,
    error_message TEXT,
    started_at TIMESTAMP,
    finished_at TIMESTAMP,
    retry_count INTEGER DEFAULT 0
);

CREATE TABLE agents (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    provider TEXT,
    model_name TEXT,
    config_json JSONB,
    version TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE connectors (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    connector_type TEXT NOT NULL,
    config_json JSONB,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE approvals (
    id UUID PRIMARY KEY,
    workflow_run_id UUID REFERENCES workflow_runs(id),
    step_run_id UUID REFERENCES step_runs(id),
    reviewer TEXT,
    status TEXT DEFAULT 'pending',
    comment TEXT,
    decided_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE audit_logs (
    id UUID PRIMARY KEY,
    actor TEXT,
    action TEXT NOT NULL,
    entity_type TEXT,
    entity_id TEXT,
    before_json JSONB,
    after_json JSONB,
    ip_address TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

---

## 12. Security and Governance

PharmAutomate should be designed for regulated and semi-regulated environments.

### 12.1 Role Model

Recommended roles:

```text
Admin
Automation Developer
Workflow Owner
Reviewer
Approver
Operator
Viewer
Auditor
```

### 12.2 Permission Examples

| Action | Admin | Developer | Owner | Reviewer | Approver | Viewer |
|---|---:|---:|---:|---:|---:|---:|
| Create workflow | Yes | Yes | Yes | No | No | No |
| Edit workflow | Yes | Yes | Own only | No | No | No |
| Run workflow | Yes | Yes | Yes | No | No | No |
| Approve result | Yes | No | Optional | No | Yes | No |
| View logs | Yes | Yes | Yes | Limited | Limited | Read-only |
| Manage secrets | Yes | No | No | No | No | No |
| Export report | Yes | Yes | Yes | Yes | Yes | Optional |

### 12.3 Secrets Management

Never store secrets as plain text.

Recommended approach:

```text
Development: .env + local encrypted secrets
Production: Vault-compatible secret manager
Cloud: Azure Key Vault-compatible abstraction
```

### 12.4 Audit Trail

Every critical action should be logged:

- Login
- Workflow created
- Workflow edited
- Workflow version published
- Workflow executed
- Step failed
- Retry triggered
- Agent output generated
- Approval decision
- Report exported
- Secret changed
- Connector changed

---

## 13. Observability and Audit Trail

A serious automation platform must make every run explainable.

Each workflow run should record:

```text
workflow_id
workflow_version
trigger_type
input parameters
start time
end time
status
step-level logs
retry count
error message
output files
approval status
user actions
AI model used
AI prompt version
AI output checksum
```

Recommended dashboard metrics:

```text
Daily workflow runs
Success/failure rate
Average run duration
Most common errors
Top workflows by execution count
Pending approvals
AI usage by workflow
File processing volume
Data extraction quality score
```

---

## 14. Installation

> This section is for the planned MVP implementation.

### 14.1 Requirements

```text
Python 3.11+
PostgreSQL 14+
Redis 7+ optional
Tesseract OCR optional
LibreOffice optional
Playwright optional
RDKit optional
```

### 14.2 Clone Repository

```bash
git clone https://github.com/your-org/PharmAutomate.git
cd PharmAutomate
```

### 14.3 Create Virtual Environment

```bash
python -m venv .venv
```

Windows:

```bat
title PharmAutomate_Setup
.venv\Scripts\activate
```

Linux/macOS:

```bash
source .venv/bin/activate
```

### 14.4 Install Dependencies

```bash
pip install -r requirements.txt
```

### 14.5 Configure Environment

```bash
cp .env.example .env
```

Example `.env`:

```env
PHARMAUTOMATE_ENV=development
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/pharmautomate
REDIS_URL=redis://localhost:6379/0
AI_PROVIDER=gemini
GEMINI_API_KEY=your_api_key_here
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_API_KEY=
OLLAMA_BASE_URL=http://localhost:11434
```

### 14.6 Initialize Database

```bash
python scripts/init_db.py
```

### 14.7 Install Playwright Browsers

```bash
playwright install
```

---

## 15. Quick Start

### 15.1 Run API Server

```bash
uvicorn pharmautomate.main:app --reload --host 0.0.0.0 --port 8000
```

### 15.2 Run Streamlit Dashboard

```bash
streamlit run app/streamlit_app.py
```

### 15.3 Run Worker

```bash
python scripts/run_worker.py
```

### 15.4 Run Scheduler

```bash
python scripts/run_scheduler.py
```

### 15.5 Run a Workflow Manually

```bash
python scripts/run_workflow.py --workflow workflows/examples/pmda_pdf_intelligence.yaml
```

---

## 16. Roadmap

### Phase 1: MVP Automation Core

- [ ] YAML workflow runner
- [ ] PostgreSQL schema
- [ ] Streamlit dashboard
- [ ] Manual trigger
- [ ] Schedule trigger
- [ ] File scan connector
- [ ] Python function connector
- [ ] Execution logs
- [ ] Basic report export

### Phase 2: Agent and Document Intelligence

- [ ] Agent registry
- [ ] Prompt template manager
- [ ] PDF reader
- [ ] OCR pipeline
- [ ] Metadata extractor
- [ ] Markdown/HTML report generator
- [ ] Human approval workflow

### Phase 3: Pharmaceutical Connectors

- [ ] PubChem connector
- [ ] ChEMBL connector
- [ ] RDKit descriptor connector
- [ ] FDA/DailyMed connector
- [ ] PMDA browser automation connector
- [ ] DrugBank local connector
- [ ] Tender CSV/XLSX cleaner

### Phase 4: Governance and Enterprise Features

- [ ] Role-based access control
- [ ] Audit log viewer
- [ ] Secret manager
- [ ] Workflow versioning
- [ ] Environment separation: dev/test/prod
- [ ] Workflow import/export
- [ ] Backup and restore

### Phase 5: Productization

- [ ] Desktop launcher
- [ ] Windows service mode
- [ ] Module marketplace
- [ ] Plugin SDK
- [ ] Installer
- [ ] Documentation site
- [ ] Demo templates
- [ ] Cloud/hybrid deployment guide

---

## 17. Design Principles

### 17.1 Local-first, Cloud-ready

PharmAutomate should run locally for sensitive pharmaceutical data, but the architecture should allow cloud or hybrid deployment later.

### 17.2 Human-in-the-loop by Default

For regulatory, QA, GMP, or scientific decisions, AI output should be treated as draft until reviewed.

### 17.3 Reproducible Automation

Every workflow run should be traceable, versioned, and reproducible.

### 17.4 Domain-specific, Not Generic

PharmAutomate should focus on pharmaceutical workflows instead of becoming a generic workflow tool.

### 17.5 Modular and Extensible

Every connector, agent, workflow, and report generator should be replaceable and extensible.

### 17.6 Security-aware from the Beginning

Secrets, audit logs, user roles, approvals, and data permissions should be included early, not added late.

---

## 18. References and Architecture Inspiration

PharmAutomate is inspired by modern enterprise automation and agentic workflow patterns, including:

- Microsoft Power Automate: low-code cloud flows, desktop RPA, process mining, and Copilot integration.
- Microsoft Copilot Studio: AI agents and agentic workflows for business processes.
- Azure Logic Apps: scalable workflow orchestration and connector-based integration.
- Azure Functions: event-driven and scheduled serverless execution.
- Microsoft Foundry Agent Service: managed platform for building, deploying, and scaling AI agents.
- Microsoft Dataverse: role-based security and enterprise data governance concepts.
- Azure Well-Architected Framework: reliability, security, cost optimization, operational excellence, and performance efficiency.

Official documentation references:

- https://learn.microsoft.com/en-us/power-automate/
- https://learn.microsoft.com/en-us/power-platform/release-plan/2026wave1/power-automate/
- https://learn.microsoft.com/en-us/azure/logic-apps/
- https://learn.microsoft.com/en-us/azure/azure-functions/
- https://learn.microsoft.com/en-us/azure/foundry/agents/overview
- https://learn.microsoft.com/en-us/power-platform/admin/wp-security-cds
- https://learn.microsoft.com/en-us/azure/well-architected/

---

## 19. Project Status

Current status:

```text
Concept and architecture design
```

Recommended next milestone:

```text
Build MVP v0.1 with YAML workflow runner, Streamlit dashboard, PostgreSQL logging, file scan connector, and one AI document intelligence workflow.
```

Suggested first MVP workflow:

```text
Folder scan → PDF OCR → AI extraction → PostgreSQL save → HTML report → reviewer approval
```

---

## 20. Footer

```text
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
PharmAutomate // PharmApp Ecosystem // © 2009–2026
NGHIEN CUU THUOC // RnD PHARMA PLUS
www.pharmapp.dev // www.nghiencuuthuoc.com
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
```

