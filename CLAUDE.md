# CLAUDE.md

This file provides guidance to AI assistants (Claude Code and similar tools) working in this repository.

## Repository Status

This repository is **newly initialized** with no committed code yet. The initial structure, language, framework, and conventions are yet to be established.

## Git Conventions

### Branch Naming
- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Documentation: `docs/<short-description>`
- AI-assisted work: `claude/<description>-<session-id>`

### Commit Messages
Use the imperative mood and keep the subject line under 72 characters:
```
Add user authentication module
Fix null pointer in payment processor
Update README with setup instructions
```

For multi-line commits, separate subject from body with a blank line and explain *why*, not *what*.

### Workflow
1. Create a feature branch from `main`
2. Make focused, atomic commits
3. Push the branch and open a pull request
4. Never force-push to `main`

## Development Guidelines for AI Assistants

### Before Making Changes
- Read existing files before editing them
- Understand the existing patterns and conventions before adding new code
- Prefer editing existing files over creating new ones

### Code Quality
- Avoid over-engineering: only implement what is directly requested
- Do not add unnecessary abstractions, helpers, or utilities for one-time use
- Do not add comments or docstrings to code you did not change
- Do not introduce backwards-compatibility shims unless explicitly required

### Security
- Never commit secrets, credentials, API keys, or `.env` files
- Validate input at system boundaries (user input, external APIs)
- Avoid common vulnerabilities: SQL injection, XSS, command injection (OWASP Top 10)

### File Management
- Do not create documentation files (`.md`) unless explicitly requested
- Do not create test files unless explicitly requested or clearly necessary
- Keep the repository clean — remove unused files rather than commenting them out

## Setting Up the Project

> This section should be updated once the project stack is chosen.

Once the technology stack is determined, document the following here:

```bash
# Install dependencies
<command>

# Run development server
<command>

# Run tests
<command>

# Run linter / formatter
<command>

# Build for production
<command>
```

## Project Structure

> To be filled in once the codebase is initialized.

```
cautious-guacamole/
├── CLAUDE.md          # This file
└── ...                # Project files to be added
```

## Testing

> To be filled in once a testing framework is chosen.

- Describe where tests live
- How to run individual tests vs the full suite
- Coverage requirements if any

## Environment Variables

> To be filled in once the project has configuration needs.

Copy `.env.example` to `.env` and fill in required values. Never commit `.env`.

## Key Decisions Log

Record significant architectural or tooling decisions here as the project evolves:

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-03-05 | Repository initialized | Initial project setup |
