# Project CAT — Computer Assistant Technology

**A long-term AI desktop assistant project built while learning computer science.**

Project CAT aims to grow from a small C command-line program into a desktop assistant that can communicate naturally, provide useful computer information, and carry out carefully approved tasks.

## Current status

**Stage:** Project setup  
**Version:** 0.1 (scaffold)  
**Implementation status:** The project is not yet a working AI assistant. The current C file is only a starter program.

## Long-term goals

- Build a reliable desktop application.
- Learn systems programming and how operating systems expose computer information.
- Add an AI conversation service.
- Store useful settings and conversation context locally.
- Support carefully controlled actions with clear user approval.
- Test, document, and release the project professionally.

## Planned technology

- **C:** systems-level application core and Windows integration.
- **Python (later):** AI/model integration and experiments.
- **SQLite (later):** local structured storage.
- **Git and GitHub:** version control, documentation, and collaboration.

The architecture may change as research and implementation teach us what works best.

## Repository layout

```text
project-cat/
├── README.md
├── .gitignore
├── docs/
│   ├── ARCHITECTURE.md
│   ├── RESEARCH.md
│   └── ROADMAP.md
├── src/
│   └── main.c
└── tests/
    └── README.md
```

## Development principles

1. Build in small, testable stages.
2. Understand code before adding complexity.
3. Keep secrets and personal data out of Git.
4. Never let an AI-generated instruction execute arbitrary system commands.
5. Require explicit approval for actions that affect the computer.
6. Document what is implemented, what is planned, and what is experimental.

## Getting started

The first milestone is a small C command-line assistant. We will develop and test it locally, then commit meaningful progress to this repository.

See [the roadmap](docs/ROADMAP.md) for the learning and development plan.
