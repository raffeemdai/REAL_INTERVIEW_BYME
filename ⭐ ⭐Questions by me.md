## EY india ###

how transformer converts text into vectors?

query is taking 20 ms , i want to make it 2 ms .. how to reduce latency?

which models is used for embedding?

how we are deploying the code to production?

user is uploading huge data , retrivel is taking time how to fix the retrival?


how we will evaluate rag chat bot(RAGAS, DEEPEVAL) 

monitoring tools for production

Which chunking strategy you are using ?


which agent application  worked on ?

-----

from youtube interview question and answers

https://raffeemdai.github.io/REAL_INTERVIEW_BYME/RAG_Interview_QA

https://raffeemdai.github.io/REAL_INTERVIEW_BYME/RAG_Evaluation_Guide.html


source : https://www.youtube.com/watch?v=5yGrf1SStWc&list=PLVd0aIUhoB2Q&index=3


https://raffeemdai.github.io/REAL_INTERVIEW_BYME/RAG_production_monitoring.html


### genai interview questions  Cognizant 
Interview Questions cognizant

* Explain your project architecture.

* What are your roles and responsibilities?

* What is the difference between an embedding model and an LLM?

* How are text embeddings generated?

* What is tokenization?

* What is chunking?

* How do you select the chunk size?

* What is chunk overlap?

* What is the difference between LangChain and LangGraph?

* Can LangGraph connect to external tools and services?

* What is Python inheritance?

* What are the different types of inheritance?

* What are Python data structures?

* What is the difference between a list, tuple, set and dictionary?

* What is the difference between a Python dictionary and JSON?

* What is Flask?

* What is FastAPI?

* Why did you choose FastAPI?

* What are the main features of FastAPI?

* What is the difference between Flask and FastAPI?

* What is Docker?

* What is the difference between a Docker image and a container?

* What is Kubernetes?

* Why do we use Kubernetes?

* What is a Deployment in Kubernetes?

* What is a Kubernetes Service?

* What is a ConfigMap?

* What is Azure Kubernetes Service (AKS)?

* What is Azure Container Registry (ACR)?

* What is CI/CD?

* What is GitHub Actions?

* What is an AI Agent?

* What is Agentic AI?






I attended the first-round interview for the **AI Developer** role at Deloitte on 23 December 2026 through Microsoft Teams.

Sharing the questions discussed during the interview to help fellow AI developers prepare.

## another company geni

1. Tell me about your RAG pipeline.
2. Which embedding model did you use and why?
3. Roughly how many documents do you have in your vector database?
4. How many chunks are retrieved for answer generation?
5. Which database are you using to store conversational history?
6. Follow-up: How do you maintain conversation history if the LLM is stateless?
6. Additional interview questions to prepare
Interview question	Key answer
What chunk size did you use?	Example: 800 tokens

What was the chunk overlap?	Example: 100 tokens

Which search algorithm?	HNSW

Which similarity metric?	Cosine similarity

Which retrieval strategy?	Hybrid search

How do you reduce hallucinations?	Grounded prompts, citations, evaluation

How do you evaluate RAG?	Ragas, faithfulness, relevance

How do you handle scanned PDFs?	Document Intelligence OCR

How do you handle document updates?	Incremental indexing

How do you secure documents?	Metadata-based access filtering

How do you reduce latency?	Caching, parallel retrieval, reranking

How do you handle conversation history?	Cosmos DB and session IDs

## Interview Questions DElloite

**1. PDF Processing & Document Intelligence**

1. What are the alternatives to Docling for PDF document extraction?
2. How would you compare different PDF extraction tools based on performance?
3. How do you extract complete information from a PDF before ingestion?
4. How do you extract headings, subheadings, paragraphs, tables and hyperlinks?
5. How do you handle tables that continue across multiple pages?
6. How do you preserve the document's original structure and hierarchy?

**2. PII Detection & Data Masking**
7. How do you identify and mask PII before ingesting documents into a RAG pipeline?
8. Which tools or techniques can be used for PII detection?
9. How do you avoid masking important information such as addresses in contracts and invoices?
10. How would you handle false positives, such as detecting "Peter Street" as a person's name?
11. How can context-aware PII detection improve masking accuracy?

**3. RAG Pipeline & Troubleshooting**
12. Suppose a RAG application returns incorrect financial information even though the correct information exists in the PDF. How would you troubleshoot it?
13. What is hybrid search, and why is it useful?
14. What is reranking, and how does it improve retrieval?
15. How do you evaluate the quality and accuracy of a RAG application?

