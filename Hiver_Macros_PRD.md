# PRD: Macros for Hiver Shared Mailboxes

**Author:** Vikash Kumar  
**Date:** June 28, 2026  
**Status:** Draft  
**Version:** 1.0

---

## 1. Background

Hiver is a helpdesk built on top of Gmail. Emails flow into Shared Mailboxes (e.g., support@, billing@, sales@), where team members pick up conversations and resolve them. Each conversation has metadata: **Assignee**, **Status** (Open / Pending / Closed), **Tags**, and **Custom Fields** (e.g., Priority, Due Date).

Agents today perform repetitive multi-step actions on conversations — assign, tag, change status, set priority — manually, one field at a time.

---

## 2. Problem Statement

High-volume support teams follow repetitive triage workflows. For example:
- A VIP customer writes in → agent adds tag "VIP", assigns to senior agent, sets Priority = Urgent
- A billing query arrives → agent adds tag "Billing", assigns to billing team, sets status to Pending

These 3–5 step sequences happen dozens of times per day, per agent. This leads to:
- **Inefficiency:** Time wasted on mechanical, repetitive clicks
- **Inconsistency:** Different agents handle the same scenario differently
- **Errors:** Steps get missed (e.g., forgetting to set priority)

**Goal:** Introduce **Macros** — named bundles of predefined actions that an agent can apply to a conversation with a single click, without leaving Gmail.

---

## 3. User Types

### 3.1 Admin
- Manages shared mailboxes, users, and configurations via the Hiver Admin Panel
- Creates **shared macros** visible to all agents in a mailbox
- Can edit, delete, activate/deactivate any macro in their mailboxes
- Responsible for standardizing workflows across the team

### 3.2 Agent (Shared Mailbox Member)
- Handles conversations day-to-day inside Gmail
- Applies macros to conversations while triaging
- Can create **personal macros** visible only to themselves
- Cannot create or modify shared macros

### 3.3 Mailbox Owner / Team Lead (future)
- May be granted permission to create shared macros without full admin access
- Milestone 2 consideration

---

## 4. Key Constraints

1. **Gmail-native UX:** Agents must never be forced to leave Gmail to apply a macro. The entire application flow happens within the Hiver Gmail sidebar.
2. **Mailbox-scoped for v1:** Macros are created per mailbox. A macro in Support@ is not visible in Billing@. This prevents cross-contamination of tags, assignees, and custom fields that differ per mailbox.
3. **Non-destructive workflow:** Macros should not break or require changes to how agents currently use Hiver. Macros are additive — agents who don't use them are unaffected.
4. **Multiple shared mailboxes:** Most customers have 2–5 mailboxes. Macro lists must be contextual — only show macros for the currently active mailbox.

---

## 5. Scope

### Milestone 1 — Core Macros (This PRD)
- Admin creates/edits/deletes shared macros per mailbox
- Agents create/manage personal macros
- Actions supported: Assign to, Set Status, Add/Remove Tags, Set Custom Fields
- Apply macro from within a Gmail conversation (Hiver sidebar)
- Audit trail in activity log
- Active/Inactive toggle for macros

### Milestone 2 — Power Features
- Canned reply / email template as a macro action
- Bulk apply macro from conversation list view
- Cross-mailbox macro sharing/copying
- Macro usage analytics dashboard
- Team Lead role for macro management

### Milestone 3 — Intelligence
- AI-suggested macros based on conversation content
- Triggered macros (condition-based auto-apply → merges with Automations)
- Macro performance insights (time saved, usage frequency)

---

## 6. Functional Requirements — Milestone 1

### 6.1 Macro Structure

Each macro consists of:

| Field | Description |
|---|---|
| **Name** | Unique within mailbox. E.g., "VIP Escalation" |
| **Mailbox** | Which shared mailbox this belongs to |
| **Visibility** | Shared (all agents) or Personal (creator only) |
| **Status** | Active / Inactive |
| **Actions** | Ordered list of actions (see 6.2) |
| **Created by** | Agent or Admin |
| **Created at / Updated at** | Timestamps |

### 6.2 Supported Actions (v1)

| Action | Values |
|---|---|
| Assign to | Any participant of the mailbox, or "Unassigned" |
| Set Status | Open, Pending, Closed |
| Add Tag | Any tag configured for this mailbox |
| Remove Tag | Any tag configured for this mailbox |
| Set Custom Field | Any custom field + value configured for this mailbox |

**Rules:**
- A macro can have multiple actions (e.g., Assign + Tag + Set Priority)
- Actions execute in order, top to bottom
- If an action references an invalid value (deleted user, removed tag), it is skipped and flagged in the audit log

### 6.3 Admin: Creating a Shared Macro

**Entry point:** Hiver Admin Panel → Shared Inboxes → [Mailbox] → Macros → "+ Add Macro"

**Flow:**
1. Click "+ Add Macro"
2. Enter macro name
3. Add actions (one by one via "+ Add Action" rows)
4. Each action row: [Action Type dropdown] + [Value dropdown]
5. Set visibility: Shared (default for admin)
6. Save → macro becomes Active immediately

**Validation:**
- Name is required and must be unique within the mailbox
- At least one action required
- Assignee must be a current participant of the mailbox

### 6.4 Agent: Creating a Personal Macro

**Entry point (Option A):** Hiver Gmail sidebar → Macros section → "+ New Macro"

**Entry point (Option B - preferred):** After manually applying actions on a conversation → "Save as Macro?" prompt appears

