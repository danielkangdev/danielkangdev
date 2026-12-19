# Hi, I'm Jian Kang

I study Math & CS at the University of Illinois Urbana-Champaign, graduating in December 2027. I build backend and distributed systems, and I test what happens when parts of them fail: crashed workers, slow replicas, missing evidence. Each project below comes with its measurements and known limits.

**Looking for software engineering roles**, in this order:

1. Spring 2027 internship
2. New grad, full-time
3. Summer 2027 internship

Contact: [dkang.uiuc@gmail.com](mailto:dkang.uiuc@gmail.com)

## Projects

### [TaskRelay](https://github.com/danielkangdev/taskrelay)
A background job queue built on PostgreSQL, in TypeScript. When a worker crashes, its job goes back to the queue and another worker runs it.

- 43 workers killed with SIGKILL across 10,000 jobs: no job lost, no duplicate report written
- Up to 3,865 jobs/s on a laptop with durable commits
- 3.3 ms median wake-up with `LISTEN/NOTIFY`, against 447 ms for fixed polling

### [SearchAgg](https://github.com/danielkangdev/searchagg)
A search aggregation service in Go, using only the standard library. It queries 64 shards at once and still answers when some are slow or down, using hedged requests, request coalescing and partial results.

- Failed requests cut from 6.61% to at most 0.02% per run, and median p95 latency from 350 ms to 66 ms
- About 5% extra requests sent to get there
- Measured on a simulated cluster with injected faults

### [Paper RAG](https://github.com/danielkangdev/paper-rag)
Question answering over research papers and internal documents, in Python. Answers cite the paper, section and page, and it declines when the evidence is weak.

- Recall@10 of 0.667 with hybrid search and reranking, against 0.489 for dense search alone
- Document-level permissions, with no unauthorized results in 8,160 checked hits
- Available through a CLI, a REST API and an MCP server

## Tools used in these projects

Go, Python, TypeScript, Node.js, PostgreSQL, SQLite, Qdrant, FastAPI, Fastify, Docker, GitHub Actions, Prometheus