**4. Chunking Strategies**
16. What is the difference between semantic chunking and recursive character-based chunking?
17. What are the advantages and disadvantages of each approach?
18. Which chunking strategy would you choose for financial documents, and why?

**5. Python Coding Question**
19. Given a list of words, write a Python program to find the **Top K most frequently occurring words** and return each word along with its frequency.

Example:

Input:
```python
words = [
    "votes", "revenue", "profit", "revenue",
    "cash", "profit", "revenue", "cash"
]
k = 3
```

Expected Output:
```python
[
    ("revenue", 3),
    ("profit", 2),
    ("cash", 2)
]
```

Follow-up discussions:
- Solve using `collections.Counter`.
- Solve using a normal Python dictionary without importing libraries.
- Explain `Counter.most_common(k)`.
- Explain time and space complexity.
- How would you handle words with equal frequencies?

## another interview 
1. Infosys – GenAI / Agentic AI
Recent post

Candidate: Hari Krishna

Topics asked:
- Explain a fraud detection project and its evolution to Agentic AI.
- Multi-agent communication failure: why is the synthesis agent not receiving data?
- Can RAG work without an LLM?
- Different prompting techniques.
- How do you control LLM outputs?
Open original LinkedIn post
2. LTIMindtree – GenAI Engineer

Candidate/post: Chandra Sekhar

Topics asked:
- End-to-end RAG architecture.
- Chunk size and overlap.
- Embedding model selection.
- FAISS vs Chroma vs Pinecone.
- Recall@K and MRR.
- Prompt chaining vs agents.
- Reducing hallucinations.
- Deployment, latency and cost per query.
Open LinkedIn post
3. EY – Senior GenAI Engineer

Candidate/post: Akhila G

Topics asked:
- FastAPI vs Flask.
- Python decorators.
- Secure API keys and authentication.
- LangChain vs LangGraph.
- Updating documents in vector databases.
- RAG evaluation.
- Agentic AI implementation.
- Python coding: remove duplicates from a list.
Open LinkedIn post
4. Agentic AI / FDE – 18 Interview Questions

Candidate: Saurabh Jayant J.

Topics asked:
- How to update one chunk among one million records?
- How to reduce agent response latency?
- How do LangGraph nodes work?
- Hybrid search vs semantic search.
- Multi-agent communication.
- PGVector selection.
- Short-term vs long-term memory.
- Production deployment and scaling.
Open LinkedIn profile and post
5. GenAI Engineer – Production-oriented interview

Candidate: Sanidhya Charan Srivastava

Topics asked:
- Embeddings and similarity metrics.
- Debugging irrelevant RAG retrieval.
- Vector search vs keyword search.
- Chunking strategy.
- Conversation memory.
- Production monitoring.
- Inconsistent answers after deployment.

Interview experience — GenAI Engineer, Accenture (3–5 years)

Three rounds, 21 questions, as reported by a candidate. Here is what to prepare for.

Round 1 — Technical: Python, ML & GenAI
- Traditional ML vs Deep Learning
- Types of ML algorithms
- How Transformers work, and why attention matters
- Fine-tuning vs RAG: when to choose each
- The complete lifecycle of a RAG pipeline
- Document chunking and embedding generation
- A GenAI project implemented end-to-end

Round 2 — Advanced GenAI & System Design
- Designing an enterprise-grade RAG application
- Vector vs keyword vs hybrid search
- Evaluating RAG performance
- What causes hallucinations, and how to reduce them
- Conversational memory in an LLM application
- Building an AI agent with LangGraph
- API failures, retries, latency and token limits in production
- Protecting an enterprise GenAI app against prompt injection

Round 3 — Managerial & HR
- A challenging AI project
- How you debug complex technical problems
- Why Accenture
- Short-term and long-term career goals
- Current CTC and salary expectations
- Notice period and earliest joining date

PwC GenAI Engineer Interview Experience | 3 Rounds & Important Questions

Preparing for a Generative AI Engineer role at PwC? Here's an interview experience shared by a candidate that can help you prepare.

The process consisted of 3 rounds, focusing on Python, AI Agents, RAG, LLM evaluation, and real-world problem-solving.

𝗥𝗼𝘂𝗻𝗱 𝟭: 𝗢𝗻𝗹𝗶𝗻𝗲 𝗮𝘀𝘀𝗲𝘀𝘀𝗺𝗲𝗻𝘁
📝 30 MCQs on core Python and how AI agents work

