## 2024-03-24 - Avoid Silent Successes in CLI Applications
**Learning:** Operations like adding a user in a terminal application must not return to menus or clear the screen immediately. Silent successes cause confusion as the user does not know if their action was successfully completed.
**Action:** Always provide explicit success confirmation messages followed by a prompt to continue (e.g., "PRESS ENTER TO CONTINUE") before clearing the screen or returning to a menu.
