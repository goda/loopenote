# LoopNote — Data Model

## Entity Relationship Summary

```
User
  └── Workspaces (Phase 2)
        └── Folders (nested, unlimited depth)
              └── Notes
                    ├── Tags (parsed from body)
                    ├── NoteLinks (from [[]] syntax)
                    ├── NoteVersions (history)
                    ├── Attachments
                    └── Shares → User | PublicLink
```

---

## Drizzle Schema (SQLite / Postgres compatible)

```typescript
// db/schema.ts

import { sqliteTable, text, integer, index } from 'drizzle-orm/sqlite-core';

// ─── Users ──────────────────────────────────────────────────────────────────
export const users = sqliteTable('users', {
  id:        text('id').primaryKey(),          // UUID
  email:     text('email').notNull().unique(),
  name:      text('name'),
  avatarUrl: text('avatar_url'),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
  updatedAt: integer('updated_at', { mode: 'timestamp' }).notNull(),
});

// ─── Folders ─────────────────────────────────────────────────────────────────
export const folders = sqliteTable('folders', {
  id:        text('id').primaryKey(),
  userId:    text('user_id').notNull().references(() => users.id),
  parentId:  text('parent_id'),                // null = root folder
  name:      text('name').notNull(),
  sortOrder: integer('sort_order').default(0),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
  updatedAt: integer('updated_at', { mode: 'timestamp' }).notNull(),
}, (t) => ({
  userIdx: index('folders_user_idx').on(t.userId),
}));

// ─── Notes ───────────────────────────────────────────────────────────────────
export const notes = sqliteTable('notes', {
  id:         text('id').primaryKey(),
  userId:     text('user_id').notNull().references(() => users.id),
  folderId:   text('folder_id').references(() => folders.id),
  title:      text('title').notNull().default('Untitled'),
  body:       text('body').notNull().default(''),   // Markdown source
  status:     text('status', { enum: ['active', 'archived'] }).default('active'),
  pinned:     integer('pinned', { mode: 'boolean' }).default(false),
  template:   text('template'),                     // template id if created from one
  createdAt:  integer('created_at', { mode: 'timestamp' }).notNull(),
  updatedAt:  integer('updated_at', { mode: 'timestamp' }).notNull(),
}, (t) => ({
  userIdx:   index('notes_user_idx').on(t.userId),
  folderIdx: index('notes_folder_idx').on(t.folderId),
  statusIdx: index('notes_status_idx').on(t.status),
}));

// ─── Tags ────────────────────────────────────────────────────────────────────
export const tags = sqliteTable('tags', {
  id:        text('id').primaryKey(),
  userId:    text('user_id').notNull().references(() => users.id),
  name:      text('name').notNull(),              // normalized lowercase
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
}, (t) => ({
  userTagIdx: index('tags_user_name_idx').on(t.userId, t.name),
}));

export const noteTags = sqliteTable('note_tags', {
  noteId: text('note_id').notNull().references(() => notes.id),
  tagId:  text('tag_id').notNull().references(() => tags.id),
}, (t) => ({
  pk: index('note_tags_pk').on(t.noteId, t.tagId),
}));

// ─── Note Links (Backlinks Index) ────────────────────────────────────────────
export const noteLinks = sqliteTable('note_links', {
  id:           text('id').primaryKey(),
  sourceNoteId: text('source_note_id').notNull().references(() => notes.id),
  targetNoteId: text('target_note_id').references(() => notes.id),   // null if unresolved
  targetTitle:  text('target_title').notNull(),   // raw [[text]] from Markdown
  createdAt:    integer('created_at', { mode: 'timestamp' }).notNull(),
}, (t) => ({
  sourceIdx: index('note_links_source_idx').on(t.sourceNoteId),
  targetIdx: index('note_links_target_idx').on(t.targetNoteId),
}));

// ─── Note Versions ───────────────────────────────────────────────────────────
export const noteVersions = sqliteTable('note_versions', {
  id:        text('id').primaryKey(),
  noteId:    text('note_id').notNull().references(() => notes.id),
  userId:    text('user_id').notNull().references(() => users.id),
  body:      text('body').notNull(),    // full Markdown snapshot
  title:     text('title').notNull(),
  savedAt:   integer('saved_at', { mode: 'timestamp' }).notNull(),
}, (t) => ({
  noteIdx: index('note_versions_note_idx').on(t.noteId),
}));

// ─── Attachments ─────────────────────────────────────────────────────────────
export const attachments = sqliteTable('attachments', {
  id:        text('id').primaryKey(),
  noteId:    text('note_id').notNull().references(() => notes.id),
  filename:  text('filename').notNull(),
  mimeType:  text('mime_type').notNull(),
  storageUrl:text('storage_url').notNull(),   // local path MVP, S3 URL Phase 2
  sizeBytes: integer('size_bytes'),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
});

// ─── Shares ──────────────────────────────────────────────────────────────────
export const shares = sqliteTable('shares', {
  id:           text('id').primaryKey(),
  noteId:       text('note_id').notNull().references(() => notes.id),
  ownerId:      text('owner_id').notNull().references(() => users.id),
  sharedWithId: text('shared_with_id').references(() => users.id),  // null = public link
  publicToken:  text('public_token').unique(),  // UUID token for public link
  permission:   text('permission', { enum: ['read', 'edit'] }).default('read'),
  expiresAt:    integer('expires_at', { mode: 'timestamp' }),        // null = no expiry
  createdAt:    integer('created_at', { mode: 'timestamp' }).notNull(),
}, (t) => ({
  noteIdx: index('shares_note_idx').on(t.noteId),
}));

// ─── Templates ───────────────────────────────────────────────────────────────
export const templates = sqliteTable('templates', {
  id:        text('id').primaryKey(),
  userId:    text('user_id').references(() => users.id),  // null = system template
  name:      text('name').notNull(),
  body:      text('body').notNull(),   // Markdown with {{placeholders}}
  icon:      text('icon'),
  isSystem:  integer('is_system', { mode: 'boolean' }).default(false),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
});
```

---

## Key Design Decisions

1. **Notes store Markdown as TEXT.** No JSON blocks, no proprietary blob format. The body is always valid Markdown.
2. **Tags are derived, not declared.** Tags are parsed from `#tag` patterns in the body and written to the `tags` + `note_tags` tables on save. Users don't manage tags independently; they emerge from writing.
3. **NoteLinks table is the backlink index.** Every save triggers a re-parse of `[[links]]` and an upsert to `note_links`. This makes backlink queries O(1).
4. **Shares use a dual model.** A share row with `shared_with_id` is a user invite; a row with `public_token` is a public link. Both coexist on the same note.
5. **Versions are full snapshots.** Diffs are complex to maintain. Full Markdown snapshots are cheap to store and trivial to restore.
6. **Postgres migration path.** Drizzle's `migrate` function and schema files are dialect-agnostic. The only change needed is the connection driver.
