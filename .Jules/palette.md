
## 2024-05-18 - Blocking Pauses in CLI
**Learning:** When pausing a CLI application for user input (e.g., using blocking calls like `getch()`), missing explicit instructions can cause users to assume the application has frozen or crashed.
**Action:** Always print explicit instructions such as 'PRESS ANY KEY TO CONTINUE' right before a blocking pause to prevent user confusion.
