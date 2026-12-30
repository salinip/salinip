<p align="center">
  <a href="https://www.linkedin.com/in/salinipanchumarthi"><img src="assets/header.png" width="100%" alt="Salini Panchumarthi, Enterprise and Solution Architect and Technical Lead. Over twenty years designing systems for finance and healthcare."/></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/salinipanchumarthi"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:salinip@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-C77DFF?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

## 👋 About me

I design the systems that regulated businesses run on, and I help teams build them well. I turn business and compliance needs into architecture that **holds up in production**, in both finance and healthcare.

At **CVS Health** I worked in architecture for eight years: I set the standards, wrote the modernization roadmap from on-premises to **Azure, PCF and Kubernetes**, and mentored the engineering teams. At **Wellington Management** I led the design of event-driven compliance platforms on **AWS**. Now I apply AI to enterprise architecture, with proofs of concept where **AI agents check portfolio data against compliance rules**.

I'm looking for **Solution Architect, Enterprise Architect and Technical Lead** roles.

<p align="center">
  <img src="assets/stats.png" width="100%" alt="20+ years of experience, 8 years in architecture, 2 regulated industries, 22 Java design patterns"/>
</p>

## 🏗️ Architecture work

The kind of problems I've been trusted with, as simple diagrams, kept general so nothing confidential is shown.

### 1. Cloud modernization at CVS Health
Wrote the modernization roadmap and led the move from on-premises hosting to containers and cloud platforms, on Kubernetes in Azure (AKS) and PCF. Teams built on the blueprints, standards and reusable frameworks I created, and proofs of concept guided each platform decision before it was adopted.

```mermaid
flowchart LR
    A["On-premises<br/>applications"] --> B["Blueprints, standards<br/>and reusable frameworks"]
    B --> C["Containers and cloud<br/>Kubernetes on AKS, PCF"]
    P["Proofs of concept<br/>on new technology"] -.guide platform choice.-> C
```

`Azure AKS` · `PCF` · `Kubernetes` · `Docker` · `Enterprise architecture`

### 2. Event-driven enterprise integration
Connected enterprise systems through events and designed each application from the user interface down to the data layer, with in-memory stores for highly available applications.

```mermaid
flowchart LR
    UI["User interface"] --> API["API"] --> DATA[("Data layer<br/>with in-memory stores")]
    S1["Enterprise<br/>system"] <-->|"Kafka, IBM MQ, RabbitMQ,<br/>Red Hat Fuse, Oracle OSB"| S2["Enterprise<br/>system"]
```

`Kafka` · `IBM MQ` · `RabbitMQ` · `Red Hat Fuse` · `Oracle OSB` · `Redis`

### 3. Compliance data platform at Wellington Management
Gave compliance teams one consistent view of holdings, accounts and benchmark data. Microservices apply trading restrictions and track violations, and an API Gateway with a GraphQL layer makes real-time reporting possible over data held in separate systems.

```mermaid
flowchart LR
    D["Holdings, accounts<br/>and benchmark data"] -->|"batch jobs and<br/>IBM MQ events"| P["Platforms kept in sync<br/>on AWS"]
    M["Microservices<br/>trading restrictions and rules"] --> V[("Violations tracked<br/>in OpenSearch")]
    U(["Compliance users"]) --> G["API Gateway<br/>and GraphQL"] --> X["Data in separate<br/>systems"]
```

`AWS` · `ECS/Fargate` · `IBM MQ` · `GraphQL` · `OpenSearch` · `Redis`

### 4. AI agents for compliance (proof of concept)
Built proofs of concept where AI agents pull portfolio data and test it against the compliance rules, using Spring AI and the Model Context Protocol (MCP).

```mermaid
flowchart LR
    A["AI agent<br/>Spring AI and MCP"] --> D["Portfolio data"] --> R["Tested against<br/>compliance rules"]
```

`Spring AI` · `MCP` · `AI agents` · `Embabel` · `Claude Code`

## 💼 Experience

### 🏦 Wellington Management · Needham, MA
*Investment management · Feb 2022 – Oct 2025*

**Lead Developer / AVP**
- **Gave compliance teams one consistent view** of holdings, accounts and benchmark data by leading the design of platforms that stay in sync through batch jobs and IBM MQ events
- **Strengthened post-trade checks** and regulatory workflows with microservices that apply trading restrictions and rules, and track violations in OpenSearch
- **Made real-time reporting possible** by placing an API Gateway and a GraphQL layer over data held in separate systems
- **Tuned databases and AWS infrastructure** (ECS/Fargate, Lambda, S3, Redis) for better performance, and supported production stability through ServiceNow
- **Built quality and security into delivery** with Jenkins pipelines, SonarQube gates, automated tests, and secrets held in CyberArk and Vault
- **Explored AI for compliance** through Spring AI and MCP proofs of concept, where agents pull portfolio data and test it against the rules

