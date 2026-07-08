## 2024-05-19 - Explicit Success/Recovery Prompts for Terminal Interfaces
**Learning:** Terminal CLI users are easily confused by silent screen clears (`system("cls")`) immediately following successful actions or invalid menu inputs, leaving them unaware of whether the action succeeded or failed.
**Action:** Always follow success states and error states with an explicit message (e.g., `Player successfully added!`) and an explicit prompt (`PRESS ANY KEY TO CONTINUE`) pausing execution before clearing the screen.
