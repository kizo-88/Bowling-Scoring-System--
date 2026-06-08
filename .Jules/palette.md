## 2024-05-18 - Missing User Feedback on Blocking Inputs
**Learning:** Terminal applications using blocking calls like `getch()` for pauses can appear to have frozen if there is no explicit visual prompt indicating that the system is waiting for user interaction.
**Action:** Always provide explicit instructions (e.g., `PRESS ANY KEY TO CONTINUE...`) before any blocking input calls intended to pause the program's execution, preventing users from assuming the application has hung.
