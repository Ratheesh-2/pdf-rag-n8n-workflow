# PDF RAG System — n8n Workflow

A fully automated **Retrieval-Augmented Generation (RAG)** pipeline built with n8n. Upload any PDF from Google Drive, embed it into a Qdrant vector store, and chat with it in real time using GPT-4.1-mini.

---

## What It Does

This workflow has two independent pipelines that work together:

**Pipeline 1 — PDF Ingestion**
Triggered manually → downloads a PDF from Google Drive → extracts text → chunks and embeds it using OpenAI → stores vectors in Qdrant.

**Pipeline 2 — Chat / Q&A**
Triggered by a chat message → embeds the user query → retrieves the top 4 most relevant chunks from Qdrant → passes them + the question to GPT-4.1-mini → returns a grounded answer.

---

## Architecture

```
INGESTION PIPELINE
==================
[Manual Trigger]
      │
      ▼
[HTTP Request] ──── GET PDF from Google Drive (uc?export=download)
      │
      ▼
[Extract from File] ──── Extract From PDF (binary → raw text)
      │
      ▼
[Qdrant Vector Store] ──── Insert Documents into "pdf_knowledge_base"
      ├── [Default Data Loader] ── Type: JSON | Mode: Load All | Splitting: Simple
      └── [Embeddings OpenAI] ──── text-embedding-3-small | Batch size: 200


Q&A PIPELINE
============
[When Chat Message Received]
      │
      ▼
[Question and Answer Chain] ──── Prompt: {{ $json.chatInput }}
      ├── [OpenAI Chat Model] ────── gpt-4.1-mini
      └── [Vector Store Retriever] ── Limit: top 4 chunks
              └── [Qdrant Vector Store2] ── Retrieve from "pdf_knowledge_base"
                        └── [Embeddings OpenAI2] ── text-embedding-3-small
```

---

## Tech Stack

| Component | Tool / Model |
|---|---|
| Workflow Automation | n8n |
| Vector Database | Qdrant |
| Embedding Model | OpenAI `text-embedding-3-small` |
| LLM | OpenAI `gpt-4.1-mini` |
| PDF Source | Google Drive (public download link) |
| Document Loader | n8n Default Data Loader |

---

## Node Breakdown

| # | Node | Role |
|---|---|---|
| 1 | When clicking 'Execute Workflow' | Manual trigger to start ingestion |
| 2 | HTTP Request | Downloads PDF from Google Drive via GET |
| 3 | Extract from File | Extracts raw text from PDF binary |
| 4 | Qdrant Vector Store | Inserts embedded chunks into Qdrant collection |
| 5 | Embeddings OpenAI | Generates embeddings for ingestion (text-embedding-3-small) |
| 6 | Default Data Loader | Loads and chunks the document (Simple splitting) |
| 7 | When Chat Message Received | Chat trigger for Q&A pipeline |
| 8 | Question and Answer Chain | Orchestrates retrieval + LLM response |
| 9 | OpenAI Chat Model1 | Generates answers using gpt-4.1-mini |
| 10 | Vector Store Retriever1 | Retrieves top 4 relevant chunks from Qdrant |
| 11 | Qdrant Vector Store2 | Reads from "pdf_knowledge_base" for retrieval |
| 12 | Embeddings OpenAI2 | Embeds user query at retrieval time (text-embedding-3-small) |

---

## Prerequisites

- n8n (self-hosted or cloud)
- Qdrant instance (local via Docker or Qdrant Cloud)
- OpenAI API key
- A PDF file hosted on Google Drive (with public "anyone with link" access)

---

## Setup & Usage

### 1. Import the workflow
- In n8n, go to **Workflows → Import from file**
- Select `PDF RAG System - Complete.json`

### 2. Configure credentials
- **OpenAI**: Add your OpenAI API key as `OpenAI account 2`
- **Qdrant**: Add your Qdrant host + API key as `QdrantApi account`

### 3. Set your PDF source
- Open the **HTTP Request** node
- Replace the URL with your own Google Drive PDF link:
  ```
  https://drive.google.com/uc?export=download&id=YOUR_FILE_ID
  ```

### 4. Run ingestion
- Click **Execute Workflow** to ingest the PDF into Qdrant

### 5. Chat with your PDF
- Click **Open Chat** at the bottom of the canvas
- Ask any question about the document

---

## Qdrant Setup (Docker — local)

```bash
docker run -p 6333:6333 qdrant/qdrant
```

The collection `pdf_knowledge_base` will be created automatically on first insert.

---

## Project Structure

```
pdf-rag-n8n-workflow/
└── PDF RAG System - Complete.json   # Full n8n workflow export
└── README.md
```

## How to Test / Verify It Works

Follow these steps to confirm both pipelines are working correctly after setup.

### Step 1 — Verify Qdrant is Running

Open your browser and go to:
```
http://localhost:6333/dashboard
```
You should see the Qdrant dashboard. If it loads, Qdrant is up.

Alternatively, check via terminal:
```bash
curl http://localhost:6333/healthz
```
Expected response: `{"title":"qdrant - vector search engine","version":"..."}`

---

### Step 2 — Run the Ingestion Pipeline

1. Open n8n and go to the **PDF RAG System - Complete** workflow
2. Click **Execute Workflow** (top right or bottom bar)
3. Watch each node turn **green** one by one — that means it succeeded
4. If any node turns **red**, click it to see the error log

**What success looks like:**
- HTTP Request node → returns binary PDF data
- Extract from File → returns extracted text
- Qdrant Vector Store → shows `X items inserted` in the output panel

---

### Step 3 — Verify Vectors Were Stored in Qdrant

After running ingestion, check the collection was created:
```bash
curl http://localhost:6333/collections/pdf_knowledge_base
```

You should see a response like:
```json
{
  "result": {
    "status": "green",
    "vectors_count": 150
  }
}
```
`vectors_count` will be greater than 0 if the PDF was embedded successfully.

---

### Step 4 — Test the Chat / Q&A Pipeline

1. Click **Open Chat** at the bottom of the n8n canvas
2. Type a question related to the PDF content, for example:
   - `"What is this document about?"`
   - `"Summarize the key points"`
   - `"What does section 2 say?"`
3. Press Enter and wait for the response

**What success looks like:**
- The response is specific to your PDF content (not a generic answer)
- The answer references actual information from the document
- Response arrives within a few seconds

---

### Step 5 — Quick Smoke Test Checklist

| Check | Expected Result |
|---|---|
| Qdrant dashboard loads at `localhost:6333` | ✅ Dashboard visible |
| All ingestion nodes turn green | ✅ No red nodes |
| `vectors_count > 0` in Qdrant collection | ✅ Vectors stored |
| Chat returns PDF-specific answer | ✅ Grounded response |
| Chat does NOT hallucinate off-topic info | ✅ Stays within document context |

---

### Common Issues

| Problem | Fix |
|---|---|
| HTTP Request fails | Check the Google Drive link is public (Anyone with link) |
| Qdrant node fails | Make sure Qdrant is running on port 6333 |
| No vectors stored | Check OpenAI API key is valid and has credits |
| Chat gives generic answers | Re-run ingestion — vectors may not have been inserted |
| n8n workflow not activating | Toggle the workflow to **Active** in the top bar |

---

---

## Built By

**Ratheesh** — student building AI/ML projects.  
Connect on [LinkedIn](https://www.linkedin.com/in/ratheesh7/) | [GitHub](https://github.com/Ratheesh-2)
