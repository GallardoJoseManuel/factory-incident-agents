# Decision log

Every significant design decision, with the alternatives considered and why one was
chosen. Open decisions are settled before the phase that needs them.

---

## D1. Language: Python 3.12

**Decided (phase 0).** It is the language of the AI and data ecosystem (LLM SDKs, MCP,
scikit-learn, pandas) and the one used in the previous project. The phase 6 frontend
will be separate.

## D2. Hand-written agent loop, no framework

**Decided (phase 0).**

Alternatives:
- **LangGraph / CrewAI / AutoGen:** they provide orchestration out of the box, but they
  hide exactly what this project sets out to study: what information flows between
  agents and what it costs. They also add fast-moving dependencies.
- **Provider-managed agents** (for example Claude Managed Agents, in beta: the provider
  runs the loop and a container for the tools, and bills session time on top of
  tokens). They remove work, but the experiment needs control over orchestration and
  custom events at every step for the control room, and the plant and its tools run
  locally.
- **Own loop on the provider's official SDK (chosen):** a few dozen lines per agent,
  full control of every step, events and traces wherever needed, and it can be
  explained end to end in an interview.

If it proves worthwhile later, the coordinator can be rewritten in LangGraph and the two
compared: that would be one more finding of the project.

## D3. Tools as MCP servers

**Decided (phase 0).** MCP (*Model Context Protocol*) is the open standard for connecting
tools to LLMs. It decouples tools from agents: the same sensor server is used by the
single agent and by the multi-agent analyst without duplicated code, and any MCP client
can test it.

## D4. Faults are injected into a simulated plant

**Decided (phase 0).** There is no public dataset of industrial incidents with the real
cause, the context (spare parts, shifts) and the correct action. By simulating the
plant, every scenario has a known answer and evaluation is automatic. The risk is a
simulator that is too easy; this is mitigated with faults that have similar signatures,
faulty sensors, false alarms and realistic noise, and phase 8 brings in real data
(C-MAPSS).

## D5. LLM provider and models

**Open (before phase 3).**

To be decided:
- **Provider:** Claude (Anthropic), Gemini (Google), local models through Ollama...
  Tool-use quality, cost and rate limits all matter. A multi-agent system makes many
  more calls than the RAG project did, so free-tier limits that worked there may not be
  enough here.
- **Models per agent:** the same model for every agent, or a strong one for the
  coordinator and cheaper ones for the specialists. This is itself one of the phase 4
  experiment variants.
- **Budget** for the evaluations.

The code will have a thin LLM-client layer so that each agent's model is configurable.

## D6. Control-room frontend technology

**Open (before phase 6).** Candidate: React + Vite with React Flow (agent graph) and a
charting library for the sensors, connected over WebSocket. Streamlit, used in the RAG
project, is a poor fit for a view that updates itself in real time.
