# BTM Jira Sprint Conversation Logbook

---

## Entry 1

### Command Prompt
```text
List down all the story from BTM
```

### Reply
There are **19 Stories** in project **`BTM`** (*Brain Tumor MRI Early Detection*):

| Key | Summary | Parent Epic | Status | Priority | Assignee |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [BTM-11](https://mramirulz10.atlassian.net/browse/BTM-11) | US-1: 2D MRI Scan Upload & Format Validation | `BTM-5` (EPIC-1) | To Do | Medium | Amirul Iman |
| [BTM-12](https://mramirulz10.atlassian.net/browse/BTM-12) | US-2: Automated MRI Preprocessing & PII De-Identification | `BTM-5` (EPIC-1) | To Do | Medium | Amirul Iman |
| [BTM-13](https://mramirulz10.atlassian.net/browse/BTM-13) | US-3: 4-Class Brain Tumor Pre-Screening & Confidence Score | `BTM-6` (EPIC-2) | To Do | Medium | Amirul Iman |
| [BTM-14](https://mramirulz10.atlassian.net/browse/BTM-14) | US-4: Low-Confidence Uncertainty Alert for Ambiguous Scans | `BTM-6` (EPIC-2) | To Do | Medium | Amirul Iman |
| [BTM-15](https://mramirulz10.atlassian.net/browse/BTM-15) | US-5: Grad-CAM Visual Attention Heatmap Overlay | `BTM-7` (EPIC-3) | To Do | Medium | Amirul Iman |
| [BTM-16](https://mramirulz10.atlassian.net/browse/BTM-16) | US-6: Automated Triage Tagging & PDF Referral Packet Export | `BTM-8` (EPIC-4) | To Do | Medium | Amirul Iman |
| [BTM-17](https://mramirulz10.atlassian.net/browse/BTM-17) | US-7: Patient Case History & End-to-End Referral Lifecycle Tracking | `BTM-9` (EPIC-5) | To Do | Medium | Amirul Iman |
| [BTM-18](https://mramirulz10.atlassian.net/browse/BTM-18) | US-8: Specialist Finding Confirmation, Override & Audit Log | `BTM-10` (EPIC-6) | To Do | Medium | Amirul Iman |
| [BTM-19](https://mramirulz10.atlassian.net/browse/BTM-19) | Enforce clinical decision-support disclaimer and immutable screening audit logging | `BTM-10` (EPIC-6) | Idea | Medium | Pravin Vasenthan |
| [BTM-20](https://mramirulz10.atlassian.net/browse/BTM-20) | US-9: Batch MRI Scan Upload & Pre-Screening Queue for Busy Clinics | `BTM-5` (EPIC-1) | To Do | Medium | Unassigned |
| [BTM-21](https://mramirulz10.atlassian.net/browse/BTM-21) | US-10: Per-Class Probability Breakdown & Clinical Sensitivity Summary | `BTM-6` (EPIC-2) | To Do | Medium | Unassigned |
| [BTM-22](https://mramirulz10.atlassian.net/browse/BTM-22) | US-11: Interactive Heatmap Opacity, Zoom & Pan Inspection Tools | `BTM-7` (EPIC-3) | To Do | Medium | Unassigned |
| [BTM-23](https://mramirulz10.atlassian.net/browse/BTM-23) | US-12: Downloadable Annotated Heatmap Snapshot for Referral Attachments | `BTM-7` (EPIC-3) | To Do | Medium | Unassigned |
| [BTM-24](https://mramirulz10.atlassian.net/browse/BTM-24) | US-13: GP Clinical Notes & Patient Symptom Context Form | `BTM-8` (EPIC-4) | To Do | Medium | Unassigned |
| [BTM-25](https://mramirulz10.atlassian.net/browse/BTM-25) | US-14: Configurable Triage Priority Badges & Urgent Escalation Guidance | `BTM-8` (EPIC-4) | To Do | Medium | Unassigned |
| [BTM-26](https://mramirulz10.atlassian.net/browse/BTM-26) | US-15: Search & Filter Patient Screening History by Urgency, Class & Date | `BTM-9` (EPIC-5) | To Do | Medium | Unassigned |
| [BTM-27](https://mramirulz10.atlassian.net/browse/BTM-27) | US-16: Overdue Urgent Referral Reminder & Escalation Alert | `BTM-9` (EPIC-5) | To Do | Medium | Unassigned |
| [BTM-29](https://mramirulz10.atlassian.net/browse/BTM-29) | US-17: Specialist False-Negative & Discordance Review Queue | `BTM-10` (EPIC-6) | To Do | Medium | Unassigned |
| [BTM-30](https://mramirulz10.atlassian.net/browse/BTM-30) | US-18: Periodic Clinical Accuracy & Recall Audit Report Export | `BTM-10` (EPIC-6) | To Do | Medium | Unassigned |

---

## Entry 2

### Command Prompt
```text
Create Sprint 1 and move at least four user stories into it. Set a sprint goal, estimate the work using story points or another suitable estimation method, and explain briefly why the selected stories belong in the sprint. DO NOT start the sprint.
```

### Reply
**Sprint 1** has been created on the **`BTM`** Scrum board (left in **`future`** state — **not started**), populated with **4 foundational user stories**, and estimated using **Fibonacci Story Points** (`Story point estimate`).

#### Sprint 1 Details
- **Sprint Name:** `Sprint 1` (ID: `3`, Board: `SCRUM board`)
- **State:** `future` (Not Started)
- **Planned Window:** `2026-12-09` → `2026-12-23` (2 weeks)
- **Sprint Goal:**  
  *Establish the validated, PII-safe 2D MRI input pipeline and core 4-class tumor pre-screening engine with calibrated confidence and low-confidence safety alerts (EPIC-1 & EPIC-2 foundation).*
- **Total Estimate:** **19 Story Points**

#### Sprint 1 Backlog & Estimates (Fibonacci Story Points)

| Key | Story | Epic | Story Points | Rationale for Estimate |
| :--- | :--- | :--- | :---: | :--- |
| [BTM-11](https://mramirulz10.atlassian.net/browse/BTM-11) | US-1: 2D MRI Scan Upload & Format Validation | `BTM-5` (EPIC-1) | **3** | Well-bounded upload checks (`.jpg`/`.jpeg`/`.png`, `>= 128x128`, `<= 10 MB`, blur/corruption rejection within 2s). |
| [BTM-12](https://mramirulz10.atlassian.net/browse/BTM-12) | US-2: Automated MRI Preprocessing & PII De-Identification | `BTM-5` (EPIC-1) | **5** | Combines resizing/normalization, channel formatting, EXIF/PII stripping with anonymized Case IDs, and `< 1s` latency SLA. |
| [BTM-13](https://mramirulz10.atlassian.net/browse/BTM-13) | US-3: 4-Class Brain Tumor Pre-Screening & Confidence Score | `BTM-6` (EPIC-2) | **8** | Core ML inference across 4 classes meeting `>= 95%` recall, `>= 92%` accuracy/macro-F1, `< 5s` latency, and mandatory disclaimer banner. |
| [BTM-14](https://mramirulz10.atlassian.net/browse/BTM-14) | US-4: Low-Confidence Uncertainty Alert for Ambiguous Scans | `BTM-6` (EPIC-2) | **3** | Threshold (`< 75%` / close top-2) uncertainty alert and guardrail forcing at least *Review Needed* triage. |

#### Why These Stories Belong in Sprint 1
1. **Strict Pipeline & Dependency Order:** As defined in [02-TEAM-ROLES-AND-SCOPES.md](file:///c:/Users/Nafiz/.gemini/antigravity/scratch/MRI-brain-tumor-scan/02-TEAM-ROLES-AND-SCOPES.md#L105), `EPIC-1` (Data & Preprocessing) must precede `EPIC-2`/`EPIC-3` (ML & XAI), which in turn feed `EPIC-4`/`EPIC-5` (Triage, PDF Referral, Case Tracker) and `EPIC-6` (Audit Loop).
2. **End-to-End Usable Core Increment:** Together, `US-1` → `US-2` → `US-3` → `US-4` form a complete, testable **upload-to-safe-classification** slice before adding Grad-CAM visualization (`EPIC-3`) and referral/PDF workflows (`EPIC-4`–`EPIC-6`) in subsequent sprints.
3. **Early Clinical Risk Mitigation:** Including PII de-identification (`US-2`) and low-confidence uncertainty alerts (`US-4`) in Sprint 1 addresses data privacy and false-negative/over-trust risks from day one.

---

## Entry 3

### Command Prompt
```text
Create Sprint 2 using the previous instructions
```

### Reply
**Sprint 2** has been created on the **`BTM`** Scrum board (left in **`future`** state — **not started**), populated with **4 user stories**, and estimated using **Fibonacci Story Points** (`Story point estimate`).

#### Sprint 2 Details
- **Sprint Name:** `Sprint 2` (ID: `4`, Board: `SCRUM board`)
- **State:** `future` (Not Started)
- **Planned Window:** `2026-12-24` → `2027-01-07` (2 weeks, following Sprint 1)
- **Sprint Goal:**  
  *Deliver Grad-CAM visual explainability and the GP-to-Specialist triage and PDF referral packet workflow (EPIC-3 & EPIC-4 core).*
- **Total Estimate:** **19 Story Points** (matching Sprint 1's 19-point capacity)

#### Sprint 2 Backlog & Estimates (Fibonacci Story Points)

| Key | Story | Epic | Story Points | Rationale for Estimate |
| :--- | :--- | :--- | :---: | :--- |
| [BTM-15](https://mramirulz10.atlassian.net/browse/BTM-15) | US-5: Grad-CAM Visual Attention Heatmap Overlay | `BTM-7` (EPIC-3) | **5** | Side-by-side 2D MRI + Grad-CAM alignment, real-time opacity/visibility toggle, and staying within the `< 5s` combined inference latency budget. |
| [BTM-24](https://mramirulz10.atlassian.net/browse/BTM-24) | US-13: GP Clinical Notes & Patient Symptom Context Form | `BTM-8` (EPIC-4) | **3** | Structured symptom checkboxes, duration, clinical notes, and urgent referral rationale check before submission. |
| [BTM-25](https://mramirulz10.atlassian.net/browse/BTM-25) | US-14: Configurable Triage Priority Badges & Urgent Escalation Guidance | `BTM-8` (EPIC-4) | **3** | Color-coded *Urgent Referral* / *Review Needed* / *Routine* priority rules and next-step escalation checklists. |
| [BTM-16](https://mramirulz10.atlassian.net/browse/BTM-16) | US-6: Automated Triage Tagging & PDF Referral Packet Export | `BTM-8` (EPIC-4) | **8** | Integrates anonymized Case ID, MRI, Grad-CAM overlay, 4-class scores, triage tag, GP clinical notes, field validation, and mandatory disclaimer into a standardized PDF export. |

#### Why These Stories Belong in Sprint 2
1. **Direct Continuation from Sprint 1:** Sprint 1 delivers validated 2D MRI preprocessing (`EPIC-1`) and 4-class classification with uncertainty alerts (`EPIC-2`). Sprint 2 builds directly on those outputs to add visual explainability (`EPIC-3`) and referral handoff (`EPIC-4`), following the roadmap sequence in [02-TEAM-ROLES-AND-SCOPES.md](file:///c:/Users/Nafiz/.gemini/antigravity/scratch/MRI-brain-tumor-scan/02-TEAM-ROLES-AND-SCOPES.md#L105).
2. **Tight Cross-Story Dependency Closure:** `BTM-16` (PDF Referral Packet Export) explicitly depends on the Grad-CAM overlay (`BTM-15`), GP clinical notes (`BTM-24`), and triage priority badges (`BTM-25`), so shipping all four together delivers a complete, exportable clinician referral workflow without blocking downstream case tracking (`EPIC-5`) and specialist audit (`EPIC-6`) in Sprint 3.

---

## Entry 4

### Command Prompt
```text
Create remaining sprint using remaining user stories using previous instructions
```

### Reply
**Sprint 3** has been created on the **`BTM`** Scrum board (left in **`future`** state — **not started**), populated with all **10 remaining active user stories**, and estimated using **Fibonacci Story Points** (`Story point estimate`). Zero active unscheduled stories remain in the backlog.

*(Note: [BTM-19](https://mramirulz10.atlassian.net/browse/BTM-19) is in `Idea` status and could not be added because Jira flagged it as archived.)*

#### Sprint 3 Details
- **Sprint Name:** `Sprint 3` (ID: `5`, Board: `SCRUM board`)
- **State:** `future` (Not Started)
- **Planned Window:** `2027-01-08` → `2027-01-22` (2 weeks, following Sprint 2)
- **Sprint Goal:**  
  *Complete end-to-end referral tracking, specialist confirmation & clinical audit governance (EPIC-5 & EPIC-6), plus remaining batch, explainability, and probability enhancements (EPIC-1 to EPIC-3).*
- **Total Estimate:** **40 Story Points**

#### Sprint 3 Backlog & Estimates (Fibonacci Story Points)

| Key | Story | Epic | Story Points | Rationale for Estimate |
| :--- | :--- | :--- | :---: | :--- |
| [BTM-17](https://mramirulz10.atlassian.net/browse/BTM-17) | US-7: Patient Case History & End-to-End Referral Lifecycle Tracking | `BTM-9` (EPIC-5) | **5** | State transitions (*Pre-Screened → Referred → Specialist Reviewed*), urgency-first queue, and timeline audit logging. |
| [BTM-18](https://mramirulz10.atlassian.net/browse/BTM-18) | US-8: Specialist Finding Confirmation, Override & Audit Log | `BTM-10` (EPIC-6) | **5** | Confirm/Override workflow, mandatory clinical rationale, false-negative override flagging, and immutable audit entries. |
| [BTM-20](https://mramirulz10.atlassian.net/browse/BTM-20) | US-9: Batch MRI Scan Upload & Pre-Screening Queue for Busy Clinics | `BTM-5` (EPIC-1) | **5** | Multi-file upload (up to 10 scans), isolated invalid-file rejection, and anonymized queue generation. |
| [BTM-21](https://mramirulz10.atlassian.net/browse/BTM-21) | US-10: Per-Class Probability Breakdown & Clinical Sensitivity Summary | `BTM-6` (EPIC-2) | **3** | Descending 4-class percentage bars, `>= 15%` runner-up tumor highlight, and 2D/sensitivity badge. |
| [BTM-22](https://mramirulz10.atlassian.net/browse/BTM-22) | US-11: Interactive Heatmap Opacity, Zoom & Pan Inspection Tools | `BTM-7` (EPIC-3) | **3** | Synchronized 1x–4x zoom/pan, `< 100ms` opacity slider, and Reset View control. |
| [BTM-23](https://mramirulz10.atlassian.net/browse/BTM-23) | US-12: Downloadable Annotated Heatmap Snapshot for Referral Attachments | `BTM-7` (EPIC-3) | **3** | Standalone `.png` comparison export with color-scale legend, disclaimer footer, and anonymized filename. |
| [BTM-26](https://mramirulz10.atlassian.net/browse/BTM-26) | US-15: Search & Filter Patient Screening History by Urgency, Class & Date | `BTM-9` (EPIC-5) | **3** | Multi-criteria filtering, `< 1s` anonymized Case ID search, and filter reset. |
| [BTM-27](https://mramirulz10.atlassian.net/browse/BTM-27) | US-16: Overdue Urgent Referral Reminder & Escalation Alert | `BTM-9` (EPIC-5) | **3** | `> 48h` overdue escalation badge, timeline timestamp, and automatic clear upon specialist review. |
| [BTM-29](https://mramirulz10.atlassian.net/browse/BTM-29) | US-17: Specialist False-Negative & Discordance Review Queue | `BTM-10` (EPIC-6) | **5** | Discordance-only QA queue pinning *Critical — Potential False Negative* overrides at the top. |
| [BTM-30](https://mramirulz10.atlassian.net/browse/BTM-30) | US-18: Periodic Clinical Accuracy & Recall Audit Report Export | `BTM-10` (EPIC-6) | **5** | Reporting-period concordance/recall calculations, `< 95%` recall warning, and anonymized CSV/PDF export. |

#### Why These Stories Belong in Sprint 3
1. **Closes the Final Workflow & Governance Stages (`EPIC-5` & `EPIC-6`):** With data/classification (`Sprint 1`) and Grad-CAM/PDF referral handoff (`Sprint 2`) established, Sprint 3 completes referral lifecycle tracking (`BTM-17`, `BTM-26`, `BTM-27`) and specialist confirmation/override + clinical audit reporting (`BTM-18`, `BTM-29`, `BTM-30`), fulfilling the dependency sequence in [02-TEAM-ROLES-AND-SCOPES.md](file:///c:/Users/Nafiz/.gemini/antigravity/scratch/MRI-brain-tumor-scan/02-TEAM-ROLES-AND-SCOPES.md#L105).
2. **Delivers Clinic-Scale & Usability Polish (`EPIC-1`–`EPIC-3`):** Batch uploads (`BTM-20`), runner-up class probability highlights (`BTM-21`), and interactive/exportable Grad-CAM inspection tools (`BTM-22`, `BTM-23`) enhance the validated core pipeline once essential screening and referral workflows are in place.
3. **Note on Sprint Capacity:** Because Sprint 3 consolidates all 10 remaining active stories into one final sprint (`40` pts vs. `19` pts in Sprints 1 and 2), you can optionally split the `EPIC-1`–`EPIC-3` enhancements (`BTM-20`–`BTM-23`, `14` pts) into a Sprint 4 later if you want to keep a ~20-point sprint cadence.

---

## Entry 5

### Command Prompt
```text
seperate sprint 3 to 2 more sprint
```
> **Clarification Answer:** `Divide Sprint 3 across 3 sprints total (Sprint 3, Sprint 4, and Sprint 5: 3–4 stories / ~11–15 pts each)`

### Reply
**Sprint 3** has been separated across **Sprint 3, Sprint 4, and Sprint 5** on the **`BTM`** Scrum board. All sprints remain in **`future`** state (**not started**), and all story points use **Fibonacci Story Points** (`Story point estimate`).

#### Sprint 3 — Case History & Referral Lifecycle Tracking (`11` pts)
- **Sprint ID:** `5` | **State:** `future` | **Window:** `2027-01-08` → `2027-01-22`
- **Sprint Goal:** *Deliver end-to-end patient case history, urgency-first referral tracking, search/filtering, and overdue escalation alerts (EPIC-5).*

| Key | Story | Epic | Story Points |
| :--- | :--- | :--- | :---: |
| [BTM-17](https://mramirulz10.atlassian.net/browse/BTM-17) | US-7: Patient Case History & End-to-End Referral Lifecycle Tracking | `BTM-9` (EPIC-5) | **5** |
| [BTM-26](https://mramirulz10.atlassian.net/browse/BTM-26) | US-15: Search & Filter Patient Screening History by Urgency, Class & Date | `BTM-9` (EPIC-5) | **3** |
| [BTM-27](https://mramirulz10.atlassian.net/browse/BTM-27) | US-16: Overdue Urgent Referral Reminder & Escalation Alert | `BTM-9` (EPIC-5) | **3** |

**Why these belong in Sprint 3:** Directly follows Sprint 2's PDF referral export (`EPIC-4`) by tracking every referred case through its full lifecycle (*Pre-Screened → Referred → Specialist Reviewed*), giving clinicians fast search/filtering and `> 48h` overdue urgent escalation alerts.

#### Sprint 4 — Specialist Confirmation & Clinical Audit Governance (`15` pts)
- **Sprint ID:** `6` | **State:** `future` | **Window:** `2027-01-23` → `2027-02-06`
- **Sprint Goal:** *Close the clinical governance loop with specialist confirmation/override audit logs, false-negative discordance review, and recall audit reporting (EPIC-6).*

| Key | Story | Epic | Story Points |
| :--- | :--- | :--- | :---: |
| [BTM-18](https://mramirulz10.atlassian.net/browse/BTM-18) | US-8: Specialist Finding Confirmation, Override & Audit Log | `BTM-10` (EPIC-6) | **5** |
| [BTM-29](https://mramirulz10.atlassian.net/browse/BTM-29) | US-17: Specialist False-Negative & Discordance Review Queue | `BTM-10` (EPIC-6) | **5** |
| [BTM-30](https://mramirulz10.atlassian.net/browse/BTM-30) | US-18: Periodic Clinical Accuracy & Recall Audit Report Export | `BTM-10` (EPIC-6) | **5** |

**Why these belong in Sprint 4:** Once referral tracking (`EPIC-5`) hands cases to specialists, `EPIC-6` enables radiologists/oncologists to confirm or override AI findings (`BTM-18`), surfaces potential false negatives in a priority QA queue (`BTM-29`), and monitors the `>= 95%` recall and `>= 92%` accuracy goals (`BTM-30`).

#### Sprint 5 — Clinic-Scale Batch & XAI Inspection Enhancements (`14` pts)
- **Sprint ID:** `7` | **State:** `future` | **Window:** `2027-02-07` → `2027-02-21`
- **Sprint Goal:** *Deliver clinic-scale batch MRI uploads, runner-up class probability summaries, and interactive/exportable Grad-CAM inspection tools (EPIC-1 to EPIC-3 enhancements).*

| Key | Story | Epic | Story Points |
| :--- | :--- | :--- | :---: |
| [BTM-20](https://mramirulz10.atlassian.net/browse/BTM-20) | US-9: Batch MRI Scan Upload & Pre-Screening Queue for Busy Clinics | `BTM-5` (EPIC-1) | **5** |
| [BTM-21](https://mramirulz10.atlassian.net/browse/BTM-21) | US-10: Per-Class Probability Breakdown & Clinical Sensitivity Summary | `BTM-6` (EPIC-2) | **3** |
| [BTM-22](https://mramirulz10.atlassian.net/browse/BTM-22) | US-11: Interactive Heatmap Opacity, Zoom & Pan Inspection Tools | `BTM-7` (EPIC-3) | **3** |
| [BTM-23](https://mramirulz10.atlassian.net/browse/BTM-23) | US-12: Downloadable Annotated Heatmap Snapshot for Referral Attachments | `BTM-7` (EPIC-3) | **3** |

**Why these belong in Sprint 5:** These stories extend the validated end-to-end clinical and governance pipeline (Sprints 1–4) with high-throughput batch clinic uploads, deeper multi-class sensitivity visibility, and advanced Grad-CAM zoom/pan/snapshot usability polish.
