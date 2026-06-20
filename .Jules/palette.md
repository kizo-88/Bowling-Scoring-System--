## 2024-10-27 - Explicit Feedback for Destructive/State-Changing Operations
**Learning:** CLI applications should not have silent successes. When a user completes a state-changing operation (like adding a player), immediately clearing the screen without explicit feedback leaves the user unsure if the operation succeeded.
**Action:** Always provide explicit success confirmation messages followed by a pause prompt (e.g., "PRESS ENTER TO CONTINUE") before returning to menus or clearing the screen.
