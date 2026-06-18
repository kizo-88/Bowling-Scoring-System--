## 2024-05-23 - Avoid Silent Successes in CLI
**Learning:** In CLI applications, silent successes (e.g., immediately clearing the screen after an operation like adding a player completes) create a poor user experience. Users cannot confirm if their action was successful, or what happened.
**Action:** Always provide an explicit success confirmation message followed by a pause (e.g., waiting for user input) before returning to menus or clearing the screen.
