# Willi Baymler

**Technology Leadership · Solution Architecture · Banking & Enterprise AI**

Open to CTO, Head of Engineering and Solution Architect roles in fintech. I stay close to the Java systems my teams build.

I build banking services and lead Java teams. At T1, I worked with architects and analysts to define the service boundaries of a bank’s internal fraud detection system. I implemented most of its microservices and coordinated engineering, analysis and DevOps work across a 15-person team.

I also led the technical stream for corporate deposits and Java development for an open API portal. At Sber, I built payment adapters and helped migrate services to a new banking platform.

## A CTO decision in one page

[Read my investment memo](./payments-investment.md) · [Explore delivery risks](https://github.com/wbdevkz/delivery-review)

A payments business loses 15% of its technology budget. Which work gets protected, what gets delayed, and what evidence would change the decision? The memo connects an investment decision to a reproducible payment failure and a release gate.

## Four decisions you can test

These independent demos use synthetic data. Each starts with a failure you can reproduce.

| Try the demo | Change one thing | Inspect the decision |
| --- | --- | --- |
| [Concurrent payments](https://wbdevkz.github.io/java-backend-lab/#Debits) | Give eight requests the same key. Only one should debit the wallet. | [Spring transaction](https://github.com/wbdevkz/java-backend-lab/blob/main/src/main/java/lab/Debits.java) · [JUnit tests](https://github.com/wbdevkz/java-backend-lab/blob/main/src/test/java/lab/LabTest.java) |
| [Enterprise RAG](https://wbdevkz.github.io/enterprise-rag-lab/) | Remove a source in the browser. Then try a valid document ID with a fabricated quote in Java. | [Evidence checks](https://github.com/wbdevkz/enterprise-rag-lab/blob/main/java/Demo.java) |
| [Fraud detection](https://wbdevkz.github.io/fraud-streams/) | Select an alert on the map and trace which rules fired together. | [Kafka state store](https://github.com/wbdevkz/fraud-streams/blob/main/src/main/java/demo/Detector.java) · [Stream test](https://github.com/wbdevkz/fraud-streams/blob/main/src/test/java/demo/StreamTest.java) |
| [Multi-agent review](https://wbdevkz.github.io/multi-agent-banking/) | Open TX-404. The missing device record keeps the case incomplete even when an agent suggests a route. | [Routing logic](https://github.com/wbdevkz/multi-agent-banking/blob/main/java/Demo.java) |

## Where I draw the system boundary

**Payments.** The wallet owns the balance and the record of a successful debit. In the demo, eight independent keys produce three successful debits and five declines. With one shared key, seven callers get the original result. The next design question is how long to retain a key and whether a decline should be replayable.

**AI review.** A model can rank evidence. The application checks that a quote exists in the cited source and that the case is still current. A human reviewer owns the decision. In the Java examples, you can run these checks without a model or network connection.

**Streaming.** The map replays a recorded run across nine cities. Use it to compare throughput and p95 latency, then run the pipeline locally to measure it on your hardware.

## Run the Java examples

The browser demos use recorded scenarios. To inspect the checks directly, run this from a clean directory with Git and JDK 17 or 21 installed.

```sh
git clone https://github.com/wbdevkz/enterprise-rag-lab.git
cd enterprise-rag-lab/java
sh run.sh
```

The same command works inside the `java/` directory of [multi-agent banking](https://github.com/wbdevkz/multi-agent-banking/tree/main/java), [payment policy review](https://github.com/wbdevkz/banking-ai-triage/tree/main/java) and [AI code review](https://github.com/wbdevkz/ai-code-review-java/tree/main/java).

For a Spring Boot example, follow the [Kafka listener and JDBC inbox](https://github.com/wbdevkz/banking-ai-triage/blob/main/src/main/java/demo/Bank.java) into the [duplicate event tests](https://github.com/wbdevkz/banking-ai-triage/blob/main/src/test/java/demo/BankTest.java).

## More engineering projects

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
