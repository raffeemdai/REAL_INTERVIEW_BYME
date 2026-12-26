---
title: "SQL Just Got a Brain: Mastering Snowflake Cortex Functions"
author: Nazeer Syed
author_url: "https://medium.com/@nazeer.td"
published: 2026-03-06
source: Medium
source_url: "https://medium.com/@nazeer.td/nowflake-cortex-ai-functions-the-sql-developers-guide-to-production-ai-702c8608f950"
reading_time: 10 min read
---

# SQL Just Got a Brain: Mastering Snowflake Cortex Functions

![Snowflake Cortex AI Functions](https://miro.medium.com/v2/1*ekk-Zz_mL3OY70jK2u_pNQ.png)

_Snowflake Cortex AI Functions_

## Stop Building ML Pipelines. Start Writing SQL.

_What if you could run a large language model, extract sentiment from a million reviews, redact PII from documents, and generate embeddings for semantic search — all inside a single SQL query, on data that never leaves your warehouse? That’s exactly what Snowflake Cortex AI functions deliver. No Python. No API keys. No model infrastructure. Just SQL._

### What Are Snowflake Cortex AI Functions?

Snowflake Cortex is Snowflake’s fully managed AI layer, baked directly into the platform. Cortex AI functions are SQL-callable functions that execute state-of-the-art language models on your Snowflake data without any model deployment, MLOps overhead, or data egress. Your data never leaves Snowflake’s secure environment.

Here’s the full function family we’ll explore in this post:

![](https://miro.medium.com/v2/1*DC8Ggu-3bhL8-7h_LFbryg.png)

## 1. `AI_COMPLETE` — Your General-Purpose LLM in SQL

**AI_COMPLETE** is the workhorse of the Cortex function family. It sends a prompt to a large language model and returns the response — all within a SQL query. It replaces the older **COMPLETE (SNOWFLAKE.CORTEX)** function and adds image support.

**Signature:**

```
AI_COMPLETE( model, prompt [, options] )
```

### Real-World Example: Automated Product Description Generation

An e-commerce team has a products table with raw attributes but no marketing descriptions. A copywriter would take days. `AI_COMPLETE` does it in seconds.

```
SELECT
  product_id,
  product_name,
  category,
  attributes,
  AI_COMPLETE(
    'claude-3-5-sonnet',
    CONCAT(
      'Write a compelling 10 word product description for an e-commerce listing. ',
      'Product: ', product_name, '. ',
      'Category: ', category, '. ',
      'Key attributes: ', attributes, '. ',
      'Tone: professional but approachable. Do not use hype words like "revolutionary".'
    )
  ) AS marketing_description
FROM products
WHERE marketing_description IS NULL
LIMIT 100;
```

![Results of AI_COMPLETE function.](https://miro.medium.com/v2/1*1gICaVwpJr4Gg-_97iRgkQ.png)

_Results of AI\_COMPLETE function._

## 2. `AI_CLASSIFY` — Zero-Shot Classification Without a Model

**AI_CLASSIFY** assigns text (or images) to one or more user-defined categories without any training data. It’s zero-shot classification with a clean SQL interface. It supersedes **CLASSIFY_TEXT (SNOWFLAKE.CORTEX)** and adds multi-label and image classification.

**Signature:**

```
AI_CLASSIFY( input, categories [, options] )
```

### Real-World Example: Customer Complaint Routing

A telecom company receives thousands of support messages daily. They need to route each one to the right department automatically.

```
WITH classified AS (
  SELECT
    ticket_id,
    customer_id,
    message_body,
    AI_CLASSIFY(
      message_body,
      ['billing_dispute', 'network_outage', 'device_support',
       'account_access', 'upgrade_request', 'general_inquiry']
    ) AS result
  FROM support_messages

)

SELECT
  ticket_id,
  customer_id,
  message_body,
  result:labels[0]::STRING  AS department_route,
FROM classified;
```

![results from AI_CLASSIFY function](https://miro.medium.com/v2/1*hdko2Klay0BiD2YEXyDYvQ.png)

_results from AI\_CLASSIFY function_

## 3. `AI_FILTER` — WHERE Clauses Powered by AI

**AI_FILTER** returns TRUE or FALSE for a given input against a natural language condition. It’s designed to power intelligent WHERE, SELECT, and JOIN … ON clauses — turning subjective filtering criteria into executable SQL logic.

**Signature:**

```
AI_FILTER( input, condition )
```

### Real-World Example: Finding Churn-Risk Reviews

Traditional keyword-based filtering misses nuance. “I might switch providers” doesn’t contain the word “cancel” but is clearly a churn signal.

```

SELECT
  review_id,
  customer_id,
  review_text,
  created_at,
  AI_FILTER(concat('The customer expresses serious dissatisfaction to cancel their subscription:', review_text))
FROM customer_reviews
```

![Result of AI_FILTER function](https://miro.medium.com/v2/1*ArqFACRyHB1PySaEnt5BCw.png)

_Result of AI\_FILTER function_

## 4. `AI_AGG` — Aggregate Insights Across Thousands of Rows

**AI_AGG** is one of the most impressive functions in the suite. It aggregates a text column across multiple rows and returns an AI-generated insight based on your prompt — and critically, it is **not subject to context window limitations**. Snowflake handles the chunking and synthesis internally.

**Signature:**

```
AI_AGG( text_column, prompt )
```

### Real-World Example: Executive Summary of All Customer Feedback This Quarter

```
SELECT
  product_line,
  COUNT(*) AS review_count,
  AVG(rating) AS avg_rating,
  AI_AGG(
    review_text,
    'Summarize the main themes in this collection of customer reviews in 3 words. Identify the top 3 recurring complaints and top 3 recurring compliments. Format your response with clear headings for Complaints and Compliments.'
  ) AS executive_summary
FROM customer_reviews
  group by 1
;
```

![Results from AI_AGG function](https://miro.medium.com/v2/1*i_jrPaoAwz4n_SjlxKknfw.png)

_Results from AI\_AGG function_

## 5. `AI_EMBED` — Semantic Search and Vector Similarity

**AI_EMBED** generates a dense vector embedding for text or image input. Embeddings represent semantic meaning as a numeric vector, enabling similarity search, clustering, deduplication, and recommendation features. It replaces EMBED_TEXT_1024 (SNOWFLAKE.CORTEX).

**Signature:**

```
AI_EMBED( model, input )
```

### Real-World Example: Semantic Search Over a Knowledge Base

Traditional `LIKE` search misses meaning. Embedding-based search finds semantically similar results even when exact words don't match.

```sql
-- Step 1: Pre-compute embeddings for your knowledge base (run once)
UPDATE knowledge_base_articles
SET embedding = AI_EMBED('snowflake-arctic-embed-l-v2.0', content)
WHERE embedding IS NULL;

-- Step 2: Semantic search at query time
WITH query_embedding AS (
  SELECT AI_EMBED('snowflake-arctic-embed-l-v2.0', 'how do I reset my two-factor authentication?') AS q_vec
)
SELECT
  a.article_id,
  a.title,
  a.content,
  VECTOR_COSINE_SIMILARITY(a.embedding, q.q_vec) AS relevance_score
FROM knowledge_base_articles a
CROSS JOIN query_embedding q
ORDER BY relevance_score DESC
```

![AI_EMBED function](https://miro.medium.com/v2/1*nbZwp6qczyIwSMjaXzsBCA.png)

_AI\_EMBED function_

## 6. `AI_EXTRACT` — Pull Structured Data from Unstructured Text

**AI_EXTRACT** reads an input — text, images, documents — and extracts specific fields you define. It's essentially a schema-on-read approach for unstructured data, and it supersedes **SNOWFLAKE.CORTEX.EXTRACT_ANSWER**.

**Signature:**

```
AI_EXTRACT( input, fields )
```

### Real-World Example: Parsing Invoice Data from Email Body Text

Finance teams often receive invoices as plain-text emails. `AI_EXTRACT` turns them into structured records:

Source table data looks like this

```sql
select * from finance_emails;
```

![Source Table](https://miro.medium.com/v2/1*Pg0akhEQVsqI0VHFJxmKbg.png)

_Source Table_

```sql
with tmp as (
SELECT
  email_id,
  sender_email,
  AI_EXTRACT(
    email_body,
    ['vendor_name', 'invoice_number', 'invoice_date', 'total_amount', 'due_date', 'line_items']
  ) AS extracted_invoice_data
FROM finance_emails
  )
select 
sender_email,
extracted_invoice_data:response:due_date :: string as due_date,
extracted_invoice_data:response:invoice_number :: string as invoice_number,
extracted_invoice_data:response:invoice_date :: string as invoice_date,
extracted_invoice_data:response:total_amount :: string as total_amount,
extracted_invoice_data:response:due_date :: string as due_date,
extracted_invoice_data:response:line_items :: string as line_items
from tmp
```

![Results from AI_EXTRACT FUNCTION](https://miro.medium.com/v2/1*MUFQ4CC7jwzZeZ79u6n9EA.png)

_Results from AI\_EXTRACT FUNCTION_

## 7. `AI_SENTIMENT` — Sentiment Analysis at Warehouse Scale

**AI_SENTIMENT** returns the emotional tone of a text input — positive, negative, neutral, or mixed — along with a confidence score. It replaces **SNOWFLAKE.CORTEX.SENTIMENT**.

**Signature:**

```
AI_SENTIMENT( text )
```

### Real-World Example: Real-Time NPS Driver Analysis

```
SELECT
  survey_response_id,
  customer_segment,
  nps_score,
  verbatim_comment,
  AI_SENTIMENT(verbatim_comment):categories[0]:sentiment
FROM nps_survey_responses;
```

![Results of AI_SENTIMENT Function](https://miro.medium.com/v2/1*P6ZYOi4HPeytP20Mn5214g.png)

_Results of AI\_SENTIMENT Function_

## 8. `AI_SUMMARIZE_AGG` and `SUMMARIZE` — Text Summarization at Any Scale

**SUMMERIZE**creates a summary of a single text block. **AI_SUMMERIZE_AGG** does the same across multiple rows — aggregating them first, then summarizing — without context window restrictions.

#### Get Nazeer Syed’s stories in your inbox

**Signature:**

```
SUMMARIZE( text )
AI_SUMMARIZE_AGG( text_column )
```

```
SELECT
  incident_id,
  title,
  full_incident_report,
  SNOWFLAKE.CORTEX.SUMMARIZE(full_incident_report) AS executive_summary
FROM incident_reports
```

![SUMMERIZE function](https://miro.medium.com/v2/1*I3k9d8HWC_wV5mOJUW8e3w.png)

_SUMMERIZE function_

✅ **Side-by-Side: Full Report + Executive Summary**

```
--FULL_INCIDENT_REPORT

At 03:12 UTC the primary database cluster became unavailable due to storage exhaustion. 
             Multiple customer transactions failed. Engineering initiated failover to standby node. 
             Root cause analysis indicates misconfigured auto-scaling thresholds. 
             Remediation included scaling storage and adjusting monitoring alerts. 
             Total impact duration was 47 minutes affecting 35% of users.

--EXECUTIVE_SUMMARY
At 03:12 UTC, the primary database cluster became unavailable due to storage exhaustion, causing transaction failures. 
Engineers initiated a failover to a standby node. 
The root cause was misconfigured auto-scaling thresholds. 
Remediation involved scaling storage and adjusting monitoring alerts. 
The incident affected 35% of users and lasted for 47 minutes.
```

**Real-World Example: Account Health Summary for Sales Teams**

source table :

```sql
select * FROM incident_reports
```

![Source Table](https://miro.medium.com/v2/1*I69vittQorqdTpXOrEYsFQ.png)

_Source Table_

```
SELECT
  AI_SUMMARIZE_AGG(
    CONCAT('Incident: ', title, '. Summary: ', SNOWFLAKE.CORTEX.SUMMARIZE(full_incident_report))
  ) AS overnight_briefing
FROM incident_reports
  ;
```

![Results from AI_SUMMARIZE_AGG Function](https://miro.medium.com/v2/1*c2WBJdNEqYUCD_CkIVlxOw.png)

_Results from AI\_SUMMARIZE\_AGG Function_

## 9. `AI_SIMILARITY` — Compare Any Two Inputs Semantically

`AI_SIMILARITY` computes the semantic similarity between two inputs without you needing to generate and store embeddings separately. It's a convenience function for one-off comparisons.

**Signature:**

```
AI_SIMILARITY( input1, input2 [, model] )
```

### Real-World Example: Detecting Duplicate Support Tickets

```
SELECT
  a.ticket_id AS ticket_a,
  b.ticket_id AS ticket_b,
  a.subject AS subject_a,
  b.subject AS subject_b,
  AI_SIMILARITY(a.description, b.description) AS similarity
FROM support_tickets a
JOIN support_tickets b
  ON a.ticket_id < b.ticket_id
  AND a.customer_id = b.customer_id  -- same customer
  AND DATEDIFF('hour', a.created_at, b.created_at) <= 24  -- within 24 hours
WHERE AI_SIMILARITY(a.description, b.description) > 0.88
ORDER BY similarity DESC;
```

![Results from AI_SIMILARITY Function](https://miro.medium.com/v2/1*_FQbfiY0Zs5WJusOnNx6EA.png)

_Results from AI\_SIMILARITY Function_

## 10. `AI_TRANSCRIBE` — Audio and Video Transcription from a Stage

`AI_TRANSCRIBE` processes audio and video files stored in a Snowflake stage and returns structured transcription output including text, timestamps, and speaker diarization.

**Signature:**

```
AI_TRANSCRIBE( file_reference [, options] )
```

### Real-World Example: Sales Call Analysis Pipeline

```
-- Transcribe all sales calls from the last 7 days
SELECT
  call_id,
  sales_rep_id,
  customer_account_id,
  call_date,
  AI_TRANSCRIBE(
    BUILD_SCOPED_FILE_URL(@sales_call_recordings, call_filename),
    { 'language': 'en', 'diarize': true }
  ) AS transcription
FROM sales_call_metadata
WHERE call_date >= CURRENT_DATE - 7
  AND transcription IS NULL;
```

The **‘diarize’: true** option labels each utterance by speaker — critical for separating the sales rep's pitch from the customer's objection.

## 11. `AI_PARSE_DOCUMENT` — OCR and Layout Extraction from Documents

**AI_PARSE_DOCUMENT** reads documents from a Snowflake stage — PDFs, images, scanned files — and extracts text using OCR, with an optional layout mode that preserves document structure. It replaces **SNOWFLAKE.PARSE.DOCUMENT**.

**Signature:**

```
AI_PARSE_DOCUMENT( file_reference, { 'mode': 'OCR' | 'LAYOUT' } )
```

### Real-World Example: Automated Contract Clause Extraction

sql

```
WITH parsed_contracts AS (
  SELECT
    contract_id,
    vendor_name,
    AI_PARSE_DOCUMENT(
      BUILD_SCOPED_FILE_URL(@vendor_contracts, file_path),
      { 'mode': 'LAYOUT' }
    ) :content::TEXT AS contract_text
  FROM vendor_contract_registry
  WHERE parsed_at IS NULL
)
SELECT
  contract_id,
  vendor_name,
  AI_EXTRACT(
    contract_text,
    ['effective_date', 'expiration_date', 'auto_renewal_clause',
     'termination_notice_days', 'total_contract_value', 'sla_terms',
     'governing_law', 'payment_terms']
  ) AS extracted_clauses,
  AI_FILTER(
    contract_text,
    'The contract contains any indemnification clause that places unlimited liability on our company'
  ) AS unlimited_liability_flag
FROM parsed_contracts;
```

LAYOUT mode is especially useful here — it preserves section headers, numbered clauses, and table structures from the original PDF.

## 12. `AI_REDACT` — Remove PII Before It Touches the Wrong Eyes

**AI_REDACT** identifies and removes personally identifiable information from text — names, email addresses, phone numbers, SSNs, financial account numbers, and more — replacing them with placeholders.

**Signature:**

```
AI_REDACT( text [, options] )
```

### Real-World Example: Creating GDPR-Compliant Analytics Datasets

Your raw customer feedback table contains PII. Before sharing it with an external analytics partner or loading it into a less-secure environment:

```sql
CREATE TABLE customer_reviews_redacted AS
SELECT
  review_id,
  product_id,
  rating,
  review_date,
  AI_REDACT(review_text) AS review_text_clean,
  AI_SENTIMENT(review_text) :sentiment::STRING AS sentiment
FROM customer_reviews_raw;
```

**source data**:

![](https://miro.medium.com/v2/1*kqzSibkwm4uEDDfXg1YyBg.png)

**Redacted Data:**

![](https://miro.medium.com/v2/1*qqePWaN5vs5ORzXCjt6JAw.png)

## 13. `AI_TRANSLATE` — Multi-Language Support Without an External API

`AI_TRANSLATE` translates text between supported languages, replacing the older `TRANSLATE (SNOWFLAKE.CORTEX)` function.

**Signature:**

```
AI_TRANSLATE( text, source_language, target_language )
```

### Real-World Example: Globalizing a Product Review Pipeline

Your marketplace operates in 12 countries. Analysts only read English. Rather than routing reviews to a translation API and back:

**Source table with multiple languages:**

![](https://miro.medium.com/v2/1*Lb_rV8x2qXFQmUP8aifjHQ.png)

**query for AI_TRANSLATE:**

```
SELECT
  review_id,
  source_language,
  original_review_text,
  AI_TRANSLATE(original_review_text, source_language, 'en') AS review_in_english
FROM product_reviews_international
WHERE source_language != 'en'
```

![](https://miro.medium.com/v2/1*AkWMD32IEV3N46zKskBxcQ.png)

## Performance Tips and Best Practices

**Materialize results, don’t re-compute.** Cortex functions consume credits. Run them once and persist results to a table rather than calling them repeatedly in downstream queries.

sql

```sql
-- Compute once
ALTER TABLE reviews ADD COLUMN sentiment VARCHAR;
UPDATE reviews SET sentiment = AI_SENTIMENT(review_text) :sentiment::STRING WHERE sentiment IS NULL;

-- Query the column, not the function
SELECT sentiment, COUNT(*) FROM reviews GROUP BY sentiment;
```

**Use incremental processing patterns.** Add a `cortex_processed_at` timestamp to your tables and only run Cortex functions on new rows:

```
WHERE cortex_processed_at IS NULL
OR cortex_processed_at < updated_at
```

**Chain functions wisely.** Some function calls are more expensive than others. `AI_COMPLETE` with a large model costs more per row than `AI_SENTIMENT`. Structure your pipelines so cheap filters run first, reducing the rows passed to expensive completions.

**Use**`AI_FILTER`**as a pre-screen.** Before running `AI_COMPLETE` on a million rows, use `AI_FILTER` to narrow the dataset to only the rows that need generative treatment.

sql

```
-- Pre-screen with AI_FILTER before running the expensive AI_COMPLETE
WHERE AI_FILTER(ticket_body, 'This ticket requires a personalized, non-templated response')
```

### Conclusion

Snowflake Cortex AI functions represent a genuine paradigm shift for data teams. The traditional model — export data to Python, call an API, re-import results, manage dependencies, handle rate limits — is replaced by a single SQL function call that runs at warehouse scale on data that never moves.

The most powerful thing about Cortex isn’t any individual function — it’s that all of them work together in a single query, on the same data, in the same transaction, with the governance and access controls you’ve already configured in Snowflake.

Found this useful? 👏 Clap it so that more people can find it, and follow me on [Linkedin](https://www.linkedin.com/in/nsyed9/) for more content on data engineering and AI. See you there.
