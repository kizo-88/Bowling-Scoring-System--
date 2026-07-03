## 2024-10-24 - Prevent Silent Success in CLI Form

**Learning:** Terminal CLI apps suffer from silent successes just as much as web applications. Immediately clearing the screen after completing an operation (like adding a player) leaves the user confused about whether their action was successful.

**Action:** Always provide explicit success confirmation messages followed by a pause before returning to menus or clearing the screen in interactive CLI applications. Use a portable `getchar()` loop to consume any leftover newlines from previous inputs.
