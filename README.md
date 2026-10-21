<!--
  BEFORE PUBLISHING:
  1. Check repo links: trading-floor, price-watch, powerlifting-engine, KnowFlow (others are your real repo names).
  2. Replace FORMANCE_PR_URL with your merged PR link.
  3. Confirm the KnowFlow stack line (marked TODO below).
  4. Upload Mahfuz_Chowdhury_CV.pdf to this repo, or delete the CV badge.
-->

<div align="center">

# Mahfuz Chowdhury

**Graduate Software Engineer &nbsp;|&nbsp; Backend & Distributed Systems**

Go · C++ · Java · Python · TypeScript &nbsp;—&nbsp; comfortable from the database to the UI

BSc Computer Science, First Class Honours (City, University of London) &nbsp;·&nbsp; ex-Software Engineer Intern, American Express

<br/>

<a href="https://mc161.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
<a href="https://linkedin.com/in/mahfuzcswe"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:mahfuzcswe@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="./Mahfuz_Chowdhury_CV.pdf"><img src="https://img.shields.io/badge/CV-2EA44F?style=for-the-badge&logo=readthedocs&logoColor=white" alt="CV"/></a>

<img src="https://img.shields.io/badge/Open_to-Graduate_SWE_roles-3FB950?style=flat-square" alt="Open to work"/>
<img src="https://img.shields.io/badge/Location-London,_UK-555555?style=flat-square" alt="London"/>

</div>

<br/>

## About

I build backend systems and care about the parts that break in production: concurrent writers, crashed workers, slow clients and flaky upstreams. At American Express I helped migrate a live service from Java to Go without breaking the teams that depended on it, and built an internal tracing tool that 10 of 12 engineering teams adopted.

I've also shipped full-stack products end to end — React front ends, Node and Python APIs, auth, deployment — and won a hackathon leading a team of four.

<br/>

## Projects

<table>
<tr>
<td width="50%" valign="top">

### [Risk Watch](https://github.com/MC-161/riskwatch-public)
Full-stack platform I deployed and kept running in production: live price streaming, async compute jobs and 50+ UI components. &nbsp;[Live](https://riskwatch.vercel.app) · [Demo video](https://youtu.be/lxeDFfbjbmo)

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

- Heavy jobs run off the request path: Celery workers, Redis Streams and a Go WebSocket gateway, so the API never blocks
- C++ simulation engine: 10k paths in **0.41s**, verified against NumPy/SciPy to 1e-6
- Diagnosed and fixed a production incident where workers silently skipped jobs

</td>
<td width="50%" valign="top">

### [Trading Floor](https://github.com/MC-161/trading-floor) &nbsp;<img src="https://img.shields.io/badge/in_progress-orange?style=flat-square" alt="In progress"/>
Real-time multiplayer system: many clients write concurrently to one shared state, live-synced to every screen. It's a stock-trading game.

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

- Concurrent writes ordered deterministically by server arrival (price–time matching engine)
- Event-sourced: any session **replays byte-identically**, and dropped clients recover state on reconnect

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Price Watch](https://github.com/MC-161/price-watch)
Horizontally scaled job scheduler that polls retailer prices and sends alerts, built to survive crashes and rate limits.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?style=flat-square&logo=testcontainers&logoColor=white)

- Reproduced a double-claim race between schedulers, fixed it with `SELECT … FOR UPDATE SKIP LOCKED`, proven on real Postgres
- Transactional outbox and idempotent dispatch, so no alert is lost or duplicated across crashes

</td>
<td width="50%" valign="top">

### [Powerlifting Analytics Engine](https://github.com/MC-161/powerlifting-engine)
In-memory columnar query engine over 4M competition results.

![C++](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=google&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Google Benchmark](https://img.shields.io/badge/Google_Benchmark-4285F4?style=flat-square&logo=google&logoColor=white)

- Ranking queries in **5.2 ms vs 103 ms** row-oriented (~20×) at half the memory
- Runs as its own gRPC service rather than via cgo, so an engine crash costs one endpoint, not the API

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [HoopsInsight](https://github.com/MC-161/HoopsInsight)
NBA analytics web app with interactive player and team dashboards. &nbsp;[Live](https://hoopsinsight.vercel.app)

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)
![Mocha](https://img.shields.io/badge/Mocha-8D6748?style=flat-square&logo=mocha&logoColor=white)

- Separate client and REST API, with backend unit and integration tests in Mocha, Chai and Sinon

</td>
<td width="50%" valign="top">

### [Sonomon](https://github.com/MC-161/DotPlot_App) &nbsp;<img src="https://img.shields.io/badge/hackathon-1st_of_7-gold?style=flat-square" alt="1st place"/>
Patient-management app with 3D breast-scan visualisation, built leading a team of 4. &nbsp;[Live](https://sonomon.vercel.app)

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

- Cut page load from **6.9s to 1.9s** by lazy-loading scans and 3D models
- Shipped 24 hours before the deadline

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [formancehq/ledger](FORMANCE_PR_URL) &nbsp;<img src="https://img.shields.io/badge/open_source-merged-8250DF?style=flat-square&logo=github" alt="Merged"/>
Contribution to an open-source double-entry ledger written in Go.

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

- Made a hot path **~9× faster** (2,580 → 287 ns/op, 62 → 4 allocs/op), verified with benchstat
- Reworked it after maintainer review to keep behaviour identical and memory bounded

</td>
<td width="50%" valign="top">

### [KnowFlow](https://github.com/MC-161/KnowFlow)
Retrieval-augmented search: ask questions in plain English and get answers grounded in your own documents.

<!-- TODO: confirm this stack matches the repo -->
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Llama 3](https://img.shields.io/badge/Llama_3-0467DF?style=flat-square&logo=meta&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-vector_search-6E40C9?style=flat-square)

- Documents embedded into a vector index; answers generated from the retrieved passages

</td>
</tr>
</table>

<br/>

## Tech

| | |
|---|---|
| **Languages** | ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Gin](https://img.shields.io/badge/Gin-008ECF?style=flat-square&logo=go&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=google&logoColor=white) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?style=flat-square&logo=shadcnui&logoColor=white) ![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=flat-square) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![TimescaleDB](https://img.shields.io/badge/TimescaleDB-FDB515?style=flat-square&logo=timescale&logoColor=black) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) |
| **Testing** | ![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white) ![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?style=flat-square&logo=testcontainers&logoColor=white) ![Mocha](https://img.shields.io/badge/Mocha-8D6748?style=flat-square&logo=mocha&logoColor=white) ![Chai](https://img.shields.io/badge/Chai-A30701?style=flat-square&logo=chai&logoColor=white) ![Google Benchmark](https://img.shields.io/badge/Google_Benchmark-4285F4?style=flat-square&logo=google&logoColor=white) |
| **Infra** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white) |





<div align="center">
<sub>Currently building Trading Floor &nbsp;·&nbsp; Off the keyboard: powerlifting meets, parkrun, basketball, badminton</sub>
</div>
