# Willi Baymler

**Solution Architecture · Java & Kotlin · Technical Leadership · Banking & Fintech · Enterprise AI**

I work on the boundary between business rules and running software. In banking, that has meant designing service boundaries for fraud detection, implementing payment adapters and leading Java development for open APIs.

I like to start design reviews with a failure case. If the caller retries a payment, which component can prove that the first request succeeded? When an AI assistant cites a policy, can a reviewer trace the answer to the document that was in force?

I’m interested in solution architecture, senior backend engineering and technical lead roles, especially on teams building distributed financial systems or integrating AI into existing products.

## Java backend engineering

I use Java to make the decisions behind a service explicit. In a payment flow, I want to know who owns the balance, which writes belong in one transaction and what another consumer will see after a retry. Those questions shape the API contract, the storage model and the tests.

**Project stack** · Java 17–21 · Spring Boot · Spring JDBC · Kafka Streams · Maven · JUnit 5 · GitHub Actions

| Start here | Read the implementation | Verify the behaviour |
|---|---|---|
| Concurrent payments | [Wallet row lock and request keys](https://github.com/wbdevkz/java-backend-lab/blob/main/src/main/java/lab/Debits.java) | [Eight workers, one wallet](https://github.com/wbdevkz/java-backend-lab/blob/main/src/test/java/lab/LabTest.java) |
| Stateful stream processing | [Kafka Streams processor and state store](https://github.com/wbdevkz/fraud-streams/blob/main/src/main/java/demo/Detector.java) | [Stream integration test](https://github.com/wbdevkz/fraud-streams/blob/main/src/test/java/demo/StreamTest.java) |
| Payment event replay | [Spring Kafka listener and JDBC inbox](https://github.com/wbdevkz/banking-ai-triage/blob/main/src/main/java/demo/Bank.java) | [Duplicate and conflicting signals](https://github.com/wbdevkz/banking-ai-triage/blob/main/src/test/java/demo/BankTest.java) |

### Try a concurrency experiment

[Java Backend Lab](https://github.com/wbdevkz/java-backend-lab) · [Compare two runs](https://wbdevkz.github.io/java-backend-lab/#Debits)

Eight requests arrive at once. Switch between a shared request key and independent keys to see how the wallet balance changes. Follow the [transaction boundary](https://github.com/wbdevkz/java-backend-lab/blob/main/src/main/java/lab/Debits.java) into the Spring Boot code and run the concurrency tests locally.

With one key, seven callers see a replay. With independent keys, three debits succeed and five encounter insufficient funds. The lab records only successful requests. In a production design I would also agree with the client on how long keys live and whether a declined request should ever be retried.

### Streaming systems

[Pulse · Real-time fraud detection](https://github.com/wbdevkz/fraud-streams) · [Explore the activity map](https://wbdevkz.github.io/fraud-streams/)

Inspect a recorded Kafka Streams run across nine cities. Select an alert to see overlapping rules, compare throughput with p95 latency, and run the live pipeline locally on the JVM.

## Enterprise AI architecture

I keep the model’s role narrow. A model can prioritize a finding or select evidence. Java checks which choices are allowed and what should happen when evidence is missing.

| Java implementation | What to try |
|---|---|
| [Multi-agent banking](https://github.com/wbdevkz/multi-agent-banking/tree/main/java) | Give the reviewer a valid suggestion while device data is missing. The evidence gap still comes first. |
| [Enterprise RAG](https://github.com/wbdevkz/enterprise-rag-lab/tree/main/java) | Rank passages with BM25. Reject a fabricated quote even when the document ID is correct. |
| [Payment policy reviewer](https://github.com/wbdevkz/banking-ai-triage/tree/main/java) | Change the case revision during inference and discard the draft. |
| [AI code review](https://github.com/wbdevkz/ai-code-review-java/tree/main/java) | Rank findings from a Java patch without passing source lines to the model. |

Run `sh java/run.sh` from any of these four repositories. Each CLI includes offline checks and an optional local model adapter. The larger demos below show the original interfaces and inference pipelines.

### Explore the original demos

[Relay · Multi-agent banking](https://github.com/wbdevkz/multi-agent-banking) · [Explore four synthetic transfers](https://wbdevkz.github.io/multi-agent-banking/)

Three local Qwen3 roles review activity, context and conflicting evidence. Try TX-404 to see why a missing device record takes precedence over a model suggestion.

[Trace · Enterprise RAG Lab](https://github.com/wbdevkz/enterprise-rag-lab) · [Try the interactive demo](https://wbdevkz.github.io/enterprise-rag-lab/)

Explore three banking scenarios, inspect the cited evidence and remove a source to see how retrieval changes. The browser preview uses recorded answers. The local version runs Qwen3 with PDF ingestion, BM25 and pgvector.

[Banking AI triage](https://github.com/wbdevkz/banking-ai-triage) · Java, Spring Boot, Kafka, Python and local Qwen3

What happens when Kafka delivers the same payment signal twice, or the case changes while an AI assistant is writing? This exercise separates event processing from a read-only RAG agent. Start with the [broker replay test](https://github.com/wbdevkz/banking-ai-triage/blob/main/src/test/java/demo/BankTest.java) and the [citation checks](https://github.com/wbdevkz/banking-ai-triage/blob/main/agent.py).

## Start with a design question

Each Java link opens runnable code. The standalone ports focus on a single decision and use in-memory state. Follow the original project for its full interface and storage design. The browser demos replay recorded JVM runs.

| If you are hiring for | Project | Java source · demo | What to inspect |
|---|---|---|---|
| Backend engineering · Java / Spring Boot | [Java Backend Lab](https://github.com/wbdevkz/java-backend-lab) | [Source](https://github.com/wbdevkz/java-backend-lab/blob/main/src/main/java/lab/Debits.java) · [Wallet debits](https://wbdevkz.github.io/java-backend-lab/#Debits) | Can concurrent retries debit the same wallet twice? |
| Cloud architecture / Python lead | [Cloud control plane](https://github.com/wbdevkz/cloud-control-plane) | [CloudQuota](https://github.com/wbdevkz/cloud-control-plane/blob/main/java/CloudQuota.java) · [Replay](https://wbdevkz.github.io/java-backend-lab/#CloudQuota) | Can concurrent provisioning exceed a CPU quota? |
| Backend engineering · Go | [Pipeline events](https://github.com/wbdevkz/pipeline-events) | [Pipeline](https://github.com/wbdevkz/pipeline-events/blob/main/java/Pipeline.java) · [Replay](https://wbdevkz.github.io/java-backend-lab/#Pipeline) | Can late events undo a finished build? |
| Identity and access · Go | [Access decisions](https://github.com/wbdevkz/access-decisions) | [Access](https://github.com/wbdevkz/access-decisions/blob/main/java/Access.java) · [Replay](https://wbdevkz.github.io/java-backend-lab/#Access) | What wins when grants conflict or expire? |
| Developer platforms · Python | [Review queue](https://github.com/wbdevkz/review-queue) | [ReviewQueue](https://github.com/wbdevkz/review-queue/blob/main/java/ReviewQueue.java) · [Replay](https://wbdevkz.github.io/java-backend-lab/#ReviewQueue) | What happens when eight reviewers claim the same item? |
| App distribution · Python | [Release channels](https://github.com/wbdevkz/release-channels) | [Releases](https://github.com/wbdevkz/release-channels/blob/main/java/Releases.java) · [Replay](https://wbdevkz.github.io/java-backend-lab/#Releases) | Can a stale deployment overwrite a rollback? |
| Kubernetes engineering | [Workload reconciler](https://github.com/wbdevkz/workload-reconciler) | [Reconciler](https://github.com/wbdevkz/workload-reconciler/blob/main/java/Reconciler.java) · [Replay](https://wbdevkz.github.io/java-backend-lab/#Reconciler) | How do stale status and shared ownership affect a rollout? |
| OpenStack storage | [Ceph upgrade planner](https://github.com/wbdevkz/ceph-upgrade-planner) | [Maintenance](https://github.com/wbdevkz/ceph-upgrade-planner/blob/main/java/Maintenance.java) · [Replay](https://wbdevkz.github.io/java-backend-lab/#Maintenance) | Which host can safely leave a replica set? |
| Web engineering management | [Delivery review](https://github.com/wbdevkz/delivery-review) | [Delivery](https://github.com/wbdevkz/delivery-review/blob/main/java/Delivery.java) · [Replay](https://wbdevkz.github.io/java-backend-lab/#Delivery) | Which blocked tasks need a conversation today? |

These are independent portfolio exercises developed with Codex using synthetic examples. The Java projects target Java 17 and run CI on JDK 17 and 21. Infrastructure examples simulate decisions locally. No client code or production data is included.
