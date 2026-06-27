## 2026-06-27 - Added Quit Hint to TUI
**Learning:** When adding styled elements (like help text) to a Bubble Tea TUI using Lipgloss, avoid adding vertical padding (e.g., `Padding(1)`) if it risks exceeding the terminal height and causing unintended scrolling or layout shifts. Use text colors or horizontal styling instead.
**Action:** Applied horizontal alignment and a subdued text color using Lipgloss without vertical padding to integrate the keyboard shortcut hint seamlessly into the existing layout without layout shifts.
