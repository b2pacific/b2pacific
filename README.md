<!-- Header -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ADD8,100:1e3a5f&height=180&section=header&text=Prashant%20Pandey&fontSize=48&fontColor=ffffff&fontAlignY=36&desc=Backend%20%26%20Platform%20Engineer%20%C2%B7%20Bengaluru%2C%20India&descAlignY=58&descSize=16" width="100%" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=00ADD8&center=true&vCenter=true&width=640&lines=I+build+identity+platforms+that+millions+log+in+through.;I+write+Go+that+makes+cloud+bills+smaller.;I+taught+an+AI+agent+to+do+on-call+triage.;Currently%3A+building+something+new+%F0%9F%9A%A7" alt="Typing SVG" /></a>

<p>
<a href="https://prashantpandey.dev"><img src="https://img.shields.io/badge/Website-000000?style=flat-square&logo=About.me&logoColor=white" /></a>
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
| 🧠 [**local-mind**](https://github.com/b2pacific/local-mind) | A local-only personal agent: pgvector memory of your Gmail & WhatsApp, a small local model reasoning over it with tools, and it acts on the web only with your approval. | Python · Postgres · pgvector |
| 🏭 [**sdlc-agent-team**](https://github.com/b2pacific/sdlc-agent-team) | Self-hosted multi-agent SDLC: an LLM router picks a pipeline (PM → Coding → Review → QA → Verifier) with retries, approval gates and an eval harness. | Python · LLMs |
| 🔬 **Gophers Eye** | Feeds Go `pprof` traces through graph parsing + LLM analysis to find the expensive call stacks in a microservice. Profiling audits: 20 min → under 2. | Go · pprof · LLMs |
| 🗂️ [**distributed_fs**](https://github.com/b2pacific/distributed_fs) | A distributed file system, because reading the papers wasn't enough. | Go |
| 🔑 [**OAuth_Manager**](https://github.com/b2pacific/OAuth_Manager) | A GitHub-style OAuth provider you can drop in as a microservice, with scoped access and rate limiting. | TypeScript · Node |
| 🌐 [**scriptdns**](https://github.com/b2pacific/scriptdns) | CLI DNS client with forward & reverse lookups across IPv4/IPv6. | JavaScript |
| 🔌 [**WebPocket**](https://github.com/b2pacific/WebPocket) | Test your WebSocket servers without living in the browser console. | JavaScript |
| 🧭 [**pathvisualiser**](https://github.com/b2pacific/pathvisualiser) | Watch Dijkstra, A\*, BFS/DFS race through mazes built by Kruskal's and Prim's. | JavaScript |

---

### 🧰 Toolbox

<div align="center">

**Languages**<br/>
<img src="https://skillicons.dev/icons?i=go,java,python,ts,js,cpp&theme=dark" />

**Data, Streaming & Storage**<br/>
<img src="https://skillicons.dev/icons?i=kafka,dynamodb,redis,mongodb,mysql,postgres&theme=dark" />
<img src="https://img.shields.io/badge/Apache_Flink-E6526F?style=for-the-badge&logo=apacheflink&logoColor=white" height="48" />
<img src="https://img.shields.io/badge/Aerospike-C22127?style=for-the-badge&logoColor=white" height="48" />
<img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" height="48" />

**Cloud, Infra & Observability**<br/>
<img src="https://skillicons.dev/icons?i=aws,docker,prometheus,grafana,githubactions,nginx&theme=dark" />

**Frameworks**<br/>
<img src="https://skillicons.dev/icons?i=spring,nodejs,express,graphql,react&theme=dark" />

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

<img height="165" src="https://github-readme-stats.vercel.app/api?username=b2pacific&show_icons=true&hide_border=true&theme=tokyonight&include_all_commits=true&count_private=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=b2pacific&layout=compact&hide_border=true&theme=tokyonight&langs_count=8" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=b2pacific&theme=tokyo-night&hide_border=true&area=true" width="100%" />

</div>

---

<div align="center">

### 💬 Let's talk

Happy to nerd out about:

`Distributed Systems` · `Databases & Storage Engines` · `Go` · `Java` · `System Design` · `Event Streaming` · `Identity & Security` · `AI Agents` · `LLMs` · `Performance Tuning` · `Compilers & DSLs` · `Platform Engineering`

…or about whatever novel you're reading right now. 📚

⚡ **Fun fact:** before all the backend work, I spent a summer making SHA-3 run on GPUs.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a5f,100:00ADD8&height=100&section=footer" width="100%" />

</div>
