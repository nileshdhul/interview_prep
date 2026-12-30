# interview_prep# Senior AI Engineer: Interview Question Bank

A set of 24 questions for a Head of Engineering interview, grouped into system design, core AI/ML and backend, and leadership. Each question includes a short note on what a strong answer covers.

---

## Part 1: System Design

**1. High-volume transaction categorization**
Design a pipeline that categorizes millions of raw transaction records daily into categories and risk signals.
*Strong answer covers:* A tiered cascade: rules and lookup tables first, then a small fine-tuned model for high-confidence cases, then an LLM only for ambiguous inputs. Include a human review queue for low-confidence predictions and a retraining loop. Trade-off: cost versus accuracy on the long tail.

**2. Release gating for an AI agent**
Design an evaluation suite that gates every prompt, model, or tool change before it reaches production.
*Strong answer covers:* Golden datasets stratified by intent and failure category, deterministic assertions alongside LLM-as-judge grading, mocked tools so side effects don't fire, regression thresholds that block deploys, and canary or shadow rollouts.

**3. RAG over sensitive data**
Design a retrieval-augmented generation system over internal documents and sensitive user data. How do you guarantee access control and data freshness?
*Strong answer covers:* Enforce access through metadata filters at retrieval time, never inside the prompt. Use hybrid retrieval (keyword, dense vectors, and re-ranking). Propagate updates and deletions through change-data-capture pipelines so revoked records disappear quickly. Require citations before returning an answer.

**4. Agent harness with tool calls**
Design the harness for a customer-facing agent that answers account questions and calls tools such as data lookups and calculations. How do you handle retries, loops, and safety?
*Strong answer covers:* Input guardrails for prompt injection and out-of-scope queries, output checks for PII and policy, separation of read and write tools, idempotency keys, step budgets, timeouts with exponential backoff, human approval for high-stakes actions, and session snapshots for replay.

**5. Serving at scale**
Serve an agent and a fine-tuned model to one million users across multiple clouds with strict P95 latency targets. How do you architect model serving?
*Strong answer covers:* When to use frontier APIs versus self-hosted open-weight models with vLLM. KV-cache memory as the concurrency bottleneck. Continuous batching, quantization (FP8, AWQ, GPTQ), and prefix caching. Autoscaling on queue depth and time-to-first-token rather than CPU, with fallback to a smaller model during spikes.

**6. Integrating Python AI services with Java or Go backends**
Your inference services must work with high-throughput Java or Go backend services. How do you define API contracts, handle async I/O, and use queues such as Kafka, SQS, or Airflow?
*Strong answer covers:* Versioned schemas, timeouts and circuit breakers on each call, idempotent consumers, and dead-letter queues. Be honest about the depth of your experience in each language and describe how you would ramp up.

---

## Part 2: Core AI/ML and Backend

**Fine-tuning and distillation**

**7. LoRA versus QLoRA versus full fine-tuning**
When does LoRA hit a ceiling, and how do you choose between it and the alternatives for a large model that must serve many locales?

**8. Distillation from a teacher to a small student model**
How did you handle distribution mismatch? Did you use hard labels, logits, or rationales? How do you keep most of the teacher's accuracy while cutting latency substantially?

**9. Dataset curation and labeling**
How do you build and quality-check a multilingual training dataset? How do you write labeling guidelines and measure inter-annotator agreement with domain reviewers?

**10. LLM versus classical ML**
For structured data or risk scoring, when does gradient-boosted trees (XGBoost or LightGBM) with feature engineering beat a fine-tuned small model?

**Agents and evaluation**

**11. LLM-as-judge bias**
How do you mitigate position bias, verbosity bias, and judge drift in LLM-as-judge grading? How do you calibrate the judge against human labels?

**12. Single-agent versus multi-agent architecture**
Why would a team move from a supervisor-model design to a single planning agent with tool calling? What latency and debugging costs does that trade-off introduce?

**13. Agent memory**
What gets promoted from short-term context to long-term vector memory? How do you handle stale or conflicting memories?

**14. Prompt injection and tool safety**
How do you defend against indirect prompt injection, such as instructions hidden in a document or a transaction memo, when an agent can call tools?

**RAG and retrieval**

**15. Retrieval failure versus generation failure**
How do you tell whether a wrong RAG answer came from retrieving the wrong chunk or from synthesizing the answer badly? Which metrics do you track: Recall@K, MRR, faithfulness?

**16. Hybrid search mechanics**
How do you combine dense-vector, keyword (BM25), and knowledge-graph scores? When would you choose Reciprocal Rank Fusion over weighted score normalization?

**Inference and observability**

**17. Why vLLM is fast**
Explain PagedAttention and continuous batching in plain terms, and how they reduce latency for a served model.

**18. Time to first token versus inter-token latency**
What separates prefill (compute-bound) from decode (memory-bandwidth-bound)? How do you optimize each?

**19. Observability for agent runs**
Which fields do you log for every agent run: trace ID, prompt version, retrieved chunk IDs, tool arguments and latency, token cost, and guardrail triggers? How does that make failures reproducible?

---

## Part 3: Leadership and Behavioral

**20. Setting technical direction**
Tell me about a time you set technical direction or pushed back on a design. What was the outcome?

**21. Offline success, production failure**
Describe a model that looked strong offline but failed in production. What did you change in your evaluation process afterward?

**22. Mentoring and design reviews**
How do you mentor engineers and run design reviews? Give one concrete example.

**23. Experience fit**
Your experience is shorter than the role's stated requirement. Why are you the right person for this role?

**24. First 90 days**
What would you deliver in your first 90 days? Expect to own one model or agent end to end, with an evaluation suite gating its releases.

---

## Preparation Tip

For each answer, name one concrete decision you made and one trade-off you accepted. Be specific about what you don't yet know. A clear, honest gap answer lands better with a Head of Engineering than a vague claim.
