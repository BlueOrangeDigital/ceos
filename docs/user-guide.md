# CEOS User Guide & Training Document

**For the Blue Orange Digital Leadership Team**

CEOS (Claude + EOS) brings the Entrepreneurial Operating System to your AI assistant. This guide covers everything you need to know to run EOS using Claude Code or Claude Cowork.

---

## Table of Contents

1. [What Is CEOS?](#what-is-ceos)
2. [Getting Started](#getting-started)
3. [The 16 Skills — Complete Reference](#the-16-skills)
4. [Syncing With Your Team](#syncing-with-your-team)
5. [Your Weekly Rhythm](#your-weekly-rhythm)
6. [Your Quarterly Rhythm](#your-quarterly-rhythm)
7. [Your Annual Rhythm](#your-annual-rhythm)
8. [The Dashboard](#the-dashboard)
9. [Data Format & File Structure](#data-format--file-structure)
10. [Workflow Ideas](#workflow-ideas)
11. [Tips & Best Practices](#tips--best-practices)
12. [Troubleshooting](#troubleshooting)
13. [Security & Privacy](#security--privacy)

---

## What Is CEOS?

CEOS is a set of 16 AI skills that implement every core EOS tool. Instead of a SaaS app, your EOS data lives as plain markdown files in a git repository. Claude acts as your EOS facilitator, coach, and record-keeper.

**What this means in practice:**

- Say "Run our L10" and Claude facilitates your entire leadership meeting
- Say "Set rocks for Q1" and Claude walks you through quarterly priority-setting
- Say "Show the dashboard" and Claude aggregates your business health from all EOS data
- Every change is tracked in git — you have a full audit trail of every decision

**Two platforms, one system:**

| Platform | Best For | How It Works |
|----------|----------|-------------|
| **Claude Code** | Technical users, terminal workflows | Skills installed via symlinks to `~/.claude/skills/` |
| **Claude Cowork** | Non-technical users, desktop workflows | Skills loaded from the plugin structure; point Cowork at the repo folder |

Both platforms read the same data, use the same skills, and sync through git.

---

## Getting Started

### For Claude Code Users

```bash
# Clone the repo
git clone https://github.com/BlueOrangeDigital/ceos.git
cd ceos

# Install skills and set up company data
./setup.sh init
```

The setup wizard asks four questions:
1. **Company name** — Blue Orange Digital
2. **Current quarter** — e.g., 2026-Q1 (auto-detected)
3. **Leadership team members** — comma-separated names
4. **L10 meeting day** — your regular meeting day

After setup, open Claude Code in the `ceos/` directory and start talking.

### For Claude Cowork Users

```bash
# Clone the repo
git clone https://github.com/BlueOrangeDigital/ceos.git
cd ceos

# Set up for Cowork
./setup.sh init --cowork
```

Then in Claude Cowork:
1. Open Cowork
2. Set your working folder to the cloned `ceos/` directory
3. Start using skills — say "Show the dashboard" or "Run our L10"

### First-Time EOS Implementation

If your company is new to EOS, start with the kickoff sequence:

1. **Focus Day** — Say: "Run our Focus Day"
2. **Vision Building Day 1** (~30 days later) — Say: "Run Vision Building Day 1"
3. **Vision Building Day 2** (~30 days later) — Say: "Run Vision Building Day 2"

If you already run EOS, skip the kickoff and begin using the skills that match your current rhythm.

---

## The 16 Skills

### Vision & Strategy

#### ceos-vto — Vision/Traction Organizer

Your company's strategic North Star document. The V/TO defines where you're going and how you'll get there.

**What it does:**
- **Review** — Displays the full V/TO and walks through each section
- **Update** — Modifies specific sections (shows changes before saving)
- **Alignment Check** — Compares your 1-Year Plan against current Rocks to flag misalignment

**V/TO Sections:**
- Core Values (3-7 permanent guiding principles)
- Core Focus (your purpose + niche)
- 10-Year Target (one big audacious goal)
- Marketing Strategy (target market, 3 uniques, proven process, guarantee)
- 3-Year Picture (revenue, headcount, key measurables)
- 1-Year Plan (this year's goals)
- Quarterly Rocks (link to current priorities)
- Issues List (link to open issues)

**Try saying:**
- "Review our vision"
- "Update our 10-year target"
- "Check alignment between our V/TO and current rocks"

---

#### ceos-kickoff — EOS Implementation Kickoff

A structured three-session sequence for companies implementing EOS for the first time.

**Three sessions (~30 days apart):**

| Session | Duration | What Happens |
|---------|----------|-------------|
| **Focus Day** | Full day | Introduce all EOS tools; draft V/TO, Accountability Chart, initial Rocks, Scorecard, L10 format |
| **Vision Building Day 1** | Full day | Deep dive into Core Values, Core Focus, 10-Year Target, Marketing Strategy |
| **Vision Building Day 2** | Full day | Complete 3-Year Picture, 1-Year Plan, set first formal Rocks, brainstorm Issues |

**Try saying:**
- "Run our Focus Day"
- "Start EOS implementation"
- "Run Vision Building Day 1"

---

#### ceos-clarity — Clarity Break

Unstructured strategic thinking time. Step away from the day-to-day to work ON the business, not IN it.

**What it does:**
- **Start** — Guides a live reflection session with four prompts
- **Log** — Record a Clarity Break that already happened
- **History** — Review past sessions; identify recurring themes

**Four reflection prompts:**
1. What's working well?
2. What's not working?
3. What's missing?
4. What needs to change?

Claude provides business context (from your V/TO, Rocks, Scorecard, and Issues) to ground your thinking. Any issues that surface can be brought to the next L10.

**Try saying:**
- "Take a clarity break"
- "Show clarity break history"
- "Log a clarity break"

---

### Execution & Traction

#### ceos-rocks — Quarterly Rocks

Your 3-7 most important priorities for the next 90 days. Each Rock has one owner, a measurable outcome, and milestones.

**What it does:**
- **Set Rocks** — Creates new Rocks for a quarter; validates alignment with the 1-Year Plan; collects milestones and attachments
- **Track Rocks** — Shows status (on-track / off-track) with milestone progress; flags overdue milestones
- **Score Rocks** — End-of-quarter binary review: complete or dropped. Calculates completion rate (target: 80%+)

**Key rules:**
- One owner per Rock (never shared)
- 3-7 Rocks per person
- Scoring is binary — no partial credit
- Milestones can be simple checklists or structured with due dates

**Try saying:**
- "Set rocks for Q1"
- "How are our rocks tracking?"
- "Score our rocks"
- "Create a rock for Josh"

---

#### ceos-todos — To-Do Tracking

Concrete actions that bridge meetings and execution. Every To-Do has one owner, a due date, and a source.

**What it does:**
- **List** — Shows open To-Dos grouped by owner, with overdue flags
- **Create** — Adds a new To-Do with title, owner, due date, and source
- **Complete** — Marks To-Do(s) as done; shows timing (early / on-time / late)
- **Review** — Calculates completion rate for a period (target: 90%+); identifies patterns

**Key rules:**
- One owner per To-Do (never "the team")
- Due date required on every To-Do
- If a To-Do has a due date 14+ days out, it might be a Rock instead
- To-Dos over 30 days overdue get flagged for discussion

**Sources:** l10, ids, quarterly, adhoc — tracks where each To-Do originated.

**Try saying:**
- "Show my to-dos"
- "Create a to-do for Josh"
- "Mark to-do done"
- "To-do completion rate"
- "What to-dos are overdue?"

---

#### ceos-scorecard — Weekly Scorecard

The 5-15 numbers that tell you whether your business is on track this week.

**What it does:**
- **Define Metrics** — Sets up metrics with owner, goal, and green/red thresholds
- **Log Weekly** — Records this week's values; auto-calculates on-track / off-track
- **Trend Analysis** — Shows 13-week trends; flags metrics off-track 3+ consecutive weeks

**Key rules:**
- 5-15 metrics (fewer is better)
- Prefer leading indicators (activity metrics) over lagging indicators (results)
- Each metric has one owner
- Off-track for 3+ weeks in a row should become an Issue for IDS

**Try saying:**
- "Log this week's scorecard"
- "Show scorecard trends"
- "Define a new metric"
- "Which metrics are off track?"

---

### Meetings & Facilitation

#### ceos-l10 — Level 10 Meeting

The structured weekly leadership meeting. Claude facilitates each section, pulls real data, and keeps you on track.

**7-Section Agenda (90 minutes):**

| # | Section | Time | What Happens |
|---|---------|------|-------------|
| 1 | Segue | 5 min | Personal and professional good news |
| 2 | Scorecard | 5 min | Review this week's numbers (pulled from data) |
| 3 | Rock Review | 5 min | Quick on-track / off-track check (pulled from data) |
| 4 | Headlines | 5 min | Customer and employee news — quick hits only |
| 5 | To-Do Review | 5 min | Check last meeting's To-Dos; calculate completion rate |
| 6 | IDS | 60 min | Identify, Discuss, Solve the top 3 issues |
| 7 | Conclude | 5 min | New To-Dos, cascading messages, meeting rating (target: 8+/10) |

**What makes this powerful:** Claude pulls real data from your Scorecard, Rocks, Issues, and previous meeting To-Dos. You don't recite numbers from memory — Claude has them ready.

**Try saying:**
- "Run our L10"
- "Start our weekly meeting"
- "Review last week's L10"

---

#### ceos-quarterly — Quarterly Conversations

Formal one-on-one conversations between manager and direct report, covering values alignment, role fit, and growth.

**5-Point Agenda:**
1. Core Values alignment review
2. GWC assessment (Get it, Want it, Capacity)
3. Rock progress — celebrate wins, discuss misses
4. Role expectations — clarity and growth opportunities
5. Two-way feedback — manager to person AND person to manager

**Try saying:**
- "Run quarterly conversation for Josh"
- "Schedule quarterly conversations"
- "Show conversation history for Sarah"

---

#### ceos-quarterly-planning — Quarterly Planning Session

The leadership team's quarterly offsite for scoring the outgoing quarter and setting the next one.

**6-Section Agenda:**
1. Score outgoing Rocks (complete / dropped)
2. Scorecard review (13-week trends)
3. V/TO check (light strategic alignment)
4. IDS (resolve pressing issues)
5. Set next quarter's Rocks
6. Conclude (summary, action items)

**Try saying:**
- "Run quarterly planning"
- "Start our quarterly session"
- "Review last quarter"

---

#### ceos-annual — Annual Planning

The comprehensive year-end review and strategic refresh.

**7-Section Agenda:**
1. Year in review — celebrate progress, analyze misses
2. V/TO refresh — update vision and strategy
3. Issues sweep — clear the backlog
4. Organizational Checkup — health assessment
5. Set Q1 Rocks
6. Set Scorecard for the new year
7. Conclude — summary and cascade

**Try saying:**
- "Plan next year"
- "Review 2025"
- "Refresh our vision"
- "Run annual planning"

---

### People & Organization

#### ceos-people — People Analyzer

Evaluate team members on Core Values alignment and GWC (Get it, Want it, Capacity to do it).

**What it does:**
- **Evaluate** — Rate a person's Core Values (+, +/-, -) and GWC (true/false); determine status
- **Review** — Team summary showing right-person-right-seat percentage
- **Quarterly** — Track evaluations over time; flag recurring themes

**Status outcomes:**
| Status | Meaning |
|--------|---------|
| Right Person, Right Seat | Values aligned AND all GWC = true |
| Below Bar | Values or GWC gaps; needs development |
| Wrong Seat | Right person, wrong role |
| Evaluating | First 90 days or mid-evaluation |

**Three Strikes Rule:** If 3+ Core Values are rated `-`, it's an automatic "wrong person" flag.

**Try saying:**
- "Evaluate Josh"
- "Quarterly people review"
- "Show people analyzer results"

---

#### ceos-accountability — Accountability Chart

Your organizational structure: who sits in what seat, and what are the 5 key roles for each seat.

**What it does:**
- **View** — Display the full org chart with seats, owners, and roles
- **Update** — Change seats, owners, or roles (shows diff before saving)
- **Audit** — Cross-reference against People Analyzer; detect multi-seat assignments, empty seats, unclear accountability

**Key rules:**
- One owner per seat (one person can own multiple seats)
- Exactly 5 key roles per seat
- Seats are defined by function, not by person

**Try saying:**
- "Show the org chart"
- "Audit the accountability chart"
- "Update the sales seat"

---

#### ceos-delegate — Delegate and Elevate

Help leaders focus on their highest and best use through a 4-quadrant task audit.

**The 4 Quadrants:**

| Quadrant | Love/Like | Great/Good | What To Do |
|----------|-----------|-----------|-----------|
| Q1 | Love it | Great at it | Keep — this is your sweet spot |
| Q2 | Like it | Good at it | Delegate when possible |
| Q3 | Don't like | Good at it | Delegate soon |
| Q4 | Don't like | Not good | Delegate immediately |

**Goal:** Spend 80%+ of your time in Q1.

**What it does:**
- **Audit** — Categorize your tasks into the 4 quadrants
- **Review** — Track delegation progress over time
- **Plan** — Create concrete delegation plans for Q3/Q4 tasks (identify delegates, training needed, timeline)

**Try saying:**
- "Run delegate and elevate for Josh"
- "What should I be delegating?"
- "Show delegation progress"

---

### Issue Resolution & Processes

#### ceos-ids — Identify, Discuss, Solve

The EOS method for resolving issues systematically.

**What it does:**
- **List** — Show open and/or solved issues; filter by priority and category
- **Create** — Capture the real issue (using 5 Whys to dig past symptoms); record perspectives; define action To-Dos
- **Update** — Move issues through stages: identified, discussed, solved; move solved issues to archive

**IDS Process:**
1. **Identify** — What is the REAL issue? (not the symptom)
2. **Discuss** — Each person shares their perspective. No solving yet.
3. **Solve** — Define at least one To-Do with an owner and due date.

**Issue categories:** vision, people, data, issues, process, traction

**Priority levels:** 1 (critical) through 5 (minor)

**Try saying:**
- "We have an issue with customer churn"
- "Show open issues"
- "IDS this problem"
- "What are our P1 issues?"

---

#### ceos-process — Core Processes

Document the 3-7 core processes that make your business run, and measure how consistently they're followed.

**What it does:**
- **Document** — Define a process with 5-20 steps, assign an owner
- **Audit** — Measure FBA score (Followed-By-All, 0-100%, target: 80%+)
- **Simplify** — Apply the 20/80 rule; eliminate non-essential steps

**Try saying:**
- "Document our sales process"
- "Audit process FBA scores"
- "Simplify the onboarding process"

---

### Health & Visibility

#### ceos-checkup — Organizational Checkup

The standard EOS 20-question health assessment across the Six Key Components.

**Six Key Components:**
1. **Vision** (6 questions) — Is your vision clear and shared?
2. **People** (4 questions) — Do you have the right people in the right seats?
3. **Issues** (2 questions) — Do you solve issues openly and effectively?
4. **Traction** (3 questions) — Are you executing on your vision?
5. **Process** (1 question) — Are core processes documented and followed?
6. **Data** (4 questions) — Are you managing by data?

**Scoring:** Each question rated 1-5 by each team member. Component scores averaged. Overall score calculated.

| Score | Interpretation |
|-------|---------------|
| 4.0 - 5.0 | Strong |
| 3.0 - 3.9 | Needs attention |
| Below 3.0 | Weak — requires action |

**Alignment analysis:** When team members rate a question very differently (range of 3+), it's flagged for discussion.

**Try saying:**
- "Run an organizational checkup"
- "How healthy is our organization?"
- "Compare our last two checkups"

---

#### ceos-dashboard — Business Health Dashboard

A read-only snapshot of your entire business at a glance.

**What it shows:**
1. V/TO Snapshot — Core Focus, 10-Year Target, 1-Year Plan summary
2. Rock Status — Total, on-track, off-track; lists off-track Rocks
3. Scorecard Health — This week's metrics; lists off-track metrics
4. Open Issues — Count by priority; oldest issue age
5. People Summary — Team size, right-person-right-seat count, below-bar count
6. Action Suggestions — Recommends which skill to use next based on the data

**Try saying:**
- "Show the dashboard"
- "Give me a business health snapshot"
- "How are we doing?"

---

## Syncing With Your Team

All 5 team members share the same git repository. The `/ceos:sync` command (or just say "sync") handles the git workflow.

### How Sync Works

```
/ceos:sync
    │
    ├─ 1. Checks for your uncommitted changes in data/
    │     └─ Auto-commits them with a descriptive message
    │
    ├─ 2. Pulls latest changes from the team
    │     └─ If conflict → Claude shows both versions and helps merge
    │
    ├─ 3. Pushes your changes to the team
    │
    └─ 4. Summary: "Synced. Pulled 3 changes, pushed 2 changes."
```

### When to Sync

- **Before starting work** — Pull the latest data from your team
- **After making changes** — Push your updates so others can see them
- **Before meetings** — Ensure everyone has the same data

### Handling Conflicts

When two people edit the same file (e.g., both update the same Rock), Claude:

1. Shows you both versions side-by-side
2. Explains what each person changed
3. Proposes a merged version
4. Asks you to confirm, edit, or pick one version

You're always in control. Claude never overwrites your data without asking.

---

## Your Weekly Rhythm

Here's how CEOS fits into your week at Blue Orange Digital:

### Monday — 30-Minute Sync Meeting

```
"Run our Monday sync"
```

A shorter, focused version of the L10:
- Quick scorecard check (2 min)
- Rock status — on track / off track (2 min)
- To-Do review from last week (3 min)
- Top issue to IDS (15 min)
- New To-Dos and wrap-up (5 min)

### During the Week

- **Log scorecard numbers** as they come in: "Log this week's scorecard"
- **Create To-Dos** as they arise: "Create a to-do for Josh: review vendor contract, due Friday"
- **Complete To-Dos** as you finish them: "Mark the vendor contract to-do done"
- **Sync regularly**: "/ceos:sync"

### Monthly — Full L10 Meeting

```
"Run our L10"
```

The full 90-minute structured meeting with all 7 sections.

---

## Your Quarterly Rhythm

### Week 1 of the Quarter — Quarterly Planning

```
"Run quarterly planning"
```

Score last quarter's Rocks, review 13-week scorecard trends, set new Rocks.

### During the Quarter — Quarterly Conversations

```
"Run quarterly conversation for [name]"
```

One-on-one conversations with each team member covering values, role fit, and growth.

### End of Quarter — Rock Scoring

```
"Score our rocks"
```

Binary scoring: complete or dropped. Target: 80%+ completion rate.

---

## Your Annual Rhythm

### Year-End — Annual Planning

```
"Run annual planning"
```

Full strategic review: refresh the V/TO, clear the issues backlog, run an organizational checkup, set Q1 Rocks.

### Periodic — Organizational Checkup

```
"Run an organizational checkup"
```

20-question health assessment. Run at least twice a year to track improvement.

### As Needed — Clarity Breaks

```
"Take a clarity break"
```

Step back from the day-to-day for strategic thinking. Insights feed into your next L10.

---

## The Dashboard

The dashboard is your go-to for a quick pulse check before any meeting or decision.

```
"Show the dashboard"
```

It reads (but never writes) data from every other skill to give you:

- Where you stand on Rocks
- Which scorecard metrics are off track
- How many open issues you have (and their priority)
- Your team's people health (right person, right seat percentages)
- Specific recommendations for what to do next

---

## Data Format & File Structure

All EOS data is stored as markdown files with YAML frontmatter. This means:

- **Human-readable** — Open any file in a text editor or GitHub and read it
- **Git-trackable** — Every change creates a diff you can review
- **AI-friendly** — Claude can read and write these files natively

### Directory Structure

```
data/
├── vision.md                    # V/TO document (one file)
├── accountability.md            # Accountability Chart (one file)
├── rocks/
│   └── 2026-Q1/                # Rocks by quarter
│       ├── rock-001-launch-beta.md
│       └── rock-002-hire-vp-sales.md
├── scorecard/
│   ├── metrics.md              # Metric definitions
│   └── weeks/
│       ├── 2026-W07.md         # Weekly entries
│       └── 2026-W08.md
├── issues/
│   ├── open/                   # Active issues
│   │   └── issue-001-customer-churn.md
│   └── solved/                 # Archived issues
├── todos/
│   ├── todo-001-send-proposal.md
│   └── todo-002-schedule-interviews.md
├── people/
│   └── josh-miramant.md        # One file per person
├── processes/
│   └── process-001-sales.md    # One file per process
├── meetings/
│   ├── l10/
│   │   └── 2026-02-19.md       # One file per L10
│   └── kickoff/
│       └── focus-day-2026-01-15.md
├── conversations/
│   └── 2026-Q1/
│       └── josh-miramant.md    # One file per person per quarter
├── quarterly/
│   └── 2026-Q1-plan.md        # One file per quarter
├── annual/
│   └── 2026-annual-plan.md    # One file per year
├── checkups/
│   └── 2026-02-19.md          # One file per checkup
├── delegate/
│   └── josh-miramant.md       # One file per person
└── clarity/
    └── 2026-02-19.md          # One file per session
```

### Example: Rock File

```markdown
---
id: rock-001
title: Launch Beta Program
owner: josh
quarter: 2026-Q1
status: on_track
created: 2026-01-02
due: 2026-03-31
milestones:
  - title: Beta invitation system built
    due: 2026-01-31
    status: done
  - title: First 10 users onboarded
    due: 2026-02-28
    status: in_progress
  - title: Feedback collection process established
    due: 2026-03-15
    status: todo
---

## Measurable Outcome

Beta program launched with 10+ users actively providing feedback.
```

---

## Workflow Ideas

Here are ways to incorporate CEOS into your team's routines beyond the standard EOS cadence.

### 1. Pre-Meeting Prep

Before any meeting, run the dashboard to see current state:

```
"Show the dashboard"
```

This gives you talking points and ensures you're discussing the most critical items.

### 2. Issue Capture Throughout the Week

When something comes up between meetings, capture it immediately:

```
"We have an issue: our onboarding time is too long"
```

It goes into the Issues list and surfaces during the next L10.

### 3. New Hire Onboarding

When someone joins the team:

1. Add them to the Accountability Chart: "Add a new seat for [role]"
2. Set their initial evaluation: "Evaluate [name]" (status: evaluating)
3. After 90 days, run a full People Analyzer evaluation

### 4. Client Relationship Reviews

Use the Scorecard to track client-facing metrics. When a metric goes off-track for 3+ weeks, it auto-surfaces in the L10.

### 5. Process Improvement Sprints

Quarterly, audit your core processes:

```
"Audit process FBA scores"
```

If any process scores below 80% FBA, create a Rock to improve it.

### 6. Leadership Development

Use Delegate and Elevate to identify growth opportunities:

```
"Run delegate and elevate for Josh"
```

Tasks in Q3 and Q4 become delegation opportunities — and potential development assignments for team members.

### 7. Strategic Off-Sites

Before a strategic session, combine:
1. Dashboard for current state
2. Clarity Break for open reflection
3. Organizational Checkup for structured assessment

This gives you both unstructured and structured perspectives to drive the conversation.

### 8. Board Meeting Preparation

Pull together a board-ready summary:

```
"Show the dashboard"
"Show scorecard trends"
"Rock status"
"Show open P1 and P2 issues"
```

This gives you V/TO alignment, execution metrics, and risk items in minutes.

### 9. Accountability Reviews

Monthly, cross-reference the Accountability Chart with People Analyzer results:

```
"Audit the accountability chart"
```

This flags empty seats, multi-seat overload, and misalignment between seat requirements and current evaluations.

### 10. End-of-Week Reflection

Friday afternoon habit:

```
"Show my to-dos"
"Mark [completed ones] done"
"/ceos:sync"
```

Close out the week clean. Your team sees your updates on Monday.

### 11. Quarterly Rock Check-Ins

Mid-quarter, do a focused Rock review outside of L10:

```
"How are our rocks tracking?"
```

If any are off-track, create To-Dos to get them back on track — or IDS the blockers.

### 12. Cross-Skill Workflows

CEOS skills reference each other. Common chains:

| Start With | Leads To | Why |
|-----------|----------|-----|
| L10 → IDS | Off-track scorecard item becomes an Issue | Systematic resolution |
| IDS → Todos | Solved issue generates action items | Accountability |
| Quarterly Planning → Rocks | Old Rocks scored, new Rocks set | 90-day cycle |
| People Analyzer → Quarterly Conversation | Evaluation informs 1-on-1 discussion | Development |
| Clarity Break → L10 Issues | Strategic insight becomes actionable issue | Bridging reflection and execution |
| Dashboard → Any Skill | Snapshot reveals what needs attention | Prioritization |

---

## Tips & Best Practices

### For All Users

1. **Sync before and after every session.** Run `/ceos:sync` when you sit down and when you're done. This prevents conflicts and keeps the team current.

2. **Let Claude pull the data.** Don't recite numbers from memory during an L10. Claude reads your actual Scorecard, Rocks, and To-Dos. Trust the data.

3. **Show diff before writing.** Every skill shows you what it's about to change and asks for confirmation. Read the diff. This is your quality check.

4. **One owner, always.** Rocks, To-Dos, Scorecard metrics, and Accountability Chart seats each have exactly one owner. If "the team" owns it, nobody owns it.

5. **Binary scoring.** EOS doesn't do partial credit. A Rock is complete or it isn't. A To-Do is done or it isn't. This clarity drives accountability.

### For Meeting Facilitators

6. **Respect the time boxes.** The L10 is 90 minutes for a reason. If you're running long on Scorecard review, bank the time for IDS — that's where the real work happens.

7. **Top 3 issues only.** In IDS, solve the 3 most important issues. Everything else goes to next week. Trying to solve everything guarantees you solve nothing well.

8. **Rate the meeting.** The 1-10 meeting rating at the end isn't optional. It's the feedback loop that makes your meetings better over time. Target: 8+.

### For Cowork Users

9. **Your working folder is the repo.** Point Cowork at the cloned `ceos/` directory. Don't copy files out or work in a different folder.

10. **Use slash commands.** Type `/ceos:sync` for explicit sync. Other skills activate automatically when you describe what you want.

---

## Troubleshooting

### "Not in a CEOS repository"

Every skill looks for a `.ceos` marker file to find the repo root. Make sure you're running Claude from within the `ceos/` directory (or a subdirectory of it).

### Sync conflicts

If `/ceos:sync` shows a conflict, Claude will walk you through it. Don't panic. Read both versions, pick the right one (or merge), and continue. Git history preserves everything — nothing is lost.

### "No scorecard for this week"

You need to log scorecard data before the L10 can use it. Run "Log this week's scorecard" before your meeting.

### Missing data directories

If `data/` directories are missing, re-run:

```bash
./setup.sh init
```

This recreates the directory structure without overwriting existing data (unless you pass `--force`).

### Skills not found (Claude Code)

Re-run the setup to re-create symlinks:

```bash
./setup.sh
```

### Skills not found (Claude Cowork)

Make sure your Cowork working folder points directly at the `ceos/` repo root (the directory containing `.ceos`).

---

## Security & Privacy

CEOS data contains sensitive business information:

- **Strategic plans** (V/TO, Rocks, 10-Year Target)
- **Personnel evaluations** (People Analyzer ratings, GWC assessments)
- **Financial metrics** (Scorecard numbers)
- **Organizational structure** (Accountability Chart, who reports to whom)
- **Meeting discussions** (L10 notes, IDS issue details)

### Recommendations

1. **Use a private repository.** The CEOS repo should be private on GitHub (or your git host). Never make it public.

2. **Control access via git permissions.** Only leadership team members should have read/write access to the repo.

3. **No data leaves the repo.** CEOS is offline-first. There's no telemetry, no cloud sync beyond git, and no external API calls. Your data stays in your files.

4. **Review before committing.** The `git diff` before each commit shows exactly what changed. Use it.

5. **Git history is your audit trail.** Every change is tracked with who made it and when. If something goes wrong, you can always revert.

---

## Quick Reference — What To Say

| I want to... | Say this |
|-------------|---------|
| See business health | "Show the dashboard" |
| Run a meeting | "Run our L10" |
| Set quarterly priorities | "Set rocks for Q1" |
| Check rock progress | "How are our rocks tracking?" |
| Log weekly numbers | "Log this week's scorecard" |
| Create an action item | "Create a to-do for Josh: [task], due [date]" |
| See my action items | "Show my to-dos" |
| Report an issue | "We have an issue with [topic]" |
| Evaluate someone | "Evaluate Josh" |
| Review the org chart | "Show the accountability chart" |
| Sync with the team | "/ceos:sync" |
| Review our vision | "Review our V/TO" |
| Think strategically | "Take a clarity break" |
| Check org health | "Run an organizational checkup" |
| Delegate tasks | "Run delegate and elevate for Josh" |
| Document a process | "Document our sales process" |
| Plan the quarter | "Run quarterly planning" |
| Plan the year | "Run annual planning" |
| Start EOS implementation | "Run our Focus Day" |
