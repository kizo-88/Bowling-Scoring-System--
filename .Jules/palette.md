## 2024-05-15 - Missing CLI Success Feedback
**Learning:** CLI applications with menus often suffer from "silent success" where an action completes and immediately drops the user back to the menu by clearing the screen. This makes users wonder if their action actually worked.
**Action:** Always provide explicit success confirmation messages followed by a pause (e.g., "PRESS ANY KEY TO CONTINUE") before returning to menus or clearing the screen in interactive CLI applications.
