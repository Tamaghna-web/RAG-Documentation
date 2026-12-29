# RAG Documentation (Task 5)

Retrieval-Augmented Generation (RAG) pipeline that answers questions about **Lakeview Public Library** using grounded help articles instead of model memory.

## How It Works
- **Retrieval:** Uses \sentence-transformers/all-MiniLM-L6-v2\ (384-dim normalized embeddings + cosine similarity) to fetch the top-*k* closest articles from 30 library help docs (\genai_helpdesk_docs_v1.json\).
- **Generation:** Passes the retrieved articles (with \[Axx]\ IDs) and strict grounding rules to \Qwen/Qwen2.5-0.5B-Instruct\ with greedy decoding (\do_sample=False\).
- **Fallback:** Instructs the model to reply \I don't know based on the library articles.\ when the retrieved context cannot answer the question.

## Evaluation & Runs
- Evaluated across **12 test questions** (9 answerable, 3 unanswerable: \Q10\–\Q12\).
- Marked each answer as \correct\, \partly correct\, \wrong\, or \made up\, distinguishing **search misses** (\ight_retrieved == False\) from **model mistakes**.
- **Run 2 change:** Tightened the system prompt (\SYSTEM_2\) while keeping \k=3\, then compared all 12 answers side-by-side.

## Files
- \RAG_.ipynb\ — Executed notebook containing retrieval, prompt builder, Run 1, Run 2, marking, and comparison table.
