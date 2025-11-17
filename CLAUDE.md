# CLAUDE.md - AI Assistant Guide for BMR Repository

> **Last Updated**: 2025-11-17
> **Repository**: CooperMurp/bmr
> **Status**: New repository - structure to be defined

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Project Structure](#project-structure)
3. [Development Workflow](#development-workflow)
4. [Key Conventions](#key-conventions)
5. [AI Assistant Guidelines](#ai-assistant-guidelines)
6. [Common Tasks](#common-tasks)
7. [Testing & Quality](#testing--quality)
8. [Deployment](#deployment)

---

## Repository Overview

### About This Project

**BMR** is currently a new repository. This document serves as a comprehensive guide for AI assistants (like Claude) working on this codebase.

**Purpose**: [To be defined as project develops]

**Technology Stack**: [To be defined]
- Language(s): TBD
- Framework(s): TBD
- Database: TBD
- Deployment: TBD

### Quick Start

```bash
# Clone the repository
git clone <repository-url>
cd bmr

# [Installation steps to be added]
```

---

## Project Structure

```
bmr/
├── [Project structure to be defined as codebase grows]
└── CLAUDE.md          # This file - AI assistant guide
```

### Key Directories

[To be filled in as project structure is established]

- **`/src`**: [Description]
- **`/tests`**: [Description]
- **`/docs`**: [Description]
- **`/config`**: [Description]

---

## Development Workflow

### Branching Strategy

**Current Strategy**: Feature branches with `claude/` prefix for AI-assisted development

- `main` - Production-ready code
- `develop` - Integration branch (if using)
- `claude/*` - AI assistant feature branches
- `feature/*` - Human-driven feature branches
- `bugfix/*` - Bug fix branches
- `hotfix/*` - Production hotfix branches

### Git Workflow

```bash
# Start new feature
git checkout -b claude/feature-name-sessionid

# Make changes and commit
git add .
git commit -m "feat: descriptive message"

# Push to remote
git push -u origin claude/feature-name-sessionid

# Create pull request
gh pr create --title "Feature: Description" --body "Detailed description"
```

### Commit Message Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, etc.)
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks
- `perf:` - Performance improvements
- `ci:` - CI/CD changes

**Examples**:
```
feat: add user authentication module
fix: resolve memory leak in data processing
docs: update API documentation
refactor: simplify error handling logic
```

---

## Key Conventions

### Code Style

[To be defined based on project language and team preferences]

**General Principles**:
- Write clear, self-documenting code
- Use meaningful variable and function names
- Keep functions small and focused
- Comment complex logic, not obvious code
- Follow DRY (Don't Repeat Yourself)

### File Naming

[To be defined]

### API Design

[To be defined if applicable]

### Error Handling

[To be defined]

### Logging

[To be defined]

---

## AI Assistant Guidelines

### When Working on This Codebase

1. **Always Read Before Writing**
   - Use `Read` tool to examine existing files before making changes
   - Understand the context and patterns before implementing

2. **Follow Existing Patterns**
   - Match the code style of surrounding code
   - Use established patterns for similar functionality
   - Don't introduce new patterns without good reason

3. **Be Thorough with Testing**
   - Run existing tests before making changes
   - Add tests for new functionality
   - Ensure all tests pass before committing

4. **Security First**
   - Avoid OWASP Top 10 vulnerabilities
   - Validate all inputs
   - Never commit secrets or credentials
   - Use parameterized queries for database operations
   - Sanitize user inputs to prevent XSS/injection attacks

5. **Use TodoWrite for Complex Tasks**
   - Break down large tasks into manageable steps
   - Track progress through the todo list
   - Mark items complete as you finish them

6. **Commit Hygiene**
   - Make atomic commits (one logical change per commit)
   - Write descriptive commit messages
   - Don't commit commented-out code
   - Don't commit debug statements

### Tool Usage Preferences

- **File Operations**: Use Read/Write/Edit tools, not `cat`/`echo`
- **Searching**: Use Grep/Glob tools, not `grep`/`find` commands
- **Code Exploration**: Use Task tool with Explore subagent for broad searches
- **Testing**: Run tests using appropriate test command (to be defined)

### Common Pitfalls to Avoid

1. Don't create files unnecessarily - prefer editing existing files
2. Don't use emojis unless explicitly requested
3. Don't skip testing after changes
4. Don't commit without running linters/formatters (if configured)
5. Don't push directly to `main` branch
6. Don't assume - ask for clarification when requirements are unclear

---

## Common Tasks

### Adding a New Feature

```bash
# 1. Create feature branch
git checkout -b claude/new-feature-name-sessionid

# 2. Implement feature
# - Write code
# - Add tests
# - Update documentation

# 3. Test
[test command to be defined]

# 4. Commit and push
git add .
git commit -m "feat: add new feature description"
git push -u origin claude/new-feature-name-sessionid

# 5. Create PR
gh pr create --title "Feature: Description" --body "Details"
```

### Fixing a Bug

```bash
# 1. Create bugfix branch
git checkout -b claude/fix-bug-name-sessionid

# 2. Write failing test (if possible)
# 3. Fix the bug
# 4. Verify test passes
# 5. Commit and push
git add .
git commit -m "fix: resolve bug description"
git push -u origin claude/fix-bug-name-sessionid
```

### Refactoring Code

```bash
# 1. Ensure tests exist and pass
# 2. Make refactoring changes
# 3. Verify tests still pass
# 4. Commit with refactor: prefix
git commit -m "refactor: improve code organization in module X"
```

### Updating Dependencies

[To be defined based on package manager]

---

## Testing & Quality

### Running Tests

[To be defined]

```bash
# Unit tests
[command TBD]

# Integration tests
[command TBD]

# E2E tests
[command TBD]

# All tests
[command TBD]
```

### Code Coverage

[To be defined]

### Linting

[To be defined]

```bash
# Run linter
[command TBD]

# Auto-fix issues
[command TBD]
```

### Type Checking

[To be defined if using typed language]

---

## Deployment

### Environments

[To be defined]

- **Development**: [description]
- **Staging**: [description]
- **Production**: [description]

### Deployment Process

[To be defined]

### CI/CD

[To be defined]

---

## Notes for AI Assistants

### Project-Specific Context

[Add important context as the project develops]

### Known Issues

[Document any known issues or technical debt]

### Future Improvements

[Track planned improvements or refactoring]

---

## Updating This Document

This document should be updated when:
- Project structure changes significantly
- New conventions are established
- Development workflow changes
- New tools or frameworks are added
- Important patterns or practices emerge

**How to Update**:
1. Make changes to this file
2. Commit with `docs: update CLAUDE.md` message
3. Ensure changes are reviewed in PR

---

## Additional Resources

- [Repository README](./README.md) - Once created
- [Contributing Guidelines](./CONTRIBUTING.md) - If applicable
- [API Documentation](./docs/API.md) - If applicable
- [Architecture Documentation](./docs/ARCHITECTURE.md) - If applicable

---

**Remember**: This is a living document. As an AI assistant, you should:
1. Keep this file updated as you learn about the project
2. Add new sections as patterns emerge
3. Document important decisions and conventions
4. Help maintain consistency across the codebase
