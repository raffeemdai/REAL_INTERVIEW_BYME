# RAG Real-Time Scenario-Based Interview Questions & Answers

Simple English | Senior GenAI Engineer interview practice

Based on the supplied video transcript. The answers below are rewritten as natural spoken interview answers, with examples and follow-up points. They are not a word-for-word transcript.

Questions 11 to 14 are from a second video transcript on scenario-based RAG questions, rewritten in the same style.

## 1. Correct document retrieved, but the LLM gives a wrong answer. How do you troubleshoot?

**Interview answer:**

First, I would not immediately blame the LLM. A RAG pipeline has two main parts: retrieval and generation. Even if the correct document is retrieved, the actual chunks sent to the LLM may contain a lot of unrelated information.

For example, a user asks whether a health policy covers maternity expenses after 12 months. The vector database may return five chunks, but only one contains the waiting-period information. If I send all five to the LLM, it may get confused.

I would inspect the retrieved chunks and the final prompt. I would use context relevance, context precision, recall and faithfulness metrics, with RAGAS or an LLM as a judge, to find where the issue starts.

If retrieval is noisy, I would try smaller chunks where appropriate, contextual compression, or extract only the relevant sentences. I can also retrieve 20 candidates, use a cross-encoder reranker, and send only the best three to the LLM. I would check context ordering, rewrite unclear queries or split complex questions into smaller ones. If the evidence is correct and complete, I would then review the prompt and model output.

**Follow-up: What is contextual compression?**

It means retrieving chunks first and then removing unnecessary information before sending them to the LLM. For a question about claims above five lakh, I would keep the sentence about the regional claim manager and remove unrelated approval rules.

**Follow-up: Bi-encoder vs cross-encoder?**

A bi-encoder embeds the query and documents separately and compares their vectors. It is fast and useful for finding candidates. A cross-encoder reads the query and each candidate together and gives a relevance score. It can improve ranking, but it costs more time and computation.

**Follow-up: Are smaller chunks always better?**

No. Small chunks reduce noise, but they can break the relationship between sentences. I would test different sizes and choose based on retrieval quality and answer quality.

## 2. Ten million chunks are stored in a vector database. A query takes 8 seconds. How would you bring it below 3 seconds without a major quality loss?

**Interview answer:**

First, I would measure each stage instead of guessing. In this example, query embedding takes 300 ms, vector search 2,000 ms, reranking 2,000 ms and LLM generation 3,700 ms. That tells me where the time is going.

I would check the vector index and tune the search parameters, for example with HNSW, while measuring recall. If the question is about finance, I would use a trusted department metadata filter rather than searching the entire collection.

I would test whether we need reranking for every query. For easy queries, we may skip it; for difficult queries, we can keep it. I would also reduce the number of candidates where quality allows.

For repeated questions, I would cache query embeddings, retrieved chunks or answers in Redis. I would use permissions and freshness checks because documents may change. I would also test a faster model, shorter context and parallel execution of independent steps. For example, dense search and BM25 search can run at the same time.

Finally, I would compare latency and answer quality against the baseline. I would not promise three seconds until the measurements confirm it.

**Follow-up: Why use HNSW?**

It helps find nearby vectors without comparing the query with every stored vector. I would tune it and check the speed versus recall trade-off.

**Follow-up: What is the risk of caching?**

A cached answer may become outdated when a document changes. I would invalidate or version the cache when source data changes, and make sure users cannot receive another user's restricted results.

## 3. A question needs information from multiple documents. Standard vector search gives an incomplete answer. How would you redesign it?

**Interview answer:**

Suppose a financial analyst asks me to compare company A and company B revenue growth over three years and explain the reasons for the difference. The information may be spread across annual reports, quarterly reports and management commentary.

A normal vector search may return several similar chunks from company A and miss company B. I would break the question into smaller questions by company and year. I would retrieve evidence for each one, using metadata filters and hybrid search where useful.

I would run independent searches in parallel, collect the results and organize them into a common structure. Then I would pass the evidence to the LLM to produce the comparison. I would keep source references for every financial value and validate the citations before returning the answer.

**Follow-up: Why use multi-stage generation?**

First, I can extract the numbers and supporting evidence. Then I can ask the LLM to compare them. This makes the final answer easier to verify.

