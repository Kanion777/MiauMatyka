# New exercise announcements

As of 0.12.1, the app automatically detects new lesson IDs in the chapter catalog. The original math lessons (IDs 0–5, revision 1) are baseline content; the first announcement is History (6–10). For additional exercise sets inside an existing lesson, set or increment that lesson's `exerciseRevision` (default 1). Do not change revisions for technical fixes or wording corrections.

Keep stable lesson IDs, chapter IDs and exerciseRevision values identical in index.html and en.html. Never reuse IDs. Both languages share the same acknowledgment key per Firebase UID in localStorage. Start and Skip acknowledge the displayed new content; closing the app without choosing does not. When multiple chapters have unseen content, Skip advances to the next chapter and Start leaves other chapters for the next launch. The announcement runs after account progress is loaded and after the first-run walkthrough. No Firestore rule changes or extra database writes are required.

The preference is per account on each device, not synced across devices. Clearing browser data resets it. Future catalog changes must be tested in both languages.
