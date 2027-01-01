# Hi, I'm Daniel Kang

- 🎓 B.S. in Math & CS, University of Illinois Urbana-Champaign, December 2026
- 🛠️ I build backend and distributed systems, and I test what happens when parts of them fail: crashed workers, slow replicas, missing evidence
- 💻 Mostly Go, Python, TypeScript and PostgreSQL
- 🔍 **Looking for software engineering roles**: New grad full-time · Internships open to recent graduates (Spring / Summer 2027)
- 📫 [dkang.uiuc@gmail.com](mailto:dkang.uiuc@gmail.com) · [LinkedIn](https://www.linkedin.com/in/danielkangdev)

## Projects

Each project comes with its measurements and known limits.

### [TaskRelay](https://github.com/danielkangdev/taskrelay)
A background job queue built on PostgreSQL, in TypeScript. When a worker crashes, its job goes back to the queue and another worker runs it.

- 43 workers killed with SIGKILL across 10,000 jobs: no job lost, no duplicate report written
- Up to 3,865 jobs/s on a laptop with durable commits
- 3.3 ms median wake-up with `LISTEN/NOTIFY`, against 447 ms for fixed polling

### [SearchAgg](https://github.com/danielkangdev/searchagg)
A sharded search engine in Go, using only the standard library: its own index and BM25 ranking over 220,392 Wikipedia articles, with two copies of every shard. It still answers when copies are stopped or the load is too high.

- 1,200 queries/s on a laptop with at least 99% complete answers, in each of four load tests
- 99.9-100% complete answers after one copy of a shard is killed at 840 queries/s, and 93-97% at 1,260
- At twice the load it can carry, admission control raises complete answers from about 25% to 62% and 86% in two runs

### [Paper RAG](https://github.com/danielkangdev/paper-rag)
Question answering over research papers and internal documents, in Python. Answers cite the paper, section and page, and it declines when the evidence is weak.

- Recall@10 of 0.667 with hybrid search and reranking, against 0.489 for dense search alone
- Document-level permissions, with no unauthorized results in 8,160 checked hits
- Available through a CLI, a REST API and an MCP server

## Open source

Pull requests merged into other projects:

- [pg-boss #1085](https://github.com/timgit/pg-boss/pull/1085) (PostgreSQL job queue for Node.js): events for when the `LISTEN/NOTIFY` connection drops and when it comes back, released in 12.44.0
- [Inspect Scout #1103](https://github.com/meridianlabs-ai/inspect_scout/pull/1103) (transcript analysis for AI agents): keeps the last tool results before a context compaction or at the end of a session, which were missing from imported Claude Code and Codex sessions
- [SQLFluff #9826](https://github.com/sqlfluff/sqlfluff/pull/9826) (SQL linter and formatter): parsing for Oracle sharded and duplicated tables, consistent-hash partitions and `TABLESPACE SET`
- [Girru #530](https://github.com/Dpro-at/Girru/pull/530) (open-source AI bot): Simplified Chinese text for setup, sign-in and shared labels

## Writing

- [When a coding agent guesses, does it tell you?](https://github.com/danielkangdev/articles/tree/main/claude-md): four versions of Claude Sonnet on 12 tasks that leave questions open, 624 runs

## Tools used in these projects

Go, Python, TypeScript, Node.js, PostgreSQL, SQLite, Qdrant, FastAPI, Fastify, Docker, GitHub Actions, Prometheus