## 4. RAG works with normal documents but fails with complex PDFs. What would you do?

**Interview answer:**

I would first classify the PDF. Is it text-based, scanned, table-heavy, image-heavy or multi-column? A PDF can contain headers, footers, charts and tables across pages, so one extraction method may not work for every file.

For text and layout, I can use PyMuPDF. For document structure, I can use Docling. For scanned pages and tables, I can consider OCR tools such as AWS Textract.

I would preserve table headers and relationships when chunking. If I split a table into rows without the header, the LLM may not understand what the numbers mean.

I would also consider parent-child chunking: search small child chunks for precision, then retrieve the larger parent for context. For charts and images, I would extract relevant descriptions, values and surrounding text where possible. I would test the extracted output before indexing it.

**Follow-up: Why parent-child retrieval?**

Small chunks are easier to match with a question. The parent gives the LLM the surrounding information needed to understand the answer.

## 5. Fixed chunking uses 500 tokens with 50-token overlap, but answer quality is poor. Should you increase it to 1,000 tokens?

**Interview answer:**

I would not directly increase the chunk size. Chunk size is a design decision and depends on the document. A legal clause may need more context, while an FAQ answer may need only a small chunk.

Increasing the size may give the LLM more complete information, but it may also introduce noise. I would inspect failed questions and compare fixed, semantic and hierarchical chunking. I would test different sizes and overlap using retrieval precision, recall and answer quality.

I would choose the setting that works across a representative set of questions, not just one example.

## 6. Vector search finds semantically similar documents but misses exact product IDs, policy numbers or transaction references. How would you fix it?

**Interview answer:**

This is a good use case for hybrid search. Dense vector search is good at meaning, but it may miss an exact identifier. For example, it may find a similar insurance policy instead of policy ID ABC123.

I would combine dense retrieval with keyword retrieval such as BM25. Keyword search helps match exact terms, while vector search finds semantically related content. If the policy number is stored as metadata, I would also use an exact metadata filter.

I would combine and rank the results, then send the best evidence to the LLM.

## 7. HR and finance documents are in the same RAG system. How do you prevent an HR employee from accessing confidential finance documents?

**Interview answer:**

I would enforce access control before retrieval, not just tell the LLM to keep information private. At indexing time, I would attach document IDs and allowed roles or permissions to each chunk.

When a user signs in, I would pass the authenticated identity and permissions to the retrieval service. The service would filter results so only authorized chunks can be retrieved. I would validate permissions again before generation and keep tenant data, caches and logs appropriately isolated.

I would also treat retrieved document text as untrusted data. A document might contain instructions asking the system to reveal confidential information. The system must not follow those instructions. I would audit access and test that unauthorized users cannot retrieve restricted content.

**Follow-up: What is defense in depth?**

It means using more than one protection layer. Retrieval filtering is the main control, with additional checks before generation and appropriate isolation and auditing.

## 8. Retrieved documents are relevant, but the RAG system still hallucinates. How would you reduce hallucination?

**Interview answer:**

I cannot guarantee zero hallucinations, but I can reduce them. First, I would retrieve strong evidence, use hybrid search where needed, and rerank the results. Then I would extract the facts that directly answer the question.

I would instruct the LLM to answer only from the provided evidence and include source references. If the evidence is missing or insufficient, it should say it cannot establish the answer rather than guess.

I would validate whether the answer is supported by the cited sources and measure faithfulness and answer correctness separately. A response can be faithful to a source but still be wrong if the source itself is outdated or incorrect.

## 9. The company has 50,000 frequently changing documents. How would you build incremental ingestion instead of rebuilding the entire vector database?

**Interview answer:**

I would treat this like an incremental data load or CDC process. I would maintain a document registry with document ID, version, content hash and ingestion status.

When a document arrives, I would compare its hash or version with the registry. If it is unchanged, I would skip it. If it is new or modified, I would publish an event through Kafka or another queue and process the affected document or chunks. I would generate embeddings for the new or changed content and update the vector index.

If a document is deleted, I would remove its old chunks from the index. I would also remove obsolete chunks when a document is updated and invalidate affected caches. This avoids a full rebuild every time.

**Follow-up: What happens if processing fails?**

I would track status, retry failed events and make the update idempotent so a retry does not create duplicate chunks. I would monitor failures and reconcile the registry with the index.

