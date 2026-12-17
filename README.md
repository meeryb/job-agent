job-agent — AI job-application & career-guidance agent

A personal project: an AI agent built from scratch in Python, without any agent framework (no LangChain, no CrewAI). Give it a CV and a target role. It ranks job offers, explains each match, finds your skill gaps, and (later) recommends courses and drafts cover letters.

What the agent does
Collect offers: reads job offers (local files for now; API sources planned).
Extract: an LLM turns each offer into structured data (skills, level, tools, contract, location, language), validated with Pydantic.
Match: deterministic Python rules compare each offer to the CV. Each skill is ✅ match, 🟡 partial or ❌ missing. Each offer gets a category:
🟢 very compatible
🟠 compatible with gaps
🔴 not very compatible
Gap analysis: counts missing skills across offers (e.g. "Docker is missing in 15 of 20 offers") to decide what to learn first.
Recommend courses (planned): only from a catalog I build myself. The LLM never generates a link.
Cover letter (planned): generated and sent only after human validation.
Design principles
LLM reads, Python decides. The LLM extracts and explains. The category is always decided by deterministic code.
No "100 % compatible" score. Categories with an explanation are more honest.
Never invent a skill. The agent must never claim a skill that is not in the CV. False positives are worse than misses.
Human-in-the-loop before any action that sends something.
Local-first and model-independent. Runs on local open-source models (Ollama) by default. One setting switches the provider (local or cloud) for comparison.
Eval-driven. Every change is measured against my own labels, one change at a time.
Project status
Phase	Topic	Status
M0	Setup & roadmap	✅
M1	LLM basics (tokens, raw API calls)	✅
M2	Agent core (tool calling, agent loop, memory)	✅
M3	Matching engine (extraction, matching, gap report, evals)	✅ 9/11 agreement with my labels (tag m3-best-9of11)
M4	RAG: embeddings, semantic skill matching, course catalog	🔄 in progress
M5	Actions (cover letter, sending with validation)	⬜
M6	Frameworks (LangGraph, for comparison only)	⬜
M7	Reliability	⬜
M8	Mastery	⬜
M9	Deep learning: neural networks & transformers	⬜
Project structure
job-agent/
├── agent_m3.py          # Agent loop (Ollama) with 3 tools: rank_offers, offer_details, gap_report
├── main.py              # Ranks all offers in offers/ and prints the gap report
├── extract.py           # Only file that talks to the LLM: call_llm() with a PROVIDER switch
├── schemas.py           # Pydantic models: Skill, RequiredSkill, Offer, CV
├── match.py             # Deterministic matching rules and categories
├── normalize.py         # Skill normalization (lowercase, split, synonyms)
├── synonyms.json        # Synonym map (M3 baseline)
├── cv.json              # CV extracted once, checked by hand
├── offers/              # Job offers (text files)
├── eval.py              # Agent ranking vs my labels
├── labels.csv           # My ground-truth categories
├── evals/               # Component evals (skill matching, retrieval, pipeline)
│   ├── skill_pairs.csv
│   ├── retrieval_eval.py
│   ├── pipeline_eval.py
│   └── ...
├── experiments/         # Embedding tests (top-k search, ESCO lookup)
└── data/                # ESCO taxonomy and caches (gitignored)
Getting started
Requirements
Python 3.11+
Ollama installed locally
Tested on a MacBook M1 with 8 GB RAM (3B models are the safe size)
Install
bash
git clone <repo-url>
cd job-agent
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
Pull the models
bash
ollama serve                          # in a separate terminal
ollama pull llama3.2:3b               # extraction + agent
ollama pull qwen3-embedding:0.6b      # skill embeddings (M4)
ollama pull qwen2.5:3b                # checker (M4 experiments)
Run

Run everything from the repo root.

bash
python main.py                        # rank offers + gap report
python agent_m3.py                    # chat with the agent (type "quit" to exit)
python eval.py                        # compare the agent with my labels
python -m evals.retrieval_eval        # skill-matching eval (Hit@1, Hit@3)
Switch the model provider

In extract.py, set PROVIDER to "ollama" (default) or "gemini". A cloud provider needs its API key in a .env file (never committed).

Evaluation
Ranking eval: the agent's category for each offer vs my own label, written before seeing the agent's output. Current score: 9/11 with llama3.2:3b.
Skill-matching eval (M4): 20 offer skills (12 should match, 8 should match nothing) against my CV skills. These 20 pairs are a dev set only and are never used for training.
Error analysis: failures are sorted by cause and the biggest category is fixed first.
Known limitations
Small sample of offers (11 labeled). Gap analysis needs ~50 offers to be meaningful.
3B local models hit capability limits on hard judgments.
Embedding similarity ≠ equivalence: "same family" skills (SQL vs SQL Server) still score close. Work in progress in M4.
ESCO covers classic skills well but misses recent tech (Docker, RAG, LLMs).
Roadmap
Final skill matcher (✅ sure / 🟡 probable / ❌ missing) and a fresh test set
Course catalog + recommend_course tool with ChromaDB
Real offer source via API (no complex scraping)
Cover letter generation with mandatory human approval
Local vs cloud model comparison
Comparison with a LangGraph version
Tech stack

Python · Ollama · Pydantic · llama3.2:3b · qwen3-embedding:0.6b · ESCO taxonomy · ChromaDB (planned)

Author
<meryem bouzoubaa>
