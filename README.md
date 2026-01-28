# omnalis_tech_doc_sketch
Draft
graph TB
    A[User Interface<br/>Upload Protocol & Select Sites] --> B[Orchestration Layer<br/>Agentic AI System]
    
    B --> C[Fine-tuned Models<br/>Extract & Classify]
    B --> D[Vector Database<br/>Semantic Search]
    B --> E[Rule Engine<br/>Validate Logic]
    B --> F[Site Data Store<br/>Query Capabilities]
    B --> G[Report Generator<br/>Compile Findings]
    
    C --> H[Data Layer]
    D --> H
    E --> H
    F --> H
    G --> H
    
    H --> I[Protocol PDFs]
    H --> J[EHR Exports]
    H --> K[Site Profiles]
    H --> L[FDA Guidance]
    H --> M[Lab Catalogs]
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style H fill:#f0f0f0
```

---

## **VERSION 7: Data Flow Diagram (Shows What Moves Where)**
```
PHASE 1: INGESTION
==================
Protocol.pdf  ──┐
TPP.docx      ──┼──→  Document Parser  ──→  Vector DB
SAP.docx      ──┘                             (Indexed chunks)


PHASE 2: EXTRACTION
===================
Vector DB  ──→  Retrieval  ──→  Fine-tuned Model  ──→  Structured Rules
                                                         {criteria: [...]}


PHASE 3: VALIDATION  
====================
Structured Rules  ──┐
                    ├──→  Rule Engine  ──→  Validation Results
Site Data       ────┘                        {pass/fail + evidence}


PHASE 4: ANALYSIS
=================
Validation Results  ──→  Agent Reasoner  ──→  Gap Analysis
                                               Risk Scoring
                                               Recommendations


PHASE 5: REPORTING
==================
All Results  ──→  Report Generator  ──→  Readiness Dossier.pdf
                                         (Evidence + Recommendations)
```

---

## **BONUS: Component Detail Table**
```
┌───────────────┬──────────────────────┬─────────────────────────┐
│  Component    │  Technology          │  Purpose                │
├───────────────┼──────────────────────┼─────────────────────────┤
│ Fine-tuned    │ GPT-4 + LoRA on      │ Extract eligibility     │
│ Models        │ 10K protocols        │ criteria, classify risks│
├───────────────┼──────────────────────┼─────────────────────────┤
│ Vector DB     │ Pinecone / Weaviate  │ Semantic search across  │
│               │                      │ large documents         │
├───────────────┼──────────────────────┼─────────────────────────┤
│ Rule Engine   │ Python + FHIR libs   │ Execute protocol-as-code│
│               │                      │ against real data       │
├───────────────┼──────────────────────┼─────────────────────────┤
│ Site Data     │ PostgreSQL + FHIR    │ Store site capabilities │
│ Store         │ schema               │ and EHR summaries       │
├───────────────┼──────────────────────┼─────────────────────────┤
│ Orchestrator  │ LangGraph / Custom   │ Multi-step workflow     │
│               │ agent framework      │ coordination            │
├───────────────┼──────────────────────┼─────────────────────────┤
│ Report Gen    │ Python + docx/PDF    │ Generate audit-ready    │
│               │ libraries            │ reports                 │
└───────────────┴──────────────────────┴─────────────────────────┘
