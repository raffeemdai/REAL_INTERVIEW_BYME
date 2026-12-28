# GenAI Interview Questions & Answers

## Cognizant and Deloitte | Practical interview preparation

Simple English, production examples and follow-up points. Company labels follow the interview questions supplied. Answers use an illustrative enterprise RAG project; replace tools, responsibilities and metrics with your actual experience.

## Part 1 — Cognizant

### 1. Explain your project architecture.
We build an enterprise chatbot that answers questions from business documents. The ingestion pipeline extracts PDF content, applies privacy rules, splits it into chunks, generates embeddings and stores them in Azure AI Search. At question time, we retrieve relevant chunks, rerank them and send them with the question and relevant chat history to an LLM. FastAPI exposes the API; Docker and AKS run the application.

**Flow:** PDF → extraction → masking → chunking → embeddings → search index. Question → retrieval → reranking → LLM → answer with citations.

**Production:** Monitor latency, failed ingestion, answer quality and cost. Apply access filters before returning documents.

### 2. What are your roles and responsibilities?
I develop ingestion and retrieval pipelines, integrate embedding models and LLMs, build FastAPI endpoints, evaluate answers and support production releases. I investigate failures using logs and retrieval traces. Mention only the work you actually did.

### 3. Embedding model vs LLM?
An embedding model converts text into a numerical vector for similarity search. An LLM generates an answer from the question and context. For example, text-embedding-3-large generates vectors; GPT-4o generates answers. Use compatible embeddings for documents and queries.

### 4. How are text embeddings generated?
Extract text, split it into chunks, send each chunk to the embedding model and receive a vector. Store the vector with chunk text, document ID, page and access metadata. At query time, embed the question using the same model and configuration.

### 5. What is tokenization?
Tokenization breaks text into units called tokens. A token can be a word, part of a word or punctuation. We count tokens to control context size, model limits and cost. Token counts depend on the model tokenizer.

### 6. What is chunking?
Chunking divides a large document into smaller meaningful pieces. Instead of retrieving a whole 200-page PDF, we retrieve the relevant section. Keep headings, table headers and source metadata with each chunk.

### 7. How do you select chunk size?
Start with a test range, for example 256, 512 and 1,000 tokens. Compare retrieval recall, answer quality, latency and cost using real business questions. Choose based on results, not a fixed standard. Financial tables may need structure-aware splitting.

### 8. What is chunk overlap?
Overlap repeats part of one chunk in the next. For a 100-token chunk with 20-token overlap, chunk 1 covers tokens 1–100 and chunk 2 covers 81–180. It helps preserve boundary context but increases storage and duplicate results.

### 9. LangChain vs LangGraph?
LangChain provides model, prompt, retriever and tool integrations. LangGraph controls stateful workflows using nodes, edges and conditional routing. Use a simple chain for straightforward RAG; use a graph when you need retries, branching or approval. They can work together.

### 10. Can LangGraph connect to external tools?
Yes. A node can call a Python function or API. An order-support agent can call an order tracking API, check status and return the result. Validate inputs, permissions, timeouts and retry limits.

### 11. What is Python inheritance?
Inheritance lets a child class reuse or override behavior from a parent class. A PDFLoader can inherit from a DocumentLoader and implement its own load method.

### 12. Types of inheritance?
Single: one parent. Multiple: more than one parent. Multilevel: a chain of classes. Hierarchical: several children share a parent. Hybrid: a combination. In production, prefer clear interfaces and avoid unnecessary complexity.

### 13. What are Python data structures?
They organize data. In RAG, a list can hold retrieved chunks, a dictionary holds metadata, a set removes duplicates and a tuple can hold a fixed pair.

### 14. List vs tuple vs set vs dictionary?
- List: ordered, mutable, allows duplicates.
- Tuple: ordered, immutable container, allows duplicates.
- Set: unique hashable elements, no guaranteed positional order.
- Dictionary: key-value mapping, unique keys, insertion ordered.
Example: use a set of chunk IDs to remove duplicates.

### 15. Python dictionary vs JSON?
A dictionary is a Python object in memory. JSON is a text format for exchanging data. Python uses True and None; JSON uses true and null. json.dumps() converts compatible Python data to JSON text; json.loads() parses JSON text.

### 16. What is Flask?
Flask is a lightweight Python web framework. We can build REST endpoints with it and add extensions as needed. It is suitable for small APIs and applications.

### 17. What is FastAPI?
FastAPI is a Python API framework with type-based validation, OpenAPI documentation and async support. In RAG, an endpoint accepts a question and session ID, calls retrieval and returns an answer.

### 18. Why choose FastAPI?
It provides request validation, automatic API documentation and async support for I/O-heavy calls. While waiting for an external model, an async application can handle other requests if the underlying clients are nonblocking.

