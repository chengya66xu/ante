# Mini Orchestrator Py

A lightweight terminal-first orchestration runtime for multi-step repository inspection.

## Why this project

This project is a small prototype for an orchestration layer in agent systems.
Instead of treating execution as a single tool call, it models task execution as a structured loop:

plan -> act -> observe -> update state -> decide next step -> finish

The current version focuses on repository inspection in terminal environments.

## Current capabilities

- confirm current workspace
- inspect top-level repository structure
- scan key metadata files
- read README / manifest previews
- infer project type
- generate structured execution traces
- distinguish execution success from useful observation

## Project structure

```text
mini_orchestrator_py/
├── main.py
├── README.md
├── requirements.txt
├── trace.json
└── orchestrator/
    ├── __init__.py
    ├── executor.py
    ├── orchestrator.py
    ├── planner.py
    ├── state.py
    ├── types.py
    └── utils.py

