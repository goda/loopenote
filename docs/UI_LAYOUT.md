# LoopNote — UI Layout

## Three-Panel Layout (Desktop)

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Header: Logo · Search (Cmd+K) · New Note (+) · User menu                │
├──────────────┬──────────────────────────────────┬───────────────────────┤
│              │                                  │                       │
│  Left Panel  │       Center: Editor / View      │    Right Panel        │
│  (240px)     │       (flexible, max 800px)      │    (280px, toggle)    │
│              │                                  │                       │
│  ─ Pinned    │  [ Note title (h1) ]             │  Backlinks            │
│  ─ All Notes │                                  │  ──────────────       │
│              │  [ TipTap Markdown editor ]      │  Referenced by:       │
│  ─ Folders   │                                  │  · Meeting 2026-05    │
│    ▼ Work    │  Slash command: /                │  · Q3 Project         │
│      ▼ 1:1s  │  Autocomplete: [[               │                       │
│      ▼ SOPs  │  Tag highlight: #tag            │  Tags                 │
│    ► Personal│                                  │  ──────────────       │
│              │                                  │  #1on1  #q3           │
│  ─ Tags      │                                  │  #sop  #decision      │
│    #1on1     │                                  │                       │
│    #q3       │                                  │  Sharing              │
│    #sop      │                                  │  ──────────────       │
│              │                                  │  🔒 Private           │
│  ─ Shared    │                                  │  Share with...        │
│  ─ Archive   │                                  │  Get link             │
│              │                                  │                       │
│  ─ Templates │                                  │  Info                 │
│              │                                  │  ──────────────       │
│              │                                  │  Created: May 20      │
│              │                                  │  Updated: just now    │
│              │                                  │  Versions (3)         │
└──────────────┴──────────────────────────────────┴───────────────────────┘
```

---

## Key UX Patterns

### Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Cmd/Ctrl + K` | Open search |
| `Cmd/Ctrl + N` | New note |
| `Cmd/Ctrl + P` | Open note switcher (recent notes) |
| `Cmd/Ctrl + \` | Toggle left sidebar |
| `Cmd/Ctrl + .` | Toggle right panel |
| `Cmd/Ctrl + S` | Manual save (auto-save also active) |
| `Cmd/Ctrl + E` | Toggle edit / preview mode |
| `/` | Open slash command menu in editor |
| `[[` | Trigger note link autocomplete |

### Editor Modes

- **Edit mode (default):** WYSIWYG Markdown via TipTap. Bold, italic, headings, lists, code blocks, tables all rendered inline.
- **Preview mode:** Read-only rendered Markdown with syntax highlighting for code.
- **Zen mode (Phase 2):** Fullscreen, no panels, focused writing.

### Mobile Layout (375px+)

- Left panel hidden by default; toggle via hamburger.
- Right panel hidden; access via "Info" icon button in top bar.
- Editor full-width.
- Floating action button for New Note.

---

## Design Principles

- **Neutral and calm.** Dark mode default. No gratuitous color. Accent used sparingly for CTAs and active states only.
- **Snappy.** No loading spinners for already-cached notes. Optimistic UI updates on save.
- **Keyboard-first.** Every action reachable without a mouse.
- **Information hierarchy.** Title dominant, tags and metadata subordinate. The note is the UI, not the chrome.