### 19. Main features of FastAPI?
Pydantic validation, type hints, async endpoints, dependency injection, OpenAPI and Swagger UI. We validate the question and session ID before running retrieval.

### 20. Flask vs FastAPI?
Flask is a general lightweight web framework; FastAPI is focused on APIs. FastAPI has integrated validation and automatic API docs. Both can serve RAG applications. Choose based on requirements and team experience.

### 21. What is Docker?
Docker packages application code, runtime and dependencies into an image. We build the RAG API image once and run it consistently across environments.

### 22. Docker image vs container?
An image is a read-only template. A container is an instance of an image with a writable runtime layer. Build an image with docker build and start a container with docker run.

### 23. What is Kubernetes?
Kubernetes orchestrates containers across machines. It manages desired replicas, scheduling, updates and recovery. Our RAG API runs in pods.

### 24. Why Kubernetes?
It supports scaling, self-healing, rolling updates and service discovery. If traffic increases, configured autoscaling can add pods. External model rate limits still need to be managed.

### 25. What is a Deployment?
A Deployment manages the desired state of application replicas and rolling updates through ReplicaSets. If replicas is 3, Kubernetes attempts to maintain three pods.

### 26. What is a Kubernetes Service?
A Service gives a stable network endpoint to a set of pods. It routes traffic to matching ready endpoints even when pod IPs change. Common types include ClusterIP, NodePort and LoadBalancer.

### 27. What is a ConfigMap?
A ConfigMap stores non-secret configuration such as model name, top K and chunk size. Keep credentials in a suitable secret management system, not in a ConfigMap.

### 28. What is AKS?
Azure Kubernetes Service is Microsoft's managed Kubernetes service. We deploy containerized applications on its worker nodes while Azure manages the control plane.

### 29. What is ACR?
Azure Container Registry stores container images. Our build pipeline pushes a tagged image to ACR and AKS pulls it to run the application.

### 30. What is CI/CD?
Continuous integration runs tests and builds when code changes. Continuous delivery prepares a validated release; continuous deployment automatically releases it. A typical flow is commit → tests → build image → ACR → AKS → health checks.

### 31. What is GitHub Actions?
GitHub Actions automates workflows using YAML files under .github/workflows/. We can run tests, build images and deploy approved releases. Use protected environments and short-lived credentials.

### 32. What is an AI agent?
An agent uses a model to decide which permitted action or tool to use to complete a task. An order agent can look up an order and check delivery status. Enforce permissions and approval for sensitive actions.

### 33. What is Agentic AI?
Agentic AI describes systems that plan and execute multiple steps toward a goal. Unlike a fixed RAG flow, an agent can choose tools, evaluate results and retry within limits. Monitor actions and use human approval when needed.

---

## Part 2 — Deloitte

AI Developer, first round, 23 December 2026, Microsoft Teams (as reported).

### 1. Alternatives to Docling for PDF extraction?
PyMuPDF is useful for fast text and image extraction; pdfplumber for tables and layout; Unstructured for document partitioning; Azure Document Intelligence, Amazon Textract and Google Document AI for managed OCR and structured extraction. Test on your own PDFs.

### 2. How compare PDF tools?
Use the same representative digital, scanned and table-heavy PDFs. Measure text and table accuracy, layout preservation, time per page, memory and cost. Compare against manually verified results before choosing.

### 3. How extract complete PDF information?
Use a layout-aware parser and OCR for scanned pages. Extract text, tables, images, links and page metadata where supported. Validate output against the original; flag missing or low-confidence content. No parser guarantees complete extraction.

### 4. How extract headings, paragraphs, tables and hyperlinks?
Use structured parser output with element types and bounding boxes. Capture headings, paragraphs, tables and link annotations where supported. Preserve section hierarchy and source page in metadata.

### 5. How handle multi-page tables?
Compare adjacent table headers, column positions, captions and page continuity. Merge only when they are the same logical table; remove repeated headers carefully. Validate totals and flag uncertain merges for review.

### 6. How preserve document structure?
Use layout-aware parsing and structure-aware chunking. Store document ID, section, subsection, page and content type. Keep table headers and units with values so retrieval preserves meaning.

### 7. How detect and mask PII before ingestion?
Extract text, detect sensitive entities, apply the approved masking policy, then chunk and embed the masked content. Restrict original files separately. Check for missed PII and send uncertain cases for review.

### 8. Which PII tools?
Microsoft Presidio, Azure AI Language, AWS Comprehend, spaCy and regular expressions. Regex helps with structured patterns; entity recognition helps with names and addresses. Combine them with business rules and validation.

