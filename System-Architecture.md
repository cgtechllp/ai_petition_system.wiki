# Component (Logical) Architecture

# Component (Logical) Architecture – Explanation

This section explains the **Component (Logical) Architecture** of the **Automated Judicial Petition Response Drafting System**.  
The architecture is divided into five major logical areas.
---

```mermaid
flowchart TB
  %% ========== Subsystems ==========
  subgraph Ingestion_Understanding["Ingestion and Understanding"]
    IN[Document Ingestion Service]
    OCR[OCR Engine]
    PARSER[Layout Parser]
    NER[Entity Extractor]
  end

  subgraph Knowledge_Retrieval["Knowledge and Retrieval"]
    CMS[CMS Connector]
    DEPT[Dept Records Connector]
    LAW[Legal DB Connector]
    VS[Vector Store]
    RAG[RAG Orchestrator]
  end

  subgraph Drafting_Review["Drafting and Review"]
    TPL[Template Library]
    TEngine[Template Engine]
    ArgGen[Argument Suggestion]
    LLMGW[LLM Gateway]
    DraftComp[Draft Composer]
    Editor[Collaborative Editor]
    VC[Version Control]
  end

  subgraph Workflow_Audit["Workflow and Audit"]
    WF[Workflow Orchestrator]
    Deadlines[Deadline Service]
    RBAC[Access Control]
    Audit[Audit Log]
    Vault[Secrets Vault]
  end

  subgraph Integration_Delivery["Integration and Delivery"]
    CMSA[CMS Adapter]
    EFILE[E-Filing Adapter]
    Notify[Notification Service]
  end

  subgraph DataStores["Data Stores"]
    DocDB[Document Store]
    OpsDB[Operational DB]
    PrecDB[Precedent Library]
    LogDB[Logs and Metrics]
  end

  %% ========== Actors ==========
  Lawyer --> IN
  Approver --> Editor

  %% ========== Flows ==========
  IN --> OCR --> PARSER --> NER --> RAG
  RAG --> VS
  RAG --> CMS
  RAG --> DEPT
  RAG --> LAW
  RAG --> ArgGen
  DraftComp --> TEngine --> TPL
  DraftComp --> ArgGen
  DraftComp --> LLMGW
  DraftComp --> VC --> Editor
  VC --> DocDB
  IN --> DocDB
  WF --> Deadlines
  WF --> Notify
  WF --> EFILE
  WF --> CMSA
  WF --> OpsDB
  Audit --> LogDB
---


## 1. Ingestion & Understanding
Responsible for **accepting petitions** and converting them into structured information.

- **Document Ingestion Service** – accepts petitions in PDF, DOCX, or scanned formats.  
- **OCR/ICR Engine** – converts scanned images into machine-readable text.  
- **Layout & Section Parser** – identifies petition structure (sections, parties, prayer, grounds, case numbers, dates).  
- **Entity & Issue Extractor (NLP)** – extracts structured legal entities and key issues from text.  

**Purpose:** Converts an *unstructured petition* into *structured legal data*.

---

## 2. Knowledge & Retrieval
Acts as the **legal brain** of the system by enriching extracted issues with background data.

- **CMS Connector** – fetches related case history from existing Case Management Systems.  
- **Department Records Connector** – retrieves internal departmental data (e.g., employee/service records, land files).  
- **Legal DB/Statutes/Precedents Connector** – searches laws, regulations, judgments, and circulars.  
- **Vector Store / Semantic Index** – stores embeddings of statutes, past responses, judgments for semantic search.  
- **RAG Orchestrator** – performs Retrieval-Augmented Generation (RAG), ranking and supplying context for drafting.  

**Purpose:** Provides **facts + law + precedents** required for building a sound legal response.

---

## 3. Drafting & Review
Handles **generation and collaborative refinement** of the draft petition response.

- **Template Library** – repository of pre-approved, legally compliant templates.  
- **Template Engine** – inserts extracted facts into the chosen template.  
- **Argument Suggestion Service** – proposes legal arguments and counter-affidavits using precedents.  
- **LLM Gateway (Policy/Guardrails)** – ensures AI-generated content follows compliance, privacy, and style rules.  
- **Draft Composer** – generates the **first draft** response combining templates, arguments, and AI suggestions.  
- **Collaborative Editor (Web)** – interface for legal officers to review and modify drafts.  
- **Versioning & Track Changes** – maintains history, highlights AI-generated sections, supports approvals.  

**Purpose:** Produces a **first draft**, supports **lawyer review**, and ensures **traceability**.

---

## 4. Workflow, Audit & Compliance
Ensures that **timelines, security, and audit trails** are properly managed.

- **Workflow Orchestrator** – manages drafting/review/approval steps.  
- **Deadline & Calendar Service** – tracks filing deadlines and court schedules.  
- **Access Control / RBAC** – role-based access for different users (lawyer, approver, admin).  
- **Audit & Provenance Log** – immutable logging of actions, edits, and AI generations.  
- **PII/Secrets Vault + KMS** – secure storage for sensitive information and encryption keys.  

**Purpose:** Guarantees **timeliness, compliance, and accountability**.

---

## 5. Integration & Delivery
Connects with external systems and ensures final filing.

- **CMS Adapter** – integrates with existing Case Management Systems.  
- **E-Filing Adapter** – enables digital submission to court portals.  
- **Notification Service** – sends alerts for deadlines, task assignments, or approvals.  

**Purpose:** Bridges the system with **judicial e-filing platforms and internal case systems**.

---

## Summary
- **Ingestion & Understanding** → Converts unstructured petitions into structured data.  
- **Knowledge & Retrieval** → Supplies relevant laws, facts, and precedents.  
- **Drafting & Review** → Generates and refines the draft with human oversight.  
- **Workflow, Audit & Compliance** → Manages deadlines, access, and audit logs.  
- **Integration & Delivery** → Ensures smooth connection with external systems and court e-filing.  



