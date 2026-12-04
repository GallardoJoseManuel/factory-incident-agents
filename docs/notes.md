# Notes

Explanations of the concepts and tools used in the project, grouped by topic.

- [Agents and multi-agent systems](#agents-and-multi-agent-systems)
- [MCP (Model Context Protocol)](#mcp-model-context-protocol)
- [Provider SDK](#provider-sdk)
- [pyproject.toml](#pyprojecttoml)
- [Ruff](#ruff)
- [CI (Continuous Integration)](#ci-continuous-integration)
- [Postgres and TimescaleDB](#postgres-and-timescaledb)
- [OpenTelemetry and Langfuse](#opentelemetry-and-langfuse)

---

## Agents and multi-agent systems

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

## MCP (Model Context Protocol)

An open protocol for connecting tools and data to LLMs; think of it as a "USB port for
AI tools".

- An **MCP server** is a small program that publishes tools, each with a name, a
  description and the parameters it accepts. For example:
  `get_sensor_readings(machine, sensor, start, end)`.
- An **MCP client** (here, each agent) connects to the server, discovers which tools
  exist and calls them.

The advantage is the separation: a tool is written once and can be used by any agent or
any MCP-compatible application (the single agent, the multi-agent analyst, or a desktop
assistant to try it by hand), with no coupling in the code.

## Provider SDK

The **provider** is the company that offers an LLM through an API (Anthropic with
Claude, Google with Gemini, ...). Its **SDK** (*Software Development Kit*) is the
official library for using that API from code: instead of building HTTP requests by
hand, the code calls functions such as `client.messages.create(...)`.

"A hand-written agent loop on top of the provider's SDK" means the agent loop is written
in this project using only that library, without a framework such as LangChain or
LangGraph in between.

## pyproject.toml

The "ID card" of a Python project: a configuration file in TOML format that holds

- the project's name, version and required Python version,
- its dependencies (and optional groups, such as `dev` for development tools),
- the configuration of tools such as pytest and ruff.

`pip install -e ".[dev]"` reads this file to know what to install (`-e` installs the
project in *editable* mode, so code changes apply without reinstalling; `[dev]` adds the
development group). It replaces the older `requirements.txt` and `setup.py`, and is the
official standard today.

## Ruff

A tool that checks Python code **without running it**. It does two jobs:

**1. Linter (`ruff check .`).** Finds errors and bad practices that Python would only
report when they fail, or never. For example:
- an `import` that is never used, or a variable that is assigned and never read;
- using a variable that does not exist (Python only fails when that line runs, which
  may be a rare case);
- classic bugs, such as a list as a default argument (`def f(x=[])`): the list is shared
  between calls and causes very hard-to-find errors;
- outdated syntax that has a better modern form.

The project enables five rule families in `pyproject.toml`: **E/F** (basic errors),
**I** (import order), **B** (common bugs) and **UP** (modern Python 3.12 syntax). Some
issues can be fixed automatically with `ruff check --fix .`.

**2. Formatter (`ruff format .`).** Rewrites the code in a uniform style (indentation,
quotes, spacing, how long lines are split), so nobody decides style by hand and the
whole project reads as if one person wrote it. With `--check` it changes nothing and
only reports files that do not comply, which is what CI does.

**Why Ruff:** it replaces three older tools (**flake8** for errors, **isort** for
imports, **black** for formatting) with a single one, written in Rust and 10–100 times
faster. It is the standard for new Python projects.

## CI (Continuous Integration)

A system that, every time code is pushed to GitHub, downloads it onto a clean machine,
installs everything and runs the checks automatically (here, `ruff` and `pytest`). If
something fails, the commit is marked with a red ✗ on GitHub; if everything passes,
with a green ✓.

It serves two purposes:
- catching straight away any change that breaks something;
- proving the project works on a machine other than the developer's own (no more "it
  works on my laptop").

The project's CI lives in `.github/workflows/ci.yml` and runs on **GitHub Actions**,
GitHub's free CI service.

## Postgres and TimescaleDB

- **Postgres (PostgreSQL)** is the most widely used open-source relational database in
  industry. It stores the business data: machines, inventory, technicians, shifts and
  work orders, as related tables queried with SQL.
- **TimescaleDB** is a Postgres extension for **time series**, such as sensor readings:
  millions of rows that are almost always queried by time window. It turns a table into
  a *hypertable*, automatically split into chunks by time, while queries stay plain SQL.

Storage is kept under control with:
- **compression** of old chunks (usually a 90 %+ saving for time series);
- **retention policies** that delete raw readings past a set age and keep only
  pre-computed aggregates (*continuous aggregates*, e.g. per-minute averages).

Both run in **Docker**, so the setup is identical on a laptop, in CI and in the cloud.

## OpenTelemetry and Langfuse

A **trace** is the full record of one execution, shaped as a tree: the incident contains
the coordinator's call, which contains the LLM call, which contains the tool call... Each
step has its duration, tokens, cost, inputs and outputs.

- **OpenTelemetry** is the open standard for producing and sending traces. It is used
  across the whole software industry, not only in AI.
- **Langfuse** is a web application that receives those traces and displays them for
  inspection, specialised in LLM applications.

Because the project emits traces through the standard, switching to another backend
(Datadog, Grafana, ...) only means changing where the traces are sent.
