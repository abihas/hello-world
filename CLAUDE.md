# CLAUDE.md - AI Assistant Guide for hello-world

This file provides guidance for AI assistants working with this repository.

## Repository Overview

This is a minimal "hello-world" repository used for testing and demonstration purposes. It serves as a simple starter project.

**Repository:** abihas/hello-world
**Primary branch:** master

## Project Structure

```
hello-world/
├── CLAUDE.md      # AI assistant guidelines (this file)
└── readme.txt     # Project readme with basic content
```

## Development Workflow

### Branch Naming Convention

When creating feature branches, use the format:
- `claude/<description>-<session-id>` for AI-assisted development

### Git Operations

1. **Committing changes:**
   - Use clear, descriptive commit messages
   - Keep commits atomic and focused

2. **Pushing changes:**
   - Always use `git push -u origin <branch-name>`
   - Branch names for Claude should follow: `claude/<feature>-<id>`

### Common Tasks

Since this is a minimal repository, typical tasks include:
- Adding new files or documentation
- Testing git workflows
- Demonstrating version control concepts

## Conventions for AI Assistants

### General Guidelines

1. **Keep it simple** - This is a minimal project; avoid over-engineering
2. **Read before modifying** - Always read existing files before making changes
3. **Preserve intent** - Maintain the simple, demonstration nature of the repo

### File Handling

- Prefer editing existing files over creating new ones
- Use descriptive commit messages that explain the "why"
- Test changes locally before committing when applicable

### Code Style

Since this repository is primarily for demonstration:
- Keep files minimal and readable
- Add comments only when necessary for clarity
- Follow standard conventions for any file types added

## Quick Reference

| Task | Command |
|------|---------|
| Check status | `git status` |
| View history | `git log --oneline` |
| Create branch | `git checkout -b <branch-name>` |
| Push changes | `git push -u origin <branch-name>` |

## Notes

- This repository was created for testing purposes
- The commit history includes messages in Dutch ("nog een wijziging" = "another change")
- Keep the repository lightweight and focused on its demonstration purpose
