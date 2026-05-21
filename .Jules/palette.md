## 2025-05-21 - [Keyboard Navigation Hints in TUI]
**Learning:** TUI users often feel trapped when there's no visible exit command, and standard string concatenation with lipgloss styles can cause unintentional style overlapping in the terminal display.
**Action:** Always render distinct text elements (like main content and keyboard hints) with separate lipgloss styles and combine them using layout functions like `lipgloss.JoinVertical` to maintain clean separation and visibility of exit shortcuts.
