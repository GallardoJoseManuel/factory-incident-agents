# factory-incident-agents

A control room where **several AI agents** handle incidents in a simulated industrial
plant. When an alarm is triggered, a coordinator splits the work among a sensor
analyst, a technician who looks up the maintenance manuals and a planner for spare parts
and shifts. A reviewer checks the proposal and a human approves the final work order.

The question driving the project: **when is a multi-agent system worth it compared with
a single agent that has every tool?** It is answered by measuring accuracy, cost and
latency on a benchmark of scenarios with injected faults, whose correct resolution is
known.

> 🚧 Work in progress. Status and phases are in the [plan](docs/plan.md).

## Documentation

- [Project plan](docs/plan.md): architecture, levels and phases.
- [Decision log](docs/decisions.md): every design decision, with alternatives and
  reasoning.
- [Devlog](docs/devlog.md): what was done in each session.
- [Notes](docs/notes.md): explanations of the concepts and tools used.

## Development

```bash
python -m venv .venv
source .venv/bin/activate        # on Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -e ".[dev]"

pytest                           # tests
ruff check .                     # linting
ruff format --check .            # formatting
```

## License

MIT
