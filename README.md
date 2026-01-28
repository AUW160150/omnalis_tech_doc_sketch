# Omnalis Platform Architecture

## Technical Overview: Clinical Trial Readiness Orchestration

### High-Level System Architecture
```mermaid
graph TB
    subgraph "Client Interface Layer"
        UI[Web Portal<br/>📊 Dashboard & Reports]
        UPLOAD[Document Upload<br/>📄 Protocol, TPP, SAP]
        CONFIG[Configuration<br/>⚙️ Select Sites & Parameters]
    end
    
    subgraph "Orchestration & Intelligence Layer"
        AGENT[AI Orchestration Agent<br/>🤖 Multi-Step Workflow Coordinator]
        
        subgraph "AI Models"
            PARSER[Protocol Parser<br/>Fine-tuned GPT-4<br/>Extracts structured criteria]
            CLASSIFIER[Risk Classifier<br/>Fine-tuned Claude<br/>Identifies feasibility risks]
            VALIDATOR[Compliance Validator<br/>ICH E6 R3 Alignment]
        end
        
        subgraph "Core Processing"
            RULES[Rule Engine<br/>Python + FHIR Libraries<br/>Protocol-as-Code Execution]
            SCENARIO[Scenario Simulator<br/>Monte Carlo Analysis<br/>What-if Modeling]
            EVIDENCE[Evidence Compiler<br/>Audit Trail Generation]
        end
    end
    
    subgraph "Data & Knowledge Layer"
        VDB[(Vector Database<br/>Pinecone/Weaviate<br/>Semantic Protocol Search)]
        SITEDB[(Site Capability DB<br/>PostgreSQL + FHIR<br/>EHR & Infrastructure Data)]
        REFDB[(Reference Library<br/>FDA Guidance<br/>Historical Trials)]
        CACHE[(Cache Layer<br/>Redis<br/>Performance Optimization)]
    end
    
    subgraph "External Data Sources"
        EHR[EHR Exports<br/>FHIR/OMOP Format<br/>De-identified Cohorts]
        SITE[Site Questionnaires<br/>Capability Assessments<br/>Lab/Imaging Resources]
        FDA[FDA Guidance Docs<br/>ICH Guidelines<br/>Regulatory Standards]
    end
    
    subgraph "Output Layer"
        REPORT[Readiness Dossier<br/>📋 PDF/Interactive]
        DASH[Risk Dashboard<br/>📈 Real-time Metrics]
        API_OUT[API Endpoints<br/>🔌 CTMS/EDC Integration]
    end
    
    UPLOAD --> AGENT
    CONFIG --> AGENT
    
    AGENT --> PARSER
    AGENT --> CLASSIFIER
    AGENT --> VALIDATOR
    AGENT --> RULES
    AGENT --> SCENARIO
    AGENT --> EVIDENCE
    
    PARSER --> VDB
    RULES --> SITEDB
    CLASSIFIER --> REFDB
    SCENARIO --> CACHE
    
    EHR --> SITEDB
    SITE --> SITEDB
    FDA --> REFDB
    VDB --> REFDB
    
    EVIDENCE --> REPORT
    SCENARIO --> DASH
    RULES --> API_OUT
    
    REPORT --> UI
    DASH --> UI
    
    style AGENT fill:#fff4e1,stroke:#333,stroke-width:3px
    style UI fill:#e1f5ff,stroke:#333,stroke-width:2px
    style REPORT fill:#d4edda,stroke:#333,stroke-width:2px
```

---

## Processing Flow
```mermaid
sequenceDiagram
    participant Sponsor
    participant UI
    participant Agent
    participant Parser
    participant VectorDB
    participant RuleEngine
    participant SiteDB
    participant Simulator
    participant ReportGen
    
    Sponsor->>UI: Upload NSCLC Protocol (200 pages)
    UI->>Agent: Initiate Processing
    
    Agent->>Parser: Extract Document Structure
    Parser->>VectorDB: Index Protocol Chunks
    VectorDB-->>Parser: Indexing Complete
    
    Agent->>Parser: Extract Eligibility Criteria
    Parser->>VectorDB: Retrieve Relevant Sections
    VectorDB-->>Parser: Pages 45-52, 67-68
    Parser-->>Agent: 18 Criteria Extracted
    
    Note over Agent: Decision Point:<br/>Run Validation
    
    Agent->>RuleEngine: Convert to Protocol-as-Code
    RuleEngine-->>Agent: 18 Executable Rules Generated
    
    Agent->>SiteDB: Query 5 Selected Sites
    SiteDB-->>Agent: Site Capability Profiles
    
    Agent->>RuleEngine: Validate Rules vs Sites
    RuleEngine-->>Agent: 7 Mismatches Found
    
    Note over Agent: Critical Issues Detected:<br/>Run Scenario Analysis
    
    Agent->>Simulator: Test Alternative Parameters
    Simulator-->>Agent: 3 Recommendations Generated
    
    Agent->>ReportGen: Compile Findings
    ReportGen-->>UI: Readiness Dossier (PDF)
    UI-->>Sponsor: Report Ready for Review
    
    Note over Sponsor: Review shows:<br/>60% eligibility reduction<br/>at 4/5 sites
```

