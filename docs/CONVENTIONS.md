# Task System Conventions

Quick reference for task syntax, tags, and file organization.

## Task Syntax

### Task States

```markdown
- [ ] Open task (not started or in progress)
- [x] Completed task
- [~] Deferred or delegated
- [>] Waiting on someone else
```

### Attributes

| Attribute | Syntax | Example |
|-----------|--------|---------|
| Person | `@person(name)` | `@person(sarah)` |
| Project | `#project(name)` | `#project(billing)` |
| Waiting | `@waiting(name)` | `@waiting(mike)` |
| Due date | `@due(YYYY-MM-DD)` | `@due(2025-02-01)` |
| Priority | `!now` `!schedule` `!delegate` | See below |
| Source | `^meeting(YYYY-MM-DD)` | `^meeting(2025-01-14)` |
| Captured | `^captured(YYYY-MM-DD)` | `^captured(2025-01-14)` |
| Context | `@context(type)` | `@context(deep-work)` |

### Priority Tags (Eisenhower Matrix)

| Tag | Quadrant | Meaning |
|-----|----------|---------|
| `!now` | DO | Do immediately - crisis/deadline (DEFAULT) |
| `!schedule` | SCHEDULE | Block time - strategic work |
| `!delegate` | DELEGATE | Delegate if possible - interruption |
| *(no tag)* | ELIMINATE | Low priority - eliminate or batch |

See [EISENHOWER.md](./EISENHOWER.md) for full explanation.

### Complete Examples

```markdown
- [ ] Review Sarah's PR @person(sarah) #project(billing) !schedule @due(2025-01-20)
- [>] Infrastructure cost estimate @waiting(mike) ^meeting(2025-01-14)
- [ ] Quick note from standup ^captured(2025-01-15) !now
- [x] Send architecture diagram (2025-01-10)
```

## Name Conventions

### People Folders

Use lowercase with hyphens:
- `sarah-chen/`
- `mike-johnson/`
- `teams/staff-meeting/`
- `teams/architecture-guild/`

### Project Folders

Use lowercase with hyphens matching how you refer to projects:
- `billing-module/`
- `sso-migration/`
- `q2-planning/`

### Tag Names

In task attributes, use the folder name:
- `@person(sarah-chen)` or `@person(sarah)` (first name ok if unique)
- `#project(billing-module)` or `#project(billing)` (abbreviation ok)

Be consistent - pick one form and stick with it.

## File Locations

```
task-system/
├── people/
│   ├── {name}/
│   │   ├── profile.md          # Role, preferences, meeting cadence
│   │   ├── next-meeting.md     # Active agenda for next 1:1
│   │   └── meetings/
│   │       └── 2025.md         # Meeting history for 2025
│   └── teams/
│       └── {team}/             # Same structure as person
│
├── projects/
│   └── {name}/
│       ├── overview.md         # Project summary
│       └── tasks.md            # Project task list
│
├── inbox/
│   └── captured.md             # Quick captures, unsorted
│
└── docs/
    ├── CONVENTIONS.md          # This file
    └── EISENHOWER.md           # Priority framework
```

## Meeting Notes Format

```markdown
## YYYY-MM-DD

**Duration:** {optional}
**Attendees:** Matt, {others}

### Discussion
- Point 1
- Point 2

### Decisions
- Decision made

### Action Items
- [ ] Matt: task @person(name) ^meeting(YYYY-MM-DD)
- [ ] Them: task @waiting(name) ^meeting(YYYY-MM-DD)

### Notes
Context, concerns, follow-up needed
```

## Quick Reference: What Goes Where

| Content | Location |
|---------|----------|
| Quick capture during meeting | `inbox/captured.md` |
| Topic to discuss with Sarah | `people/sarah/next-meeting.md` |
| Task you owe Sarah | `people/sarah/next-meeting.md` AND/OR `projects/{project}/tasks.md` |
| Task Sarah owes you | `people/sarah/next-meeting.md` with `@waiting(sarah)` |
| Historical meeting notes | `people/sarah/meetings/2025.md` |
| Project-specific task | `projects/{name}/tasks.md` |
| General notes about Sarah | `people/sarah/profile.md` |

## Attribute Search Patterns

The system searches for these patterns:

```bash
# Tasks for a person (that you owe them)
@person(sarah)

# Tasks waiting on someone
@waiting(sarah)

# Tasks for a project
#project(billing)

# Priority searches
!now        # Do immediately
!schedule   # Block time for this
!delegate   # Delegate if possible

# Tasks from a specific meeting
^meeting(2025-01-14)
```

## Tips

1. **Be consistent with names** - Use the same form everywhere
2. **Don't over-tag** - Only add attributes that add value
3. **Capture fast, process later** - Use inbox liberally
4. **Weekly review** - Process inbox, classify priorities
5. **Link tasks to meetings** - Use `^meeting()` for traceability