### 9. How avoid masking important addresses?
Classify the address and its context. A public company address may be retained if policy allows; a private customer address may need masking. Use document type, approved rules and review for uncertain cases.

### 10. False positive: Peter Street?
Use surrounding words, address patterns and entity context to distinguish a street from a person's name. Tune recognizers using labeled examples. A street address may still be sensitive, depending on policy.

### 11. Context-aware PII detection?
Look at the entity and nearby text, document type and business purpose. Peter works here suggests a person; Peter Street suggests a location. Apply policy to decide whether to mask, retain or review.

### 12. Correct financial value exists in PDF but answer is wrong. How troubleshoot?
Verify the source value and year. Check extraction, table headers, units, chunking, indexing, retrieval, reranking and final prompt. Find the first stage where the value is lost or changed. Correct that stage and rerun a regression test.

Example: FY2025 revenue is $15m but the answer says $10m from FY2024. Check year metadata and whether the correct table row reached the LLM.

### 13. What is hybrid search?
Hybrid search combines keyword and vector retrieval. Keyword search helps with exact IDs and terms; vector search finds similar meaning. Combine rankings and apply access filters. Useful for policy numbers and financial terms.

### 14. What is reranking?
A reranker scores candidate chunks against the question and reorders them. For example, retrieve 20 candidates and send the best 5 to the LLM. Tune these numbers using evaluation; reranking adds latency and cannot recover missing candidates.

### 15. How evaluate RAG?
Evaluate retrieval and generation separately. Measure recall at K, context precision, faithfulness, answer correctness and citation accuracy. Maintain a test set with expected answers and sources. Use Ragas or DeepEval plus human review. Track latency and cost after every change.

### 16. Semantic vs recursive chunking?
Recursive splitting uses separators such as paragraphs, sentences and spaces to fit a size limit. Semantic splitting uses meaning or topic changes to choose boundaries, often using embeddings. Both can be combined with document structure.

### 17. Advantages and disadvantages?
Recursive splitting is fast, simple and size-controlled but may split related content. Semantic splitting can preserve topic boundaries but costs more and produces variable sizes. Evaluate both on your documents.

### 18. Which chunking for financial documents?
Use structure-aware chunking with recursive splitting for large sections. Preserve table headers, year, currency, units and footnotes. Store page references. Test financial questions against verified values before release.

### 19. Python coding: Top K frequent words
Input: votes, revenue, profit, revenue, cash, profit, revenue, cash; K=3.

Expected: [('revenue', 3), ('profit', 2), ('cash', 2)].

#### Method 1 — Counter
```python
from collections import Counter
words = ['votes', 'revenue', 'profit', 'revenue',
         'cash', 'profit', 'revenue', 'cash']
print(Counter(words).most_common(3))
```
Counter counts each word. most_common(k) returns the K highest counts; ties follow first encounter order.

#### Method 2 — Dictionary, no imports
```python
def top_k_words(words, k):
    if k <= 0:
        return []
    counts = {}
    for word in words:
        counts[word] = counts.get(word, 0) + 1
    return sorted(counts.items(),
                  key=lambda x: x[1], reverse=True)[:k]

print(top_k_words(words, 3))
```
Counting takes O(N) average time. Sorting U unique words takes O(U log U); space O(U). For small K, heap selection can reduce selection time to O(U log K).

#### Equal frequencies
Define a tie rule. Stable sorting preserves first encounter order. For alphabetical ties use:
```python
sorted(counts.items(), key=lambda x: (-x[1], x[0]))[:k]
```
This gives revenue, cash, profit. If the interviewer expects profit before cash, use first encounter order.

---

## Additional interview questions from the earlier discussion

### How many documents and chunks are in your vector database?
Report actual counts. Example: 10,000 documents with an average of 10 chunks gives about 100,000 chunk records. Document count and vector count are different. Explain how you measure both.

### How many chunks do you retrieve?
An example is 20 candidates, reranked to 5 for generation. Tune using recall, answer quality, token cost and latency. These are examples, not defaults.

### Where do you store conversational history?
PostgreSQL can store session ID, user ID, role, message and timestamp. Redis can cache recent messages. Retrieve relevant history for follow-up questions and optionally rewrite the query before search. Limit retention and access; do not send the entire history unnecessarily.

### Why store conversational history?
It helps the chatbot understand follow-ups such as 'Which one has the best battery?' after recommending laptops. LLM requests do not automatically include prior turns. Retrieve the relevant messages by session ID and pass them as context.

## Revision checklist
- Explain what it is, why it is used, how it works and one production issue.
- Use actual project metrics rather than inventing numbers.
- Be ready to explain retrieval quality, document parsing, PII masking, latency and cost.
