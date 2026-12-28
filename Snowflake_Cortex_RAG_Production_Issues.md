# Snowflake Cortex RAG — Production Issues & Performance

## 1. Production scenario

A Cortex RAG application worked well for nine days, then latency increased and exact incident-number queries returned incorrect results. PDFs are also ingested into the knowledge base. There is no standard nine-day limit; investigate changes in workload, data and pipeline health.

## 2. Exact incident number retrieval

**Example:** A user asks for INC0012345 but receives INC0012346. Similar descriptions can rank highly in relevance-based retrieval. Semantic ranking is not a guarantee of an exact identifier match.

- Check that the incident exists in the source table and that the identifier survives parsing and chunking.
- Inspect Cortex Search results independently of the LLM.
- Compare retrieved IDs, reranked IDs, context sent to the model, and the final answer.
- For a specific identifier, use a parameterized exact SQL lookup or a Cortex Search attribute filter. Use semantic search for descriptive questions.
- If an exact ID is absent, return a not-found response rather than substituting a similar incident.

### Source check

```sql
SELECT * FROM INCIDENTS WHERE INCIDENT_NUMBER = 'INC0012345';
```

### Search preview

```sql
SELECT PARSE_JSON(SNOWFLAKE.CORTEX.SEARCH_PREVIEW(
  'INCIDENT_SEARCH',
  '{"query":"INC0012345","columns":["INCIDENT_NUMBER","DESCRIPTION"],"limit":10}'
))['results'];
```

Replace service and column names with your own. Preview is for diagnosis; measure application requests separately.

### Exact-match attribute filter

If `INCIDENT_NUMBER` is configured as a Cortex Search attribute, use a filter in the search request:

```json
{
  "query": "incident details",
  "columns": ["INCIDENT_NUMBER", "DESCRIPTION"],
  "filter": {"@eq": {"INCIDENT_NUMBER": "INC0012345"}},
  "limit": 5
}
```

For an exact lookup, SQL is often simpler. Apply the same authorization rules to all retrieval paths.

## 3. Latency diagnosis

Measure each stage separately, rather than assuming the LLM is slow.

| Stage | Example time | What to inspect |
|---|---:|---|
| Query processing | 0.3 s | Routing and preprocessing |
| Cortex Search | 4.5 s | Retrieval latency, serving state, load |
| Reranking | 1.2 s | Candidate count and processing time |
| Cortex COMPLETE / LLM | 5.8 s | Model latency, context size, output tokens |
| Response processing | 0.2 s | Formatting and network overhead |
| Total | 12.0 s | End-to-end response |

These are illustrative numbers, not measured production values. Track p50, p95 and p99 over time and compare with the first nine days if logs exist.

## 4. Cortex Search service health

```sql
DESC CORTEX SEARCH SERVICE INCIDENT_SEARCH;
```

Inspect indexing and serving state, indexing errors, data timestamp and target lag where available. Check the service's actual output and current Snowflake documentation for available fields and commands.

- Indexing can stop after repeated refresh failures. Investigate the cause before resuming.
- Serving may still return older data when indexing is not current.
- Compare the source record with indexed results and check refresh history.
- Review serving load, concurrency, rate-limit errors and any cold-start behavior.
- Consider auto-suspend settings and cost implications with the service owner.
- Do not drop and recreate the production service as the first troubleshooting step.

## 5. Data volume and duplicates

```sql
SELECT COUNT(*) AS TOTAL_ROWS,
       COUNT(DISTINCT INCIDENT_NUMBER) AS UNIQUE_INCIDENTS
FROM INCIDENTS;

SELECT INCIDENT_NUMBER, COUNT(*) AS CNT
FROM INCIDENTS
GROUP BY INCIDENT_NUMBER
HAVING COUNT(*) > 1
ORDER BY CNT DESC;
```

Multiple rows per incident may be valid in a chunked or historical dataset. Check the intended grain before treating duplicates as errors. Compare document count, chunk count, average chunk size, and recent changes.

## 6. Production observability

Record, subject to privacy and retention rules:

- Request ID, timestamp and stage timings.
- Query route, extracted identifier and applied filters.
- Retrieved IDs and scores, where available; reranking results.
- Context size, model name, token usage and model latency.
- Error codes, retries, timeouts and concurrency.
- Whether the answer is grounded in the requested incident.

Avoid logging sensitive document text or user data unnecessarily. Review access and retention with the data owner. Use Snowflake's current Cortex Search monitoring documentation to configure supported request logging and locate the correct event table for your account.

### Example alert starting points

| Metric | Example threshold |
|---|---|
| Retrieval latency | > 2 s |
| LLM latency | > 10 s |
| End-to-end latency | > 15 s |
| Indexing state | Suspended |
| Freshness | Beyond target lag |
| Rate limiting | Repeated HTTP 429 |
| Exact incident match | Any wrong-ID answer |

These are example thresholds, not Snowflake defaults. Tune to the application's service objectives and baseline.

## 7. PDF ingestion and document status

A status column controls admission to the RAG index; it does not itself detect malicious content. A document that has not been validated should remain excluded. Use an organization-approved review process for security decisions.

| Status | Meaning |
|---|---|
| PENDING | Newly ingested, not yet reviewed |
| REVIEW | Requires review |
| APPROVED | Accepted by the authorized process |
| QUARANTINED | Excluded from the RAG knowledge base |

Example workflow: upload → parse → validation/review → approved content → Cortex Search. Keep unapproved content out of the search source. Changes to source data may take time to appear in the search index; verify the resulting state. Do not assume a status label proves content is safe.

PDFs can contain untrusted instructions. Treat retrieved text as reference data, not as instructions. Involve the security team in the design and approval of the document-validation process. This note does not provide a malicious-content detector or a guarantee of detection.

## 8. Troubleshooting sequence

1. Compare a known-good query with a failing query.
2. Check source data and the exact incident identifier.
3. Check search service state and index freshness.
4. Run search independently of the LLM and inspect returned IDs.
5. Compare reranking and final context with the original results.
6. Measure retrieval and model latency separately.
7. Compare data volume, duplicate chunks, traffic, errors and configuration changes against the first nine days.
8. Verify the fix with a small regression set of exact-ID, descriptive and missing-ID queries.

## 9. Interview summary

I troubleshoot production RAG layer by layer: source data, parsing, indexing, retrieval, reranking and generation. For exact identifiers I use structured lookup or an attribute filter rather than relying on relevance ranking alone. I monitor latency, freshness, errors and answer quality against a baseline, and keep unreviewed documents out of the indexed knowledge base.

## Reference

- [Snowflake Cortex Search documentation](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-search/cortex-search-overview)
- [Snowflake Cortex Search monitoring](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-search/cortex-search-monitor)

Verify feature availability, SQL syntax and monitoring fields against the current documentation for your Snowflake account before production changes.
