# Devlog

A record of what is done in each session, the decisions taken and why, and the problems
that come up. Concepts are explained in [notes.md](notes.md).

---

## 2026-12-04 — Phase 0: idea, plan and foundations

### Where the project comes from

The goal is a system of agents that act on a real process, with coordination between
several agents and a real-time deployment. Incident management in an industrial plant
was chosen because:

- In real life the process is already split among specialists (whoever reads the data,
  whoever knows the machines, whoever plans the work), so several agents make sense
  rather than being decoration.
- It turns the existing RAG work into one tool of a larger system and ties it to the
  industrial sector.
- Faults can be injected into a simulated plant, so every scenario has a known correct
  answer and can be evaluated automatically.

The full plan is in [plan.md](plan.md) and the decisions in [decisions.md](decisions.md).
Concepts such as agents, multi-agent systems and MCP are explained in
[notes.md](notes.md).

### Foundations

- Package layout `src/factory_agents/` with one subpackage per block: `simulation`,
  `tools`, `agents` and `evaluation`.
- `pyproject.toml` with the development dependencies: `pytest` for tests and `ruff` for
  linting and formatting.
- GitHub Actions CI: every push checks the style and runs the tests.
