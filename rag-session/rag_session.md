# RAG Educational Session — Revenue Protection Chatbot

> **Session Goal**: Understand Retrieval-Augmented Generation (RAG) from fundamentals to production implementation, using our Revenue Protection chatbot as a hands-on case study.

---

## Table of Contents

1. [What is RAG?](#1-what-is-rag)
2. [Why RAG? The Problem it Solves](#2-why-rag-the-problem-it-solves)
3. [RAG vs Fine-Tuning](#3-rag-vs-fine-tuning)
4. [RAG Architecture — Deep Dive](#4-rag-architecture--deep-dive)
5. [RAG Category Taxonomy](#5-rag-category-taxonomy)
6. [Key RAG Concepts](#6-key-rag-concepts)
7. [Our Implementation — RP RAG Chatbot](#7-our-implementation--rp-rag-chatbot)
8. [Code Walkthrough](#8-code-walkthrough)
9. [RAG Evaluation & Quality](#9-rag-evaluation--quality)
10. [Common Failure Modes & Mitigations](#10-common-failure-modes--mitigations)
11. [Best Practices](#11-best-practices)
12. [Interview-Ready Q&A](#12-interview-ready-qa)
13. [Further Reading](#13-further-reading)

---

## 1. What is RAG?

**Retrieval-Augmented Generation (RAG)** is an AI architecture that supercharges Large Language Model (LLM) responses by dynamically fetching relevant, up-to-date information from an external knowledge source at inference time.

Rather than relying purely on the static knowledge baked into model weights during training, a RAG system:
1. **Retrieves** the most relevant documents/data for a given query
2. **Augments** the LLM prompt with that retrieved context
3. **Generates** a grounded, accurate answer based on real data

```
┌──────────────────────────────────────────────────────────────┐
│                     RAG = Retrieve + Augment + Generate      │
│                                                              │
│   User Query ──► Retriever ──► Retrieved Context             │
│                                      │                       │
│                                      ▼                       │
│                              ┌──────────────┐                │
│                              │   LLM Prompt  │               │
│                              │  ┌──────────┐ │               │
│                              │  │ Context  │ │               │
│                              │  │ from DB  │ │               │
│                              │  └──────────┘ │               │
│                              │  ┌──────────┐ │               │
│                              │  │  User    │ │               │
│                              │  │ Question │ │               │
│                              │  └──────────┘ │               │
│                              └──────┬───────┘                │
│                                     ▼                        │
│                              Grounded Answer                 │
└──────────────────────────────────────────────────────────────┘
```

RAG directly tackles the biggest practical LLM pain-points:
- **Hallucination** — LLMs make up facts; RAG grounds answers in real documents
- **Knowledge staleness** — LLMs are frozen at training time; RAG fetches live data
- **Lack of domain depth** — LLMs have broad but shallow knowledge; RAG injects domain-specific expertise

This makes RAG the dominant pattern for production AI applications: enterprise search, Q&A bots, legal/financial assistants, code helpers, and analytics agents.

---

## 2. Why RAG? The Problem it Solves

### The LLM Knowledge Problem

```
┌─────────────────────────────────────────────────────┐
│              LLM Without RAG                        │
│                                                     │
│  User: "What RP algorithms detect tampering?"       │
│                                                     │
│  LLM:  "I don't have specific information about     │
│         your RP system..."                          │
│         ─── OR WORSE ───                            │
│         "RP uses XYZ algorithm..."  (hallucinated)  │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│              LLM With RAG                           │
│                                                     │
│  User: "What RP algorithms detect tampering?"       │
│                                                     │
│  [Retriever finds relevant RP50 algorithm docs]     │
│                                                     │
│  LLM:  "Based on the RP50 documentation, the        │
│         Revenue Protection system uses the RCLQ     │
│         (Register Consumption Consistency with      │
│         Last Quarter) algorithm and Over Current    │
│         detection to identify potential tampering." │
│                                                     │
│         ✓ Grounded  ✓ Accurate  ✓ Cited             │
└─────────────────────────────────────────────────────┘
```

### Key Benefits

| Benefit | Description |
|---------|-------------|
| **Accuracy** | Answers grounded in actual documents, not model guesses |
| **Up-to-date** | Swap/update documents anytime — no retraining needed |
| **Auditable** | Every answer traces back to source documents |
| **Cost-effective** | No expensive fine-tuning or retraining cycles |
| **Domain-specific** | Inject proprietary knowledge the LLM was never trained on |

---

## 3. RAG vs Fine-Tuning

| Aspect | RAG | Fine-Tuning |
|--------|-----|-------------|
| **Knowledge update** | Swap documents instantly | Retrain the model (hours/days) |
| **Cost** | Low (API calls + vector DB) | High (GPU compute for training) |
| **Hallucination risk** | Low (grounded in retrieved docs) | Medium (can still hallucinate) |
| **Domain adaptation** | Add documents to knowledge base | Requires labeled training data |
| **Auditability** | High (source documents cited) | Low (knowledge in opaque weights) |
| **Catastrophic forgetting** | No risk | Model may forget prior knowledge |
| **Setup complexity** | Medium (retrieval pipeline) | High (training pipeline + data) |
| **Best for** | Q&A, search, knowledge bases | Style/tone adaptation, task specialization |

> **Takeaway**: RAG separates *knowledge storage* (the retrieval index) from *reasoning* (the LLM), making it cheaper, updatable in real-time, and auditable via retrieved sources.

---

## 4. RAG Architecture — Deep Dive

A RAG system has two main pipelines:

### 4.1 Ingestion Pipeline (Offline — One-Time)

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│  Documents   │     │  Document    │     │   Text Splitter  │
│  (PDF, CSV,  │────►│  Loader      │────►│   (Chunking)     │
│   DB, etc.)  │     │  (PyPDF,     │     │  chunk_size=1000 │
│              │     │   CSV, SQL)  │     │  overlap=200     │
└──────────────┘     └──────────────┘     └────────┬─────────┘
                                                   │
                                                   ▼
                                          ┌──────────────────┐
                                          │  Embedding Model │
                                          │  (Siemens GPT)   │
                                          │  text → vector   │
                                          └────────┬─────────┘
                                                   │
                                                   ▼
                                          ┌──────────────────┐
                                          │  Vector Database │
                                          │  (ChromaDB)      │
                                          │  Persistent      │
                                          │  storage         │
                                          └──────────────────┘
```

**Step-by-step:**
1. **Load** — Read raw documents (PDFs, CSVs, databases) into text
2. **Chunk** — Split large documents into smaller, semantically coherent pieces
3. **Embed** — Convert each chunk into a numerical vector (embedding) that captures its meaning
4. **Store** — Save vectors + metadata in a vector database for fast similarity search

### 4.2 Query Pipeline (Online — Every Query)

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  User Query  │────►│  Embed Query     │────►│  Similarity      │
│  "What is    │     │  (same model     │     │  Search          │
│   RP arch?"  │     │   as ingestion)  │     │  (top-K nearest) │
└──────────────┘     └──────────────────┘     └────────┬─────────┘
                                                       │
                                              Retrieved chunks
                                                       │
                                                       ▼
                                              ┌──────────────────┐
                                              │  Prompt Assembly │
                                              │  System prompt + │
                                              │  Context chunks +│
                                              │  User question   │
                                              └────────┬─────────┘
                                                       │
                                                       ▼
                                              ┌──────────────────┐
                                              │  LLM Generation  │
                                              │  (Siemens GPT)   │
                                              │  → Answer        │
                                              └──────────────────┘
```

**Step-by-step:**
1. **Embed query** — Convert user question to a vector using the same embedding model
2. **Retrieve** — Find the top-K most similar chunks from the vector database
3. **Augment** — Inject retrieved chunks into the LLM prompt as context
4. **Generate** — LLM reads context + question and produces a grounded answer

---

## 5. RAG Category Taxonomy

RAG approaches split into two high-level families:

```
                            RAG
                ┌───────────┴───────────┐
           Vector RAG              Vector-less RAG
      Dense/semantic retrieval    Sparse/structured retrieval
        ┌─────┴─────┐            ┌─────┬──────┬──────────┐
      Naive      Hybrid       Keyword  Graph  SQL    Reasoning
    Basic top-K  Vector+BM25  BM25/    KG     Text   PageIndex
                 RRF merge    TF-IDF   trav.  to-SQL  tree idx
```

### Comparison Table

| Approach | Retrieval Engine | Best For | Key Tools | Complexity |
|----------|-----------------|----------|-----------|------------|
| **Naive Vector RAG** | Embedding similarity, cosine top-K | General Q&A, chatbots, rapid prototypes | ChromaDB, FAISS | Low |
| **Hybrid RAG** | Vector + BM25, RRF merge | Production systems needing both semantic + keyword | Elasticsearch + VDB | Medium |
| **Keyword RAG (BM25)** | TF-IDF / BM25, no embeddings | Codes, jargon, IDs, citations | Elasticsearch, OpenSearch | Low |
| **Graph RAG (KG-RAG)** | Knowledge graph traversal | Relationships, multi-hop Q&A | Neo4j, Amazon Neptune | High |
| **SQL RAG (Text-to-SQL)** | LLM generates SQL, queries DB | Structured data, analytics | Any SQL DB + LangChain | Medium |
| **Reasoning RAG** | Hierarchical tree index + LLM traversal | Long docs, finance, legal | PageIndex (VectifyAI) | High |

### Detailed Descriptions

**Naive (Vector) RAG** — The foundational pattern. Documents are chunked, embedded, and stored in a vector database. At query time, the question is embedded and top-K nearest chunks are retrieved by cosine similarity. *This is what our RP chatbot implements.*

**Hybrid RAG** — Combines dense vector search with sparse BM25/TF-IDF keyword search, merging results using Reciprocal Rank Fusion (RRF). Captures both semantic meaning and exact keyword matches.

**Keyword RAG (BM25)** — Classical IR algorithms without neural embeddings. Extremely fast, zero compute cost, highly precise for exact-term matching (medical codes, legal citations, part numbers).

**Graph RAG (KG-RAG)** — Stores knowledge as a property graph (nodes = entities, edges = relationships). Uniquely powerful for multi-hop questions requiring chaining facts across entities.

**SQL RAG (Text-to-SQL)** — LLM translates natural-language questions into SQL, executes against a live database. Ideal for analytics Q&A where ground truth lives in structured tables.

**Reasoning RAG (PageIndex)** — Documents indexed as hierarchical tree structures. LLM traverses the tree step-by-step to locate relevant pages. Handles very long documents better than chunk-based methods.

---

## 6. Key RAG Concepts

### 6.1 Embeddings

Embeddings are numerical vector representations of text that capture semantic meaning. Similar texts produce similar vectors.

```
"Revenue Protection detects tampering"  →  [0.12, -0.45, 0.78, ..., 0.33]  (1024 dims)
"RP identifies meter fraud"            →  [0.11, -0.43, 0.76, ..., 0.31]  (similar!)
"The weather is sunny today"           →  [0.89, 0.22, -0.15, ..., -0.67] (different!)
```

**In our project**: We use Siemens GPT's `qwen3-embedding-0.6b` model producing 1024-dimensional vectors.

### 6.2 Chunking

Chunking splits large documents into smaller pieces before embedding. This is critical because:
- Embeddings work better on smaller, semantically coherent text
- LLMs have context window limitations
- Smaller chunks ensure more precise retrieval

```
┌─────────────────────────────────────────┐
│          Original Document (10 pages)   │
│                                         │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐    │
│  │Chunk │ │Chunk │ │Chunk │ │Chunk │    │
│  │  1   │ │  2   │ │  3   │ │  4   │    │
│  │1000ch│ │1000ch│ │1000ch│ │1000ch│    │
│  └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘    │
│     │◄─200──►│◄─200──►│◄─200──►│        │
│            overlap   overlap   overlap  │
└─────────────────────────────────────────┘
```

**Chunking strategies:**

| Strategy | How it works | Best for |
|----------|-------------|----------|
| Fixed-size | Split at fixed token/char count | Simple, general purpose |
| Recursive | Split on `\n\n` → `\n` → `.` → ` ` (hierarchy) | Structured documents |
| Sentence-based | Split at sentence boundaries | Preserving complete thoughts |
| Semantic | Split where embedding similarity drops | Topic-coherent chunks |

**In our project**: `RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)` — splits on paragraph, line, sentence, then word boundaries with 200-char overlap for context continuity.

### 6.3 Vector Databases

Vector databases store embeddings and enable fast similarity search (nearest neighbor lookup).

| Database | Type | Key Feature |
|----------|------|-------------|
| **ChromaDB** | Embedded / Server | Simple API, named collections, persistent |
| **FAISS** | In-memory library | Facebook AI, extremely fast, no server needed |
| **Pinecone** | Cloud-managed | Fully managed, serverless, production-ready |
| **Weaviate** | Self-hosted / Cloud | Hybrid search built-in, GraphQL API |
| **Qdrant** | Self-hosted / Cloud | Filtering, payload storage, gRPC |

**In our project**: ChromaDB with persistent storage and named collections (`rp_guides`, future `rp_faq`, `rp_tickets`).

### 6.4 Reciprocal Rank Fusion (RRF)

RRF is a rank aggregation algorithm that merges ranked lists from multiple retrieval sources without score normalisation:

```
Score(doc) = Σ  1 / (rank_i + k)    where k = 60 (typically)
```

Used in Hybrid RAG to combine vector search rankings with BM25 rankings into a single re-ranked list.

### 6.5 Re-Ranking

Initial retrieval returns top-K candidates quickly but imprecisely. A re-ranker then re-scores each candidate against the query with deeper computation, promoting the most relevant chunks.

```
Query ──► Retriever (fast, top-20) ──► Re-Ranker (precise, top-5) ──► LLM
```

Popular re-rankers: Cohere Rerank, BGE-Reranker, FlashRank.

---

## 7. Our Implementation — RP RAG Chatbot

### 7.1 Project Overview

We built a **Revenue Protection RAG chatbot** using the **Naive Vector RAG** pattern:

| Component | Technology | Details |
|-----------|-----------|---------|
| **LLM** | Siemens GPT (`qwen-3.6-27b`) | Chat completion via OpenAI-compatible API |
| **Embeddings** | Siemens GPT (`qwen3-embedding-0.6b`) | 1024-dimensional vectors |
| **Vector Store** | ChromaDB | Persistent, named collections |
| **Framework** | LangChain | Chain composition, prompt templates |
| **UI** | Streamlit | Web chat interface |
| **Data** | 6 RP PDF documents | Architecture, Workflow, Algorithms, User Guide |

### 7.2 Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                    RP RAG Chatbot Architecture                   │
│                                                                  │
│  ┌────────────────┐          ┌────────────────────┐              │
│  │  Streamlit UI  │          │   CLI (main.py)    │              │
│  │  (app.py)      │          │   REPL interface   │              │
│  └───────┬────────┘          └─────────┬──────────┘              │
│          │                             │                         │
│          └──────────┬──────────────────┘                         │
│                     ▼                                            │
│            ┌────────────────┐                                    │
│            │  rag_chain.py  │  LangChain pipe:                   │
│            │  build_chain() │  retriever | format | prompt | llm │
│            └───┬────────┬───┘                                    │
│                │        │                                        │
│      ┌─────────▼── ┐  ┌──▼──────────────────┐                    │
│      │ retriever   │  │ Siemens GPT Chat    │                    │
│      │ .py         │  │ (siemens_gpt.py)    │                    │
│      │ top-5 merge │  │ qwen-3.6-27b        │                    │
│      └─────┬───────┘  └──────────────────── ┘                    │
│            │                                                     │
│      ┌─────▼─────────────────────────────────┐                   │
│      │          ChromaDB Vector Store        │                   │
│      │  ┌────────────┬──────────┬───────────┐│                   │
│      │  │ rp_guides  │ rp_faq  │ rp_tickets ││                   │
│      │  │ 430 chunks │ (future)│  (future)  ││                   │
│      │  │ 6 PDFs     │         │            ││                   │
│      │  └────────────┴──────────┴───────────┘│                   │
│      └───────────────────────────────────────┘                   │
│                                                                  │
│  ┌─────────────────────────────────────────── ┐                  │
│  │        Ingestion Scripts (offline)         │                  │
│  │  ingest_pdf.py ──► PyPDFLoader             │                  │
│  │       ──► RecursiveCharacterTextSplitter   │                  │
│  │       ──► SiemensGPT Embeddings (1024-dim) │                  │
│  │       ──► ChromaDB "rp_guides"             │                  │
│  │  ingest_faq.py     (stub — future)         │                  │
│  │  ingest_tickets.py (stub — future)         │                  │
│  └─────────────────────────────────────────── ┘                  │
└──────────────────────────────────────────────────────────────────┘
```

### 7.3 Data Flow — End to End

```
INGESTION (one-time):
━━━━━━━━━━━━━━━━━━━━

docs/rp/*.pdf (6 files, 100 pages)
      │
      ▼  PyPDFLoader
100 page-level documents
      │
      ▼  RecursiveCharacterTextSplitter(1000 chars, 200 overlap)
430 chunks (with page + file metadata)
      │
      ▼  Siemens GPT qwen3-embedding-0.6b
430 vectors (1024 dimensions each)
      │
      ▼  ChromaDB
Stored in collection "rp_guides" at chroma_store/


QUERY (every question):
━━━━━━━━━━━━━━━━━━━━━━

User: "What algorithms does RP50 use?"
      │
      ├──► Siemens GPT embed_query() → 1024-dim vector
      │         │
      │         ▼  ChromaDB similarity search
      │    Top 5 most relevant chunks returned
      │         │
      │         ▼  _format_docs()
      │    "[RP_GUIDE]\n<chunk1>\n---\n[RP_GUIDE]\n<chunk2>..."
      │
      └──► Combined into prompt:
              System: "You are an expert RP assistant..."
              Context: {5 retrieved chunks}
              Human: "What algorithms does RP50 use?"
                    │
                    ▼  Siemens GPT qwen-3.6-27b
                    │
                    ▼  StrOutputParser → streamed text
                    │
              "Based on the RP50 documentation, the system uses
               RCLQ (Register Consumption Consistency with Last
               Quarter) and Over Current detection algorithms..."
```

### 7.4 LangChain Chain Pattern

The core of our RAG pipeline is a single LangChain Expression Language (LCEL) chain:

```python
chain = (
    {
        "context": retriever | _format_docs,  # retrieve + format
        "question": RunnablePassthrough()      # pass question through
    }
    | prompt      # ChatPromptTemplate (system + human)
    | llm         # Siemens GPT ChatOpenAI
    | StrOutputParser()  # extract text from LLM response
)

# Usage:
chain.stream("What is RP architecture?")  # streaming
chain.invoke("What is RP architecture?")  # full response
```

This declarative pipe pattern means:
1. `retriever(question)` → 5 document chunks
2. `_format_docs(chunks)` → formatted context string with `[RP_GUIDE]` tags
3. `prompt` merges context + question into a chat message
4. `llm` sends to Siemens GPT and gets response
5. `StrOutputParser` extracts the text content

### 7.5 File Structure

```
rp-chatbot/
├── siemens_gpt.py      ← Siemens GPT wrappers (build_embeddings, build_llm)
├── ingest_pdf.py       ← PDF → chunks → embeddings → ChromaDB
├── retriever.py        ← Multi-collection ChromaDB similarity search
├── rag_chain.py        ← LangChain chain: retriever | prompt | llm
├── app.py              ← Streamlit web UI (chat + streaming)
├── main.py             ← CLI REPL interface
├── pyproject.toml      ← Dependencies
├── .env.example        ← API config template
├── ingest_faq.py       ← [Stub] Future FAQ ingestion
└── ingest_tickets.py   ← [Stub] Future ticket ingestion
```

---

## 8. Code Walkthrough

### 8.1 Siemens GPT Integration (`siemens_gpt.py`)

```python
# Uses langchain-openai with custom base_url pointing to Siemens GPT
def build_embeddings():
    return OpenAIEmbeddings(
        model="qwen3-embedding-0.6b",
        openai_api_key=SIEMENS_GPT_API_KEY,
        openai_api_base="https://api.siemens.com/llm/v1",
    )

def build_llm(temperature=0):
    return ChatOpenAI(
        model="qwen-3.6-27b",
        temperature=temperature,
        openai_api_key=SIEMENS_GPT_API_KEY,
        openai_api_base="https://api.siemens.com/llm/v1",
    )
```

**Key insight**: Siemens GPT exposes an OpenAI-compatible API, so we use `langchain-openai` with a custom `base_url` — no custom HTTP client needed.

### 8.2 Document Ingestion (`ingest_pdf.py`)

```python
# Load all PDFs from docs/rp/
loader = PyPDFLoader(pdf_path)
pages = loader.load()  # → one Document per page

# Chunk into smaller pieces
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,      # max 1000 characters per chunk
    chunk_overlap=200,    # 200 chars shared between adjacent chunks
    separators=["\n\n", "\n", ".", " "],  # split hierarchy
)
chunks = splitter.split_documents(pages)

# Embed and store
Chroma.from_documents(chunks, embeddings, collection_name="rp_guides")
```

### 8.3 Retriever (`retriever.py`)

```python
def build_retriever(k_guides=5):
    guides_store = Chroma(collection_name="rp_guides", ...)
    guides_retriever = guides_store.as_retriever(search_kwargs={"k": 5})

    # Auto-detects and includes FAQ/tickets if they exist
    def retrieve(query):
        results = guides_retriever.invoke(query)
        if faq_retriever:    results += faq_retriever.invoke(query)
        if tickets_retriever: results += tickets_retriever.invoke(query)
        return results

    return RunnableLambda(retrieve)
```

### 8.4 RAG Chain (`rag_chain.py`)

```python
SYSTEM_PROMPT = """You are an expert Revenue Protection assistant...
Use ONLY the context below to answer the user's question.
Context:
{context}"""

chain = (
    {"context": retriever | _format_docs, "question": RunnablePassthrough()}
    | ChatPromptTemplate.from_messages([("system", SYSTEM_PROMPT), ("human", "{question}")])
    | build_llm(temperature=0)
    | StrOutputParser()
)
```

### 8.5 Streamlit UI (`app.py`)

```python
@st.cache_resource          # Cache chain across reruns (don't rebuild every time)
def get_chain():
    return build_chain()

# Streaming response
with st.chat_message("assistant"):
    chain = get_chain()
    response = st.write_stream(chain.stream(question))  # Token-by-token display
```

---

## 9. RAG Evaluation & Quality

### Evaluation Metrics

| Metric | What it Measures | Question it Answers |
|--------|-----------------|-------------------|
| **Context Precision** | Are retrieved chunks relevant? | "Did we fetch the right documents?" |
| **Context Recall** | Are all necessary facts retrieved? | "Did we miss any important documents?" |
| **Faithfulness** | Does the answer only use retrieved context? | "Is the LLM hallucinating beyond the context?" |
| **Answer Relevance** | Does the answer address the query? | "Is the response actually helpful?" |

### Retrieval-Level Metrics

| Metric | Description |
|--------|-------------|
| **Hit@K** | Is the correct document in the top-K results? |
| **MRR** (Mean Reciprocal Rank) | How high is the correct document ranked? |
| **NDCG** (Normalized Discounted Cumulative Gain) | Quality of the full ranked list |

Frameworks like **RAGAS** automate these using LLM-as-judge evaluation.

---

## 10. Common Failure Modes & Mitigations

| # | Failure Mode | Symptom | Mitigation |
|---|-------------|---------|------------|
| 1 | **Retrieval failure** | Wrong/irrelevant chunks retrieved | Hybrid RAG + re-ranking + query rewriting |
| 2 | **Context overflow** | Too many chunks exceed LLM limits | Tighter top-K + re-ranking |
| 3 | **Hallucination despite retrieval** | LLM ignores context, makes up facts | Faithfulness-focused prompting + citation checks |
| 4 | **Stale index** | Outdated documents in vector store | Incremental indexing pipelines, re-ingestion |
| 5 | **Prompt injection** | Malicious content in retrieved docs | Input sanitisation and guardrails |
| 6 | **Chunk boundary issues** | Relevant info split across chunks | Increase overlap, use semantic chunking |
| 7 | **Embedding mismatch** | Different models for ingest vs query | Always use the same embedding model |

---

## 11. Best Practices

### Chunking
- Experiment with `chunk_size` and `chunk_overlap` for your specific documents
- Use `RecursiveCharacterTextSplitter` to respect document structure
- Consider semantic chunking for topic-coherent chunks

### Retrieval
- Start with Naive RAG, add complexity only when needed
- Use metadata filtering to narrow search scope
- Consider re-ranking for higher precision

### Prompting
- Be explicit: "Use ONLY the context below"
- Tag sources: `[RP_GUIDE]`, `[FAQ]`, `[TICKET]` for clarity
- Instruct the LLM to say "I don't know" when context is insufficient

### Production
- Monitor retrieval quality with evaluation metrics
- Implement incremental indexing for document updates
- Use persistent vector stores (not in-memory)
- Cache embedding computations where possible

---

## 12. Q&A

### Q1: What is RAG and why is it preferred over fine-tuning?
RAG augments LLM responses by retrieving external knowledge at inference time, so the model always has access to current, domain-specific information without retraining. Fine-tuning bakes knowledge into weights — expensive, slow to update, and prone to catastrophic forgetting. RAG separates knowledge storage from reasoning, making it cheaper, updatable in real-time, and auditable.

### Q2: Explain the difference between Naive RAG and Hybrid RAG.
Naive RAG uses only dense vector search (embedding similarity). Hybrid RAG combines dense vector search with sparse BM25 keyword search, merging results via RRF. Hybrid outperforms Naive on queries with specific terms, product codes, or named entities that vector search can miss.

### Q3: What is chunking and why does chunk size matter?
Chunking splits documents into smaller pieces before embedding. Too small = chunks lack context. Too large = diluted relevance and exceeded context windows. Common strategies: fixed-size, recursive, sentence-based, semantic. Best size depends on document structure and embedding model.

### Q4: What is Reciprocal Rank Fusion (RRF)?
RRF merges ranked lists from multiple retrieval sources: `Score(doc) = Σ 1/(rank + k)`. Used in Hybrid RAG to combine vector + BM25 rankings without score normalisation. Consistently outperforms individual retrievers.

### Q5: Vector RAG vs Graph RAG?
Vector RAG retrieves semantically similar text chunks — fast and general but treats chunks independently. Graph RAG uses knowledge graph traversal for multi-hop reasoning across entity relationships. Graph RAG excels at complex relational queries impossible to answer from isolated chunks.

### Q6: How does SQL RAG work?
LLM translates natural-language query into SQL, executes against a live database, feeds results back to LLM for answer generation. Limitations: schema complexity, dialect differences, ambiguous columns, risk of incorrect queries.

### Q7: What evaluation metrics assess RAG quality?
Context Precision (relevant chunks?), Context Recall (all necessary facts?), Faithfulness (no hallucination?), Answer Relevance (addresses query?). Retrieval metrics: MRR, NDCG, Hit@K. RAGAS framework automates these.

### Q8: What is the role of re-ranking?
Initial retrieval returns top-K candidates quickly but imprecisely. A re-ranker (cross-encoder or LLM-as-judge) re-scores candidates with deeper computation, promoting the most relevant chunks. Dramatically improves faithfulness.

### Q9: Semantic chunking vs fixed-size chunking?
Semantic chunking splits at natural semantic boundaries (where embedding similarity between consecutive sentences drops), producing coherent, self-contained chunks. Fixed-size splits at arbitrary positions, potentially splitting sentences or mixing topics.

### Q10: Main RAG failure modes?
(1) Wrong chunks retrieved → Hybrid RAG + re-ranking. (2) Context overflow → tighter top-K. (3) Hallucination despite context → faithfulness prompting. (4) Stale index → incremental indexing. (5) Prompt injection via retrieved content → sanitisation + guardrails.

---

## 13. Further Reading

- **LangChain Documentation**: https://python.langchain.com/docs/
- **ChromaDB Documentation**: https://docs.trychroma.com/
- **RAGAS (RAG Evaluation)**: https://docs.ragas.io/
- **RAG Guide PDF**: See `rag-session/RAG_Guide_Complete.pdf` for the complete reference
- **Project Spec**: See `rp-chatbot/Prompt.md` for full requirements
- **Implementation Log**: See `rp-chatbot/Context.md` for decisions and changes

---

> *Session prepared for the Revenue Protection team — based on RAG_Guide_Complete.pdf and the RP RAG Chatbot implementation.*
