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
 
 
 
 
 


## RAG deploymment using azure devops


<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/c1518b64-4842-4672-b8e8-6f2dea768e9a" />


We developed our RAG application using Python, FastAPI and LangChain. We maintain the source code in Azure Repos. Whenever developers merge code into the main branch, Azure DevOps triggers the CI pipeline to build and test the application.

After successful testing, we build a Docker image and push it to Azure Container Registry. The CD pipeline deploys the image to Azure App Service or AKS.

Our application connects to Azure AI Search for vector retrieval and Azure OpenAI for response generation. We use Azure Key Vault for secrets and Application Insights for monitoring.
