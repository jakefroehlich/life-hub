# Life Hub

A tiny phone-first task hub. Tap a category tile to get your next task (in order, or picked at random). Tiles fill up as you finish things and show a 🔥 streak when you complete a category several days in a row.

## Editing your tasks

All tasks live in `tasks.json`. On your laptop, open it on GitHub, click the pencil icon, make changes, and commit. The site updates within a minute or two.

Each task looks like this:

```json
{ "id": "p-guitar", "text": "Guitar 15 min", "repeat": "weekdays", "note": "Optional details or a link" }
```

- `repeat`: `"daily"`, `"weekdays"`, `"once"`, or a list of days like `["mon", "wed", "sat"]`
- `from` / `until` (optional): dates like `"2027-01-04"` to limit when a task shows up
- `id`: must be unique. Don't reuse an old id, or the app will think the new task is already done.

Each category has an `order`: `"inOrder"` shows the next task in the list (good for routines), `"random"` picks one for you.

## Editing on your phone

Long-press a tile (or double-click it on a computer) to open the full editor for that category: rename it, change its color and order, edit, reorder, add, or delete tasks. Those edits save on that device. To make them permanent, tap **Download tasks.json** in the editor and replace `tasks.json` here.

## Your progress

Progress is saved in the browser on the device you use (your phone). Use **Back up** now and then to save a copy; **Restore** loads it back.

**Quick add** saves a task on that device only. For anything permanent, add it to `tasks.json`.
