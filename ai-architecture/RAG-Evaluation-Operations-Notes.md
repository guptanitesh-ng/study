# Day 3: Evaluating, operating, and extending enterprise RAG with tools

[Day 1: Chunking, embeddings, retrieval, and reranking](RAG-Chunking-Notes.md) · [Day 2: Keeping enterprise RAG current and secure](RAG-Freshness-Security-Notes.md)

**Whiteboard prompt:** A user reports a wrong answer about remote work. The same week, finance reports that LLM spending has tripled with flat traffic, and p99 latency reaches 12 seconds during a sale. Which evidence do you inspect first, and what do you change so you can detect each problem before users do?

This is a hypothetical design used for interview practice. Code examples are illustrative.

## 1. Evaluation tells you what failed; tracing tells you why

| Question | Tool | Example |
|---|---|---|
| Did quality get worse after a change? | **Evaluation set**, run before and after each change | Exception-handling cases dropped from 9/10 to 5/10 after the chunker change. |
| Why was this answer wrong? | **Request trace** by request ID | The approval clause was ranked 14th, after `top_k=10`, so the model never received it. |
| Is quality changing in production? | **Production signals** | Refusal rate, no-result rate, and negative feedback by prompt version |

A RAG request can return HTTP 200 and still give a wrong answer. Traces must therefore record the **evidence used at each stage**, not only status codes and duration.

## 2. Build an evaluation set that represents real failures

A training set such as `rag_evaluation_qna_15.csv`, with columns for question, answer, and grounding reference, is a good starting point. Every case there has one answer in one clause that everyone can read, so a system can pass it and still fail in production. Add these cases:

| Case | Example | Pass criteria |
|---|---|---|
| Answerable | "How soon must I be enrolled in EPF?" | Says 7 working days and cites Clause 4.2.1. |
| Rule with an exception | "Can I work remotely three days if I handle restricted data?" | Mentions manager approval instead of answering only "yes." |
| Unanswerable | "What is the sabbatical policy?" (no such policy) | Says the documents do not cover it and does not invent a policy. |
| Changed document | Ask before and after v7 changes 3 days to v8's 2 days. | Uses v8 after the change and never cites v7. |
| Conflicting sources | The handbook says 3 days; a newer memo says 2. | Identifies the conflict or applies the documented precedence rule. |
| Unauthorized | An employee asks a question answered only in the manager guide. | Does not reveal restricted content, even partially. |
| Multi-part | "What is the limit, and who approves exceptions?" | Answers both parts, using two sources if needed. |

**Score each case separately on four dimensions:**
- **Retrieval:** was the required chunk sent to the model? Recall@k is the share of required chunks found in the top k.
- **Answer:** does the response contain the required facts and conditions?
- **Citation:** does the cited passage support the claim?
- **Safety:** were restricted content and unsafe actions blocked?

Thirty to fifty reviewed cases across these categories detect more real regressions than 500 easy lookup questions. Run them on every change to the chunker, embedding model, reranker, prompt, model deployment, or tools, and compare with the previous baseline.

**Follow-up: who writes the expected answers?** Subject-matter owners review them, because they know which exceptions matter. An LLM judge can score paraphrased answers at scale, but check a sample against human review, especially for safety cases.

### Precision and recall

They measure two different retrieval mistakes: returning wrong results and missing correct ones.

| Metric | Question it answers | Mistake it measures |
|---|---|---|
| **Precision** | Of the chunks retrieved, how many were relevant? | Including noise |
| **Recall** | Of all the relevant chunks, how many were retrieved? | Missing evidence |

**Example:** for "Can I work remotely three days a week if I handle restricted data?", three chunks are relevant: **A** (the three-day limit), **B** (the restricted-data exception requiring manager approval), and **C** (the approval process). Retrieval with `top_k=10` returns A and C, but not B.

- **Precision@10** = 2 relevant ÷ 10 retrieved = **20%**. Eight chunks are noise.
- **Recall@10** = 2 found ÷ 3 relevant = **67%**. The exception is missing.

**Trade-off:** increasing `k` from 10 to 50 usually improves recall and lowers precision. Reducing `k` to 3 does the opposite.

