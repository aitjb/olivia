# CLAUDE.md

This file provides guidance for AI assistants working with the Olivia repository.

## Project Overview

Olivia is a new project in its initial setup phase. This document should be updated as the project evolves to reflect the current codebase structure, conventions, and workflows.

## Repository Structure

```
olivia/
├── CLAUDE.md          # AI assistant guidance (this file)
└── .git/              # Git repository
```

> **Note:** This project is in early development. Update this section as directories and files are added.

## Development Setup

### Prerequisites

_To be defined as the project takes shape._

### Getting Started

```bash
git clone <repository-url>
cd olivia
# Additional setup steps to be added
```

## Git Workflow

### Branch Naming

- Feature branches: `claude/<description>-<id>` (for AI-assisted development)
- Follow the branch naming conventions established by the team

### Commits

- Write clear, descriptive commit messages
- Use conventional commit style when applicable (e.g., `feat:`, `fix:`, `docs:`, `refactor:`)

### Remote

- Origin: configured via local proxy
- Always push with tracking: `git push -u origin <branch-name>`

## Code Conventions

_To be established as the project develops. Update this section with:_

- Language and framework choices
- Code style and formatting rules
- Naming conventions
- File organization patterns

## Testing

_To be defined. Update this section with:_

- Test framework and runner
- How to run tests
- Test file naming and location conventions
- Coverage requirements

## Build & Scripts

_To be defined. Update this section with:_

- Build commands
- Available scripts
- Development server setup
- Production build process

## Linting & Formatting

_To be defined. Update this section with:_

- Linter configuration
- Formatter configuration
- Pre-commit hooks

## CI/CD

_To be defined. Update this section with:_

- Pipeline configuration
- Deployment process
- Environment details

## Key Architectural Decisions

_Document important architectural choices here as they are made._

## Common Tasks

_Add frequently performed development tasks and their commands here._

---

*Last updated: 2026-02-24*
*Update this file whenever significant changes are made to the project structure, tooling, or conventions.*
