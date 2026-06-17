## 2024-06-17 - Avoid Silent Successes in CLI Interactions
**Learning:** Silent success after an interaction (e.g., adding an item and immediately clearing the screen to return to a menu) causes user confusion. Users are left wondering if their action was actually processed.
**Action:** Always provide an explicit success confirmation message followed by a pause (e.g., "PRESS ANY KEY TO CONTINUE") before returning to menus or clearing the screen in CLI applications.
