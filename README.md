# 🔐 JOCKY — Cross-Platform Forensic Investigation & Threat Hunting Platform

> **From complex forensic commands to one unified investigation language.**

JOCKY is a **domain-specific forensic investigation language and orchestration platform** designed to simplify computer and network forensic analysis across **Windows and Ubuntu/Linux** environments.

It provides investigators with a unified way to collect evidence, analyze suspicious activity, correlate events, map findings to **MITRE ATT&CK**, visualize attack chains, and generate explainable forensic reports.

---

## 🚨 Problem Statement

Modern endpoint security solutions can restrict proprietary forensic software and custom investigation scripts, making deep system and network analysis difficult.

Traditional forensic investigations often require:

* Multiple tools
* OS-specific commands
* Manual evidence correlation
* Large volumes of logs
* Complex forensic queries
* Time-consuming investigation workflows

The original problem statement proposes creating a new programming language/framework called **JOCKY** for systematic computer and network forensic analysis across Windows and Ubuntu.

---

## 💡 Our Solution

### JOCKY — Next-Generation Forensic Investigation Platform

Instead of relying on numerous OS-specific forensic commands, JOCKY provides a **high-level forensic DSL (Domain-Specific Language)**.

The investigator describes **what needs to be investigated**, and JOCKY translates the investigation into approved forensic collection and analysis operations.

### Core Flow

```text
Investigator
     ↓
Natural Language Query
     ↓
GenAI Investigation Assistant
     ↓
JOCKY DSL
     ↓
Forensic Intermediate Representation
     ↓
Windows / Ubuntu Collectors
     ↓
Evidence Pipeline
     ↓
Rule + ML Analysis
     ↓
Attack Graph
     ↓
MITRE ATT&CK Mapping
     ↓
Explainable Findings
     ↓
Investigation Report
```

---

# ⭐ Key Features

## 1. 🧑‍💻 JOCKY Forensic DSL

Investigators can write simple forensic commands without directly dealing with PowerShell, Bash, WMI, SQL, or other OS-specific technologies.

Example:

```text
CASE "INCIDENT-2026-001"

TARGET endpoint-01

COLLECT:
    processes
    network_connections
    autoruns
    file_events
    users
    authentication_logs

ANALYZE:
    suspicious_processes
    unusual_network_activity
    persistence
    privilege_changes

MAP_TO MITRE ATT&CK

GENERATE REPORT
```

---

## 2. 🌐 Cross-Platform Investigation

The same investigation can be executed across supported operating systems.

### Supported Platforms

* 🪟 Windows
* 🐧 Ubuntu/Linux

The proposed architecture uses OS-specific forensic collectors behind a common JOCKY runtime.

---

## 3. 🔍 Automated Evidence Collection

JOCKY can organize evidence from multiple sources:

* Processes
* Files
* Network connections
* Users
* Authentication logs
* Persistence mechanisms
* System metadata

---

## 4. ⏱️ Evidence Timeline

Investigation events are automatically correlated into a chronological timeline.

Example:

```text
10:02  → User Login
   ↓
10:05  → Suspicious Process
   ↓
10:06  → File Created
   ↓
10:07  → External Network Connection
   ↓
10:08  → Credential Access Indicator
```

This helps investigators understand **what happened and when**.

---

## 5. 🕸️ Attack Graph

JOCKY converts collected evidence into relationships between entities.

```text
User
 │
 ▼
Process
 ├──────────► File
 │
 ├──────────► Network
 │
 └──────────► Child Process
                  │
                  ▼
             External IP
```

Graph analysis helps identify suspicious relationships between users, processes, files, domains and network connections.

---

## 6. 🤖 AI/ML-Based Detection

JOCKY combines rule-based detection with machine learning.

Possible ML techniques include:

* Isolation Forest
* Random Forest
* XGBoost
* Autoencoders
* Graph-based anomaly detection

For the MVP, the proposed solution recommends **Isolation Forest + rule-based detection**.

---

## 7. 🧠 GenAI Investigation Assistant

Investigators can ask questions using natural language.

Example:

