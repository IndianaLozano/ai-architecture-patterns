# LinkedIn post (attach a screenshot of the site; put the link in the first comment)

## English

Most AI demos break the moment they meet production.

Over the last weeks I mapped the architecture patterns that keep LLM systems reliable, and turned them into a free field guide:

→ 12 patterns, from prompt chaining and routing to agent loops, RAG and MCP tool gateways
→ For each one: when to use it, when to skip it, and what it costs
→ A pattern picker: tick what's true about your use case and get the smallest architecture that covers it
→ A section I rarely see covered: an agent is a workload. Give it an identity (workload identity, mTLS, scoped tokens, policy outside the model)

The rule I keep coming back to: single prompt → workflow → agent. Move right only when your evals prove the simpler step fails.

I come from backend and platform engineering (Java, Spring, Kubernetes, PKI), so this guide is written from the "how do we run this safely" side.

Next up: a Spanish edition and Java + Spring Boot reference implementations for each pattern.

Link in the first comment. Which pattern do you use most in production? 👇

#AI #SoftwareArchitecture #LLM #AIEngineering #Java #PlatformEngineering

---

## Español

La mayoría de las demos de IA se rompen apenas llegan a producción.

Armé una guía gratuita con los patrones de arquitectura que hacen que los sistemas con LLMs sean confiables:

→ 12 patrones: prompt chaining, routing, agentes, RAG, gateways MCP y más
→ Para cada uno: cuándo usarlo, cuándo no, y cuánto cuesta
→ Un selector de patrones: marcás tu caso de uso y te arma la arquitectura mínima
→ Seguridad de agentes: un agente es un workload, dale una identidad (workload identity, mTLS, tokens con scope)

La regla: prompt único → workflow → agente. Avanzá solo cuando tus evals demuestren que lo simple no alcanza.

Link en el primer comentario. ¿Qué patrón usás más en producción? 👇

#IA #ArquitecturaDeSoftware #LLM #Java #Argentina

---

## First comment

Guide: https://indianalozano.github.io/ai-architecture-patterns/
Source (stars and feedback welcome): https://github.com/IndianaLozano/ai-architecture-patterns
