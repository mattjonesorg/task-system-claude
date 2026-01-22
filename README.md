# Task & Notes Management System

A markdown-based personal productivity system for managers, powered by Claude Code skills.

## Quick Start

1. Open this folder in VS Code with Claude Code extension
2. Start using natural language:
   - "capture: need to follow up with Mike about deployment"
   - "what do I owe Sarah?"
   - "prep for my 1:1 with Sarah"
   - "weekly review"

## Features

- **Quick Capture** - Jot tasks and notes fast during meetings
- **Person-Centric View** - See all commitments by relationship
- **Project-Centric View** - Track tasks by project
- **Meeting Workflow** - Prep before, process after
- **Eisenhower Prioritization** - Focus on what matters
- **Transcript Parsing** - Extract tasks from meeting recordings

## Skill Triggers

| Say... | To... |
|--------|-------|
| "capture: [task]" | Quick capture a task or note |
| "what do I owe Sarah?" | See tasks for a person |
| "tasks for billing project" | See tasks for a project |
| "prep for 1:1 with Sarah" | Get pre-meeting briefing |
| "close meeting with Sarah" | Process and archive meeting notes |
| "add person Jordan" | Create new person profile |
| "new project API Gateway" | Create new project |
| "parse transcript" | Extract tasks from pasted transcript |
| "weekly review" | GTD-style weekly planning |

## Directory Structure

```
├── .claude/skills/task-manager/   # Claude skill
├── people/                        # Person-centric organization
│   ├── {name}/
│   │   ├── profile.md
│   │   ├── next-meeting.md
│   │   └── meetings/2025.md
│   └── teams/
├── projects/                      # Project-centric organization
│   └── {name}/
│       ├── overview.md
│       └── tasks.md
├── inbox/                         # Quick capture landing zone
├── templates/                     # Reusable templates
└── docs/                          # Documentation
```

## Task Syntax

```markdown
- [ ] Task description @person(name) #project(name) !priority @due(date)
- [x] Completed task
- [>] Waiting on someone @waiting(name)
```

## Priority Tags (Eisenhower Matrix)

| Tag | Meaning |
|-----|---------|
| `!now` | DO: Do now (default for new tasks) |
| `!schedule` | SCHEDULE: Block time for this |
| `!delegate` | DELEGATE: Delegate if possible |
| *(no tag)* | ELIMINATE: Low priority |

## Documentation

- [docs/CONVENTIONS.md](./docs/CONVENTIONS.md) - Task syntax reference
- [docs/EISENHOWER.md](./docs/EISENHOWER.md) - Priority framework
