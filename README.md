# Hi, I'm Deepak Menon

CS/AI student in Johor Bahru. Currently studying at Sri Sathya Sai Institute of Higher Learning, BS Hons Computer Science Minor in Data Science.  I build AI systems for places where mistakes are expensive: production incidents, medical imaging, and private data.

## Featured projects

### [Governed Ops MCP](https://github.com/deepakmeno51/governed-ops-mcp)
An AI agent triages an outage. A human approves the exact SQL before anything changes.
- Approval state machine enforced inside Postgres, so the server's own database role cannot approve its requests
- SHA-256 request binding, idempotent execution, 10-minute expiry, and rollback hints
- Hash-chained audit log that exposes any edited row
- 180 tests, 55 end-to-end checks, and 24 attack scenarios (prompt injection, SQL injection, forged approvals), with CI on every push

`Python` `FastMCP` `Postgres` `Docker` `FastAPI`

### [Guarded Hybrid RAG](https://github.com/deepakmeno51/Guarded-Hybrid-RAG-Architecture-for-Music-Production)
A privacy-first assistant that answers beginner music production questions with no paid OpenAI APIs.
- Dense (ChromaDB) and BM25 retrieval, merged with reciprocal rank fusion
- Auto-merging retriever that grows 128-token chunks into 512-token parents
- Input guard that blocks jailbreaks, plus in-memory PII scrubbing before the LLM sees a query
- Pydantic-validated answers with sources and a confidence score

`Python` `LlamaIndex` `ChromaDB` `Groq`

### [ICH Triage](https://deepakmeno51.github.io/work/ich-triage.html)
A 3D sequential pipeline that triages intracranial hemorrhage subtypes and rules out bleeds on head CT, built to run on limited compute.

`PyTorch` `MONAI` `XGBoost`

## Also built
- [Raft Game Clone](https://github.com/deepakmeno51/Raft-Game-Clone): a TypeScript survival game with ocean simulation, debris hooking, raft building, and resource crafting
- [Quantum Trials](https://github.com/deepakmeno51/Quantum-Trials): Bell states and quantum teleportation, simulated in Python with IBM Qiskit

## Find me
[Portfolio](https://deepakmeno51.github.io/) | [LinkedIn](https://www.linkedin.com/in/deepak-menon-356862290/)
