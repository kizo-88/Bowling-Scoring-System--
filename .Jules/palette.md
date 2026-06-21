## 2024-05-24 - CLI Silent Success & Ambiguous Pauses
**Learning:** In CLI applications, clearing the screen immediately after an action succeeds (e.g., adding a player) leaves users confused about whether the action actually worked. Furthermore, `getch()` pauses without a prompt make the CLI appear frozen.
**Action:** Always provide explicit success messages (e.g., "Player successfully added!") and a `PRESS ANY KEY TO CONTINUE` prompt before clearing the screen or returning to a menu.
