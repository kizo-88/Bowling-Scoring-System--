## 2024-05-24 - CLI Silent Success
**Learning:** Adding items in interactive CLI applications silently (and immediately clearing the screen) leads to a disorienting user experience, as the user is unsure if the action succeeded.
**Action:** Always provide explicit success confirmation messages followed by a pause (e.g., `PRESS ANY KEY TO CONTINUE...`) before returning to menus or clearing the screen, allowing users to register the outcome.