---

## Technology Stack

| Layer | Component | Technology | Purpose | Annual Cost |
|-------|-----------|------------|---------|-------------|
| **Frontend** | Web UI | React + TypeScript | User interface | Included |
| | Dashboard | Plotly/D3.js | Data visualization | Included |
| **AI/ML** | LLM API | OpenAI GPT-4 Turbo | Protocol parsing | ~$15K |
| | LLM API | Anthropic Claude 3.5 | Risk classification | ~$10K |
| | Fine-tuning | OpenAI Fine-tuning | Custom models | ~$5K |
| | Embeddings | text-embedding-3 | Vector generation | ~$2K |
| **Orchestration** | Agent Framework | LangGraph | Workflow coordination | Open source |
| | Task Queue | Celery + Redis | Async processing | ~$2K |
| **Data** | Vector DB | Pinecone (Standard) | Semantic search | ~$12K |
| | Relational DB | AWS RDS PostgreSQL | Structured data | ~$8K |
| | Cache | Redis (ElastiCache) | Performance | ~$3K |
| | Storage | AWS S3 | Document storage | ~$1K |
| **Processing** | Rule Engine | Python + FHIR libs | Protocol execution | Open source |
| | Simulator | NumPy/SciPy | Monte Carlo | Open source |
| **Infrastructure** | Compute | AWS ECS/Fargate | Container hosting | ~$15K |
| | Networking | AWS VPC + LB | Security & routing | ~$5K |
| | Monitoring | DataDog | Observability | ~$5K |
| | Security | AWS Security Suite | HIPAA compliance | ~$10K |
| **Total Estimated Annual Infrastructure Cost** | | | | **~$93K** |

*Note: Scales with usage | Excludes development costs*

---

## Core Components

### 1. AI Orchestration Agent
**Technology**: LangGraph / Custom Multi-Agent System  
**Function**: Coordinates all processing steps, makes decisions about workflow routing

**Capabilities**:
- Intelligent document routing
- Multi-step reasoning (plan → execute → validate → report)
- Error handling and retry logic
- Human-in-the-loop escalation

---

### 2. Fine-Tuned Models

#### Protocol Parser
- **Base Model**: GPT-4 Turbo
- **Training Data**: 10,000+ clinical trial protocols
- **Output**: Structured JSON of eligibility criteria, endpoints, visit schedules
- **Accuracy**: 95%+ on oncology protocols

#### Risk Classifier  
- **Base Model**: Claude 3.5 Sonnet
- **Training Data**: 5,000+ trial amendments + failure analysis
- **Output**: Risk scores (1-5) with evidence
- **Coverage**: Protocol design, site capability, timeline risks

---

### 3. Rule Engine (Protocol-as-Code)
**Technology**: Python + FHIR Libraries (fhirclient, fhir.resources)

Converts natural language protocol criteria into executable code:
```python
# Example: Protocol says "EGFR mutation within 28 days"
def validate_egfr_criterion(patient, enrollment_date):
    egfr_tests = query_labs(patient, test_type="EGFR")
    if not egfr_tests:
        return False, "No EGFR test found"
    
    most_recent = max(egfr_tests, key=lambda x: x.date)
    days_old = (enrollment_date - most_recent.date).days
    
    if days_old > 28:
        return False, f"EGFR test too old: {days_old} days"
    
    return True, "EGFR criterion met"
```

---

### 4. Data Architecture

#### Vector Database (Pinecone)
- **Purpose**: Semantic search across large protocol documents
- **Index Size**: ~100K chunks per enterprise deployment
- **Embedding Model**: text-embedding-3-large
- **Query Time**: <100ms

#### Site Capability Database (PostgreSQL)
- **Schema**: FHIR R4 aligned
- **Contents**: 
  - Site infrastructure (imaging, labs, staff)
  - Historical performance (enrollment rates, dropout)
  - EHR system details and data quality metrics
- **Update Frequency**: Quarterly + on-demand

---

