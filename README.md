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
