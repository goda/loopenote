# LoopNote — API Reference (MVP)

Base URL: `/api/v1`

All authenticated routes require `Authorization: Bearer <jwt>` header.

---

## Authentication

| Method | Path | Description |
|---|---|---|
| POST | `/auth/magic-link` | Send magic link to email |
| GET | `/auth/verify?token=` | Verify magic link, return JWT |
| POST | `/auth/logout` | Invalidate session |
| GET | `/auth/me` | Get current user |

---

## Notes

| Method | Path | Description |
|---|---|---|
| GET | `/notes` | List notes (filter: folder, tag, status, pinned) |
| POST | `/notes` | Create note |
| GET | `/notes/:id` | Get note with tags, backlinks, shares |
| PATCH | `/notes/:id` | Update note (body, title, folderId, pinned, status) |
| DELETE | `/notes/:id` | Delete note permanently |
| POST | `/notes/:id/archive` | Archive note |
| POST | `/notes/:id/restore` | Restore archived note |
| GET | `/notes/:id/versions` | List version history |
| GET | `/notes/:id/versions/:versionId` | Get specific version body |
| POST | `/notes/:id/versions/:versionId/restore` | Restore to version |
| GET | `/notes/:id/backlinks` | Get notes that link to this note |

### Note Body

```json
// POST /notes
{
  "title": "Q3 Planning — 1:1 with Alex",
  "body": "# Q3 Planning — 1:1 with Alex\n\n#1on1 #q3\n\n## Agenda\n...",
  "folderId": "folder_abc123",
  "templateId": null
}

// Response
{
  "id": "note_xyz789",
  "title": "Q3 Planning — 1:1 with Alex",
  "body": "...",
  "folderId": "folder_abc123",
  "status": "active",
  "pinned": false,
  "tags": ["1on1", "q3"],
  "createdAt": "2026-05-20T21:00:00Z",
  "updatedAt": "2026-05-20T21:00:00Z"
}
```

---

## Folders

| Method | Path | Description |
|---|---|---|
| GET | `/folders` | Get full folder tree |
| POST | `/folders` | Create folder |
| PATCH | `/folders/:id` | Rename / move folder |
| DELETE | `/folders/:id` | Delete folder (must be empty or cascade) |

---

## Tags

| Method | Path | Description |
|---|---|---|
| GET | `/tags` | List all tags with note count |
| GET | `/tags/:name/notes` | Get notes with a specific tag |
| PATCH | `/tags/:id` | Rename tag (updates all notes) |
| DELETE | `/tags/:id` | Delete tag index (does not edit note bodies) |

---

## Search

| Method | Path | Description |
|---|---|---|
| GET | `/search?q=&folder=&tag=&from=&to=` | Full-text search with filters |

---

## Sharing

| Method | Path | Description |
|---|---|---|
| POST | `/notes/:id/shares` | Share with user email or create public link |
| GET | `/notes/:id/shares` | List shares for a note |
| DELETE | `/shares/:shareId` | Revoke a share |
| GET | `/shared/:token` | Public endpoint — get shared note by token (no auth) |

---

## Templates

| Method | Path | Description |
|---|---|---|
| GET | `/templates` | List system + user templates |
| POST | `/templates` | Create custom template |
| DELETE | `/templates/:id` | Delete custom template |

---

## Import / Export

| Method | Path | Description |
|---|---|---|
| POST | `/import/markdown` | Upload single .md file |
| POST | `/import/zip` | Upload .zip of .md files |
| GET | `/export/note/:id` | Download note as .md |
| GET | `/export/all` | Download all notes as .zip |
