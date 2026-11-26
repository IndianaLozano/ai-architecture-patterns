# AI Architecture Patterns

A field guide to building LLM systems that survive production: 12 architecture patterns, a pattern picker, a security spotlight on agent identity, and a production checklist.

**Live site:** https://indianalozano.github.io/ai-architecture-patterns/
**Author:** Indiana Lozano, Senior Software Engineer, Argentina
**First published:** 2026-11-26

## What's inside

| Code | Pattern | Category |
|------|---------|----------|
| AP-01 | Prompt Chaining | Workflow |
| AP-02 | Routing | Workflow |
| AP-03 | Parallelization | Workflow |
| AP-04 | Orchestrator–Workers | Agentic |
| AP-05 | Evaluator–Optimizer | Workflow |
| AP-06 | Tool-Using Agent Loop | Agentic |
| AP-07 | Retrieval-Augmented Generation | Knowledge |
| AP-08 | Tool Gateway (MCP) | Knowledge |
| AP-09 | Memory Layers | Knowledge |
| AP-10 | Guardrails Sandwich | Production |
| AP-11 | Human-in-the-Loop Gate | Production |
| AP-12 | Caching & Model Cascade | Production |

Each pattern covers: the problem it solves, a flow diagram, when to use it, when to skip it, the trade-off, and one production practice.

## Roadmap

- [x] v1.0: pattern catalog, picker, agent security spotlight, best practices
- [ ] v1.1: Spanish edition (Edición en español)
- [ ] v1.2: reference implementations in Java 21 + Spring Boot (one module per pattern, with evals)
- [ ] v1.3: secure agent reference: SPIFFE workload identity + mTLS to an MCP server on Kubernetes

## Run locally

It's one static file. Open `index.html` in a browser, or run:

```bash
python3 -m http.server 8000
```

## License

- **Content** (text, diagrams, structure, pattern descriptions): © 2026 Indiana Lozano, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Share it with credit; no commercial use; no modified versions.
- **Code** (HTML/CSS/JS of the site and future code samples): [MIT](LICENSE-CODE).

See [AUTHORSHIP.md](AUTHORSHIP.md) for how to cite this work.

## Contact

Feedback and pattern suggestions are welcome through [Issues](https://github.com/IndianaLozano/ai-architecture-patterns/issues).