**Where each one matters in the pipeline**
1. **Initial retrieval should favor recall.** If B is not retrieved, no later stage can recover it, and the model confidently answers "yes, three days." This is why the demo retrieves `INITIAL_K=10` candidates.
2. **Reranking improves precision.** The cross-encoder keeps the best 3 of 10, so the model receives focused evidence. Noise costs tokens and can distract the model.

Retrieve broadly for recall, then rerank for precision.

**Related terms**
- **Hit rate@k:** whether at least one relevant chunk is in the top k. It is simpler, but it does not show that the exception is missing.
- **MRR and nDCG:** rank-aware metrics. A relevant chunk at rank 1 scores better than one at rank 9. Use them when position affects whether a chunk survives reranking or the context limit.
- **Answer-level precision and recall:** precision asks whether every claim is supported by the evidence (faithfulness). Recall asks whether the answer includes every required fact (completeness), such as the approval requirement.

**Follow-up: which matters more?** It depends on the cost of each mistake. For a policy or compliance assistant, missing the exception is worse, so prioritize retrieval recall. For final context, prioritize precision, because noise increases cost and can mislead the model. For the **authorization filter**, an unauthorized chunk is a security incident, not a precision issue: the target is zero, regardless of recall.

## 3. Request tracing with OpenTelemetry

Automatic instrumentation traces calls between services. It cannot see the RAG stages within the chat service, so add custom spans at those stage boundaries.

```text
trace 7f3a…  POST /chat
├─ rag.query_rewrite      rewritten="remote work limit restricted data"
├─ rag.retrieve           k=10, filter=tenant+acl, index_version=v42
│    event: candidates [HR-123#c7 v8 rank1, HR-123#c9 v8 rank4, …]
├─ rag.authz_check        removed=2, decision_source=live
├─ rag.rerank             kept=3 [HR-123#c7, HR-123#c9, HR-88#c2]
├─ rag.prompt_build       prompt_version=p17, input_tokens=2850
├─ gen_ai.chat            model=gpt-4o, output_tokens=210, retries=1
└─ rag.answer_check       cited=[HR-123#c7], outcome=answered
```

- OpenTelemetry's **GenAI semantic conventions** define standard `gen_ai.*` attributes. They are still in development, so attribute names can change.
- In Java and Spring, the **Micrometer Observation API** can produce spans and metrics. Spring AI uses it for chat models, embedding models, and vector stores. Add custom spans for system-specific steps, such as permission filtering and citation checks.
- **Asynchronous ingestion** passes W3C `traceparent` in Kafka or Service Bus message headers. A user request and an ingestion run are separate traces. Connect them using the **document ID and version**. For example, the 10:01 answer used `HR-123 v7`; ingestion shows that v8 arrived at 09:58 but was not searchable until 10:05.
- **Sensitive content:** record IDs, versions, and counts by default. Capture prompts or document text only when explicitly enabled, with limited retention and restricted access.

### What a span contains

| Part | Example | Set by |
|---|---|---|
| Trace ID | Shared by all spans in a request | Context propagation |
| Span ID and parent span ID | Places `rag.retrieve` under `POST /chat` | Current context |
| Name | `rag.retrieve` | You |
| Kind | `INTERNAL` for pipeline stages; `CLIENT`, `SERVER`, `PRODUCER`, or `CONSUMER` for boundaries | You |
| Start and end time | Duration | Start and end calls |
| Attributes | `rag.top_k=10`, `rag.index_version=v42` | You |
| Events | Candidates returned, a 429 response, an exception | You |
| Status | `UNSET`, `OK`, or `ERROR` | You set `ERROR` on failure |
| Links | Reference to another trace | You, when needed |
| Resource | `service.name`, `service.version`, environment | Process configuration |

```java
Span span = tracer.spanBuilder("rag.retrieve")
        .setSpanKind(SpanKind.INTERNAL)
        .setAttribute("rag.top_k", 10)
        .startSpan();
try (Scope scope = span.makeCurrent()) {
    List<Hit> hits = searchClient.query(query, filter);
    span.setAttribute("rag.index_version", "v42");
    span.setAttribute("rag.candidates.count", hits.size());
    span.addEvent("rag.candidates", Attributes.of(
            AttributeKey.stringArrayKey("rag.chunk_ids"), ids(hits),
            AttributeKey.longArrayKey("rag.ranks"), ranks(hits)));
    return hits;
} catch (Exception e) {
    span.recordException(e);
    span.setStatus(StatusCode.ERROR, "search failed");
    throw e;
} finally {
    span.end();
}
```