```text
Find suspicious processes communicating
with external IPs during the last 24 hours.
```

The assistant can convert the request into a JOCKY investigation plan:

```text
COLLECT processes
COLLECT network_connections

FILTER external_connections

CORRELATE process_network

TIME_RANGE 24h
```

The investigator then reviews and approves the investigation.

The proposed architecture specifically recommends grounding the AI assistant in collected case evidence rather than allowing unsupported conclusions.

---

## 8. 🎯 MITRE ATT&CK Mapping

Observed activities can be mapped to relevant **MITRE ATT&CK techniques**.

This provides investigators with a standardized way to understand and communicate attack behavior.

---

## 9. 📊 Explainable Risk Score

Instead of only showing a numerical threat score, JOCKY provides reasons behind the finding.

Example:

```text
Risk Score: 87/100

Reasons:
✓ Suspicious process chain
✓ Unusual outbound connection
✓ Persistence indicator
✓ Rare executable
✓ Abnormal login pattern
```

This makes AI/ML findings easier for investigators to review.

---

## 10. 🔐 Evidence Integrity

Each evidence package can contain:

```text
SHA-256 Hash
Timestamp
Collector Version
Endpoint ID
Case ID
Digital Signature
```

This helps maintain evidence integrity throughout the investigation process.

---

## 11. 📋 Chain of Custody

JOCKY maintains an investigation trail:

```text
Collected
    ↓
Hashed
    ↓
Uploaded
    ↓
Analyzed
    ↓
Reviewed
    ↓
Exported
```

This allows investigators to track how evidence was handled.

---

## 12. 🖥️ Multi-Endpoint Investigation

A central console can manage investigations across multiple endpoints.

Example:

```text
100 Endpoints

Healthy       86
Suspicious     9
High Risk      5
```

Investigators can select multiple endpoints and execute an approved investigation centrally.

---

## 13. 🌐 Threat Intelligence Integration

JOCKY can enrich investigation data using threat-intelligence information.

Potential indicators include:

* IP addresses
* Domains
* URLs
* File hashes
* Processes
* Files

The proposed architecture identifies **OpenCTI, STIX and TAXII** as integration options.

---

## 14. 📄 Automated Investigation Reports

JOCKY can generate investigation reports containing:

* Incident Summary
* Affected Systems
* Timeline
* Evidence
* Attack Chain
* MITRE Mapping
* Risk Assessment
* Indicators
* Investigation Steps
* Chain of Custody

Possible export formats:

```text
PDF
JSON
CSV
```

---

## 15. 🔄 Investigation Replay

A selected incident can be replayed chronologically.

```text
Initial Event
      ↓
Process Execution
      ↓
Persistence
      ↓
Network Communication
      ↓
Additional Activity
```

This provides a visual representation of how an incident developed.

---

# 🏗️ System Architecture

```text
                  ┌─────────────────────┐
                  │    Investigator     │
                  │         UI          │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │   JOCKY Console     │
                  │ Dashboard + Cases   │
                  └──────────┬──────────┘
                             │
                       HTTPS / API
                             │
             ┌───────────────┴───────────────┐
             ▼                               ▼
     ┌───────────────┐               ┌───────────────┐
     │ Windows Agent │               │ Ubuntu Agent  │
     └───────┬───────┘               └───────┬───────┘
             │                               │
             └───────────────┬───────────────┘
                             ▼
                  ┌─────────────────────┐
                  │   Evidence Pipeline │
                  ├─────────────────────┤
                  │ Processes           │
                  │ Files               │
                  │ Network             │
                  │ Users               │
                  │ Logs                │
                  │ Persistence         │
                  └──────────┬──────────┘
                             ▼
                  ┌─────────────────────┐
                  │ Detection & AI      │
                  ├─────────────────────┤
                  │ Rule Engine         │
                  │ ML Detection        │
                  │ Graph Analysis      │
                  │ MITRE Mapping       │
                  │ LLM Assistant       │
                  └──────────┬──────────┘
                             ▼
                  ┌─────────────────────┐
                  │ Investigation View  │
                  ├─────────────────────┤
                  │ Timeline            │
                  │ Attack Graph         │
                  │ Risk Score           │
                  │ Explainability       │
                  │ Report               │
                  └─────────────────────┘
```

