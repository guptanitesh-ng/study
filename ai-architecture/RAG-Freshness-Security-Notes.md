# Day 2: Keeping enterprise RAG current and secure

[Day 1: Chunking, embeddings, retrieval, and reranking](RAG-Chunking-Notes.md) · **Next: [Day 3: Evaluation, operations, and agentic tools](RAG-Evaluation-Operations-Notes.md)**

**Whiteboard prompt:** A policy owner changes the remote-work allowance from three days to two. Later, Alice loses access to the policy. Her next question hits an answer cache. Which component prevents the wrong answer in each case?

This is a hypothetical design. Think of the index as an Elasticsearch projection: it helps find evidence, but it does not own the policy or decide who may read it.

## 1. Start with two clocks, not with Kafka

Ask the policy owner **how long the old text may be served**, and the security owner **how soon a revoked reader must be denied**. Change frequency determines how much work ingestion does; the consequence of a stale read determines how quickly changes must take effect.

| Corpus | Practical choice | Why |
|---|---|---|
| Public product manuals | Index on release or periodically. Provide a way to block a withdrawn safety notice sooner if required. | No per-reader document check; even an infrequently edited notice can need urgent withdrawal. |
| Common employee handbook | If the business accepts yesterday's text, sync nightly. Separately enforce current staff access according to the offboarding requirement. | Content freshness and who can read it are different questions. |
| Confidential deal room | Index text asynchronously. If removal must apply to the next request, verify access with a sufficiently current authority before disclosing evidence or a cached answer. | An adviser removed at 10:00 must not see the deal price at 10:01 just because the memo itself hasn't changed. |