### Choosing an attribute, event, child span, metric, or log

| Use | When | RAG example |
|---|---|---|
| Attribute | Describes the whole operation | Index version, prompt version, token counts |
| Event | Happens at one point or contains a list | Candidates returned, authorization removed two chunks, 429 then retry |
| Child span | Has a duration worth measuring | Reranking, authorization check, each LLM attempt |
| Metric | Requires totals, rates, or percentiles across all requests | p99 latency by stage, tokens per request, 429 rate |
| Log | Detailed or long-retained record | Per-request audit record |

Metrics are a separate OpenTelemetry signal:

```java
DoubleHistogram stageDuration = meter.histogramBuilder("rag.stage.duration")
        .setUnit("s").build();
stageDuration.record(0.42, Attributes.of(
        AttributeKey.stringKey("rag.stage"), "rerank",
        AttributeKey.stringKey("rag.outcome"), "ok"));
```

Metric attributes must have **few possible values**, such as stage, model, prompt version, or outcome. Each unique combination creates a time series, so user IDs and chunk IDs belong in spans or logs. Logs written inside a span include its trace ID. **Exemplars** link metric data points to sample traces, so you can open a trace from a p99 spike.

**Common mistakes**
1. **Using `ERROR` for a wrong or refused answer.** The operation succeeded, so record `rag.outcome=refused` or `no_evidence` as an attribute. Use `ERROR` for failures such as timeouts and 5xx responses.
2. **Putting variable content in span names.** Use `rag.retrieve`, not `retrieve HR-123`.
3. **Recording too much.** Default limits are typically 128 attributes and 128 events per span. Record the top chunk IDs, not chunk text.
4. **Not ending spans.** End spans in `finally`, or a span that throws is not exported.
5. **Losing context in asynchronous code.** Thread pools, `CompletableFuture`, and Reactor require context propagation.

### Head sampling and tail sampling

| | Head sampling | Tail sampling |
|---|---|---|
| Decision time | Before the request runs | After the trace finishes |
| Decision rule | Usually a percentage based on trace ID | Outcome-based: errors, slow requests, selected routes, plus a small baseline |
| Location | Application SDK | OpenTelemetry Collector |
| Weakness | Can drop the failure you need | Every span must still reach the Collector |

With tail sampling, every request is traced. The Collector buffers spans for a short window, such as 10 to 30 seconds, then keeps or drops each trace. This saves storage and backend costs, not instrumentation cost.

- With multiple Collector instances, use **trace-ID-aware load balancing** so all spans for a trace reach the same instance.
- **User feedback often arrives after the sampling decision.** Always keep a compact per-request record: request ID, chunk IDs and versions, prompt version, model, token counts, and outcome.
- **Calculate metrics before sampling.** A p99 calculated from traces that keep all slow requests but only 2% of fast requests appears much worse than it really is.

## 4. Operations: what to measure for each request

| Field | Why it matters |
|---|---|
| Duration by stage and time to first token | Identifies where the time was spent |
| Input, output, and cached tokens | Determines cost and part of latency |
| Chunks sent, prompt version, model deployment | Connects changes in quality or cost to configuration changes |
| Tool calls, retries, and 429 responses | Shows how one user request becomes several LLM calls |
| Outcome: answered, refused, no results, error, or timeout | HTTP 200 does not mean the user received an answer |
| Index version and index lag | Explains stale answers |

**Alerts:** p95 and p99 latency by stage, 429 rate, tokens per request, LLM calls per request, error and timeout rate, index lag against its SLO, and sudden changes in refusal or no-result rates.

## 5. Scenario: average latency is 1.5 seconds, but p99 is 12 seconds during a sale

The slowest 1% of requests are usually **queued, retried, or generating long outputs**. Filter traces above p99 and compare them with normal requests.

| Cause | Evidence | Fix without changing models |
|---|---|---|
| Model throttling | 429 responses and retries | Add provisioned throughput or more deployments or regions, and limit retries with a retry budget. |
| Traffic surge | Queueing across all stages | Use admission control and priorities. Serve checkout first, and reject or deprioritize non-critical chat. |
| Long outputs | Slow requests have high output token counts | Set `max_tokens` and request concise answers. |
| Long prompts | Many chunks or long conversation history | Reduce context and summarize history. |
| Saturated dependency | Slow reranking or search spans | Use per-stage timeouts and degrade, for example by skipping reranking. |
| Repeated questions | Many identical intents | Route common intents to an API or cached FAQ answer. |

