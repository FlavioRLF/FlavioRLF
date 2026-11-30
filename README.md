![](assets/signature.svg)

# Flávio Ribeiro Lima Filho

**Backend Engineering & Intelligent Systems**  
Computer Engineer · Distributed Systems · Applied AI

I’m a software engineer from Brazil working on distributed backend systems. I design services that need to coordinate work as load grows and recover without losing or repeating it. That concern with reliability shapes my approach to intelligent systems: What can a model decide, and which guarantees must the surrounding software provide?

## Backend Engineering & Distributed Systems

<img src="assets/java.svg" alt="" width="22" height="22"> Java &nbsp; <img src="assets/spring.svg" alt="" width="22" height="22"> Spring Boot &nbsp; <img src="assets/quarkus.svg" alt="" width="22" height="22"> Quarkus &nbsp; <img src="assets/postgresql.svg" alt="" width="22" height="22"> PostgreSQL

I build Java microservices, from REST APIs to asynchronous consumers and batch jobs. The difficult cases often occur after a write succeeds: a consumer stops before acknowledging a message and the broker redelivers it, or a restarted job encounters a record it has already processed.

- **Idempotency and transactional consistency:** recording a message ID and applying its business effect in separate transactions leaves a failure window between the two writes.
- **Concurrency and batch processing:** adding workers can improve throughput, but only if they can claim work without processing the same record twice. Restart behavior matters as much as the initial partitioning.

## AI Engineering & Intelligent Systems

My undergraduate research used a language model for decision support. I’m now exploring how agents fit into backend workflows. A model might choose the next tool in a workflow; deterministic code should still check its arguments, enforce permissions and decide whether a retry is safe. Consequential actions should require human approval.

- **Application development:** <img src="assets/python.svg" alt="" width="22" height="22"> Python &nbsp; <img src="assets/fastapi.svg" alt="" width="22" height="22"> FastAPI &nbsp; <img src="assets/openai.svg" alt="" width="22" height="22"> OpenAI API. My thesis used this stack for a triage prototype.
- **Agent orchestration and automation:** <img src="assets/langchain.svg" alt="" width="22" height="22"> LangChain &nbsp; <img src="assets/langgraph.svg" alt="" width="22" height="22"> LangGraph &nbsp; <img src="assets/n8n.svg" alt="" width="22" height="22"> n8n. My interests include context engineering and connecting tools through the <img src="assets/mcp.svg" alt="" width="22" height="22"> Model Context Protocol (MCP).
- **AI-assisted engineering:** <img src="assets/claude.svg" alt="" width="22" height="22"> Claude &nbsp; <img src="assets/codex.svg" alt="" width="22" height="22"> Codex. For coding assistants, the useful output is a reviewable change that meets explicit acceptance criteria.
- **Model execution and evaluation:** I’m exploring how local inference compares with cloud-hosted LLMs on the same tasks. Useful checks include tool selection, latency and what happens when a model returns an invalid result.

## Cloud Architecture, Operations & Observability

<img src="assets/kubernetes.svg" alt="" width="22" height="22"> Kubernetes &nbsp; <img src="assets/docker.svg" alt="" width="22" height="22"> Docker &nbsp; <img src="assets/aws.svg" alt="" width="22" height="22"> AWS &nbsp; <img src="assets/helm.svg" alt="" width="22" height="22"> Helm

My professional work includes container orchestration with Kubernetes, CI/CD and production troubleshooting. For a slow application, I look for the limiting resource before changing the deployment: more replicas can relieve CPU saturation but can also increase pressure on an already busy database. AWS architecture is an area of study.

<img src="assets/prometheus.svg" alt="" width="22" height="22"> Prometheus metrics can reveal a latency spike in <img src="assets/grafana.svg" alt="" width="22" height="22"> Grafana; an <img src="assets/opentelemetry.svg" alt="" width="22" height="22"> OpenTelemetry trace can distinguish time in a queue from time in a downstream call. A trace ID then connects the slow operation to its logs. My [observability notes](https://github.com/FlavioRLF/Developer-Playbook/blob/main/docs/observabilidade/README.md) describe the signals and how to correlate them.

## Selected Work

### Distributed systems · [Idempotency lab](https://github.com/FlavioRLF/idempotency-lab)

Personal lab comparing two Java consumers after a database commit but before broker acknowledgement. One repeats the write on redelivery; the other checks a stored message ID.

### Applied AI · Hospital triage prototype

Undergraduate thesis in Computer Engineering. A FastAPI service used the OpenAI API to suggest a triage priority from patient intake information and stored the result in PostgreSQL. Its purpose was to study clinical decision support.

### More Code and Notes

[Quarkus API with Cucumber](https://github.com/FlavioRLF/quarkus-cucumber) tests an HTTP contract with a mocked service. The [Developer Playbook](https://github.com/FlavioRLF/Developer-Playbook) includes Portuguese guides to [AI-assisted engineering](https://github.com/FlavioRLF/Developer-Playbook/blob/main/docs/ia-engenharia/README.md) and [Helm troubleshooting](https://github.com/FlavioRLF/Developer-Playbook/blob/main/docs/kubernetes-openshift/helm-upgrade-falha.md).

**Languages:** Portuguese (Native) · English (C1 — Advanced)
