# CLAUDE.md

This file provides guidance for AI assistants (including Claude) working on the LearningCC repository.

## Project Overview

LearningCC is a learning-oriented repository currently in its initial bootstrap phase. No application code, build system, or frameworks have been established yet.

## Repository Structure

```
LearningCC/
├── CLAUDE.md          # AI assistant guidance (this file)
└── README.md          # Project description
```

## Current State

- **Language/Framework**: Not yet chosen
- **Build system**: Not configured
- **Testing**: Not configured
- **Linting/Formatting**: Not configured
- **CI/CD**: Not configured
- **Dependencies**: None

## Git Workflow

- **Default branch**: `master`
- **Remote**: origin

## Conventions for AI Assistants

### General

- Read existing files before modifying them.
- Keep changes minimal and focused on what was requested.
- Do not add unnecessary abstractions, comments, or boilerplate.
- When establishing new tooling or frameworks, prefer widely-adopted, well-documented options.

### Commits

- Write clear, concise commit messages that describe the "why" not just the "what."
- Do not commit secrets, credentials, or environment files.

### When Adding New Code

Since this project is starting fresh, when introducing new code:

1. Choose a language/framework appropriate to the task and document the choice in this file.
2. Set up a build system and document build commands below.
3. Add a testing framework and document test commands below.
4. Add linting/formatting and document commands below.
5. Update the "Repository Structure" section above to reflect the new layout.

## Commands Reference

_To be populated as tooling is added to the project._

<!-- Example format:
```
npm install        # Install dependencies
npm run build      # Build the project
npm test           # Run tests
npm run lint       # Run linter
```
-->