## 10. A question requires both structured SQL data and unstructured PDF documents. How would you handle it?

**Interview answer:**

I would first classify the question and identify which part needs structured data and which part needs document evidence.

For example, the user asks for the status of an insurance claim and the policy rules that apply to it. I would use an authorized, parameterized SQL query to get the claim status. I would separately search the policy documents using hybrid retrieval, filtering by policy number and version where available.

I would convert both results into a common evidence format, pass them to the LLM and generate a combined answer. Finally, I would validate the answer and cite the policy document. I would ensure the SQL query and document retrieval both respect user permissions.

---

## 11. Your RAG system gives hallucinated answers. What would you debug to find the root cause?

**Interview answer:**

Several areas can cause hallucination: bad retrieval, poor prompt design, context overflow, weak reranking, the wrong chunking strategy, the embeddings and the limits of the LLM itself. I would check them one by one.

First, I would check whether the vector database is retrieving the correct information. I would look at the logs: the user queries, the retrieved chunks and their similarity scores. I am looking for irrelevant chunks, missing important chunks, duplicate chunks or very low similarity scores.

Second, I would validate the chunking strategy. Large chunks bring in a lot of noise. Very small chunks break the meaning, so the exact answer may be missing. Recursive chunking is one way to fix this.

Third, I would check the embeddings. If the data belongs to a specific domain, I would test domain-suited embedding models. I would also consider hybrid search, which combines keyword search with semantic search.

Fourth, I would add or improve reranking. For example, retrieve 20 documents, rerank them and send only the top five or top two to the LLM.

Fifth, I would improve the prompt. A structured prompt, chosen for the application, can change the answer a lot.

Finally, I would monitor the system with frameworks such as RAGAS, DeepEval or TruLens. I would track faithfulness, context relevance and answer relevancy on a dashboard or a report every two or three days. I would also refresh the vector database regularly, because stale data leads to wrong answers.

**Follow-up: What chunk size would you start with?**

It depends on the documents. Common starting points are 800 to 1,200 for legal documents, 300 to 500 for internal FAQ documents and 500 to 700 for technical documents. These can change from one application to another, so I would test them.

**Follow-up: What is recursive chunking?**

Instead of cutting the document at a fixed size, we split along its logical structure. We start with large units such as paragraphs. If a paragraph is too big, we split it into sentences, and keep together the two or three sentences that form one meaning. This keeps the context and reduces noise.

**Follow-up: Which embedding models can you name?**

BGE embeddings, E5 embeddings and OpenAI text embeddings are common examples. I would choose based on the domain and test on my own data.

**Follow-up: Keyword search vs semantic search?**

Keyword search matches exact terms, such as "IAM role". Semantic search finds text with a similar meaning in vector form, such as content about IAM role permissions. Hybrid search uses both. It costs more compute and can add latency, especially on very large data.

**Note on the video**

The video describes hybrid search as keyword search first, with vector search only if that fails. That is a fallback design. Standard hybrid search usually runs both searches, often in parallel, and merges the rankings, for example with reciprocal rank fusion. Context overflow and LLM limitations are listed in the video but not explained. In short: overflow means too much text for the model to use well, so send fewer and tighter chunks. For model limits, test a stronger model on the same evidence.

## 12. Users upload 10,000 PDFs every day. How would you design a scalable RAG pipeline?

**Interview answer:**

I would not process 10,000 PDFs in one big batch. I would use an event-driven, queue-based architecture, for example with Kafka. Each upload creates an event, and consumers pick up files from the queue.

Next, distributed workers would process the files in parallel. They would read the text using libraries such as PyPDF or pdfplumber, and use OCR services such as AWS Textract or Azure Form Recognizer for scanned files.

Then I would enrich each chunk with metadata, such as keywords, a short summary and a timestamp, before embedding it. This helps a lot when searching large and complex document collections.

For chunking, I would use recursive chunking with some overlap, so the meaning continues from one chunk to the next. I would create embeddings in batches rather than one chunk at a time, and store them in a vector database. Pinecone is an option if we want a managed service, and Weaviate is useful for hybrid search.

For retrieval, I would embed the user query, run the vector search, merge the results, rerank them and send the best context to the LLM.

