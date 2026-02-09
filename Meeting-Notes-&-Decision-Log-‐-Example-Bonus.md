Add quick summaries and action items.

Create meeting entries.

What does every meeting entry include?

Who were the attendees?

What was the type of meeting?

What was the agenda?

What is a summary of the discussion?

What kinds of decisions did you make?

What sort of action items came out of the meeting?

# Sprint 2 Stand up 1 Meeting Report

  Date: 02/01/2026

## Introduction

  - Meeting Format: In person (Zoom)
  - Attendance and Participation: Austin, Haedon, Jose, Ryan

## Sprint Retrospective

### What Went Well

  - Austin: Rallying in chaotic circumstances.

### What Didn't

  - Everyone: Delegating tasks. Hard to figure out how things work while developing. Lack of
  project mentor.
  - Jose: Communication styles.

### Lessons Learned

  Creating user stories that lead to tickets is the bridge between business and engineering.

## Team Roles
  ┌───────────────┬───────────────┐
  │     Role      │    Person     │
  ├───────────────┼───────────────┤
  │ Scrum Master  │ Jose          │
  ├───────────────┼───────────────┤
  │ Product Owner │ Haedon        │
  ├───────────────┼───────────────┤
  │ Dev Team      │ Ryan + Austin │
  └───────────────┴───────────────┘

  Role/Person

  Scrum Master / Jose
  Product Owner / Haedon
  Dev Team / Ryan + Austin

## Sprint Goals & Priorities

### Priorities

  - Communication! This will be crucial this sprint, since we will need to work together to
  integrate our sections of code.
  - Tasks on Trello. Haedon is advocating for tasks to be tracked on Trello. It can be easy
  to lose track of these bugs.

  Goals

  - Integrate Pre/post processing layer to CLI layer
    - Add imports to CLI
  - Integrate pre/post processing layer to Inference layer
    - Currently, inference layer produces shape [1, 4, F, T] mask, processor expects [1, 2,
  F, T] mask.
    - Refactor to support 4 stems
  - Integration testing
    - Write integration tests for the connection of each layer
    - Write integration tests for the entire system
  - Re-train model
    - Tuning
    - Copy dataset to HPC
  - Pick a license
  - Global constants file
  - Create file structure:
    - src/
        - processing/
      - cli/
      - training/
      - models/
      - inference/
      - utility/

### Major Decisions and Questions

  One big decision we made during our sprint planning meeting is to restructure our source
  folder. Currently, we have a few subfolders for our preprocessing, reconstruction, models,
  and training. The new src/ folder structure will be the following:

  src/
  . processing/
  . cli/
  . models/
  . inference/
  . utility/


---
# 🕐 Weekly Stand-Up / Status Meeting Agenda (60 Minutes)

## 1. Opening & Framing (5 minutes)

- Quick check-in
- Restate **weekly objective(s)**

Austin: Got throught CLI
Haedon: Got through wiki and rough config
Ryan: Inference
Jose: Preprocessing

## 2. Team Round-Robin Updates (20 minutes)

**~3–5 minutes per person**

Each person covers:

- **What I completed this week**
    - Key outcomes, not tasks
- **What I’m working on next week**
    - Priorities + estimated effort
- **Blockers / risks**
    - Technical, scheduling, dependency issues

---
## Notes

_Austin_: Did CLI. Blockers: Cam | Will help Jose or Ryan later this week

_Ryan_: Got Dataset uploaded to HPC share. Got a mockup working, trained 200 epochs. Comparing 3 different epochs. Can't do inference until this is all figured out. Blockers: Not knowing what he's doing. Q times / trainings.

_Haedon_: Updated CI/CD page on the wiki. Did a lot of wiki. Working on validation PR for tickets. Wants to set up logging mechanisms. Info logs or debug logs. Setting up a global logging config (~20 lines), can be targeted when working with logs. Validation PR EOD.
---
## 3. Deep Dives / Discussion Topics (15–20 minutes)

**Time-boxed discussion of:**
- Blockers that affect multiple people
- Design decisions
- Integration issues
- Scope changes

---
# Notes

_Austin_: Where can I help Jose/Ryan. Does it make sense to have all stems go into default 
_Haedon_: We could implement Spike Tickets and Integration Tickets.

We've discussed where features will be proposed, discussed, and tracked. We can attach md files to a spike for future reference. 

_Austin_: Will work on more cli stuff. Will work on tensor board stuff.

_Ryan_: Recommends folks get experience with training the model.

---
## 4. Milestones, Deadlines & Alignment (5–7 minutes)

- Upcoming deliverables
- Internal deadlines vs external (professor / client)
- Who owns what next week
- Adjust scope if needed

---
## Notes

_Austin_: We have stand ups due. 

We need to get aligned on when the sprint is actually over. Austin will be reaching out to the professor.

PR1 due NEXT THURSDAY, as well as evaluation survey.

Sprint planning meeting number 2 will be February 2nd.

Jose will be working on sprint planning doc for next

Next meeting is Sunday January 25th, 2025 4pm EST


___

## 5. Risks, Quality & Process Check (5 minutes)

- Any new risks this week?
- Technical debt concerns?
- Process issues (communication, workload balance)


---

# Meeting 1 01/11/2026
## Review Status on Monday Items Due (10 min)

- Development Plan is done.
- Sprint planning meeting is in progress.

## Division of Programming Tasks for Sprint #1 (30 min)

- **Austin:** 
	- CLI
		- `separate` command
			- Flags for target input and output.
	- .`pyproject.toml`
- **Haedon:** 
	- Input Validation
	- Output Validation
- **Jose:**
	- Preprocessing
	- Reconstruction
	- Audio I/O
- **Ryan:** 
	- Model Inference Integration
- **Cameron:**
	- Training Scaffold
	- Submission


## File Structure (5 min)

- `src/`
- `tests/`
- `.gitignore`
- `README.md`
- `pyproject.toml`
- `requirements.txt`
- `ruff.toml`

## GitHub Rules and Policies for Group (15 min)

- Only complete builds get pushed to `main`.
- Merges require code review/approval by at least one other team member.
- Feature development needs to be done in feature branches.
---