For one SharePoint library, start with a worker polling [Microsoft Graph drive delta](https://learn.microsoft.com/en-us/graph/api/driveitem-delta?view=graph-rest-1.0). Follow the pages, process changes and deletion markers, and save the next checkpoint after successful processing. Retrying the same page must be safe. Reconcile source and index periodically to repair gaps. A document change feed is not proof of current group membership.

Introduce a queue or broker for a concrete need: absorb bursts, retry expensive ingestion, or replay a stream for multiple consumers. A revocation sitting safely in Kafka is still **not enforced** by an indexer five minutes behind. Measure time from source change to searchable version, not just queue depth.

## 2. A text edit, a deletion, and a permission change are different jobs

Persist a stable source ID (scoped to the tenant), source version, chunk key, and source location with each chunk. If access differs by section, preserve that boundary when chunking. An embedding represents meaning; it cannot tell you which original file owns it.

| Source change | What the worker does | Failure to guard against |
|---|---|---|
| `HR-123` v7 becomes v8 | Fetch v8, parse and chunk it. Stage the new chunks; switch retrieval to v8 once ready, then retire v7. | A half-published version could omit the exception. A delayed v7 job must not make v7 active again. |
| `HR-123` is deleted | Mark the source ID deleted, stop serving its chunks, invalidate dependent caches, then clean up indexed records. **Nothing to embed.** | Keep a versioned deletion marker (tombstone), or check authoritative state, so an older retry cannot resurrect the policy. A missed delete requires reconciliation. |
| Alice loses permission | Update the authorization state and any derived access filters. Check cached and expanded evidence too. **No text change, no new vectors.** | A stale allow decision can leak through an answer cache even if search now correctly denies access. |

**Can I identify just the changed chunks?** A change feed may tell you only that the file changed. For a five-page policy, re-chunk the file and rebuild its vectors: simple and usually cheap. If embedding is expensive, hash the *exact embedding input* (including any heading prefix) and match it under the same model version and settings. Reuse unchanged vectors, but write the new version's source metadata. If the edited sentence appears in two overlapping chunks, both change. Inserting a paragraph may shift many boundaries; chunk position alone is not identity.

**What protects a request before cleanup?** The serving path can discard candidates whose parent is deleted or whose version is no longer active, before sending text to the reranker or model. That only works **after** the status change is known. If the business cannot tolerate the sync window, verify current source status at read time or use a status service with the required consistency. If it cannot confirm eligibility, omit that evidence rather than guess.

## 3. Finding every chunk of a document without similarity search

There are two lookup directions: **hit to source** for citations, **source to all chunks** for updates and deletes. Never issue a nearest-neighbor query to discover which chunks to delete: a top-ten result cannot reliably enumerate a document's eleven chunks.

| Backend | How `HR-123` leads to its chunks |
|---|---|
| PostgreSQL with pgvector | Keep `source_doc_id`, `version`, text, and vector as columns. Use exact SQL predicates or a join to the active document record for eligibility; use vector distance only for relevance. |
| FAISS | Raw hits are numeric labels. The application or wrapper maps label to chunk text and source; maintain a reverse map from source ID to chunk IDs. Removal support depends on index type, and some flat indexes shift positions after removal. For the small training demo, rebuilding from surviving documents is simpler. [FAISS ID/removal semantics](https://github.com/facebookresearch/faiss/wiki/Special-operations-on-indexes) |
| Elasticsearch | Index each chunk as a search document with its own `_id` and `source_doc_id` as a `keyword`. An exact `term` query finds all matching chunks; the same criterion works with [delete by query](https://www.elastic.co/docs/api/elasticsearch/operation/operation-delete-by-query). Include tenant scope when needed. |
| Azure AI Search | Give each chunk a unique key and a filterable `source_doc_id`. In a push-indexing design, filter by the source ID, enumerate the matching keys across pages, and [delete by those keys](https://learn.microsoft.com/en-us/azure/search/search-how-to-delete-documents). The filter finds the children; the keys identify what to delete. |

In the Day 1 LangChain demo, `similarity_search()` returns a `Document` because the wrapper resolves a FAISS hit through its document store, not because FAISS decoded the PDF name from the vector.

## 4. The 10:01 request: check the path that actually runs

Alice was removed at 10:00. At 10:01 she repeats yesterday's question.

- **Search miss in the answer cache:** authenticate Alice; apply trusted tenant and access filters on keyword and vector retrieval. For strict revocation, batch-check the distinct source IDs at the appropriate permission granularity before an external reranker or model receives text. Ten chunks from two documents may mean only two checks. Expanded parent text and citations must respect the same boundaries.
- **Answer cache hit:** search never runs. The cache handler checks the current eligibility of **all source documents supplied to the model**, not just the cited ones. If any is denied, discard the whole cached answer: hiding its citation does not remove the confidential sentence. Regenerate from permitted evidence if available.
- **Authority unavailable:** do not use evidence or return a sensitive cached answer whose access cannot be established. If nothing sufficient remains, say the answer is unavailable.

“Live” describes the guarantee, not necessarily a network hop per chunk. An authorization service may safely reuse a decision if it can establish that the decision reflects the required permission changes. A five-minute TTL alone cannot promise next-request revocation. [Google's Zanzibar paper](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/) illustrates how consistency guarantees and caching can coexist.

## 5. Cache what repeats, not every question

| What repeats? | Candidate design | Main trap |
|---|---|---|
| Same request under the same scope | Exact answer cache, keyed by effective question, relevant conversation context, trusted scope, and configuration version. | Free-text or voice requests can produce mostly one-off keys. Including a user ID doesn't prove the user still has access. |
| Same meaning, different wording | Semantic answer cache: search embeddings of previous **questions**, then determine whether the candidate answer is safe to reuse. | “Can employees work remotely?” and “Can contractors work remotely?” may retrieve the same passage but require opposite answers. Measure wrong hits, not just hit rate. |
| Same stable FAQ intent | Route a button or an unambiguous spoken request to a canonical FAQ ID and approved answer for the right product and audience. | This is intent routing, not reuse of an arbitrary past model answer. Ambiguous or personalized requests take the normal path. |
| Same expensive retrieval or rerank | Cache a bounded, ordered list of chunk IDs and versions. Recheck eligibility, then load text. On stale or denied hits, retrieve again. | Saves retrieval work, not generation. Per-replica caches duplicate memory; a shared cache costs a network hop. |

**How do I look up an answer by question but invalidate it by document?** Use a primary entry such as `answer:K` containing text and dependencies `[HR-123:v8, HR-456:v3]`. For targeted eviction, maintain reverse sets such as `depends:HR-123 -> {K, ...}`. On change, evict dependent entries; expire or clean up reverse references as entries disappear. A reverse lookup by *permission ID* is not always necessary: on-hit authorization can handle a group change even if neither document changed. A newly added policy won't be in any old dependency set; use a collection version or accepted expiry window when new evidence changes old answers.

**Is caching worth the memory?** Don't enable it by default. Measure repeats within a safely reusable scope and the cost actually avoided. Bound memory by bytes with eviction, use TTL for lifetime, and avoid admitting every one-off answer. TTL alone doesn't bound a burst; a bounded cache with no hits still wastes work. For a voice assistant with ten popular FAQs and a long tail, route those FAQs before adding a general answer cache.

## 6. Indirect prompt injection: permission is not intent

A user asks about remote work. A retrieved policy tells the assistant to request payroll records. This is **indirect prompt injection**: the instruction came through retrieved data, not the user. Source text can be relevant evidence without being authorized to direct the application.

For a policy-only workflow, do not expose a payroll tool. In a broader workflow, the model may *propose* a call; the application checks that the operation fits the user-requested task, validates arguments, and enforces the authenticated identity's permissions on the specific resources. The underlying service enforces access too. Delimit retrieved text as data, but do not rely on the model obeying that delimiter. The decisive follow-up is the **payroll administrator**: they might have permission to read salaries, but asking about remote work did not authorize a salary lookup.

## Whiteboard rehearsal: name the component and the decision

1. **The indexer receives v8 twice, then v7.** Explain how retries do no harm and how the publisher prevents a version regression.
2. **The source deleted a policy; its vector is still searchable.** Point to the document ID, the status check before evidence leaves the service, and the cleanup worker. Say what changes if the delete event was missed entirely.
3. **Alice's question hits a cached answer after revocation.** Point to the cache handler, not just the retriever. Name what it checks and what it refuses to return.
4. **A malicious document persuades the model to request salaries.** Assume the model followed the instruction. Explain why the application still does not execute the call.

**Interview close:** "I'd agree separate limits for stale content and stale access. I'd sync documents incrementally, trace each chunk to its source, and use current eligibility checks where a delayed update could disclose protected content. Then I'd test the paths that skip the normal flow: a retry after deletion, a cache hit after revocation, and a tool request that came from a document rather than the user."
