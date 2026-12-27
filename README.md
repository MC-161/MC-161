# Mahfuz Chowdhury

Graduate software engineer in London. I build backend and distributed systems in Go, Java, C++ and Python, and I like proving they work: benchmarks, race reproductions, tests against real databases.

- First Class BSc Computer Science, City, University of London (2026)
- Software engineer intern at American Express (2025): helped move a live transaction processor from Java to Go, and co-built a tracing tool adopted by 10 of 12 engineering teams
- **Available now for graduate roles in London**

**[Portfolio](https://mcswe.vercel.app)** · **[CV](https://mcswe.vercel.app/Mahfuz_Chowdhury_CV.pdf)** · **[LinkedIn](https://linkedin.com/in/mahfuzcswe)** · **[Email](mailto:mahfuzcswe@gmail.com)**

## Projects

Product videos and architecture diagrams for all four are on [my portfolio](https://mcswe.vercel.app/#projects).

<table>
<tr>
<td width="50%" valign="top">

<a href="https://weak-link.vercel.app"><img src="images/weak-link.jpg" alt="Weak Link: which lift is holding you back?" width="100%"></a>

### Weak Link

A C++ columnar query engine that compares your lifts with 4 million competition results.

- **5.2 ms** per query, against 104.9 ms for the row-based version, using half the memory
- Runs as its own gRPC service behind a Go API, so an engine crash costs one endpoint, not the whole API

`C++20` `Go` `gRPC`

[Try it](https://weak-link.vercel.app) · [Code](https://github.com/MC-161/liftstore)

</td>
<td width="50%" valign="top">

<a href="https://github.com/MC-161/priceWatch"><img src="images/price-watch.jpg" alt="Price Watch: know when the price drops" width="100%"></a>

### Price Watch

Watches product pages and sends one alert when a price drops to your number. Released as a Mac app.

- In tests on real PostgreSQL, 8 threads race for 1,000 jobs and **each is claimed exactly once**
- The price and its alert are saved in one transaction, so a crash never loses an alert

`Java` `Spring Boot` `PostgreSQL` `Testcontainers`

[Download](https://github.com/MC-161/priceWatch/releases/latest) · [Code](https://github.com/MC-161/priceWatch)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://riskwatch1.vercel.app"><img src="images/risk-watch.jpg" alt="RiskWatch: learn to trade without the risk" width="100%"></a>

### Risk Watch

A portfolio risk platform for students and new investors. My final-year project.

- C++ engine runs a 10,000-path Monte Carlo in **0.41 s**, matching NumPy and SciPy to six decimal places
- Long jobs run on Celery workers and report back through Redis Streams and a Go WebSocket gateway, so the API never blocks

`C++17` `Python` `Go` `Redis` `TimescaleDB` `React`

[Try it](https://riskwatch1.vercel.app) · [Code](https://github.com/MC-161/riskwatch-public)

</td>
<td width="50%" valign="top">

<a href="https://trading-floor-xi.vercel.app"><img src="images/trading-floor.jpg" alt="Trading Floor: coming soon" width="100%"></a>

### Trading Floor (in progress)

A multiplayer trading game: everyone trades live against one shared order book.

- Go matching engine puts concurrent orders in price–time order
- Event-sourced, so any session **replays byte for byte** and dropped players recover exactly

`Go` `WebSocket` `TypeScript`

[Try a sample round](https://trading-floor-xi.vercel.app) · Code not public yet

</td>
</tr>
</table>

## Open source

**[formancehq/ledger #1988](https://github.com/formancehq/ledger/pull/1988)**: made account matching in a Go ledger about 9× faster (2,580 to 287 ns per op). After two rounds of review, the maintainer closed it unmerged: the saving was too small next to a database round trip to justify a process-wide cache. The lesson I took: profile the whole request before optimising one part.

## Earlier work

- **[Sonomon](https://github.com/MC-161/DotPlot_App)**: patient management with 3D scan viewing. Won 1st of 7 teams, leading a team of 4. [Live](https://sonomon.vercel.app)
- **[HoopsInsight](https://github.com/MC-161/HoopsInsight)**: NBA player and team analytics. [Live](https://hoopsinsight.vercel.app)
- **[KnowFlow](https://github.com/MC-161/KnowFlow-architecture)**: system design for searching internal documents in plain English

## Skills

- **Languages:** Java, Go, Python, SQL, TypeScript, JavaScript, C++, C, Bash
- **Frameworks and tools:** Spring Boot, JUnit, Testcontainers, FastAPI, Celery, React, gRPC, pybind11
- **Data and messaging:** PostgreSQL, TimescaleDB, Redis, Kafka, MongoDB
- **Infrastructure:** Docker, Kubernetes, AWS, GitHub Actions, Nginx, Linux