---

# 🛠️ Technology Stack

## Frontend

* Next.js
* TypeScript
* Tailwind CSS
* shadcn/ui
* Recharts
* React Flow
* Leaflet

## Backend

* Python
* FastAPI
* Pydantic
* Celery
* Redis

## JOCKY Compiler

* Python
* ANTLR / Lark
* Forensic Intermediate Representation

## Databases

* PostgreSQL
* Neo4j
* MinIO / S3-compatible object storage

## AI/ML

* Scikit-learn
* Isolation Forest
* Graph Analysis
* LLM
* RAG-based investigation assistant

## Cybersecurity

* MITRE ATT&CK
* STIX 2.1
* TAXII
* OpenCTI

## Deployment

* Docker
* Docker Compose
* AWS / Azure / GCP for future cloud deployment

The proposed technology stack identifies Next.js/TypeScript for the frontend, FastAPI/Python for the backend, PostgreSQL/Neo4j for data storage, and MinIO/S3 for evidence artifacts.

---

# 📁 Project Structure

```text
JOCKY/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── services/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── models/
│   │   ├── services/
│   │   ├── detection/
│   │   ├── jocky/
│   │   └── main.py
│   │
│   ├── requirements.txt
│   └── Dockerfile
│
├── agents/
│   ├── windows/
│   └── ubuntu/
│
├── ml/
│   ├── anomaly_detection/
│   ├── feature_engineering/
│   └── models/
│
├── jocky/
│   ├── lexer/
│   ├── parser/
│   ├── ast/
│   ├── validation/
│   └── ir/
│
├── datasets/
│
├── reports/
│
├── docker-compose.yml
│
└── README.md
```

---

# 🔄 Investigation Workflow

```text
LOGIN
  ↓
Dashboard
  ↓
Select Endpoint
  ↓
Create Investigation
  ↓
Write / Generate JOCKY Query
  ↓
Validate
  ↓
Investigator Approval
  ↓
Collect Evidence
  ↓
Normalize Data
  ↓
AI + Rule Analysis
  ↓
Threat Intelligence Enrichment
  ↓
MITRE Mapping
  ↓
Build Timeline
  ↓
Build Attack Graph
  ↓
Risk + Explanation
  ↓
Investigator Review
  ↓
Generate Report
```

Explicit investigator approval is included before collection actions in the proposed workflow.

---

# 🚀 Getting Started

## 1. Clone Repository

```bash
git clone https://github.com/YOUR-USERNAME/JOCKY.git
cd JOCKY
```

## 2. Start Backend

```bash
cd backend
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### Linux / Ubuntu

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run FastAPI:

```bash
uvicorn app.main:app --reload
```

---

## 3. Start Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open:

```text
http://localhost:3000
```

---

## 4. Docker Deployment

The proposed MVP can run using Docker Compose with services such as:

```text
Frontend
Backend
PostgreSQL
Redis
Neo4j
MinIO
```

Start the services:

```bash
docker compose up --build
```

---

# 🧪 Example Investigation

### Investigator Query

```text
Find suspicious processes and network
connections from the last 24 hours.
```

### Generated JOCKY

```text
COLLECT processes
COLLECT network_connections

ANALYZE:
    process_anomalies
    network_anomalies

CORRELATE:
    processes WITH network_connections

MAP MITRE ATT&CK
```

### Investigation Output

```text
17,842 Events
      ↓
134 Suspicious Events
      ↓
12 Correlated Activities
      ↓
3 High-Confidence Findings
```

The demonstration workflow in the solution uses this type of natural-language-to-JOCKY investigation flow.

---

# 📊 Detection Pipeline

```text
Raw Endpoint Telemetry
          ↓
Feature Engineering
          ↓
Rule-Based Detection
          +
ML Anomaly Detection
          ↓
Graph Correlation
          ↓
MITRE ATT&CK Mapping
          ↓
Risk Scoring
          ↓
