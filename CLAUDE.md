# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and similar tools) working on the Christmas-Tree repository.

## Project Overview

**Christmas-Tree** is a project initialized by Moon-Steven. As of the initial commit (2025-12-15), the repository is in its earliest stage — only a README exists. This file documents the current state and establishes conventions to follow as the project grows.

## Repository State

- **Status:** Early inception / placeholder
- **Primary language:** Not yet determined
- **Framework:** Not yet determined
- **Tests:** None yet
- **Dependencies:** None yet

## Directory Structure

```
Christmas-Tree/
└── README.md        # Project title only
```

As the project develops, this section should be updated to reflect the actual structure.

## Development Workflow

### Branching

- The default branch is `master` (local) / `main` (remote)
- Feature branches should follow the pattern: `<author>/<short-description>` or `claude/<task-description>`
- Never push directly to `master`/`main` without a review

### Commits

- Write clear, descriptive commit messages in the imperative mood (e.g., "Add ASCII tree renderer", not "Added" or "Adding")
- Keep commits focused and atomic — one logical change per commit
- Commit message format:
  ```
  <short summary under 72 chars>

  <optional body with more detail>
  ```

### Git Push

- Always push with tracking: `git push -u origin <branch-name>`
- Branch names starting with `claude/` are used for AI-assisted work sessions

## Code Conventions

Since no code exists yet, these are the recommended defaults to follow when the project is built out:

### General

- Prefer readability over cleverness
- Keep functions small and single-purpose
- Avoid over-engineering for hypothetical future requirements

### If JavaScript/TypeScript

- Use `const` by default; only use `let` when reassignment is needed
- Prefer `async/await` over raw `.then()` chains
- 2-space indentation

### If Python

- Follow PEP 8
- Use type hints for function signatures
- 4-space indentation

### If other language

- Update this section with the appropriate style guide reference

## Testing

No test setup exists yet. When tests are added:

- Document the test runner and how to run tests here
- Aim for tests alongside source files or in a dedicated `tests/` directory
- CI should run tests on every pull request

## Building & Running

No build system exists yet. When one is established:

- Document the build command here
- Document the run/start command here
- Document any required environment variables

## Key Files to Know

| File | Purpose |
|------|---------|
| `README.md` | Project title / entry point |
| `CLAUDE.md` | This file — AI assistant guidance |

## Updating This File

This file should be updated whenever:
- A new language, framework, or dependency is added
- The directory structure changes significantly
- New development workflows or conventions are adopted
- Build or test commands change

Keep it accurate and concise. It is the primary reference for AI assistants resuming work on this project.
