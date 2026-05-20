## 2024-05-20 - Add explicit continuation prompts and format input fields
**Learning:** Terminal applications can feel frozen when waiting for synchronous user input (`getch()`) without an explicit visual prompt. Small formatting details, like adding trailing spaces to input prompts, significantly improve text input readability.
**Action:** When working on CLI apps, always ensure blocking read operations (like `getch()` or `scanf()`) have an explicit user instruction preceding them (e.g., "Press any key to continue..."), and append a space after input label colons to avoid cursor crowding.
