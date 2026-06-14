## 2024-05-14 - Explicit Success Confirmation in CLI
**Learning:** Silent successes in CLI applications (e.g. exiting immediately after data entry and then clearing the screen via a menu loop) leave the user unsure if the action was successfully completed.
**Action:** When implementing actions in a CLI, avoid silent successes by always providing explicit success confirmation messages followed by a pause (e.g. 'PRESS ANY KEY TO CONTINUE') before returning to menus or clearing the screen.
