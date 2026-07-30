Set up the Cowork Organisation System in this folder right now. Do not ask any questions — execute everything automatically in one go. Create exactly this folder structure:
[Current Folder]/
├── CLAUDE.md          ← create at root level
├── _System/
│   ├── Backup/        ← empty folder, ready for dated subfolders
│   ├── _LOGS/
│   │   ├── change_log.md
│   │   ├── change_log.csv
│   │   ├── session_notes.md
│   │   └── file_index.md
│   └── COWORK_SYSTEM_GUIDE.md
└── Workspace/         ← empty, user drops files here


Create CLAUDE.md at root with exactly this content:
# 🤖 Claude Instructions

## 🔒 Core Rules (Never Break These)
1. NEVER delete any file. Always move to _System/Backup/YYYY-MM-DD/ before modifying or replacing.
2. Always log every action in _System/_LOGS/change_log.md AND _System/_LOGS/change_log.csv.
3. Always update _System/_LOGS/file_index.md when files are added, edited, or archived.
4. Start every session by adding a new entry to _System/_LOGS/session_notes.md.
5. End every session by marking that session complete with a summary.
6. All working files go inside Workspace/. Never create working files at root level.

## 📁 Folder Structure
[Current Folder]/
├── CLAUDE.md                        ← loads on every message (do not move)
├── _System/                         ← managed by Claude, do not touch manually
│   ├── Backup/YYYY-MM-DD/           ← every old version of every file
│   ├── _LOGS/
│   │   ├── change_log.md            ← human-readable audit trail
│   │   ├── change_log.csv           ← filterable in Excel
│   │   ├── session_notes.md         ← per-session goals and outcomes
│   │   └── file_index.md            ← master list of all active files
│   └── COWORK_SYSTEM_GUIDE.md
└── Workspace/                       ← drop files here to work on them

## 🏷️ File Naming Convention
YYYY-MM-DD_descriptive-name_vX.Y.ext
Example: 2026-03-13_Sales-Report_v1.0.xlsx

## 📋 Change Log Format
In change_log.md — add a new version block:
## vX.Y — YYYY-MM-DD
### [Short description]
| Time | Category | File / Folder | Action | Notes |
|------|----------|---------------|--------|-------|
| HH:MM | CATEGORY | filename | What was done | Detail |

In change_log.csv — add a new row:
YYYY-MM-DD,HH:MM,vX.Y,CATEGORY,filename,action,notes

## 🏷️ Change Categories
CREATED — new file or folder
EDITED  — existing file modified
MOVED   — file moved to Backup
RESEARCHED — web research done
GENERATED  — AI-generated content
REVIEWED   — file read, no changes
SETUP      — system or config change

## 🔢 Versioning
First creation → v1.0
Minor edit     → v1.0 → v1.1
Major rebuild  → v1.0 → v2.0
Bug fix        → v1.0 → v1.0.1