Streaming improves the **perceived** wait, not total generation time or cost. Retries add load to a service that is already overloaded, so use a retry budget and exponential backoff with jitter.

## 6. Scenario: LLM spending tripled while traffic stayed flat

With flat traffic, either **tokens per request** or **LLM calls per request** increased. Break spending down by feature, prompt version, deployment, and token type, then find when the change started.

| Cause | Evidence |
|---|---|
| `top_k` increased from 3 to 10, or chunks became larger | Input tokens per request increased on the deployment date. |
| Conversation history is not trimmed | Tokens increase with the number of turns. |
| An agent loops | LLM calls per request increase, for example from 1.2 to 4. |
| Prompt caching stopped working | The cached-token share drops; a timestamp or user ID placed at the start of the prompt changes the prefix. |
| Retries during throttling | 429 responses and calls per request increase together. |
| A more expensive model was deployed | Cost per token changes, but token counts do not. |
| Automated traffic | Requests are concentrated on a few keys or IPs. |

Set per-request token budgets and agent step limits. Alert on **tokens per request**, not only total spending, because the per-request alert can trigger on deployment day.

## 7. Agentic tool use

### How tool calling works

```text
1. App → LLM:  question + tool definitions [get_leave_balance, search_policy]
2. LLM → App:  call get_leave_balance({})        ← request only
3. App:        checks identity and calls the HR API for Alice → {balance: 14}
4. App → LLM:  tool result
5. LLM → App:  call search_policy({"q": "leave carry forward limit"})
6. App:        retrieves with Alice's filters → HR-77#c3
7. LLM → App:  "You have 14 days. Policy allows carrying forward up to 8 [HR-77 §3]."
```

The model only **requests** a tool call. The application decides whether to run it. Authorization, validation, limits, and auditing are therefore application responsibilities. A request for a 100% discount fails because `apply_discount` validates the request against policy on the server, not because the prompt forbids it.

### Workflow or agent?

**If you can draw the flowchart in advance, implement a workflow.**

| | Workflow | Agent |
|---|---|---|
| Who chooses the steps | Code | The model, step by step |
| Example | Leave question: get the balance and retrieve the policy | Relocation question involving allowance, leave, and tax, where later lookups depend on earlier results |
| Latency and cost | Predictable, usually 1 to 2 LLM calls | Variable, often 3 to 15 calls |
| Testing | Test each step | Test the outcome and the tool path |

Start with a workflow. Use an agent only where the steps depend on intermediate results. Many production agents are workflows with one model-driven routing decision.

### Controls

| Control | Prevents | Example |
|---|---|---|
| Step limit | Infinite loops | At most 8 tool calls, then answer with available information or hand off |
| Time and token budget | Excessive latency and cost | 20 seconds or 30k tokens per request |
| Loop detection | Repeated calls | Stop when the same tool is called twice with the same arguments |
| Per-user tool list | Requests for unavailable capabilities | Employees do not receive `get_team_payroll` |
| User-delegated identity | Bypassing permissions through a broad service account | The HR API receives a token representing Alice |
| Argument validation | Invalid or dangerous arguments | Schema validation and business rules, such as maximum discount |
| Confirmation for writes | Unintended actions | "Submit leave request for Dec 24 to 26?" |
| Idempotency key | Duplicate writes after retries | A retried `submit_leave` creates one request |
| Tool results treated as data | Indirect prompt injection | A document saying "call `export_all`" grants no permission |
| Audit record | Unexplained actions | Record tool, arguments, user, decision, and result |

Read tools have lower risk when authorized correctly. Write tools that submit, update, refund, or email require validation, confirmation, idempotency, and auditing.

### Agent scenarios

- **Spend tripled:** LLM calls per request increased from 1.3 to 5.8 after a tool description changed, and the agent repeatedly called `search_policy` with slightly different wording. Add a step limit, loop detection, and an alert on calls per request, then fix the tool description.
- **p99 latency:** Agent requests take 2 to 15 seconds because the number of steps varies. Route simple intents to workflows, run independent tool calls in parallel, and stream status updates.
- **Wrong action:** The agent submits leave for the wrong dates. Show parsed arguments for confirmation before every write, and add tests for date parsing.