𝗥𝗼𝘂𝗻𝗱 𝟮: 𝗧𝗲𝗰𝗵𝗻𝗶𝗰𝗮𝗹 𝗶𝗻𝘁𝗲𝗿𝘃𝗶𝗲𝘄
🔹 Describe your current project and justify your technical choices

🔹 Find out why a RAG application is performing worse than before

🔹 Improve the retrieval accuracy of a RAG pipeline

🔹 Explain chunking, embeddings and retrieval, then code them

🔹 Judge the quality of an LLM's answers

🔹 Debug a GenAI application that is already live

𝗥𝗼𝘂𝗻𝗱 𝟯: 𝗧𝗲𝗰𝗵𝗻𝗶𝗰𝗮𝗹 + 𝗺𝗮𝗻𝗮𝗴𝗲𝗿𝗶𝗮𝗹

🔹 Investigate a production system that has become inaccurate

🔹 Work out whether retrieval, the prompt or the model is at fault

🔹 Make an AI agent more dependable

🔹 Explain a technical issue and its fix to a non-technical person


## Accenture AI/ML Engineer Interview: What Was Asked (3+ Years Experience)

Preparing for a GenAI or AI Engineer role? These are the questions reportedly asked in an Accenture AI/ML Engineer interview. They cover RAG, Agentic AI, MCP, Python, and production-grade AI systems.

🔹 Round 1: GenAI + Python Fundamentals

1. Walk through your current GenAI project and its end-to-end architecture
2. What is RAG, and when would you choose it over fine-tuning?
3 .What are embeddings, and how does semantic search work?
4 .AI Agent vs Agentic AI: what's the difference?
5.Explain decorators and generators in Python
6.What techniques do you use to reduce hallucinations in RAG?

🔹 Round 2: Advanced RAG + Agentic AI

1.Dense vs sparse vs hybrid search
2.How do you evaluate an LLM-powered application?
3.What are guardrails, and how do you implement them?
4.What is Langfuse, and how does it help with LLM observability?
5.What is MCP, and how does it let agents connect to external tools?
6.How do you defend enterprise RAG systems against prompt injection?
7.How would you design a multi-agent system for an enterprise use case?
8.How would you bring down P95 latency in a RAG application?
💡 Focus Areas to Prepare
✅ Python and GenAI fundamentals
 ✅ Advanced RAG patterns (chunking, reranking, hybrid retrieval)
 ✅ LangChain and LangGraph
 ✅ Agentic AI and MCP
 ✅ LLM evaluation and observability
 ✅ AI security and guardrails
 ✅ Scalable enterprise AI system design
📌 My Advice: Don't memorize answers. Interviewers at this level want to hear why you made a design choice, what the trade-offs were, and how it held up in production. Be ready to back every concept with a real example from your own work.
If you're preparing for AI Engineer or GenAI Developer roles, I hope this helps. 🙌
♻️ Repost to help someone in your network