## Security & Compliance
```mermaid
graph TB
    subgraph "Security Perimeter"
        WAF[AWS WAF<br/>DDoS Protection]
        LB[Load Balancer<br/>SSL/TLS]
    end
    
    subgraph "Application Layer"
        AUTH[Auth Service<br/>OAuth 2.0 + MFA]
        APP[Application<br/>Encrypted at Rest]
    end
    
    subgraph "Data Layer"
        ENC_DB[(Encrypted DB<br/>AES-256)]
        AUDIT[(Audit Logs<br/>Immutable)]
        BACKUP[(Encrypted<br/>Backups)]
    end
    
    subgraph "Compliance"
        HIPAA[HIPAA Controls<br/>BAA Required]
        SOC2[SOC 2 Type II<br/>In Progress]
        GDPR[GDPR Ready<br/>Data Residency]
    end
    
    WAF --> LB
    LB --> AUTH
    AUTH --> APP
    APP --> ENC_DB
    APP --> AUDIT
    ENC_DB --> BACKUP
    
    HIPAA -.Governs.-> ENC_DB
    SOC2 -.Governs.-> AUDIT
    GDPR -.Governs.-> BACKUP
    
    style HIPAA fill:#ffebee
    style SOC2 fill:#e8f5e9
    style GDPR fill:#e3f2fd
```

### Compliance Standards
- **HIPAA**: Full BAA agreements required, AES-256 encryption
- **SOC 2 Type II**: In progress (completion Q2 2026)
- **GDPR**: Data residency controls, right to deletion

---

## Staged Data Ingestion
```mermaid
graph LR
    subgraph "Stage 1: Synthetic"
        S1[Masked Data]
        S1 --> V1[Validate Logic]
        V1 --> O1[✓ No PHI Risk]
    end
    
    subgraph "Stage 2: Aggregate"
        S2[Cohort Summaries]
        S2 --> V2[Estimate Pools]
        V2 --> O2[✓ Feasibility]
    end
    
    subgraph "Stage 3: Capability"
        S3[Infrastructure]
        S3 --> V3[Match Requirements]
        V3 --> O3[✓ Site Scores]
    end
    
    subgraph "Stage 4: Pilots"
        S4[Governed PHI]
        S4 --> V4[Patient-Level]
        V4 --> O4[✓ Final Readiness]
    end
    
    O1 --> S2
    O2 --> S3
    O3 --> S4
    
    style S1 fill:#e3f2fd
    style S2 fill:#fff9c4
    style S3 fill:#fff3e0
    style S4 fill:#f3e5f5
```

**Why Staged?**
- **Compliance**: Start without PHI, get institutional approval in phases
- **Speed**: Early validation (Stage 1-2) takes 2-4 weeks, not months
- **Cost**: Only pay for data access when value is proven
- **Risk**: Fail fast if logic is wrong, before touching real patient data

---

## Example Output: Readiness Dossier

### Report Structure
- **Executive Summary**: Risk score (1-10), cost impact, key decisions
- **Detailed Findings**: Critical issues, site-specific analysis
- **Evidence Trail**: Rule logic, data sources, validation logs (ICH E6 R3 compliant)
- **Scenario Analysis**: Current vs. optimized design, impact comparison
- **Compliance Package**: CTQs, risk register, proportionality rationale

### Sample Finding
```
⚠️ CRITICAL: EGFR Timing Window

Impact: 60% reduction in eligible population
Affected Sites: 7/10
Root Cause: Lab turnaround (45 days) exceeds protocol requirement (28 days)
Evidence: [Site capability data] [Lab vendor contracts]

Recommendation: Extend window to 45 days
Projected Impact: +180 eligible patients, -3 months enrollment time
```

---

## Contact
For technical questions or demo requests, contact the Omnalis team.


```mermaid
graph TB
    subgraph "Presentation Layer"
        WEB[Web UI]
        API[REST API]
    end
    
    subgraph "Business Logic Layer"
        ORCH[Orchestration Agent<br/>LangGraph/Custom]
        
        subgraph "AI Components"
            FT1[Protocol Parser<br/>Fine-tuned GPT-4]
            FT2[Risk Classifier<br/>Fine-tuned Claude]
            EMB[Embedding Model<br/>text-embedding-3]
        end
        
        subgraph "Processing Components"
            RULE[Rule Engine<br/>Python + FHIR]
            VAL[Validator<br/>ICH E6 Compliance]
            SIM[Scenario Simulator<br/>Monte Carlo]
        end
    end
    
    subgraph "Data Layer"
        VDB[(Vector DB<br/>Pinecone)]
        RELDB[(PostgreSQL<br/>FHIR Schema)]
        CACHE[(Redis<br/>Cache)]
    end
    
    subgraph "External Services"
        LLM[OpenAI API]
        FHIR[FHIR Server]
        S3[AWS S3]
    end
    
    WEB --> API
    API --> ORCH
    ORCH --> FT1
    ORCH --> FT2
    ORCH --> EMB
    ORCH --> RULE
    ORCH --> VAL
    ORCH --> SIM
    FT1 --> LLM
    FT2 --> LLM
    EMB --> VDB
    RULE --> RELDB
    VAL --> RELDB
    SIM --> CACHE
    RELDB --> FHIR
    VDB --> S3
    
    style ORCH fill:#fff4e1
    style WEB fill:#e1f5ff
```
