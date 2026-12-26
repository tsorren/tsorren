# Tadeo Sorrentino

**Software Engineer | End-to-End Client Solutions · Python · TypeScript · AI Agents**

I'm a developer. I like understanding the problem with the client, designing solutions, and building them. The latest is a Python CRM that 18 people use today.

Software Engineer at **WirData** · Information Systems Engineering student at **UTN FRBA** (GPA 8.94/10) · English C2, Spanish native

[Portfolio](https://tsorren.github.io) · [LinkedIn](https://www.linkedin.com/in/tadeo-sorrentino/) · [Email](mailto:tadeosorrentino@gmail.com)

## Recent results

- **Client work:** a CRM in production since November 2026, used by **18 people** across three teams I trained in 3 sessions.
- **AI agents:** I built that CRM by directing agents through specs and PR audits: **1,200+ unit tests** and **98% test coverage**.
- **Engineering:** cut deployment cycle time by **75%**, from ~21 minutes to 3–5.

## The CRM, end to end

A technology company with sales and implementation teams had its information scattered across its previous CRM, Excel spreadsheets, WhatsApp chats, and personal calendars.

1. **Understand:** I gathered requirements in weekly meetings with its executives, and together we documented 60+ decisions.
2. **Build:** I developed the CRM in Odoo 19 with Python, as sole maintainer.
3. **Deliver:** I took it to production and trained the three teams.

Executives now see the stage of every lead, who did what, and which tasks are overdue.

## Also at WirData

- I designed the hexagonal architecture of two multi-tenant services (IAM and virtualization) in TypeScript, on Kubernetes and Galera.
- I deployed the admin stack of the company's hybrid AI platform (LiteLLM, PostgreSQL, and Hermes Agent, with local models served by vLLM), now in internal use.

## Projects

- **[DonaTrack](https://github.com/tsorren/DonaTrack-TP-DDS)** · 2026 · university, team of 9<br>
  A donation management system with 5 event-driven microservices. I led the design and owned the contracts between services.<br>
  *Java 21, Spring Boot 4, RabbitMQ, PostgreSQL, Keycloak*
- **[SemanticUMLDiff](https://github.com/tsorren/SemanticUMLDiff)** · 2026 · personal, built solo<br>
  A GitHub Action that compares the UML models of a pull request by meaning, not as text, and shows only what changed.<br>
  *Python, PlantUML, GitHub Actions*
- **[Metamapa](https://github.com/tsorren/Metamapa-TP-DDSI)** · 2025 · university, team project<br>
  A collaborative mapping system with 5 microservices and role-based access. I led the team's planning and design decisions.<br>
  *Java 17, Spring Boot, Spring Security, MySQL, Docker*
- **[Sofa Factory](https://github.com/tsorren/Fabrica-de-Sillones-TP-BBDD)** · 2025 · university, team of 4<br>
  ~522,000 rows migrated into a 21-table model, plus a star schema with 10 business KPI views.<br>
  *SQL Server, T-SQL*

More university work: [Distributed OS Simulation](https://github.com/tsorren/OS-Simulation-TP-SSOO) (Go) · [Tienda Sol](https://github.com/tsorren/Tienda-Sol-TP-DDSO) (React and Node.js e-commerce, built in a team) · [Advanced Programming Techniques](https://github.com/tsorren/Paradigmas-Avanzados-TP-TADP) (Ruby and Scala, team of 5)

## How I work with AI agents

- In the CRM repository, I direct **Claude Code** with specs, written rules, automated blocks that stop improper pushes and merges, and an auditor agent with no write access.
- I implemented a framework that loads only the context each task needs. I estimate it cuts loaded context by more than 65%.
- I evaluated the skills I wrote for agents by comparing results with and without them.

## Skills

- **Client work:** requirements gathering, functional analysis, role-based UX auditing, user training
- **Languages:** Python, TypeScript / JavaScript, Java, SQL, Go
- **Backend:** Odoo 19, Spring Boot, Node.js / Express, REST APIs, RabbitMQ, Keycloak, PostgreSQL
- **Quality and delivery:** Playwright, Testcontainers, JUnit, GitHub Actions, Docker, Kubernetes, Linux
- **AI:** Claude Code, spec-driven development, context engineering, harness engineering, agent evals, MCP servers
