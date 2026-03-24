# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working with this repository.

## Project Overview

**cmdBlockDraw** is a repository currently in its initial state with no source code committed yet. This document will be updated as the codebase evolves. Use the sections below as the expected conventions and workflows to follow when contributing.

---

## Repository Status

- **State**: Empty / initial setup — no source files exist yet.
- **Remote**: `984JC/cmdBlockDraw` on GitHub.
- **Active development branch**: `claude/add-claude-documentation-dgXzy`

---

## Git Workflow

### Branch Naming
- Feature branches: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`
- Docs branches: `docs/<short-description>`
- Claude-initiated branches: `claude/<task-slug>`

### Commit Messages
- Use the imperative mood: "Add feature" not "Added feature"
- Keep the subject line under 72 characters
- Reference issue numbers when applicable: `Fix crash on empty input (#42)`

### Push Protocol
- Always push with tracking: `git push -u origin <branch-name>`
- Never force-push to `main` or shared branches
- Open a pull request for all changes to `main`

---

## Development Workflow

Since the project is in its initial phase, the following conventions should be established as code is added:

### Setting Up the Project
```bash
# Clone the repository
git clone <repo-url>
cd cmdBlockDraw

# Install dependencies (update once package manager is chosen)
# e.g., npm install / pip install -r requirements.txt / cargo build
```

### Running the Project
```bash
# To be documented once entry point is established
```

### Running Tests
```bash
# To be documented once test framework is chosen
```

### Building
```bash
# To be documented once build system is established
```

---

## Code Conventions

### General
- Prefer clarity over cleverness — code should be easy to read at a glance
- Keep functions small and focused on a single responsibility
- Avoid introducing external dependencies unless clearly necessary

### File Organization
- Source files go in `src/`
- Tests mirror the source structure under `tests/` or `src/__tests__/`
- Configuration files stay at the project root
- Documentation goes in `docs/`

### Naming
- Use descriptive names; avoid abbreviations unless universally understood
- Constants: `UPPER_SNAKE_CASE`
- Functions/variables: `camelCase` (JS/TS) or `snake_case` (Python/Rust)
- Classes/types: `PascalCase`

---

## AI Assistant Guidelines

When working in this repository as an AI assistant:

1. **Read before editing** — always read a file before modifying it.
2. **Minimal changes** — only change what is needed for the task at hand; avoid refactoring unrelated code.
3. **No speculative features** — do not add functionality that was not requested.
4. **No force pushes** — never push with `--force` to shared branches.
5. **Confirm destructive actions** — ask before deleting files, dropping data, or resetting history.
6. **Commit on the correct branch** — always verify you are on the designated feature branch before committing.
7. **Keep CLAUDE.md current** — update this file whenever the project structure, workflow, or conventions change significantly.

---

## Updating This File

When the project gains source code, update the following sections:

- [ ] Project overview with actual purpose and feature description
- [ ] Language and framework used
- [ ] Setup / install instructions
- [ ] How to run the project
- [ ] How to run tests
- [ ] How to build / package
- [ ] Architecture overview
- [ ] Key files and their roles
- [ ] Environment variables / configuration
- [ ] Deployment instructions (if applicable)
