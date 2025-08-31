
# 1- Sequence – Petition to First Draft

Following diagram shows the sequence diagram of how we understood the flow. Please correct if possible.

```mermaid
sequenceDiagram
  actor Lawyer
  participant Ingest as Document Ingestion
  participant OCR as OCR/ICR
  participant Parser as Section Parser
  participant NER as NLP Extractor
  participant RAG as RAG Orchestrator
  participant VS as Vector Store
  participant Conn as Data Connectors
  participant TPL as Template Library
  participant TE as Template Engine
  participant LLMGW as LLM Gateway
  participant Draft as Draft Composer
  participant DocDB as Doc Store

  Lawyer ->> Ingest: Upload petition
  Ingest ->> OCR: If scanned
  OCR -->> Ingest: Extracted text
  Ingest ->> Parser: Parse structure
  Parser ->> NER: Extract parties/issues
  NER ->> RAG: Key issues/queries
  RAG ->> VS: Semantic search
  RAG ->> Conn: Fetch facts/laws
  RAG -->> Draft: Relevant context
  Draft ->> TPL: Select template
  Draft ->> TE: Populate template
  Draft ->> LLMGW: Request clause generation
  LLMGW -->> Draft: Suggested arguments
  Draft ->> DocDB: Store Draft v1
  Draft -->> Lawyer: Provide draft link
```

1. Petition goes Ingestion → Processing → Knowledge Retrieval → Draft Generation → Review → Filing.
2. Each stage has automation, but also checkpoints for human review (lawyers/approvers).

