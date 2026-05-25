## 2024-05-18 - C Console Alignment Formatting issues
**Learning:** Tables designed with hardcoded padding like `|     %d      |        %s        |` become completely misaligned when the values being interpolated vary in string length.
**Action:** Always use specific string alignment formatting parameters (like `%-10d` and `%-18s`) to ensure column widths stay fixed regardless of interpolated value lengths, improving the visual UI of console apps.
