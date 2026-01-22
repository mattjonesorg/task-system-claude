# The Eisenhower Matrix

A decision-making framework for prioritizing tasks based on urgency and importance.

## The Problem It Solves

Most people spend their days reacting to whatever feels most urgent. Emails, messages, "quick questions" - these constant interruptions crowd out the work that actually matters. The Eisenhower Matrix forces you to distinguish between:

- **Urgent:** Time-sensitive, demands immediate attention
- **Important:** High impact, contributes to long-term goals and values

These are NOT the same thing. The key insight: **what's urgent is rarely important, and what's important is rarely urgent.**

## The Four Quadrants

```
                    URGENT                    NOT URGENT
              ┌─────────────────────┬─────────────────────┐
              │                     │                     │
              │        DO           │      SCHEDULE       │
   IMPORTANT  │                     │                     │
              │  Crises, deadlines  │  Planning, growth   │
              │  Emergencies        │  Relationships      │
              │                     │  Strategic work     │
              ├─────────────────────┼─────────────────────┤
              │                     │                     │
              │      DELEGATE       │      ELIMINATE      │
NOT IMPORTANT │                     │                     │
              │  Interruptions      │  Time wasters       │
              │  Some meetings      │  Busy work          │
              │  Some emails        │  Escape activities  │
              │                     │                     │
              └─────────────────────┴─────────────────────┘
```

## DO: Urgent + Important → DO IT NOW

**Tag:** `!now`

**Examples:**
- Production system down
- Customer escalation with deadline
- Project deliverable due today
- Health emergency

**Reality check:** If everything is in DO, you're in crisis mode. That's not sustainable. Most DO items started as SCHEDULE items that were neglected until they became urgent.

**Action:** Handle these immediately, but ask: "How did this become urgent? What SCHEDULE work could have prevented this?"

## SCHEDULE: Important but NOT Urgent → SCHEDULE IT

**Tag:** `!schedule`

**Examples:**
- Relationship building with your team
- Career development conversations
- Strategic planning
- Learning new skills
- Process improvements
- Health and exercise

**This is where the magic happens.** SCHEDULE is where leadership, growth, and proactive work live. The problem? Nothing is screaming for your attention, so it's easy to postpone.

**The paradox:** Spending more time in SCHEDULE *reduces* time spent in DO. Prevention beats firefighting.

**Action:** Block time on your calendar for SCHEDULE work. Protect it. This is your highest-leverage time.

## DELEGATE: Urgent but NOT Important → DELEGATE IT

**Tag:** `!delegate`

**Examples:**
- Some phone calls
- Some meetings (do you need to be there?)
- Some emails (can someone else handle?)
- Other people's priorities masked as yours

**The trap:** DELEGATE items feel productive because you're busy. But busyness ≠ effectiveness. Ask: "Would anything bad happen if I didn't do this?"

**Action:** Delegate when possible. Say no. Set boundaries. Batch these tasks.

## ELIMINATE: Neither Urgent nor Important → ELIMINATE IT

**Tag:** (no priority tag)

**Examples:**
- Excessive social media
- Busy work with no outcome
- Some status meetings
- Perfectionism on low-stakes tasks

**Reality check:** Some ELIMINATE time is fine - we all need breaks. But if you're spending significant time here, something is off.

**Action:** Audit ruthlessly. Eliminate or reduce.

## Using This in the Task System

When you capture a task, consider adding a priority tag:

```markdown
- [ ] Fix production bug @person(mike) !now
- [ ] Write quarterly planning doc !schedule
- [ ] Update wiki formatting !delegate
- [ ] Organize old files (no tag - eliminate/batch)
```

**Default stance:** New tasks default to DO (`!now`). During weekly review, reclassify as needed. When you tag something `!schedule`, you're committing to blocking time for it.

## The Weekly Review Question

Each week, ask yourself:

1. What DO items this week could have been prevented with SCHEDULE work?
2. What SCHEDULE work am I neglecting?
3. What DELEGATE items can I actually delegate or eliminate?
4. Where am I wasting time in ELIMINATE territory?

The goal over time: **shrink DO and DELEGATE, grow SCHEDULE, audit ELIMINATE.**

## Attribution

Named after President Dwight D. Eisenhower, who reportedly said:
> "What is important is seldom urgent, and what is urgent is seldom important."

Popularized by Stephen Covey in *The 7 Habits of Highly Effective People* as "Put First Things First."

## Quick Reference

| Quadrant | Tag | Action |
|----------|-----|--------|
| DO: Urgent + Important | `!now` | Do now (default for new tasks) |
| SCHEDULE: Important only | `!schedule` | Block time (highest value) |
| DELEGATE: Urgent only | `!delegate` | Delegate if possible |
| ELIMINATE: Neither | (no tag) | Eliminate or batch |