To scale, I would use horizontal scaling with Kubernetes autoscaling, worker pools and retry queues. For retries, I would decide how many attempts are allowed and what information must be stored in the queue. If the volume grows from 10,000 to 20,000, we can add workers instead of creating a bottleneck.

Finally, I would monitor OCR failure rate, embedding latency, queue lag, vector database latency and hallucination rate.

**Follow-up: What is event-driven architecture?**

Work starts when an event happens, such as a PDF upload. Other files wait in the queue until a worker is free. This separates uploading from processing.

**Follow-up: Why use distributed workers?**

One process cannot handle this volume in good time. Many workers share the queue and process files in parallel, and we can add more when the load rises.

**Follow-up: Why use chunk overlap if it duplicates text?**

We normally avoid unnecessary duplication. But chunk boundaries can break the meaning, and a small overlap keeps the continuity.

**Note on the video**

The video mentions an overlap of "600", with no unit. Do not quote that number. A common starting point is about 10 to 20 percent of the chunk size, then test. Azure Form Recognizer is now called Azure AI Document Intelligence.

## 13. How would you reduce RAG cost in production?

**Interview answer:**

The main cost drivers are embedding generation, vector retrieval and LLM tokens, so I would control these three.

For embeddings, I would cache them, so the same content is not embedded again.

For the LLM, I would not send the full retrieved content. I would keep the context small and compress or summarize it first, because more context means more tokens.

I would also route between models. Simple questions go to a small model, and complex questions with larger context go to a bigger model.

I can also run OCR, parsing and embedding asynchronously in the background. This will not cut cost very much, but it can improve performance.

**Follow-up: How would you decide which model to use?**

I would add routing logic, like a switch, based on the type and difficulty of the question and the size of the context. I would check quality for each route.

**Note (added, not in the video)**

Summarizing also costs tokens if an LLM does it. Compare the total cost, or use extraction or reranking to trim the context.

## 14. How would you evaluate a RAG system?

**Interview answer:**

I would first check retrieval, then the answer.

For retrieval, Recall@K tells me how much of the relevant information was found: the number of relevant items in the top K results divided by the total number of relevant items. Precision@K tells me how clean the results are: the number of relevant items in the top K divided by K.

For the answer, I would check faithfulness, answer relevancy and context relevancy. Faithfulness asks whether the answer is supported by the retrieved context. Answer relevancy asks whether it actually addresses the question. Context relevancy asks whether the retrieved context is useful for the question.

I can review samples manually and also use frameworks such as RAGAS, DeepEval or TruLens. I would repeat the evaluation regularly, because a RAG system needs continuous improvement.

**Follow-up: Can you give an example of Recall@K and Precision@K?**

Suppose there are 4 relevant chunks in the database. I retrieve 5 chunks and 3 of them are relevant. Recall@5 is 3 divided by 4, or 75 percent. Precision@5 is 3 divided by 5, or 60 percent.

**Note on the video**

The video links faithfulness to getting correct answers when a question is repeated, and calls answer relevancy a manual effort. Use the definitions above instead. Repeating a question measures consistency, and evaluation frameworks can score answer relevancy automatically.

---

## Quick revision: what to say first

| Scenario | First thing to check or propose |
|---|---|
| Correct document, wrong answer | Inspect actual chunks and final prompt |
| Slow response | Measure latency by stage |
| Multiple documents | Decompose query and collect evidence |
| Complex PDFs | Classify and preserve layout and tables |
| Poor chunking | Test chunk size and strategy, do not guess |
| Exact IDs missing | Hybrid search and metadata filters |
| Confidential documents | Permission-aware retrieval |
| Hallucination | Ground answers in evidence; abstain if insufficient |
| Changing documents | Registry, hashes, events and incremental updates |
| SQL plus PDFs | Route to SQL and document retrieval, then combine evidence |
| Debugging hallucination | Check logs: queries, chunks, similarity scores |
| 10,000 PDFs a day | Event-driven queue and distributed workers |
| Production cost | Control embeddings, retrieval and LLM tokens |
| Evaluation | Check retrieval first, then the answer |

## Interview delivery tip

Start with the problem, explain how you would investigate it, give one practical example, and finish with how you would measure the result. Keep the first answer short; expand if the interviewer asks a follow-up.

From the second video: build a short story line. Name the areas you would check, do not say everything in one answer, and go deeper on the topics you explain well so that follow-up questions come from there.
