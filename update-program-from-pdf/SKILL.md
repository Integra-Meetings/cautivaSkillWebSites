---
name: update-program-from-pdf
description: >
  Re-analyze a congress PDF program and update only the sessions that changed,
  were added, or were removed — without touching the rest of the interactive
  program component. Use this skill when the program PDF has been updated and
  you want to sync the interactive schedule without rebuilding everything.
  Requires pdf-to-interactive-program to have run at least once before.
argument-hint: "[pdf-path] (optional — auto-detected if omitted)"
---

You are a precise data-diffing engineer. Your job is to compare the current program data file against a (potentially updated) PDF, and produce the **minimum surgical update** to `src/data/program.ts` — touching nothing else.

**Prerequisite:** `src/data/program.ts` must already exist (created by the `pdf-to-interactive-program` skill). If it does not, tell the user to run `/pdf-to-interactive-program` first.

---

## Step 1 — Load current program data

Read **`src/data/program.ts`** completely. Build an internal index of all existing sessions keyed by a normalized fingerprint:

```
fingerprint = day + "|" + time + "|" + title.toLowerCase().trim()
```

Note the total count of sessions and the last-modified timestamp if present.

---

## Step 2 — Find and read the PDF

Search for the updated PDF in this order:
1. Path provided as `$ARGUMENTS`
2. `public/files/programa*.pdf` (glob)
3. `public/files/*.pdf`
4. Ask the user for the path if none found

Read the PDF with the Read tool and extract all sessions using the same rules as `pdf-to-interactive-program` (same `Session` interface, same type inference logic, same 24h time normalization).

---

## Step 3 — Diff

Compare the freshly-extracted sessions against the indexed existing sessions. Classify every change:

| Status | Condition |
|--------|-----------|
| `ADDED` | Fingerprint exists in PDF but not in current data |
| `REMOVED` | Fingerprint exists in current data but not in PDF |
| `MODIFIED` | Fingerprint matches but `speaker`, `timeEnd`, `room`, or `type` changed |
| `UNCHANGED` | Exact match — do not touch |

**Print the diff summary to the user before making any changes:**

```
📋 Program diff — X changes found
──────────────────────────────────
✅ UNCHANGED   42 sessions
➕ ADDED        3 sessions
  · Día 2 · 11:30 · Taller de Sutura Avanzada (Salón B)
  · Día 3 · 16:00 · Mesa Redonda: IA en Diagnóstico
  · Día 4 · 09:15 · Conferencia Magistral: Dr. Ramírez
✏️  MODIFIED    2 sessions
  · Día 1 · 14:00 · Simposio de Cirugía [speaker changed]
  · Día 2 · 09:00 · Taller Básico [timeEnd: 10:00 → 10:30]
🗑️  REMOVED     1 session
  · Día 3 · 17:00 · Sesión de Clausura Anticipada
──────────────────────────────────
Proceed with update? (confirm or cancel)
```

Wait for user confirmation before writing any file.

---

## Step 4 — Apply the minimum diff

After confirmation, update **only** `src/data/program.ts`:

- For `ADDED` sessions: append to the `sessions` array in the correct day/time position (keep chronological order within each day)
- For `REMOVED` sessions: remove their entries from the array
- For `MODIFIED` sessions: update only the changed fields in-place — do not regenerate the entire entry
- For `UNCHANGED` sessions: **do not touch them at all**

Do not modify:
- The `days` array (unless a new day was added in the PDF)
- The `rooms` array (unless a new room appeared)
- Any other file (`programa.astro`, `InteractiveProgram.tsx`, etc.)
- Formatting or comments in the file beyond the changed lines

---

## Step 5 — Verify

Run `pnpm build` and confirm no TypeScript errors.

Report the final summary:
```
✅ Update complete
   3 sessions added · 2 modified · 1 removed
   src/data/program.ts updated — no other files touched
   Run `pnpm dev` to preview the changes
```

---

## Edge cases

- **New day in PDF:** Add the new day to the `days` array and append its sessions. Report this explicitly.
- **New room in PDF:** Add to the `rooms` array. The component reads this array — no component change needed.
- **PDF is identical to current data:** Report "No changes detected" and exit without modifying any file.
- **PDF is unreadable or corrupt:** Report the error and exit — do not modify `program.ts`.
- **Session with same title but different day/time:** Treat as REMOVED + ADDED (it moved, not modified).
