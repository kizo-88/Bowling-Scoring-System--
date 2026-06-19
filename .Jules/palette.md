## 2024-06-25 - Avoid Silent Success in CLI Menu Actions
**Learning:** Immediate screen clears after processing an action (like adding a user or item) rob the user of context, leaving them uncertain if the action succeeded.
**Action:** Always provide an explicit success message followed by a prompt requiring a keypress before clearing the screen and returning to a menu.