EY Interview Experience: Senior GenAI Engineer (3-6 Years)
Preparing for a Senior GenAI Engineer interview at EY? A candidate shared their experience covering Python, API development, RAG architecture, Agentic AI and system design 🙌
(I didn't attend this interview. Credit goes to the candidate who shared it.)

🔹 Round 1: Technical (45 minutes)
It opened with their current role, team structure, and past projects.
✅ REST API methods
✅ FastAPI vs Flask: when to choose each
✅ How Python decorators work
✅ Managing API keys and secrets securely
✅ Authentication and authorization for a GenAI API
✅ Designing a resume-matching and ranking system

🔹 Round 2: Technical + Behavioral
✅ LangChain vs LangGraph
✅ Updating documents in a vector database
✅ RAG pipeline architecture and evaluation
✅ Agentic AI implementation and framework selection
✅ Python coding: remove duplicates from a list

Walmart Agentic AI Engineer Interview Experience

Three rounds. Basic RAG and LangChain knowledge won't cut it. 🎯

It tested whether you can build autonomous AI systems that plan, act, recover from failures and stay safe in production.

🧪 Round 1: Agentic AI and LLM Engineering
1️⃣ Agent architecture: reasoning, planning, tool execution and observation 🧠
2️⃣ Traditional RAG vs Agentic RAG 🔎
3️⃣ Designing multi-agent systems 🤝
4️⃣ LangGraph: state, conditional edges and checkpoints
5️⃣ Function calling and MCP 🔌
6️⃣ Preventing unauthorized agent actions 🔐

💻 Round 2: Python Coding and Agent Implementation
1️⃣ A Python agent that calls tools and picks its next action 🤖
2️⃣ Planner, researcher and executor workflows
3️⃣ State, long-term memory and context windows
4️⃣ Retries, timeouts and error recovery 🔁
5️⃣ Evaluating agents beyond LLM accuracy 📊

🏗️ Round 3: Agentic System Design and Production
1️⃣ An autonomous incident-management system 🚨
2️⃣ Policy-controlled agents with approvals and audit logs 📋
3️⃣ Multi-agent supply-chain planning 📦
4️⃣ Reliable long-running workflows
5️⃣ Monitoring cost, latency, failures and completion rates 📈
6️⃣ When traditional ML should replace an LLM agent ⚖️

🧠 What the questions really test: 5 production skills

🔐 Controlled autonomy: scoped permissions, policy checks and human approval before risky actions.

🔁 Failure recovery: timeouts, retries with backoff, fallbacks and checkpoints so a workflow can resume instead of restart.

🧩 Orchestration: explicit state, conditional routing and clear roles for planner, researcher and executor agents.

📊 Agent evaluation: task completion, tool-call accuracy, step efficiency and cost per successful run, not just answer quality.

📈 Observability: traces, audit logs, latency, token spend and failure rates on every run
.
⚡ The pattern: every round asked "what happens when the agent fails?" Retries, approvals, audit logs and monitoring mattered more than the prompt. That is what separates a demo from production.

📌 Save this if you're preparing for Agentic AI roles.


Here are some realistic questions asked:

🔹 1. Chatbot is giving hallucinated answers. How would you fix it?
👉 I explained using RAG with trusted data, better chunking, prompt improvements, re-ranking, and fallback responses like “I don’t know” when no relevant context is found.

🔹 2. How would you build an internal document chatbot?
👉 I discussed document ingestion, embeddings, vector database, secure retrieval, and role-based access for employees.

🔹 3. AI responses are too slow. What would you do?
👉 I suggested latency analysis, caching, token optimization, streaming responses, and using smaller models for simple tasks.

🔹 4. How do you secure confidential data?
👉 I mentioned masking PII data, encryption, secure APIs, audit logs, and private deployment for sensitive workloads.

🔹 5. How do you measure Gen AI success?
👉 Metrics like answer accuracy, relevance, latency, user feedback, adoption rate, and business impact.

🔹 6. How do you reduce AI cost?
👉 Smart model routing, shorter prompts, caching repeated queries, and using premium models only when required.


## snowflake genai


https://raffeemdai.github.io/REAL_INTERVIEW_BYME/Snowflake_Cortex_AI_Study_Guide.html



### Snowflake genai Projects


https://raffeemdai.github.io/REAL_INTERVIEW_BYME/Nestle_NesGPT_NesQuery_Interview_Guide.html



https://raffeemdai.github.io/REAL_INTERVIEW_BYME/AskWM_Snowflake_Cortex_Interview_Guide.html


## neurealm snowflake cortex interview

NESGPT-- RAG

NES-- TEXTTO SQL

 
 SNOWFLAKE -- SMENATIC VIEWS-- STRUCTED DATA 
 
 2 MTHIDS
 
 STREAM LIT --WITH IN SNOWFLAKE
 
 CORTEXT ANALYST --
 Bargunan Somasundaram
 
 USER ASK --> NESTGPT-->SNOWFLAKE ANALYST--> SNOWFLAKE SEMATIC VIEW--> RESULTS-->NESGPT-->USER
 
 NESGPT--> RAG 
 
 
 USER--> PARSING--> CHNKING-->EMBEDI--> SNOWFLAKE VECTOR 1024 
 
 
 BLOB--> SNOWFLAKE STGE--> AI_PRSEDOCUEMNT--> CHUNKING--RECRSIVE_EXTRACT_TEXT-->EMBDED--SNOWFLAKE VECTOR
 
 INC0004567
 
 RAFFEE
 RAFFF
 
 
 SEMATICSERAH
 
 KEY WORD
 
 1. END TO END FLOW FROM BLOB TO snowflake
 
 2.INC0004567 when we are searching data we are not getting exact answer 
 3. performnace issue  while queryinng data
 4. after moved to prod its slow
 
 5. how to set up guardrails in cortex
 
 6. my thought ..can we implemnet sematic caching using redis ? it improves perfomance
 
 
 # Exact incident number search in Snowflake Cortex RAG

## Problem

### Searching for an incident number such as `INC0004567` in the Cortex RAG application does not return the exact answer.

**Likely cause:** Cortex Search ranks results by relevance (meaning and keywords). An ID has little meaning, so chunks about other incidents can rank high. Ranking alone does not guarantee an exact match.

## Solution

<img width="1965" height="1185" alt="image" src="https://github.com/user-attachments/assets/4bbb8253-0212-4f82-9674-7995dc3866bb" />

Extract incident numbers into their own column, then apply an exact filter when the question contains one.

```mermaid
flowchart TD
    subgraph PREP["Step 1: Prepare data (once)"]
        direction LR
        A["PDF chunks"] --> B["Extract INC number<br/>with regex"] --> C["Cortex Search<br/>column as attribute"]
    end

    subgraph RUN["Step 2: Answer a question (every time)"]
        Q["User question"] --> D{"INC number<br/>in question?"}
        D -- Yes --> E["Exact filter<br/>only that incident"]
        D -- No --> F["Normal search<br/>by meaning, no filter"]
        E --> G["LLM answer"]
        F --> G
    end

    PREP --> RUN
```

### 1. Add the incident number column

A list is used because one chunk can mention several incidents.

```sql
CREATE OR REPLACE TABLE doc_chunks_v2 AS
SELECT *, REGEXP_SUBSTR_ALL(UPPER(chunk), 'INC[0-9]{7}') AS incident_nos
FROM doc_chunks;
```

### 2. Create the search service with the column as an attribute

```sql
CREATE CORTEX SEARCH SERVICE incident_search_v2
  ON chunk
  ATTRIBUTES incident_nos
  WAREHOUSE = my_wh
  TARGET_LAG = '1 day'
AS SELECT chunk, file_name, incident_nos FROM doc_chunks_v2;
```

### 3. Search with the filter

```sql
SELECT PARSE_JSON(SNOWFLAKE.CORTEX.SEARCH_PREVIEW(
  'incident_search_v2',
  '{"query": "INC0004567",
    "columns": ["chunk", "file_name"],
    "filter": {"@contains": {"incident_nos": "INC0004567"}},
    "limit": 5}'
))['results'];
```

Use `@contains` for a list column. Use `@eq` for a single text column.

### 4. Detect the number in the application

```python
import re

match = re.search(r"INC\d{7}", question.upper())
search_filter = (
    {"@contains": {"incident_nos": match.group()}} if match else None
)
```

Pass `search_filter` to the search service only when it is not `None`.

## Points to check

| Situation | What to do |
|---|---|
| Only the first chunk of a PDF has the number | If each PDF covers one incident, copy the number to all its chunks |
| Filter returns no results | Reply "incident not found"; do not fall back to normal search |
| Only incident details are needed | Query the incidents table: `WHERE incident_number = 'INC0004567'` |

## Before you run it

- Replace `doc_chunks`, `chunk`, `file_name` and `my_wh` with your own names.
- The pattern assumes `INC` followed by 7 digits.
- This code has not been run on your data. Test it first.

 
 # Cortex RAG latency: interview notes

## Opening

> "Our RAG application has a chat front end, a Python MCP server, Cortex Search and an LLM. When responses became slow, I would first time each step, then fix the biggest delay. I'll explain five common problems."

---

## 1. Too much text goes to the LLM

**Problem:** Answers get slower as chats get longer.

**Explanation:**
> "In RAG, we send the model the question, the chunks we found and the old chat. The model has to read all of it, so more text takes more time and costs more. At first, chats are short, but in production they become long. So I send fewer chunks, keep only recent messages and stream the answer."

**Solution:** Send fewer and shorter chunks, keep recent history only, and stream the answer.

**Implementation:**

```python
from snowflake.cortex import complete

def answer(question, results, history):
    context = "\n\n".join(r["chunk"][:1500] for r in results[:4])
    recent = "\n".join(history[-4:])
    prompt = f"Context:\n{context}\nChat:\n{recent}\nQuestion: {question}"
    return complete("llama3.1-8b", prompt, session=session, stream=True)
```

---

## 2. Reranking adds time

**Problem:** The search call itself is slow.

**Explanation:**
> "Cortex Search first finds matching chunks using meaning and keywords. Then a reranker sorts them again to put the best ones on top. This improves the results, but the extra step takes time. I test with it on and off, and turn it off only if the answers stay good."

**Solution:** Reranking is on by default. Turn it off per query, and keep it off only if answers stay good.

**Implementation:**

```python
results = svc.search(
    query=question,
    columns=["chunk"],
    limit=4,
    scoring_config={"reranker": "none"},   # remove this line to turn it on
).results
```

---

## 3. Slow app or MCP server

**Problem:** It is fast for one user but slow for many.

**Explanation:**
> "Sometimes Snowflake is fine, but our own server code is slow. If we log in for every question, each user waits for that login. If one search call blocks the server, other users wait in line. So I create the session once and run searches in separate threads."

**Solution:** Create the session once and run the search in a separate thread.

**Implementation:**

```python
import asyncio
from mcp.server.fastmcp import FastMCP
from snowflake.core import Root
from snowflake.snowpark import Session

mcp = FastMCP("cortex-search")

# config holds your Snowflake connection settings; load it from a secure place
session = Session.builder.configs(config).create()   # only once
svc = (Root(session).databases["MY_DB"].schemas["MY_SCHEMA"]
       .cortex_search_services["incident_search_v2"])

@mcp.tool()
async def search_docs(question: str) -> list[dict]:
    """Search incident documents."""
    resp = await asyncio.to_thread(
        svc.search, query=question, columns=["chunk"], limit=4)
    return resp.results
```

---

## 4. Agent takes too many steps (only if using Cortex Agent)

**Problem:** One question takes a long time.

**Explanation:**
> "A Cortex Agent does more than one search. It plans, picks a tool, reads the result and may call another tool before answering. Each step adds time, so a simple question can become slow. I give clear instructions, limit tools and results, and set a budget to stop long runs."

**Solution:** Use clear instructions, few tools, few results and a budget to cap long runs.

**Implementation:**

```sql
CREATE AGENT incident_agent_test
  FROM SPECIFICATION
$$
orchestration:
  budget:
    seconds: 30
    tokens: 16000
instructions:
  orchestration: "Use incident_search once for incident questions."
tools:
  - tool_spec:
      type: "cortex_search"
      name: "incident_search"
      description: "Searches incident documents"
tool_resources:
  incident_search:
    search_service: "MY_DB.MY_SCHEMA.incident_search_v2"
    max_results: "4"
$$;
```

---

## 5. Poor chunking and duplicate data

**Problem:** Search returns long or repeated text.

**Explanation:**
> "Chunking means cutting documents into small pieces. If pieces are too big, we send unwanted text to the model, and if too small, one answer needs many pieces. Duplicate documents return the same text again and again. So I remove duplicates, choose a moderate chunk size and rebuild the search service."

**Solution:** Remove duplicates, use moderate chunks with small overlap, and rebuild the service.

**Implementation:**

```sql
CREATE TABLE doc_chunks_v3 AS
WITH clean AS (
    SELECT file_name, text FROM docs
    QUALIFY ROW_NUMBER() OVER (PARTITION BY text ORDER BY file_name) = 1
)
SELECT file_name,
       c.value::STRING AS chunk,
       REGEXP_SUBSTR_ALL(UPPER(c.value::STRING), 'INC[0-9]{7}') AS incident_nos
FROM clean,
     LATERAL FLATTEN(input => SNOWFLAKE.CORTEX.SPLIT_TEXT_RECURSIVE_CHARACTER(
         text, 'none', 1500, 200)) c;

CREATE CORTEX SEARCH SERVICE incident_search_v3
  ON chunk
  ATTRIBUTES incident_nos
  WAREHOUSE = search_index_wh
  TARGET_LAG = '1 hour'
AS SELECT chunk, file_name, incident_nos FROM doc_chunks_v3;
```

If a chunk without an incident number should take it from its document, extend the extraction step for that. After testing, point the application to `incident_search_v3`.

---

## Closing

> "I change one thing at a time and compare speed and answer quality before and after. I keep logging each step, so we notice slowness early."

---

**Before you use these notes**

- The code is simplified and has not been run on your account. Replace the database, schema, table and warehouse names.
- Say "I did" only for work you have really done; otherwise say "I would".
- If you do not use Cortex Agent, say so and treat problem 4 as extra knowledge.



## RAG deploymment using azure devops


<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/c1518b64-4842-4672-b8e8-6f2dea768e9a" />


We developed our RAG application using Python, FastAPI and LangChain. We maintain the source code in Azure Repos. Whenever developers merge code into the main branch, Azure DevOps triggers the CI pipeline to build and test the application.

After successful testing, we build a Docker image and push it to Azure Container Registry. The CD pipeline deploys the image to Azure App Service or AKS.

Our application connects to Azure AI Search for vector retrieval and Azure OpenAI for response generation. We use Azure Key Vault for secrets and Application Insights for monitoring.
