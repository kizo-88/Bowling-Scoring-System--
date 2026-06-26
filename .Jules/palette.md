## 2024-05-18 - Prevent Silent Successes in CLI
**Learning:** Users can be confused when an action succeeds but the screen clears immediately without confirmation, leading them to think the application has failed or ignored their input. A silent success is bad UX in CLI apps.
**Action:** Always provide an explicit confirmation message (e.g., "Player successfully added!") and a pause (e.g., waiting for ENTER) before continuing back to the menu.
