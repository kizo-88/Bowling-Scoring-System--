## 2024-05-24 - Avoiding Silent Successes in CLI Interfaces
**Learning:** Actions like adding a player that clear the screen and immediately return to a menu leave the user unsure if their action succeeded. Silent successes break the flow.
**Action:** Always provide explicit success confirmation messages followed by a pause (e.g., `PRESS ENTER TO CONTINUE`) before returning to menus or clearing the screen, using standard POSIX-compliant method for pausing.