### 🛡️ The Judge Group · Client: Chubb (insurance)
*Jan 2022 – Feb 2022*

**App API Integration Architect**
- **Designed the integration layer** between systems with Spring Boot and Apache Camel services, Kafka event flows and message routing, and Cassandra for high-volume data

### 💊 CVS Health · Smithfield, RI
*Healthcare and pharmacy · Sep 2013 – Oct 2021*

**Advisor, Architecture**
- **Set the technical direction** for enterprise applications through blueprints, standards and reusable frameworks that teams built on
- **Wrote the modernization roadmap** and led the shift from on-premises hosting to containers and cloud, using Kubernetes on Azure (AKS) and PCF
- **Guided platform decisions with evidence** by running proofs of concept on emerging technologies, then driving adoption of the chosen platforms
- **Connected enterprise systems** through event-driven flows across Kafka, IBM MQ, RabbitMQ, Red Hat Fuse and Oracle OSB
- **Mentored engineering teams**, raised code quality, and served as the subject matter expert when production issues needed one
- **Designed solutions from user interface to API to data layer**, with Redis, Infinispan and PCC as in-memory stores for highly available applications
- **Shaped the data platform** across Oracle, DB2, SQL Server, Teradata and Snowflake, including replication with GoldenGate
- **Made security and monitoring part of delivery** with SSO/LDAP, Veracode and Checkmarx scans, Splunk, Prometheus and Grafana

### 🏥 Boston Children's Hospital · Boston, MA
*Mar 2012 – Sep 2013*

**Application Development Specialist III**
- **Enabled clinical systems** (Epic, Cerner, MetaVision) and medical devices to share data by building the interfaces between them to HL7 standards
- **Supplied research registries** (PRAN, STS) with data through automated pipelines, and bridged Java and .NET services with JNBridge

### 📜 Earlier career
Collaborative Consulting / CGI, CSC / DXC, Premier, Wells Fargo and First Data, Fidelity Investments, and Quincy College (Adjunct Faculty).
- **Updated DoDAF architecture artifacts** and role-based access controls on federal programs for CMS and the Department of Defense
- **Planned the rebuild of a bank's Perl applications in Java**, covering target architecture and migration steps
- **Brought retail payment systems up to PCI/PA-DSS standards** and integrated a new payment gateway

## 🛠️ Skills and tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,aws,azure,kubernetes,docker,kafka,rabbitmq,graphql,redis,oracle,cassandra,jenkins,gitlab,grafana,prometheus,py,js&perline=9" alt="Java, Spring, AWS, Azure, Kubernetes, Docker, Kafka, RabbitMQ, GraphQL, Redis, Oracle, Cassandra, Jenkins, GitLab, Grafana, Prometheus, Python, JavaScript"/>
</p>

- **Architecture:** blueprints and standards, modernization roadmaps, microservices, SOA, event-driven design, enterprise integration patterns, DoDAF
- **Leadership:** mentoring, design direction, technology evaluation, proofs of concept, code quality, Agile delivery
- **AI:** Spring AI, Model Context Protocol (MCP), AI agents and agent skills, Embabel, Claude Code, GitHub Copilot
- **Security:** OAuth, OIDC, SSO, LDAP, RBAC, CyberArk, HashiCorp Vault, Veracode, Checkmarx, SonarQube

## 💻 Hands-on code

- [**design-patterns**](https://github.com/salinip/design-patterns): 22 Gang of Four design patterns in Java (creational, structural and behavioral), each in its own folder
- [**pal-tracker**](https://github.com/salinip/pal-tracker): a Spring Boot REST service with Gradle, Flyway database migrations and a CI workflow
- [**pal-tracker-distributed**](https://github.com/salinip/pal-traker-distributed-bkp): the same app split into microservices (allocations, backlog, registration and timesheets) behind a Eureka discovery server

## 🎓 Certifications and education

- **Google AI Professional Certificate**, Google
- **Claude Code in Action**, Anthropic
- **Certified Associate in Project Management (CAPM)**, Project Management Institute
- **IBM RAG and Agentic AI**, IBM (in progress)
- **M.S., Computer Science**, University of Massachusetts Boston
- **M.Tech., Water & Environment Resources Engineering**, NIT Warangal, India

## 🤝 Let's connect

I'm looking at Solution Architect, Enterprise Architect and Technical Lead roles. If you are modernizing a platform or bringing AI into one, message me on [LinkedIn](https://www.linkedin.com/in/salinipanchumarthi) or write to [salinip@gmail.com](mailto:salinip@gmail.com).
