# Devlog

A record of what is done in each session, the decisions taken and why, and the problems
that come up. New concepts are explained in "Notes: ..." sections.

---

## 2026-12-04 — Phase 0: idea, plan and foundations

### Where the project comes from

After the RAG assistant for the University of Cádiz regulations, the next portfolio
project had to cover what was still missing: agents that act on a real process,
coordination between several agents, and a real-time deployment. Incident management in
an industrial plant was chosen because:

- In real life the process is already split among specialists (whoever reads the data,
  whoever knows the machines, whoever plans the work), so several agents make sense
  rather than being decoration.
- It turns the existing RAG work into one tool of a larger system and ties it to the
  industrial sector.
- Faults can be injected into a simulated plant, so every scenario has a known correct
  answer and can be evaluated automatically.

The full plan is in [plan.md](plan.md) and the decisions in [decisions.md](decisions.md).

### Notes: what an agent is, and when there are "several"

An **agent** is an LLM inside a loop: it receives a task, decides which tool to use, the
program runs the tool and returns the result, and the LLM decides again, until it
considers the task finished. The difference from a fixed workflow (first A, then B, then
C) is that **the model decides the order and number of steps**.

```
task → LLM → tool? ─yes→ run tool → result ─┐
        ↑                                   │
        └───────────────────────────────────┘
          no → final answer
```

A **multi-agent system** is several of those loops, each with its own instructions, its
own tools and **its own context** (what it has read). What is gained:

- **Cleaner contexts:** the sensor analyst does not fill its context with manuals, and
  the technician never sees thousands of readings. With less noise, each one decides
  better.
- **Parallelism:** the specialists work at the same time.
- **Specialisation:** different instructions and models for each role; for example, a
  cheap model to read data and a strong one to coordinate.

What is lost:

- **Information along the way:** the coordinator only sees each specialist's summary,
  not everything it read. If the summary leaves out a key detail, nobody recovers it.
- **Cost and latency:** more model calls and more repeated tokens (every agent needs its
  own copy of the incident context).
- **Complexity:** more moving parts that can fail, and harder debugging.

That is why the comparison with a single agent is the core of the project: it is not
assumed that multi-agent is better.

### Notes: what MCP is

**MCP** (*Model Context Protocol*) is an open protocol for connecting tools and data to
LLMs. An **MCP server** publishes tools (with their name, description and parameter
schema) and an **MCP client** (the agent) discovers and calls them. The advantage is the
separation: the sensor tools are written once and used by any agent or any
MCP-compatible application, with no coupling in the code.

### Foundations

- Package layout `src/factory_agents/` with one subpackage per block: `simulation`,
  `tools`, `agents` and `evaluation`.
- `pyproject.toml` with the development dependencies: `pytest` for tests and `ruff` for
  linting and formatting.
- GitHub Actions CI: every push checks the style and runs the tests.
- The repository is written in English so it works as a portfolio piece for companies
  in any country.
