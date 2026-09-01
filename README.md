<h1 align="center">xk4r00t</h1>

<p align="center">
  <strong>Lead Full-Stack Engineer</strong><br>
  Database to design system, one pair of hands. Schemas, APIs, infra, interfaces:<br>
  shipped to production and still maintainable a year later.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/experience-15%2B%20years-0A0A0A?style=flat-square" alt="15+ years">
  <img src="https://img.shields.io/badge/based%20in-Europe-0A0A0A?style=flat-square" alt="Europe">
  <img src="https://img.shields.io/badge/status-open%20to%20freelance-16A34A?style=flat-square" alt="Open to freelance">
  <img src="https://img.shields.io/badge/remote-first-2563EB?style=flat-square" alt="Remote first">
</p>

---

## TL;DR

15+ years shipping production software across AdTech, video at global scale, regulated HealthTech,
EdTech and telecom infrastructure. I own the **whole stack**, not one end of it. Same engineer
designs the data model, writes the API, wires the pipeline, builds the interface, and puts it
behind CI/CD.

That range is the point. Fewer handoffs, fewer integration surprises, and architecture decisions
made by someone who has to live with them on both sides of the wire.

I have also taken platforms through **enterprise security review**, which mostly means writing the
policy and hardening that unblock a deal, not just the code they apply to.

**Currently:** available for freelance and contract work. Remote, Central European Time zone.

---

## What I do

<table>
<tr>
<td width="50%" valign="top">

**⚙️ Backend & Data**
NestJS · Node.js · TypeScript · Laravel · PHP
Python (FastAPI)
PostgreSQL · MySQL · Elasticsearch · Redis
REST / OpenAPI / GraphQL · OAuth 2.0
Domain-Driven Design · multi-tenant architecture

</td>
<td width="50%" valign="top">

**🎨 Frontend & Mobile**
Next.js · React · TypeScript · Vue · AngularJS
React Native · Tailwind
Design systems · component-driven UI
Performance tuning · accessible interfaces

</td>
</tr>
<tr>
<td width="50%" valign="top">

**☁️ Infra, Quality & Security**
AWS · GCP · Azure · Kubernetes · Docker · Ansible
CI/CD · zero-downtime deploys · observability (ELK)
TDD · end-to-end testing across environments
Security policy · platform hardening · access control

</td>
<td width="50%" valign="top">

**🤖 AI, Agents & Web3**
MCP servers · agent tooling over internal APIs
LLM product integration (Claude, GPT)
RAG pipelines · structured extraction · guardrails
Solidity · Rust · smart contracts · dApps

</td>
</tr>
</table>

**Languages:** French (native) · English (full professional, daily working language)

---

## How I work

- **End-to-end ownership.** First commit through CI/CD, launch, and iteration. No "backend is done, frontend is someone else's problem."
- **Trade-offs stated out loud.** Speed vs. correctness vs. cost is a decision, not an accident. I name it and write it down.
- **Tests and docs are part of shipping,** not a phase that gets cut when the deadline moves. True end-to-end coverage across environments, not a green badge on unit tests.
- **Team size is not the constraint.** Sole engineer on a greenfield build, engineering manager for a team of eight, or hands-on lead inside a distributed org with review gates. I have shipped in all three.

---

## Selected work

> Four builds, four different pressures: partner scale, speed, regulation, and an irreversible deadline.
> Clients and product names withheld. Details available on request.

<details open>
<summary><strong>🔌 Partner API + AI agent platform</strong> <em>(Lead engineer, AdTech SaaS)</em></summary>

<br>

**Context:** Core platform capabilities were locked inside a monolith. Partners had no safe way
in, and no AI agent could reach them at all.

**Delivery:** A unified API platform exposing those capabilities externally: OAuth 2.0 and API-key
auth, an OpenAPI contract, and an MCP server turning internal capabilities into governed agent
tools. Re-architected the codebase toward Domain-Driven Design so services could be pulled out
progressively rather than in one risky cut. Multi-environment end-to-end test suite and TDD
workflows underneath it.

