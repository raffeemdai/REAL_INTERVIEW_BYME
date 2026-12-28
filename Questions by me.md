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
