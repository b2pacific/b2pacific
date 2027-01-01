<!-- Header -->
<div align="center">

<img src="./assets/header.svg" width="100%" alt="Prashant Pandey · Backend & Platform Engineer" />

<p>
<a href="https://www.linkedin.com/in/prashant-pandey-3545aa1ab/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" /></a>
<a href="https://x.com/b2pacific"><img src="https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white" /></a>
<a href="https://dev.to/b2pacific"><img src="https://img.shields.io/badge/DEV-0A0A0A?style=flat-square&logo=dev.to&logoColor=white" /></a>
<a href="https://leetcode.com/b2pacific/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=LeetCode&logoColor=black" /></a>
<a href="https://www.codechef.com/users/b2pacific"><img src="https://img.shields.io/badge/CodeChef-5B4638?style=flat-square&logo=Codechef&logoColor=white" /></a>
<img src="https://komarev.com/ghpvc/?username=b2pacific&style=flat-square&color=00ADD8&label=profile+views" />
</p>

</div>

---

### 👋 Hey, I'm Prashant

I'm a backend engineer who likes the unglamorous, load-bearing parts of a system: **auth, identity, event pipelines, and the platforms other engineers build on top of.**

I spent ~4 years at **[CRED](https://cred.club)** going from writing my first production service to architecting the company's **multi-tenant IAM platform** and **OAuth 2.0 / OpenID Connect** stack, all in Go. Along the way I wrote a programming language, shut down a few dozen deployers, and built an AI agent that does the first 18 minutes of incident triage for you.

When I'm not in a terminal, I'm usually in a novel. Mostly fiction, because production already gives me enough non-fiction. 📖

```go
type Engineer struct {
    Name        string
    Location    string
    Writes      []string
    ThinksIn    []string
    Shipped     map[string]string
    OffTheClock string
    Motto       string
}

var prashant = Engineer{
    Name:     "Prashant Pandey",
    Location: "Bengaluru, India 🇮🇳",
    Writes:   []string{"Go", "Java", "Python", "TypeScript", "C++"},
    ThinksIn: []string{"Distributed Systems", "IAM", "OAuth2/OIDC", "Event-Driven Systems", "AI Agents"},
    Shipped: map[string]string{
        "Multi-Tenant IAM":      "Auth + User + Device services, one platform, N partner apps",
        "Identity Federation":   "Authorization Server + IdP + Consent Service",
        "A DSL, from scratch":   "parser + evaluator in Go, replaced sandboxed JS",
        "AI on-call buddy":      "agentic triage loop over 60+ tools",
    },
    OffTheClock: "reading fiction 📚 (debugging plot holes instead of prod)",
    Motto: `"Experience is the name everyone gives to their mistakes." — Oscar Wilde`,
}
```

---

### 📈 Impact, in numbers

<div align="center">

| | | |
|:---:|:---:|:---:|
| **81–83%** <br/> <sub>cut in recurring infra cost by consolidating 25+ deployers into one Go event-processing platform</sub> | **20 min → <2 min** <br/> <sub>incident investigation time, via a solo-built AI triage agent wired into Loki, Datadog & Zenduty</sub> | **25–30%** <br/> <sub>platform CPU saved by replacing JS runtimes with a Go DSL parser + evaluator</sub> |
| **$5.4K / month** <br/> <sub>saved on Apache Flink infra through utilisation analysis and smarter scaling</sub> | **68%** <br/> <sub>fewer production scaling failures by handling OS signals and runtime lifecycle properly</sub> | **50%** <br/> <sub>faster pipeline creation by integrating the Streaming Platform with the Attribute Store</sub> |

</div>

---

### 🛠️ Things I've built at work

<details open>
<summary><b>🔐 Identity & Security</b></summary>
<br/>

- **Multi-Tenant IAM Platform:** a single identity platform in Go across Auth, User and Device services, so new partner apps onboard without duplicating infrastructure.
- **OAuth 2.0 + OpenID Connect Federation:** Authorization Server, Identity Provider and Consent Management Service that let third-party apps "Sign in with CRED" and access user data only with explicit consent.
- **Fraud Detection:** a Device Verification Service that catches multi-device logins to stop SMS-spoofing account takeovers, plus a rule-engine-driven Fraud Service where new policies are config, not code.

</details>

<details>
<summary><b>⚙️ Platform & Infrastructure</b></summary>
<br/>

- **Central DSL:** designed a language, wrote its parser and evaluation engine in Go, and retired un-sandboxed JavaScript runtimes across the platform.
- **Centralised Processing Platform:** consolidated 25+ deployers into 30 ECS containers, with an **81–83%** drop in recurring cloud spend.
- **Performance work:** tightened Aerospike access scopes for **40 ms** lower cross-container latency.

</details>

<details>
<summary><b>🤖 AI & Data</b></summary>
<br/>

- **AI IAM Triage Platform:** an agentic loop with 60+ tools across core microservices, logs and metrics that writes up RCAs automatically.
- **Real-time Audience Estimator:** Databricks (Spark) + S3 + Aerospike with a high-density bitmap model that forecasts a campaign's blast radius before it goes out.
- **Streaming Platform × Attribute Store:** an integration that helped deliver a **6%** fraud reduction and **8%** better voucher distribution.
- **Collections Allocation Engine:** re-architected a legacy pipeline onto TimeFold (Java / Spring Boot) for multi-line-of-business scale.

</details>

---

### 🧪 Side quests

| Project | What it is | Stack |
|---|---|---|
| 🔑 [**revokebound**](https://github.com/b2pacific/revokebound) | OAuth delegation for AI agents, where "revoke" means it: revoking stops sub-agents too, and even writes that are already running. A design demo, not for production. | Go · OAuth 2.0 / DPoP · MCP · Postgres |
| 🚨 [**incident-agent**](https://github.com/b2pacific/incident-agent) | Finds the root cause of a production incident and quotes its evidence. Code checks every quote, then a second model tries to prove the first one wrong. Read-only. | Go · LLMs · Kubernetes · MCP |
| 🕸️ [**crossripple**](https://github.com/b2pacific/crossripple) | "What breaks in other repos if I change this endpoint?" Follows HTTP, gRPC and Kafka links across services, and ties them to issues, docs and Slack threads. | Go · tree-sitter · Postgres · MCP |
| 🎲 [**rulebreaker**](https://github.com/b2pacific/rulebreaker) | Build rules on any event data without code, then let it search for the sequence of events that gets past them, before you go live. | Go · TypeScript · Z3 |
| 🧠 [**local-mind**](https://github.com/b2pacific/local-mind) | A local-only personal agent: pgvector memory of your Gmail & WhatsApp, a small local model reasoning over it with tools, and it acts on the web only with your approval. | Python · Postgres · pgvector |
| 🏭 [**sdlc-agent-team**](https://github.com/b2pacific/sdlc-agent-team) | Self-hosted multi-agent SDLC: an LLM router picks a pipeline (PM → Coding → Review → QA → Verifier) with retries, approval gates and an eval harness. | Python · LLMs |
| 🔬 **Gophers Eye** | Feeds Go `pprof` traces through graph parsing + LLM analysis to find the expensive call stacks in a microservice. Profiling audits: 20 min → under 2. | Go · pprof · LLMs |
| 🌐 [**scriptdns**](https://github.com/b2pacific/scriptdns) | CLI DNS client with forward & reverse lookups across IPv4/IPv6. | JavaScript |
| 🔌 [**WebPocket**](https://github.com/b2pacific/WebPocket) | Test your WebSocket servers without living in the browser console. | JavaScript |

#### 🌍 Open source

I contribute to open source whenever something I use needs fixing or could be better. Bug fixes, features, docs: if I hit it, I'd rather send a PR than file a complaint. Browse my [**repositories**](https://github.com/b2pacific?tab=repositories) and [**pull requests**](https://github.com/pulls?q=is%3Apr+author%3Ab2pacific+is%3Apublic) to see what I've been up to.

---

### 🧰 Toolbox

<div align="center">

**Languages**<br/>
<img src="./assets/toolbox/languages.svg" alt="Go, Java, Python, TypeScript, JavaScript, C++" />

**Data, Streaming & Storage**<br/>
<img src="./assets/toolbox/data.svg" alt="Kafka, Flink, Aerospike, DynamoDB, Redis, MongoDB, MySQL, PostgreSQL, Databricks" />

**Cloud, Infra & Observability**<br/>
<img src="./assets/toolbox/infra.svg" alt="AWS, Docker, Prometheus, Grafana, GitHub Actions, Nginx" />

**Frameworks**<br/>
<img src="./assets/toolbox/frameworks.svg" alt="Spring, Node.js, Express, GraphQL, React" />

</div>

---

### 🗺️ The road so far

```
2019 ──┬── 🎓 IIIT Bhopal · B.Tech, Electronics & Communication (CGPA 8.37)
2020 ──┼── 🛠️  Freelance & startup gigs: Solo Securities, ManKiBaat, Gritsa Technologies
       ├── ❄️  Winter of Code · open source on Canvasboard
2021 ──┼── 🌱 Develop for Good · React Native + Salesforce/Heroku for a non-profit
       ├── 🔬 IIT Bhilai · Research Intern, porting SHA-3 to CUDA on GPUs
       ├── 🚀 iNeuron.ai · Built the admin backend from scratch (Node, Mongo, Redis, AWS)
2023 ──┼── 💳 CRED · Backend Engineer: streaming, attribute store, collections, fraud
2025 ──┼── 🔐 CRED · Backend Engineer 2: IAM, OAuth/OIDC, DSLs, AI triage
2026 ──┴── 🚧 Building what's next...
```

---

### 📊 GitHub at a glance

<div align="center">

<img src="./profile-summary-card-output/tokyonight/0-profile-details.svg" width="100%" />

<img src="./profile-summary-card-output/tokyonight/3-stats.svg" width="49%" />
<img src="./profile-summary-card-output/tokyonight/2-most-commit-language.svg" width="49%" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/b2pacific/b2pacific/output/github-snake-dark.svg" />
  <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/b2pacific/b2pacific/output/github-snake.svg" width="100%" />
</picture>

</div>

---

<div align="center">

### 💬 Let's talk

Happy to nerd out about:

`Distributed Systems` · `Databases & Storage Engines` · `Go` · `Java` · `System Design` · `Event Streaming` · `Identity & Security` · `AI Agents` · `LLMs` · `Performance Tuning` · `Compilers & DSLs` · `Platform Engineering`

…or about whatever novel you're reading right now. 📚

⚡ **Fun fact:** before all the backend work, I spent a summer making SHA-3 run on GPUs.

<img src="./assets/footer.svg" width="100%" />

</div>
