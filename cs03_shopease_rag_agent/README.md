# ShopEase RAG + Tool-Using AI Agent

**Case Study 03 · Analytics Solutions Bootcamp #07 — Artificial Intelligence Essentials**
Author: Brent Nicole C. Cardaño

A retrieval-augmented generation (RAG) assistant and a tool-calling AI agent for the fictional *ShopEase Philippines* customer-support scenario. Everything runs **locally on a CPU-only laptop** with [Ollama](https://ollama.com) (`nomic-embed-text` for embeddings, `qwen2.5:7b` for chat), so no customer data leaves the machine.

## Highlights
- **RAG** over 5 documents (PDF, DOCX, Markdown, TXT, HTML) → 37 section-aware chunks → 768-dimension embeddings → cosine top-3 retrieval → answers that cite their source file.
- **Agent** with 10 read-only data tools and 2 *simulated* write tools. Policy search is exposed as a tool (RAG as a tool).
- **Guard layer:** role permissions, input validation, audit log, simulated actions, masked e-mails. The dataset is never modified.
- **Evaluation:** retrieval hit@3, refusal of unanswerable questions, tool recall, answer-fact recall, a "no unapproved promises" check and latency, plus an honest account of what failed.

## Architecture
```mermaid
flowchart TD
    subgraph P1["Part 1 - RAG"]
        D["Policies, FAQ, handbook"] --> C["Section-aware chunks"]
        C --> E["Embeddings (nomic-embed-text)"]
        E --> V["Vector store (NumPy matrix)"]
        Q["User question"] --> R["Cosine top-3 retrieval"]
        V --> R
        R --> G["Augmented prompt to the LLM"]
        G --> A["Answer with source file"]
    end
    subgraph P3["Parts 2-4 - Agent"]
        U["Support question"] --> L["LLM (qwen2.5:7b) chooses tools"]
        L --> GL{"Guard layer: role, validation, audit log"}
        GL --> T["Data tools: orders, customers, tickets, products, stores, inventory, dates"]
        GL --> S["search_policy (RAG as a tool)"]
        T --> L
        S --> L
        L --> F["Final answer for the support rep"]
    end
    R -.-> S
```

## Repository structure
```text
cs03_shopease_rag_agent/
├── 07_cs03_shopease_rag_agent.ipynb   # the full notebook (run with outputs)
├── data/                              # ShopEase dataset supplied by the course (fictional)
├── evidence/                          # screenshots of the final run
├── requirements.txt
└── README.md
```

## Brief → notebook map
| Requirement | Notebook section |
|---|---|
| Select knowledge documents, extract text from PDF / DOCX / MD / TXT / HTML | 1-2 |
| Chunking (section-aware, contextual headers) | 3 |
| Embeddings and vector store | 4 |
| Embed the question and retrieve top-k by cosine similarity | 5 |
| Augmented prompt and generation | 6 |
| Tests: 6 answerable and 2 not-in-the-documents questions | 7 |
| Structured-data tools (customers, orders, products, stores, inventory, tickets, date helpers) | 8 |
| RAG as a tool | 9 |
| Guard layer, tool schemas, agent loop | 10 |
| Single-tool and multi-tool questions | 11-12 |
| Key exercise: Agent + RAG (CUST-001, ORD-1025, SKU-0042, TKT-5001) | 13 |
| Inventory, shipping, warranty and support-ticket questions | 14 |
| Evaluation | Evaluation |
| Agent safety (permissions, validation, audit, human approval) | 15 |
| Short reflection | last cell |

## Results (qwen2.5:7b, local, CPU only)
| Check | Result |
|---|---|
| Retrieval hit@3 (answerable questions) | 100% |
| Unanswerable questions declined | 100% |
| Tool recall | 100% |
| Answer-fact recall | 57% |
| No unapproved promises (keyword check) | 100% (the check is weak, see limitations) |
| Mean latency per agent answer | 181 s |

Per-question agent results:

| Question | Tool recall | Answer-fact recall | Seconds |
|---|---|---|---|
| What product did CUST-001 purchase in ORD-1025? | 1.0 | 0.00 | 117 |
| Which stores currently have SKU-0042 in stock? | 1.0 | 1.00 | 27 |
| Is ORD-1025 within the damaged-item reporting window as of 2026-09-02? | 1.0 | 1.00 | 74 |
| Is the product in ORD-1025 potentially still under warranty? | 1.0 | 0.00 | 135 |
| Find CUST-001's latest support ticket and summarize what to review | 1.0 | 1.00 | 86 |
| Key question: what should Support tell CUST-001 about the damaged item? | 1.0 | 0.43 | 647 |

One run per setting. A local model is not fully repeatable, so small differences between runs are expected.

## Key findings and limitations
- **RAG worked, and similarity scores could not tell answerable from unanswerable questions.** The two not-in-the-documents questions scored 0.607 and 0.754, inside the range of the answerable ones (0.696-0.917), so the refusal came from the prompt rule, not from a score threshold.
- **The key Agent + RAG question timed out in four earlier runs** (with `qwen2.5:7b` and `3b`; up to 45 minutes each). It finished (in 647 s) only after I raised the context to 8192, capped replies at 700 tokens and cached the answer. Even then the trace shows about 20 policy searches, 14 of them the identical query "What is the typical processing time for a return or refund request?". Each search returns three chunks, so the repeats alone add several thousand tokens, which probably pushed the earlier runs past Ollama's default context window until the model stalled. A better fix, not yet built, is to de-duplicate identical tool calls and cap the calls per tool.
- **The final key answer was only partly right.** It missed the opened Personal Care exclusion, the zero stock at the fulfilling store and the supervisor approval. The agent had searched for the exclusion rule and for who must approve refunds, and had called the inventory and ticket tools, but the final answer ignored those results, so a complete tool trace did not mean a complete answer.
- **Two simple questions scored 0 on answer facts.** The product answer talked about stock instead of naming the toothbrush, and the warranty answer never gave the end date (2026-11-28). Tool recall was 100% for both, so choosing the right tools did not guarantee a good final answer.
- **My "no unapproved promises" check is a short keyword list**, so it missed phrases such as "a replacement will be arranged". A stronger check would use a second model pass or a longer phrase list.
- **Process guardrail:** a rule in code lists the tools a return/damage/warranty question needs, and sends the agent back to call any it skipped. It fired once in section 14 (the warranty question); in the final evaluation run no question needed a nudge.
- **Model choice matters.** `llama3.1` often printed tool calls as text and invented tool arguments; `qwen2.5:7b` with a defined process in the system prompt, input validation and a text-tool-call fallback was far more reliable.

## Part 4 safety controls (demonstrated in the notebook)
Role-based tool permissions (a read-only support agent cannot issue refunds), strict ID/date validation (an injected ID such as `ORD-1025'; DROP TABLE...` is rejected), an audit log of every call, simulated write actions that need human supervisor approval, and masked customer e-mails.

## How to run
1. Install Ollama, then:
   ```text
   ollama pull nomic-embed-text
   ollama pull qwen2.5:7b
   ```
2. Install the packages (Python 3.10+; I used 3.13.5):
   ```text
   pip install -r requirements.txt
   ```
3. Give the model a larger context window (this is what I used). On Windows, run `setx OLLAMA_CONTEXT_LENGTH 8192`, then quit Ollama from the system tray and start it again. After a request, `ollama ps` should show `8192` in the CONTEXT column.
4. Start Jupyter, open `07_cs03_shopease_rag_agent.ipynb`, and run all cells. Just before the key question (section 13) there is a patch cell that sets a 600-second timeout, caps replies at 700 tokens and caches answers; nothing needs changing. Expect the agent sections to be slow on a CPU (about 5 tokens per second on my laptop).

Without Ollama, setting `BACKEND = "offline"` runs every cell with a TF-IDF retriever and a rule-based planner. That is a labelled teaching fallback, not an LLM.

## Evidence
Screenshots of the final run, in the `evidence/` folder:

- **RAG answers (section 7):** [1](evidence/01_rag_answers.png) · [2](evidence/01b_rag_answers.png) · [3](evidence/01c_rag_answers.png) · [4](evidence/01d_rag_answers.png) · [5](evidence/01e_rag_answers.png) · [6](evidence/01f_rag_answers.png) · [7](evidence/01g_rag_answers.png) · [8](evidence/01h_rag_answers.png)
- **Key question, Agent + RAG (section 13):** [1](evidence/02_key_question_answer.png) · [2](evidence/02b_key_question_answer.png)
- **Evaluation tables:** [1](evidence/03_evaluation_tables.png) · [2](evidence/03b_evaluation_tables.png) · [3](evidence/03c_evaluation_tables.png)
- **Safety demo and audit log (section 15):** [1](evidence/04_safety_audit_log.png) · [2](evidence/04b_safety_audit_log.png)
- **`ollama ps` showing the 8192 context:** [screenshot](evidence/05_ollama_ps_8192.png)

## Data
The `data/` folder holds the fictional ShopEase dataset supplied by the course for this exercise. If this repository is public, keep the data only if your instructor allows it.

## Acknowledgements
Course exercise for the Analytics Solutions Bootcamp. An AI assistant (Claude) helped with code and documentation; every result above comes from my own runs.
