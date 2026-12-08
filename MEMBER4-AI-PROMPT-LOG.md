# AI Prompt & Response Log: Member 4 (Task Breakdown, Assignments & Workflow Execution)

- **Project:** Early Detection of Brain Tumors from MRI Images Using Deep Learning
- **Member:** Arib (Member 4, Clinical Application & Referral Workflow Lead)
- **AI Tool:** Google Antigravity (connected to Jira Cloud via Atlassian CLI `twg`)
- **Jira Site:** `mramirulz10.atlassian.net` (Project Key: `BTM`)
- **Date:** 2026-12-08

---

## Entry 1: Connecting Jira Cloud and Auditing the Live Backlog

**My Prompt:**
> Act as an Artificial Intelligence in Project Management professor and help me connect Jira.

**AI Response (Key Highlights):**
- Reviewed `00-PROJECT-CHARTER.md` and recommended the official **Atlassian Teamwork Graph CLI (`twg`)** plugin to establish direct OAuth access to Jira Cloud.
- Guided installation and verified authentication (`twg doctor`) to `mramirulz10.atlassian.net` (Project `BTM` — *Brain Tumor MRI Early Detection*).
- Audited the live Jira backlog and flagged three immediate Agile governance gaps: flat `Medium` priorities across all items, concentrated ownership on one member, and no subtask decomposition for Sprint 1 stories.

---

## Entry 2: Subtask Breakdown, 5-Member Ownership, Priorities & Workflow Progression

**My Prompt:**
> Break at least 2 user stories into smaller tasks/subtasks, assign owners across the 5 members, set realistic priorities, and update workflow statuses (`To Do`, `In Progress`, `In Review`, `Done`) with visible evidence.

**AI Response (Key Highlights):**
- **Subtask Decomposition (3 User Stories → 13 Subtasks + 1 PM Task):**
  - `BTM-11` (**US-1:** 2D MRI Upload & Validation) → `BTM-33` (Nafiz, `High`, **Done**), `BTM-34` (Arib, `High`, **Testing / In Review**), `BTM-35` (Pravin, `Medium`, **In Progress**), `BTM-36` (Azam, `Medium`, **To Do**).
  - `BTM-13` (**US-3:** 4-Class Pre-Screening & Confidence) → `BTM-37` (Amirul, `Highest`, **Done**), `BTM-38` (Nafiz, `High`, **Testing / In Review**), `BTM-39` (Amirul, `Highest`, **In Progress**), `BTM-40` (Pravin, `High`, **To Do**).
  - `BTM-16` (**US-6:** Triage Tagging & PDF Referral Export) → `BTM-41` (Arib, `Highest`, **Done**), `BTM-42` (Amirul, `High`, **Testing / In Review**), `BTM-43` (Arib, `High`, **In Progress**), `BTM-44` (Azam, `High`, **In Progress**), `BTM-45` (Arib, `Low`, **To Do**).
  - Created Sprint 1 governance task `BTM-46` (**PM-1:** Sprint 1 Scope, RACI & Risk Register Baseline — Azam, `High`, **Done**).
- **Balanced 5-Member Ownership (38 live issues, 0 unassigned):**
  Mapped all Epics, Stories, Tasks, and Subtasks to `02-TEAM-ROLES-AND-SCOPES.md`: **Azam** (`3`), **Nafiz** (`6`), **Amirul** (`11`), **Arib** (`12`), and **Pravin** (`6`).
- **Clinical-Risk Prioritization:**
  Set native Jira priorities across all 4 tiers on the 14 newly created items (`Highest`: 3, `High`: 8, `Medium`: 2, `Low`: 1) and applied `Priority-Highest` / `Priority-High` / `Priority-Medium` / `Priority-Low` labels to pre-existing Epics and Stories (`BTM-5`–`BTM-30`) where Jira's Team-Managed edit layout hides the native `Priority` field.
- **Workflow Statuses & Visible Evidence:**
  Updated statuses across all four stages—**To Do** (`19`), **In Progress** (`10`), **Testing / In Review** (`4`, tagged `in-review`), and **Done** (`5`)—with timestamped **Evidence Comments** logged on all 25 transitioned items in Jira.
- **Board Polish Recommendations:**
  Flagged two quick Jira UI admin steps before screenshots: renaming the `Testing` board column to `In Review` (automatically updates `BTM-14`, `BTM-34`, `BTM-38`, `BTM-42`) and starting `Sprint 1` so cards display on the Active Scrum Board.
