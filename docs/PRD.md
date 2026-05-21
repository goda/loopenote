# LoopNote — Product Requirements Document (PRD)

**Version:** 0.1.0-MVP  
**Author:** Goce Jankuloski  
**Status:** Draft  
**Last Updated:** 2026-05-20  

---

## 1. Problem Statement

Managers and supervisors need to capture and organize a continuous stream of work: meeting notes, 1:1 conversations, project decisions, SOPs, and follow-ups. Today's tools fail them in at least one critical way:

- **OneNote** is powerful but bloated, slow, and stores content in a proprietary format.
- **Loop** excels at real-time sharing but lacks personal organization and offline resilience.
- **Notion** is flexible but overwhelming — setup cost is high and writing is sluggish.
- **Obsidian** has excellent linking but was designed for solo use, not work teams.

**LoopNote's answer:** Markdown as the canonical source of truth, a calm and snappy UX, and just enough structure (folders, links, tags, sharing) to serve real work without overwhelming it.

---

## 2. Target User

**Primary persona: The Working Supervisor**

- Manages 3–10 direct reports
- Has 5–15 recurring meetings per week
- Needs reliable search over historical notes
- Wants to share specific notes with teammates or reports
- Prefers keyboard-driven workflows
- Expects web-app quality: no installs, accessible on any device

---

## 3. Product Principles

1. **Markdown is the source of truth.** The note body is always stored as Markdown. The app renders it; it never owns it.
2. **Hierarchy + Network.** Folders give mental models; links and tags give discovery. Both coexist.
3. **Private by default, shareable by choice.** Notes are private unless explicitly shared.
4. **Speed is a feature.** Note open, search, and navigation must feel instant.
5. **No lock-in.** Export any note or all notes as `.md` files at any time.
6. **Ship MVP, extend thoughtfully.** Do less. Do it well. Add collaboration and AI in phase 2.

---

## 4. User Stories

### Core Capture
- As a supervisor, I want to create a new note in 1 keypress so I can start writing immediately.
- As a supervisor, I want to write in Markdown so my notes stay portable and formatted.
- As a supervisor, I want to add `#tags` inline so I can categorize notes without switching context.

### Organization
- As a user, I want to organize notes in folders and nested subfolders to mirror my team/project structure.
- As a user, I want to pin important notes so they're always at the top.
- As a user, I want to archive notes I no longer need without deleting them.

### Linking & Discovery
- As a user, I want to link notes together using `[[Note Title]]` syntax so I can build connected context.
- As a user, I want to see which notes reference the current note (backlinks) so I can trace threads.
- As a user, I want to search by keyword, tag, or folder to find any note in under 1 second.

### Sharing
- As a supervisor, I want to share a note with a colleague by email invite so they can read it.
- As a supervisor, I want to share a note via a secure link so external stakeholders can view it.
- As a supervisor, I want to grant edit permission on a note to allow collaborative editing.

### Work Workflows
- As a supervisor, I want to use pre-built templates (meeting note, 1:1, SOP, project note) to start structured notes faster.
- As a user, I want to see version history of a note so I can review what changed.
- As a user, I want to export my notes as Markdown files so I'm never locked in.

---

## 5. Functional Requirements

### 5.1 Notes
- [ ] Create, read, update, delete, archive, restore notes
- [ ] Markdown body as canonical storage format
- [ ] Title extracted from first `# Heading` in content or set manually
- [ ] Created at / updated at timestamps, auto-managed
- [ ] Pinned / favorited flag
- [ ] Status: `active`, `archived`
- [ ] Attachments: images (inline in Markdown), files (linked)
- [ ] Version history with diff preview

### 5.2 Folders
- [ ] Create, rename, delete, nest folders
- [ ] Notes belong to exactly one folder (or root)
- [ ] Move notes between folders
- [ ] Folder hierarchy in left sidebar (expandable tree)

### 5.3 Tags
- [ ] Inline `#tag` parsing from Markdown body
- [ ] Tags indexed on save
- [ ] Tag browser panel / sidebar
- [ ] Filter notes by one or more tags
- [ ] Tag management (rename, merge, delete)

### 5.4 Links & Backlinks
- [ ] `[[Note Title]]` syntax creates a note link
- [ ] Autocomplete for `[[` trigger showing matching notes
- [ ] Link resolves to the referenced note
- [ ] Backlinks panel showing all notes that reference this note
- [ ] Unlinked mention detection (future)

### 5.5 Search
- [ ] Full-text search across title and body
- [ ] Filter by folder, tag, date range, author
- [ ] Results highlight matching terms
- [ ] Keyboard shortcut to open search (`Cmd/Ctrl+K`)

### 5.6 Sharing & Permissions
- [ ] Notes are private by default
- [ ] Share with user by email (read or edit)
- [ ] Share via secure public link (read-only)
- [ ] Revoke share
- [ ] Shared notes visible in a "Shared with me" view

### 5.7 Templates
- [ ] Meeting Note template
- [ ] 1:1 Note template
- [ ] SOP template
- [ ] Project Note template
- [ ] Decision Log template
- [ ] Custom template creation

### 5.8 Import / Export
- [ ] Import single `.md` file
- [ ] Import `.zip` of Markdown files (preserves folder names)
- [ ] Export single note as `.md`
- [ ] Export all notes as `.zip`

### 5.9 Authentication
- [ ] Magic link email login
- [ ] Microsoft SSO (priority for work use)
- [ ] JWT session management

---

## 6. Non-Functional Requirements

| Requirement | Target |
|---|---|
| Note open latency | < 100ms |
| Search response | < 300ms for ≤ 5,000 notes |
| Time to first note (new user) | < 30 seconds |
| Mobile responsive | Yes (375px+) |
| Keyboard-first | Full keyboard nav and shortcuts |
| Accessibility | WCAG AA |
| Export portability | 100% Markdown, no proprietary format |
| Offline (Phase 2) | Service worker + local cache |
| Uptime (Phase 2) | 99.5% |

---

## 7. Out of Scope (MVP)

- Real-time collaborative editing (cursors, presence)
- Block-level drag-and-drop like Notion/Loop
- AI summarization or action-item extraction
- Mobile native apps
- Calendar integration
- Graph view of note relationships
- Offline-first sync