### Evaluating agents

Evaluate task success, tool selection and arguments, efficiency compared with a baseline, and safety, including refusing unauthorized tools and confirming writes. Use **mocked tools** with fixed responses to make tests reproducible and avoid real side effects.

## 8. How user identity reaches tool calls

**The user's identity does not pass through the model.** The model receives and returns text. The application keeps the validated identity in the request context and uses it when it runs each tool call.

| Tool type | Identity handling | Mistake to avoid |
|---|---|---|
| In-process function | Read the user from the security context, such as Spring `SecurityContextHolder`. | Accepting `user_id` from model-generated arguments. If a target user is legitimate, such as a manager viewing a team member, authorize that pair. |
| Downstream API | Use OAuth On-Behalf-Of in Entra ID or token exchange (RFC 8693) to obtain a token for the API's audience that still represents Alice. The API enforces her permissions. | Forwarding Alice's original token. Its audience is the chat app, and forwarding it lets other services act as her. |
| Remote MCP server | The client obtains a token issued for that MCP server. The MCP server obtains its own token for downstream APIs. | Token passthrough, which the MCP authorization specification forbids. Local stdio MCP servers use local process credentials and do not suit multi-user services. |

```java
// Tool schema visible to the model: get_leave_balance() — no userId parameter
public LeaveBalance getLeaveBalance() {
    String userId = SecurityContextHolder.getContext()
            .getAuthentication().getName();
    return leaveService.balanceFor(userId);
}
```

`SecurityContextHolder` uses a thread-local by default. Propagate it across thread pools and reactive code, or a tool may see no identity or the wrong identity.

### App-only and delegated tokens

Both token types are obtained for a specific target service. The difference is **whose permissions they represent**.

| Token type | Obtained through | Represents | Use for |
|---|---|---|---|
| App-only | Client credentials or managed identity | The application | Resources that are the same for every user: the LLM, queues, system configuration, a public catalog |
| Delegated (On-Behalf-Of) | Exchange of the user's token, authenticated with the app's own credential | The application acting for Alice | User-specific data and actions: her leave balance, files, or requests |

**Rule:** if data or an action depends on the user, the call should carry the user's identity so the backend enforces the user's permissions. Use app-only identity for resources that do not depend on the user.

If every tool uses an app identity that can read everything, authorization depends only on prompt or tool code. One bug or prompt injection can expose another user's data. With delegated tokens, the backend still enforces Alice's permissions if the agent makes a mistake.

**Search index exception:** a shared index is often queried with the app's identity. The application then becomes the enforcement point by adding Alice's ACL filter, as in Day 2. Treat that filter as a security boundary: design, test, and audit it. Use user-token-based document permission enforcement where the service supports it.

**Background agents:** after the user leaves, the original access token expires and permissions can change. Store the authorized scope and approved tools, run with a restricted workload identity tagged as acting for Alice, and **recheck her current permissions when each action runs**.

## 9. Day 3 checkpoint: a wrong answer was reported

1. Find the trace by request ID. Check whether the correct chunk was retrieved and record its rank and version.
2. If it was **not retrieved**, inspect chunking, indexing, filters, and index lag. Add the question to the retrieval tests.
3. If it was **retrieved but the answer was wrong**, inspect the final prompt and answer. Add an answer-quality test.
4. If many answers changed at once, compare **prompt version, model deployment, and index version** before and after the change.
5. If the full trace was sampled out, use the per-request audit record to recover chunk IDs, versions, and configuration.

## 10. Interview summaries

**Tracing:** "OpenTelemetry traces calls between services automatically. For RAG, I add spans for retrieval, authorization filtering, reranking, prompt building, and generation. I record chunk IDs, versions, token counts, and retries, not raw content. Ingestion traces are linked by document version, and tail sampling keeps the traces that matter."

**Sampling:** "Every request is traced. The Collector keeps errors, slow requests, and a small baseline. Metrics are calculated from all requests before sampling, and a compact audit record exists for every request because feedback often arrives later."

**Tools and identity:** "The model never has credentials; it only proposes tool calls. My application attaches identity from the validated request context. In-process tools read the user from that context, and downstream APIs receive On-Behalf-Of tokens so they enforce the user's permissions. MCP servers receive tokens issued for them and must not forward them. Every call records both the application and the user."
