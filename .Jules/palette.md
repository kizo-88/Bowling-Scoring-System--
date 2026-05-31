## 2024-05-18 - Destructive Action Confirmation in CLI
**Learning:** The legacy CLI tool lacked safeguards for destructive changes, leading to poor user experience if an entry was accidentally deleted without confirmation. Adding simple yes/no prompts greatly improves interaction safety and aligns with modern UX standards even in terminal applications.
**Action:** Always include confirmation dialogs before executing destructive actions, such as `delete_player`, in terminal interfaces.
