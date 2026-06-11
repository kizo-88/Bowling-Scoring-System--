## 2024-05-24 - Add Explicit Input Prompts Before getch()
**Learning:** Users often perceive CLI applications as "frozen" when paused with blocking calls like `getch()` without an explicit prompt.
**Action:** Always print explicit instructions such as '\nPRESS ANY KEY TO CONTINUE...' before pausing for user input.