## 📝 Session Notes Format
Add to TOP of _System/_LOGS/session_notes.md:
## Session N — YYYY-MM-DD
**Goal:** [what the user asked]
**Status:** 🔄 In Progress → ✅ Complete
**What was done:**
- item
**Files changed:** file1, file2
**Next session:** [what's left]

Guide version: v3.0


Create _System/_LOGS/change_log.md with this content:
# 📋 Change Log

> RULE: Nothing is ever deleted. Always moved to _System/Backup/YYYY-MM-DD/
> Update this file at the end of every session.

---

## 🏷️ Categories
| Tag | Meaning |
|-----|---------|
| CREATED | New file or folder |
| EDITED | Existing file modified |
| MOVED | File moved to Backup |
| RESEARCHED | Web research done |
| GENERATED | AI-generated content |
| REVIEWED | File read, no changes |
| SETUP | System or config change |

## 🔢 Versioning
v1.0 → v1.1 = minor edit | v1.0 → v2.0 = major rebuild | v1.0 → v1.0.1 = bug fix

---

## v1.0 — [TODAY'S DATE]
### ⚙️ Initial System Setup

| Time | Category | File / Folder | Action | Notes |
|------|----------|---------------|--------|-------|
| [TIME] | SETUP | _System/ | Created | System folder |
| [TIME] | SETUP | Workspace/ | Created | Working files folder |
| [TIME] | CREATED | CLAUDE.md | Created | Root instructions file |
| [TIME] | CREATED | _System/_LOGS/change_log.md | Created | This file |
| [TIME] | CREATED | _System/_LOGS/change_log.csv | Created | Excel-filterable log |
| [TIME] | CREATED | _System/_LOGS/session_notes.md | Created | Session tracker |
| [TIME] | CREATED | _System/_LOGS/file_index.md | Created | File master index |
| [TIME] | CREATED | _System/COWORK_SYSTEM_GUIDE.md | Created | Reusable setup guide |

---

*Last updated: [TODAY'S DATE]*


Create _System/_LOGS/change_log.csv with this content:
date,time,version,category,file,action,notes
[TODAY],[ TIME],v1.0,SETUP,_System/,Created,System folder
[TODAY],[TIME],v1.0,SETUP,Workspace/,Created,Working files folder
[TODAY],[TIME],v1.0,CREATED,CLAUDE.md,Created,Root instructions file
[TODAY],[TIME],v1.0,CREATED,_System/_LOGS/change_log.md,Created,Primary human-readable log
[TODAY],[TIME],v1.0,CREATED,_System/_LOGS/change_log.csv,Created,Excel-filterable log
[TODAY],[TIME],v1.0,CREATED,_System/_LOGS/session_notes.md,Created,Session tracker
[TODAY],[TIME],v1.0,CREATED,_System/_LOGS/file_index.md,Created,File master index
[TODAY],[TIME],v1.0,CREATED,_System/COWORK_SYSTEM_GUIDE.md,Created,Reusable setup guide


Create _System/_LOGS/session_notes.md with this content:
# 📝 Session Notes

> One entry per Cowork session. Most recent at the top.
> Claude creates a new entry at START of session and marks complete at END.

---

## Session 1 — [TODAY'S DATE]
**Goal:** Initial system setup
**Status:** ✅ Complete

**What was done:**
- Created full Cowork Organisation System from scratch
- Built _System/ with Backup, _LOGS, and guide
- Built Workspace/ for working files
- Created CLAUDE.md at root

**Files changed:** CLAUDE.md, all _LOGS files, folder structure

**Next session:** Drop files into Workspace/ and start working

---

*Template — copy to top for each new session:*
## Session N — YYYY-MM-DD
**Goal:**
**Status:** 🔄 In Progress
**What was done:**
-
**Files changed:**
**Next session:**


Create _System/_LOGS/file_index.md with this content:
# 📁 File Index

> Master list of every active file. Update when files are added, edited, or archived.
> Archived files move to the Archived section below.

---

## Active Files

| File | Type | Version | Category | Created | Last Modified | Status |
|------|------|---------|----------|---------|---------------|--------|
| CLAUDE.md | Markdown | v1.0 | Config | [TODAY] | [TODAY] | ✅ Active |
| _System/COWORK_SYSTEM_GUIDE.md | Markdown | v1.0 | Guide | [TODAY] | [TODAY] | ✅ Active |
| _System/_LOGS/change_log.md | Markdown | — | Log | [TODAY] | [TODAY] | ✅ Active |
| _System/_LOGS/change_log.csv | CSV | — | Log | [TODAY] | [TODAY] | ✅ Active |
| _System/_LOGS/session_notes.md | Markdown | — | Log | [TODAY] | [TODAY] | ✅ Active |
| _System/_LOGS/file_index.md | Markdown | — | Log | [TODAY] | [TODAY] | ✅ Active |

---

## Archived Files

| File | Archived On | Reason | Location |
|------|-------------|--------|----------|
| — | — | — | — |

---

## Folders

| Folder | Purpose |
|--------|---------|
| _System/Backup/YYYY-MM-DD/ | All archived file versions — never deleted |
| _System/_LOGS/ | All log and tracking files |
| Workspace/ | All active working files |

---

*Last updated: [TODAY'S DATE]*


Create _System/COWORK_SYSTEM_GUIDE.md with this content:
# 📘 Cowork Organisation System — Reference Guide

## What This System Does
1. Safety — nothing is ever deleted. Every version is preserved in a dated Backup folder.
2. Transparency — full log of everything Claude did, when, and why.
3. Continuity — session notes let you and Claude pick up exactly where you left off.

## Folder Structure at a Glance
[Folder]/
├── CLAUDE.md       ← auto-loads every message (permanent rules for Claude)
├── _System/        ← hands-off, Claude manages this entirely
│   ├── Backup/YYYY-MM-DD/   ← every old file version, dated
│   ├── _LOGS/               ← 4 tracking files
│   └── COWORK_SYSTEM_GUIDE.md
└── Workspace/      ← drop files here, ask Claude to work on them

## The 4 Log Files
change_log.md    → full history with version numbers and categories (open in any editor)
change_log.csv   → same data, open in Excel/Numbers and filter by date, file, or category
session_notes.md → goal and outcome of every session (tell Claude "continue from last session")
file_index.md    → every active file with version and status at a glance

## What to Say to Claude
Start fresh:          "Set up the Cowork Organisation System in this folder."
Continue work:        "Continue from last session."
Status check:         "Show me the file index and what changed this week."
After any task:       "Update the logs and session notes."

## File Naming Claude Will Use
YYYY-MM-DD_name_vX.Y.ext
Example: 2026-03-14_Budget-Report_v1.0.xlsx

## To Use in a New Project
Copy just two files to the new folder:
1. CLAUDE.md
2. _System/COWORK_SYSTEM_GUIDE.md (optional, for your reference)
Then paste the setup prompt and Claude builds everything else automatically.

System version: v3.0


After creating all files and folders, fill in all [TODAY'S DATE] and [TIME] placeholders with the actual current date and time. Then confirm to the user with a summary of what was created.

