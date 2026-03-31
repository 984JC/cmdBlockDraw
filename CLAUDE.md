# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**cmdBlockDraw** is a repository currently in its initial state with no source code committed yet. This document will be updated as the codebase evolves.

- **Remote**: `984JC/cmdBlockDraw` on GitHub
- **Active development branch**: `claude/init-project-bdwiy`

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

## Code Conventions

### File Organization
- Source files go in `src/`
- Tests mirror the source structure under `tests/` or `src/__tests__/`
- Configuration files stay at the project root
- Documentation goes in `docs/`

### Naming
- Constants: `UPPER_SNAKE_CASE`
- Functions/variables: `camelCase` (JS/TS) or `snake_case` (Python/Rust)
- Classes/types: `PascalCase`

---

## Updating This File

When the project gains source code, add:
- Project purpose and feature description
- Language and framework
- Setup/install, run, test, and build commands
- Architecture overview and key files
- Environment variables / configuration