**Flow (Option B - Save as Macro):**
1. Agent manually assigns conversation, adds tag, sets priority
2. Hiver detects 2+ actions performed in quick succession
3. A subtle prompt appears: *"You just performed 3 actions. Save as Macro?"*
4. Agent clicks "Save as Macro" → slide-in panel opens with actions pre-filled
5. Agent names the macro → Save
6. Macro saved as Personal, visible only to this agent

### 6.5 Agent: Applying a Macro

**Entry point:** Hiver sidebar panel within any conversation

**Flow:**
1. Agent opens a conversation in Gmail
2. In the Hiver sidebar, a "⚡ Run Macro" row is visible (below custom fields)
3. Agent clicks → searchable dropdown opens listing available macros
4. Agent types to filter by name, or scrolls
5. Hovering a macro shows a tooltip: list of actions it will perform
6. Agent clicks macro name → actions execute
7. Sidebar fields update instantly (assignee, status, tags, custom fields change in real-time)
8. Toast notification: *"Macro 'VIP Escalation' applied"* + **Undo** button (5-second window)
9. Activity log records: *"Macro 'VIP Escalation' applied by [Agent Name]"*

**Macro list order:**
- Personal macros shown first (with a "Personal" label)
- Shared macros shown below (with a "Shared" label)
- Alphabetical within each group
- Search filters across both groups

### 6.6 Macro Management — Admin View

**Location:** Admin Panel → Shared Inboxes → [Mailbox] → Macros

**List view columns:**
- Name
- Actions (count + preview)
- Visibility (Shared / Personal)
- Created by
- Last updated
- Usage (last 7 days)
- Active/Inactive toggle

**Admin can:**
- Create new shared macros
- Edit any shared macro
- Delete any shared macro (with confirmation)
- Toggle active/inactive (inactive macros are hidden from agents)
- View personal macros created by agents (read-only, cannot edit)

### 6.7 Macro Management — Agent View

**Location:** Hiver sidebar → Macros section → "Manage" link (opens a simple list)

**Agent can:**
- View their personal macros
- Edit personal macros
- Delete personal macros
- View shared macros (read-only)

### 6.8 Conflict Handling

| Scenario | Behavior |
|---|---|
| Macro assigns to agent not in mailbox | Skip action, show warning in toast |
| Macro references deleted tag | Skip action, log warning |
| Macro references deleted custom field | Skip action, log warning |
| Macro sets status that's already set | Apply silently (idempotent) |
| Two macros applied in sequence | Second macro overwrites first |

### 6.9 Audit Trail

Every macro application is recorded in the conversation activity log:

> *"⚡ Macro 'VIP Escalation' applied by Jake Williams — Assigned to: Sarah, Tag added: VIP, Priority set to: Urgent"*

This uses the existing activity log infrastructure — no new system needed.

---

## 7. Non-Functional Requirements

| Requirement | Target |
|---|---|
| Macro apply latency | < 500ms for all field updates to reflect |
| Macro list load time | < 300ms |
| Max macros per mailbox | 100 shared + unlimited personal (soft limit) |
| Max actions per macro | 10 |

---

## 8. Out of Scope (v1)

- Canned reply / email template as a macro action
- Bulk apply from conversation list
- Cross-mailbox macros
- Macro triggered automatically (that's Automations)
- Macro categories/folders
- Macro sharing between agents (personal → shared promotion requires admin)

---

## 9. Success Metrics

### Primary Metrics (30/60/90 day targets)

| Metric | Definition | Target |
|---|---|---|
| **Macro Adoption Rate** | % of active agents who use a macro at least once/week | > 40% by day 60 |
| **Macros Created** | Total shared + personal macros created per mailbox | > 5 per mailbox within 30 days |
| **Macro Apply Rate** | % of conversations where a macro was applied | > 15% of all conversations |

### Secondary Metrics

| Metric | Definition |
|---|---|
| **Time to Triage** | Avg time from conversation open to all fields set — compare macro vs. non-macro conversations |
| **Consistency Score** | Std deviation of field-setting patterns for same conversation types (lower = more consistent) |
| **Undo Rate** | % of macro applications that are undone within 5s — indicates misfire |
| **Personal Macro Creation** | # of personal macros created per agent — indicates agent-level engagement |

### Guardrail Metrics (watch for regression)

| Metric | Threshold |
|---|---|
| Macro apply error rate | < 1% of applications result in skipped actions |
| Support tickets about Macros | < 2% of Macros-using customers raise issues |

---

## 10. UX Summary

### Admin creates macro:
`Admin Panel → Shared Inboxes → [Mailbox] → Macros → + Add Macro`

### Agent applies macro:
`Gmail conversation → Hiver sidebar → ⚡ Run Macro → search → click → done`

### Agent creates personal macro:
`Gmail conversation → perform actions manually → "Save as Macro?" prompt → name it → save`

---

## 11. Open Questions

1. **Macro limits:** Should we cap shared macros per mailbox? What's the UX when the list grows to 50+ macros?
2. **Ordering:** Should admins be able to pin/reorder macros in the picker list?
3. **Permissions:** Should admins be able to restrict which agents can create personal macros?
4. **Overlap with Automations:** How do we communicate the distinction clearly in the UI? Should the Macros page link to Automations with an explanation?
5. **Inactive macros:** If a macro is deactivated mid-use, should in-progress applications complete?

---

## 12. Milestones & Timeline (Indicative)

| Milestone | Features | Estimated Duration |
|---|---|---|
| M1 — Core Macros | Create, apply, manage, audit trail | 6–8 weeks |
| M2 — Power Features | Canned reply, bulk apply, analytics, cross-mailbox | 6 weeks |
| M3 — Intelligence | AI suggestions, triggered macros | 8–10 weeks |
