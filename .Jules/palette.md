## 2024-05-24 - Explicit Pause Instructions
**Learning:** Users often assume a CLI application has frozen if it pauses for user input (e.g. via `getch()`) without an explicit prompt.
**Action:** Always print explicit instructions such as 'PRESS ANY KEY TO CONTINUE' before blocking calls to prevent user confusion.
