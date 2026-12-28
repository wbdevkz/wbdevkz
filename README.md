# Willi Baymler

**Solution architecture · Java & Kotlin · Banking integrations**

I work on the boundary between business rules and running software. In banking, that has meant designing service boundaries for fraud detection, implementing payment adapters and leading Java development for open APIs.

## Streaming systems

[Pulse · Real-time fraud detection](https://github.com/wbdevkz/fraud-streams) · [Explore the activity map](https://wbdevkz.github.io/fraud-streams/)

Inspect a recorded Kafka Streams run across nine cities. Select an alert to see overlapping rules, compare throughput with p95 latency, and run the live pipeline locally with Java 17.

## Enterprise AI architecture

[Relay · Multi-agent banking](https://github.com/wbdevkz/multi-agent-banking) · [Explore four synthetic transfers](https://wbdevkz.github.io/multi-agent-banking/)

Three local Qwen3 roles review activity, context and conflicting evidence. Try TX-404 to see why a missing device record takes precedence over a model suggestion.

[Trace · Enterprise RAG Lab](https://github.com/wbdevkz/enterprise-rag-lab) · [Try the interactive demo](https://wbdevkz.github.io/enterprise-rag-lab/)

Explore three banking scenarios, inspect the cited evidence and remove a source to see how retrieval changes. The browser preview uses recorded answers. The local version runs Qwen3 with PDF ingestion, BM25 and pgvector.

[Banking AI triage](https://github.com/wbdevkz/banking-ai-triage) · Java 17, Spring Boot, Kafka, Python and local Qwen3

What happens when Kafka delivers the same payment signal twice, or the case changes while an AI assistant is writing? This exercise separates event processing from a read-only RAG agent. Start with the [broker replay test](https://github.com/wbdevkz/banking-ai-triage/blob/main/src/test/java/demo/BankTest.java) and the [citation checks](https://github.com/wbdevkz/banking-ai-triage/blob/main/agent.py).

## Start with a design question

| If you are hiring for | Try this exercise | What to inspect |
|---|---|---|
| Cloud architecture / Python lead | [Cloud control plane](https://github.com/wbdevkz/cloud-control-plane) | Can concurrent provisioning exceed a CPU quota? |
| Backend engineering · Go | [Pipeline events](https://github.com/wbdevkz/pipeline-events) | Can late events undo a finished build? |
| Identity and access · Go | [Access decisions](https://github.com/wbdevkz/access-decisions) | What wins when grants conflict or expire? |
| Developer platforms · Python | [Review queue](https://github.com/wbdevkz/review-queue) | What happens when eight reviewers claim the same item? |
| App distribution · Python | [Release channels](https://github.com/wbdevkz/release-channels) | Can a stale deployment overwrite a rollback? |
| Kubernetes engineering | [Workload reconciler](https://github.com/wbdevkz/workload-reconciler) | How do stale status and shared ownership affect a rollout? |
| OpenStack storage | [Ceph upgrade planner](https://github.com/wbdevkz/ceph-upgrade-planner) | Which host can safely leave a replica set? |
| Web engineering management | [Delivery review](https://github.com/wbdevkz/delivery-review) | Which blocked tasks need a conversation today? |

These are independent portfolio exercises developed with Codex using synthetic examples. Each repository includes runnable tests, design notes and limitations. Infrastructure examples simulate decisions locally. No client code or production data is included.
