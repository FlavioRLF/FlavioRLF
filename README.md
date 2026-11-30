# Flávio Ribeiro Lima Filho

**Software engineer working on backend and distributed systems**

I'm a software engineer from Brazil. I started working professionally in February 2024, the year I earned my bachelor's degree in Computer Engineering. Most of my work is in Java. My interest in applied AI comes from building a hospital triage prototype for my undergraduate thesis.

## Backend engineering and distributed systems

I build REST APIs, message consumers, and batch jobs in Java, primarily with Spring Boot and Quarkus. When a service misbehaves in production, I use logs, metrics, and traces to narrow down the cause. I also work with Angular when a change needs to reach the user interface.

My [idempotency lab](https://github.com/FlavioRLF/idempotency-lab) explores a problem I care about: a consumer writes to the database, then stops before acknowledging the message. The broker delivers it again. The lab puts two Java consumers side by side so you can see what changes when one records which messages it has already processed.

## Applied AI: thesis and current interests

For my thesis, I investigated whether a language model could help assign a triage priority from patient intake information. I built the prototype in Python with FastAPI, used the OpenAI API for the model step, and stored the results in PostgreSQL. The goal was to study decision support, not to replace clinical judgment.

I'm now interested in how software engineers can check the work of language models. My [engineering notes on AI](https://github.com/FlavioRLF/Developer-Playbook/blob/main/docs/ia-engenharia/README.md) describe how I approach a small change: define what a correct result looks like, give the model only the context it needs, then review the diff and run the tests. I'm exploring how that approach might work with tools connected through MCP (Model Context Protocol).

## More of my work

- [Quarkus API with Cucumber](https://github.com/FlavioRLF/quarkus-cucumber): executable scenarios describe what a caller should receive when creating, updating, or looking up a customer.
- [Developer Playbook](https://github.com/FlavioRLF/Developer-Playbook): my technical notebook, written in Portuguese. It includes troubleshooting guides for Maven builds, SQL queries, and deployments on Kubernetes and OpenShift.

I'm studying AWS architecture in preparation for the AWS Certified Solutions Architect – Associate exam and considering graduate study in AI.

**Languages:** Portuguese (native) and English (advanced).
