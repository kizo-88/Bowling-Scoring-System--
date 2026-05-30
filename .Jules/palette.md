## 2025-02-23 - Terminal Form Feedback

**Learning:** When users submit forms in terminal applications (like adding a player), immediately clearing the screen and returning to the menu creates a jarring, ambiguous experience. Without a pause state, users are left uncertain if their submission succeeded, failed, or was silently ignored.

**Action:** Always provide explicit success/error feedback ("Player added successfully!") followed by a pause (`getch()`) and buffer clear when submitting forms in terminal apps, allowing the user to digest the confirmation before clearing the screen (`system("cls")`).