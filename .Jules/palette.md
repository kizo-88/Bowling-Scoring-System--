## 2024-05-17 - Add feedback to terminal forms
**Learning:** In CLI apps, state-changing actions (like form submissions) should provide explicit success feedback and a pause (e.g. 'press any key'). Otherwise, when the terminal clears and returns to the menu, users may be confused about whether the action succeeded.
**Action:** Always add success messages and a blocking key prompt before exiting a terminal form flow.