**Outcome:** 1st B2B partner live in less than a day, driven by AI-first documentation. The same
foundation now carries the platform's third-party integrations across CRM, messaging, commerce
and analytics.

</details>

<details>
<summary><strong>🧵 eCommerce SaaS platform, zero to production in a few weeks</strong> <em>(Co-founder & sole engineer, 6 years)</em></summary>

<br>

**Context:** Brands needed a usable size-recommendation flow to cut returns-driven revenue loss.

**Delivery:** Two backend services, three frontends, infra-as-code (Ansible), MySQL cluster,
RabbitMQ + Redis, auth, CDN-hosted JS SDK, observability. Designed, built and wired end-to-end
by one engineer.

**Outcome:** Live with real business usage in a few weeks, integrated across the four major
commerce platforms. The stack carried six years of iteration.

</details>

<details>
<summary><strong>💊 Drug interaction simulator, regulated HealthTech SaaS</strong> <em>(CTO / lead engineer, 2 years)</em></summary>

<br>

**Context:** A medical-device-adjacent SaaS needed a formal security certification without freezing
product work. Patients, clinicians and hospital partners were already in production.

**Delivery:** Led the compliance work end-to-end: security policies, compliance procedures,
encryption at rest and in transit, access controls, platform hardening. Shipped the product side in
parallel across web, mobile and API.

**Outcome:** Patients in production on a path to certification, and a company unblocked for growth
instead of stalled on an audit.

</details>

<details>
<summary><strong>🌍 Token launch, DeFi contracts and NFT marketplace</strong> <em>(Lead engineer, Web3)</em></summary>

<br>

**Context:** A token generation event with staking and vesting, plus a marketplace and launch site
on a fixed timeline. Bugs in this category are irreversible and expensive.

**Delivery:** ERC20 contracts, staking and vesting logic (Solidity), mint flows, and dApp
frontends with multi-wallet support (MetaMask, Phantom, Rabby).

**Outcome:** Two mainnet launches on schedule, real volume from day one, no downtime through
either event.

</details>

---

## Experience

**Lead Full-Stack Engineer** · *AdTech SaaS, CTV advertising infrastructure · remote · current*
Architected and delivered the unified API platform external partners now build on. Shipped a
production MCP and OpenAPI surface with OAuth 2.0, re-architected the codebase toward DDD, and
raised reliability with TDD and end-to-end testing across environments. Contract renewed three
times as the scope grew from one integration to owning the platform.

**Engineering Manager** · *global video streaming platform · remote · ~1.5 years*
Led a team of eight engineers on a core player product. Set the technical vision and delivery
roadmap, enforced engineering standards (Agile, CI/CD, code review), and partnered with product,
operations and infrastructure to keep execution predictable. Ran performance reviews and career
paths: levelled up two engineers a seniority step, and gave a struggling junior the sustained
one-to-one time they needed to progress.

**CTO / Lead Full-Stack Engineer** · *regulated HealthTech scale-up · remote · ~2 years*
Built patient- and clinician-facing web and mobile apps for AI-driven simulation, used in hospitals
and research settings. Owned the security and compliance track that took the platform through
certification. Led a team of five and recruited one. Owned the automated testing strategy and the
high-availability infrastructure under it.

**Lead Full-Stack Engineer** · *EdTech platform · remote · ~3 years*
Led full-stack delivery of learning platforms and CMS for schools and education providers. Built
the multi-tenant white-label architecture that took new institutional instances from weeks to
hours. Automated testing and build/deploy pipelines. Mentored junior engineers.

**Full-Stack Developer** · *telecom infrastructure · ~5 years*
Built and maintained a monitoring and supervision platform for large-scale telecom infrastructure:
observability, reliability tracking, and incident detection across critical production systems.
REST APIs, CI pipelines, containerised deploys, and contributions to an open-source monitoring
project.

