# Construction AI Assistant - Mini Rag

## Problem Statement
Construction customers often struggle to find **clear, reliable answers** hidden across policies, FAQs, and brochures.  
This project builds a **Mini RAG system** that ensures every answer is **traceable back to official documents**.

---

## Solution Approach
The assistant follows a simple but reliable pipeline:

1. **Read Internal Documents**
   - Policies, FAQs, and specs are broken into understandable sections.
   - Each section is treated as a source of truth.

2. **Semantic Understanding**
   - User questions are converted into embeddings.
   - Relevant document sections are retrieved using semantic similarity.

3. **Explainable Answers**
   - Retrieved sections are shown to the user.
   - Final answers are generated only from those sections.

---

## Why This Design?
- Prevents hallucinations.
- Builds user trust.
- Easy to audit and explain to non-technical stakeholders.

---

## Models Used
- **Embeddings:** Sentence Transformers (MiniLM)
- **Vector Search:** FAISS (local)
- **LLM:** FLAN-T5 (local, CPU)

These choices ensure the system runs **offline, cheaply, and reliably**.

---

## Transparency Example
**User Question:** How are payments protected during construction?

**System Shows:**
- Escrow-based payment model
- Stage verification by project manager

**Final Answer:**
Payments are held in escrow and released only after stage verification.

---

## Environment Configuration

This project uses a `.env` file for configurable runtime parameters such as:
- Embedding model selection
- LLM model selection
- Retrieval depth (TOP_K)
- Generation limits
- Strict grounding mode


### Example `.env` (template only)

Create a `.env` file in the project root with the following structure:

```env
EMBEDDING_MODEL=all-MiniLM-L6-v2
LLM_MODEL=google/flan-t5-base
TOP_K=3
MAX_NEW_TOKENS=150
STRICT_GROUNDING=true

The .env file is included only to simplify local setup and reproducibility.
In production, this is a critical security risk and .env must never be committed.




## How to Run Locally
```bash
1. Create Virtual Environment
python -m venv venv
.\venv\Scripts\Activate.ps1

2. Install Requirements
pip install -r requirements.txt

3. Run the Application
python app/main.py
```

---

## Quality Review
- Answers remain fully grounded.
- If documents lack information, the system clearly states so.
- Prioritizes correctness over verbosity.

---

## Author
**Bhavya**