Explainable Findings
```

---

# 📦 Dataset Strategy

The proposed solution recommends combining multiple data sources.

### Synthetic Forensic Dataset

Example files:

```text
process_events.csv
network_events.csv
file_events.csv
login_events.csv
endpoint_events.csv
```

Classes:

```text
Normal
Suspicious
Malicious
```

### Public Cybersecurity Data

Potential data categories include:

* Windows event logs
* Network flows
* Malware behavior
* Intrusion detection data
* Endpoint telemetry

Dataset licensing should be verified before incorporating public datasets into a final submission.

---

# 🔐 Security Principles

JOCKY is designed around defensive forensic investigation.

Security controls include:

* TLS communication
* Signed agents
* Role-Based Access Control
* API authentication
* Evidence hashing
* Audit logs
* Least privilege
* Encrypted storage
* Immutable evidence records
* Investigator approval
* Tenant isolation

The architecture explicitly emphasizes authenticated communication, authorization and case-specific permissions.

---

# 🎯 MVP Scope

The recommended initial MVP focuses on **7 core components**:

1. JOCKY DSL
2. Windows + Ubuntu collectors
3. Central Next.js dashboard
4. Evidence timeline
5. Process/network anomaly detection
6. Attack graph + MITRE mapping
7. GenAI investigation assistant

Additional features can then be added:

8. Chain of custody
9. Automated PDF reports
10. Multi-endpoint investigation

This staged approach is specifically recommended in the solution document.

---

# 🔮 Future Scope

Planned expansion includes:

* macOS forensics
* Cloud workload forensics
* Mobile forensics
* IoT/OT forensics
* Automated threat hunting
* Federated threat intelligence
* Advanced AI investigation agents
* National-scale cyber-threat intelligence integration

---

# 🌟 What Makes JOCKY Different?

JOCKY is not intended to be another:

* ❌ Antivirus
* ❌ SIEM
* ❌ EDR

Its central identity is a **domain-specific forensic investigation language and orchestration platform**.

The key concept is:

```text
Natural Language
       ↓
      JOCKY
       ↓
    Evidence
       ↓
  Attack Graph
       ↓
   Explanation
       ↓
 Investigation Report
```

The proposed solution identifies this end-to-end flow as the central innovation of the project.

---

# 📈 Scalability

### Stage 1 — 1–10 Endpoints

```text
Docker Compose
```

### Stage 2 — 10–1,000 Endpoints

```text
Redis
Celery
PostgreSQL Replicas
Object Storage
```

### Stage 3 — 1,000+ Endpoints

```text
Kafka
Kubernetes
Distributed Workers
Elasticsearch / OpenSearch
Neo4j Cluster
```

---

# 👥 Target Users

JOCKY is designed for:

* Digital Forensic Investigators
* SOC Analysts
* Incident Response Teams
* Threat Hunters
* Cybersecurity Researchers
* Security Operations Centers
* Enterprise Security Teams

---

# 📜 License

This project is currently developed as a cybersecurity/forensics prototype.

Add your selected license before public distribution, for example:

```text
MIT License
```

---

# ⚠️ Responsible Use

JOCKY is intended for **authorized defensive security, digital forensics, incident response, threat hunting, and cybersecurity research**.

Only use the platform on systems and networks for which you have explicit authorization.

---

# 👨‍💻 Project

**JOCKY — Cross-Platform Forensic Investigation & Threat Hunting Platform**

### Core Innovation

> **Natural Language → JOCKY → Evidence → Attack Graph → Explanation → Report**

---

## ⭐ Project Highlights

```text
🔐 Cross-Platform Forensics
🧑‍💻 Domain-Specific Forensic Language
🤖 AI/ML Anomaly Detection
🧠 GenAI Investigation Assistant
🕸️ Attack Graph Analysis
🎯 MITRE ATT&CK Mapping
⏱️ Evidence Timeline
🔒 Evidence Integrity
📋 Chain of Custody
🌐 Multi-Endpoint Investigation
📄 Automated Reports
🚀 Scalable Architecture
```

---

**Built for next-generation digital forensic investigation and defensive cybersecurity.**
