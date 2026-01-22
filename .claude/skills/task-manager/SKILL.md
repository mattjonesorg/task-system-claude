---
name: task-manager
description: Markdown-based task and notes management system for managers with many 1:1s. Use for ANY task, meeting, or notes related request including: (1) capturing tasks/notes - 'capture', 'quick note', 'add task', 'remember', (2) querying tasks - 'what do I owe', 'tasks for', 'show me', 'find', (3) meeting prep - 'prep for 1:1', 'meeting with', 'before my meeting', (4) meeting close - 'close meeting', 'meeting done', 'wrap up', (5) setup - 'add person', 'new project', 'set up', (6) transcript parsing - 'parse transcript', 'extract from meeting', (7) weekly review - 'weekly review', 'plan my week'. System uses Eisenhower Matrix priorities (!now, !schedule, !delegate) and person/project tags (@person, #project, @waiting).
---

# Task Manager Skill

A markdown-based productivity system for enterprise managers with many direct reports and projects.

## System Overview

```
task-system/
├── people/                    # Person-centric organization
│   ├── {name}/
│   │   ├── profile.md         # Role, preferences, meeting cadence
│   │   ├── next-meeting.md    # Active agenda for next 1:1
│   │   └── meetings/YYYY.md   # Meeting history by year
│   └── teams/{team}/          # Team meetings (same structure)
├── projects/
│   └── {name}/
│       ├── overview.md        # Project summary
│       └── tasks.md           # Project task list
└── inbox/captured.md          # Quick capture landing zone
```

## Task Syntax

```markdown
- [ ] Task description @person(name) #project(name) !priority @due(YYYY-MM-DD)
- [x] Completed task (date)
- [>] Waiting on someone @waiting(name)
```

## Priority Tags (Eisenhower Matrix)

| Tag | Quadrant | Action |
|-----|----------|--------|
| `!now` | DO: Urgent+Important | Do immediately (default for new tasks) |
| `!schedule` | SCHEDULE: Important | Block time for this |
| `!delegate` | DELEGATE: Urgent | Delegate if possible |
| (no tag) | ELIMINATE | Low priority |

See references/eisenhower.md for full explanation when user needs it.

---

## Operations

### 1. Task Capture

**Triggers:** "capture", "quick note", "add task", "remember", "jot down"

**Workflow:**
1. Parse input for: task content, @person, #project, !priority, @due, @waiting
2. Default priority: `!now` unless context indicates otherwise
3. Destination: `inbox/captured.md` (default) or direct to person/project if specified
4. Format: `- [ ] {content} {tags} ^captured(YYYY-MM-DD)`

**Response:** Brief confirmation with tag suggestions. Keep SHORT - user is likely in a meeting.

```
✓ Captured to inbox:
- [ ] Follow up with Mike about deployment @person(mike) !now

Move to Mike's next-meeting? Tag as #project(infrastructure)?
```

**Unknown person/project:** Capture to inbox, offer to create: "No profile for 'jordan' - want me to set them up?"

### 2. Task Query

**Triggers:** "what do I owe", "tasks for", "find", "show me", "what's on my plate"

**Query patterns:**
- "What do I owe Sarah?" → `@person(sarah)` NOT `@waiting`
- "What does Sarah owe me?" → `@waiting(sarah)`
- "Tasks for billing project" → `#project(billing)` or read `projects/billing/tasks.md`
- "What's urgent?" → `!now` across all files
- "What should I schedule?" → `!schedule` across all files

**Search approach:**
```bash
grep -r "@person(sarah)" people/ projects/ inbox/
grep -r "!now" people/ projects/ inbox/
```

**Response format:** Group by quadrant or by source file. Include counts. Flag waiting items >7 days with ⚠️.

### 3. Meeting Prep

**Triggers:** "prep for", "meeting with", "before my 1:1", "get ready for"

**Workflow:**
1. Read `people/{name}/profile.md` - role, preferences
2. Read `people/{name}/next-meeting.md` - queued items
3. Read latest entry from `people/{name}/meetings/YYYY.md`
4. Search for `@person(name)` and `@waiting(name)` across all files

**Output format:**
```markdown
## 1:1 Prep: {Name}
**Meeting:** {Day Time} | **Last Met:** {Date} | **Cadence:** {frequency}

### Quick Context
{from profile.md}

### Your Agenda ({count} items)
{from next-meeting.md + found tasks}

### You Owe {Name} ({count})
{tasks with @person(name) not @waiting}

### {Name} Owes You ({count})
{tasks with @waiting(name)}

### Context from Last Meeting
{summary from meetings/YYYY.md}
```

### 4. Meeting Close

**Triggers:** "close meeting", "meeting done", "finished 1:1", "wrap up"

**Workflow:**
1. Gather notes (from user message or current next-meeting.md)
2. Append new entry to `people/{name}/meetings/YYYY.md`
3. Update `people/{name}/next-meeting.md`:
   - Remove completed/discussed items
   - Add new action items
   - Update "Last Meeting" date
   - Add fresh context

**Quick close:** "quick close Sarah - decided Feb 1, I owe test review, she owes timeline"

### 5. Setup (Person or Project)

**Person triggers:** "add person", "new 1:1", "set up [name]"

Create:
```
people/{name}/
├── profile.md      # Defaults: Bi-weekly cadence, Slack comms
├── next-meeting.md # Empty agenda template
└── meetings/YYYY.md
```
Add to `people/_index.md`.

**Project triggers:** "add project", "new project", "create project"

Create:
```
projects/{name}/
├── overview.md     # Status: Active, Started: today
└── tasks.md        # Empty with quadrant headers
```
Add to `projects/_index.md`.

**Response:** Confirm files created, show defaults assumed, point to file for editing.

### 6. Transcript Parse

**Triggers:** "parse transcript", "extract from meeting", user pastes transcript text

**Workflow:**
1. Identify speakers from transcript patterns
2. Extract action items: "I'll...", "Can you...", "We need to...", deadlines
3. Extract decisions: "We decided...", "We agreed..."
4. Attribute to people, tag with @person/@waiting/#project
5. Present for review before saving

**Output:** List extracted items with source quotes, ask for confirmation before filing.

### 7. Weekly Review

**Triggers:** "weekly review", "plan my week", "review tasks"

**Five phases:**
1. **Get Clear:** Process inbox/captured.md - file, do, delegate, defer, or delete each item
2. **Get Current:** Review all commitments - upcoming 1:1s, project status, waiting items, overdue
3. **Get Creative:** Capture anything else on mind
4. **Get Focused:** Classify by Eisenhower quadrant, identify week's priorities
5. **Summary:** Show focus items, changes made, reflection prompts

---

## File Templates

### people/{name}/profile.md
```markdown
# {Full Name}

**Role:** {role}
**Team:** {team}
**Meeting Cadence:** {Weekly/Bi-weekly/Monthly} ({Day} {Time})
**Preferred Communication:** Slack

## Working Style Notes
- (Add notes)

## Current Focus Areas
- (Add focus areas)
```

### people/{name}/next-meeting.md
```markdown
# Next 1:1 with {Name}

**Scheduled:** TBD
**Last Meeting:** (first meeting)

## Topics to Discuss
- 

## Items I Owe {Name}
(none yet)

## Items {Name} Owes Me
(none yet)

## Notes/Context to Remember
- 
```

### projects/{name}/tasks.md
```markdown
# {Project Name} - Tasks

## Active

### DO: Urgent + Important

### SCHEDULE: Important (Block Time For)

### DELEGATE: Urgent (Delegate?)

### Backlog

## Blocked

## Completed
```

---

## Key Behaviors

1. **Be brief** during capture - user is likely in a meeting
2. **Default to !now** for new tasks - nothing falls through cracks
3. **Single source of truth** - tasks live in one place, tags make them findable
4. **Close once** - task in one file, tags make it appear in all relevant queries
5. **Offer to create** unknown people/projects rather than just failing
6. **Flag stale items** - waiting >7 days gets ⚠️
7. **Explain Eisenhower** if user seems unfamiliar (see references/eisenhower.md)