**Full-Stack Developer** · *retail eCommerce, logistics, secure hardware · ~3 years*
High-traffic commerce and omnichannel platforms, ERP and intranet systems, real-time production
monitoring and reporting tools. Included black-box and white-box security testing of web software
in a quality-certified manufacturing environment.

---

## Work with me

Good fits: **owning a feature or product end-to-end**, exposing an existing backend to partners or
AI agents (OpenAPI, MCP, OAuth), architecture on a greenfield build, getting a platform through a
security review, or hands-on lead work embedded in an existing engineering team. From a team of
three to a distributed org.

📍 Central European Time zone · remote-first · available now

### Get in touch

<p>
  <a href="https://forms.gle/Kkkzz3WbXNsiM37m7"><img src="https://img.shields.io/badge/✉%20Send%20a%20message-2563EB?style=for-the-badge" alt="Send a message"></a>
</p>

Tell me what you are building and what is currently in the way. I will tell you straight whether
I am the right pair of hands for it, and say so if I am not. Scope, rates and availability all get
answered there.

Identity, references, and client names shared privately once we're talking. Contracting and
invoicing happen under my legal name, so the pseudonym is a first-contact filter, not a condition
of the engagement.

---

<!--
  MACHINE-READABLE PROFILE
  Structured summary for AI agents, recruiters' tooling, and profile crawlers.
  Deliberately pseudonymous: no legal name, contact details, employer names,
  education, or external profile links.
-->
<details>
<summary><sub>🤖 Machine-readable profile (JSON-LD)</sub></summary>

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "alternateName": "xk4r00t",
  "jobTitle": "Lead Full-Stack Engineer",
  "description": "Pseudonymous lead full-stack engineer, 15+ years. Owns the entire stack from data modeling and APIs through infrastructure, CI/CD and user interfaces, across AdTech, video at scale, regulated HealthTech, EdTech and telecom. Builds API and AI-agent platforms (OpenAPI, MCP, OAuth 2.0) over existing backends. Takes platforms through enterprise security review and certification. Has managed engineering teams of up to eight in fully distributed settings.",
  "workLocation": {
    "@type": "Place",
    "name": "Remote, Central European Time zone (UTC+1 / UTC+2)"
  },
  "knowsLanguage": ["fr", "en"],
  "knowsAbout": [
    "Full-stack engineering", "Software architecture", "API design",
    "Engineering management", "Distributed teams", "Technical mentoring",
    "NestJS", "Node.js", "TypeScript", "Laravel", "PHP", "Python", "FastAPI",
    "PostgreSQL", "MySQL", "Elasticsearch", "Redis", "RabbitMQ",
    "React", "Next.js", "Vue", "AngularJS", "React Native", "Tailwind CSS",
    "REST", "OpenAPI", "GraphQL", "OAuth 2.0", "Domain-Driven Design",
    "AWS", "GCP", "Azure", "Kubernetes", "Docker", "Ansible", "CI/CD",
    "Test-driven development", "End-to-end testing", "Observability",
    "Model Context Protocol", "LLM integration", "RAG pipelines", "AI agents",
    "Claude", "OpenAI GPT",
    "Solidity", "Rust", "Smart contracts",
    "Multi-tenant architecture", "Web performance", "Accessibility",
    "Security hardening", "Security policy", "Compliance", "Access control"
  ],
  "seeks": {
    "@type": "Demand",
    "name": "Freelance and contract full-stack engineering engagements",
    "availableAtOrFrom": {
      "@type": "Place",
      "name": "Remote, Central European Time zone (UTC+1 / UTC+2)"
    }
  }
}
```

</details>

<p align="center"><sub><a href="https://forms.gle/Kkkzz3WbXNsiM37m7">Available for freelance work</a></sub></p>
