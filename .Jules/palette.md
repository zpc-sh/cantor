## 2025-02-23 - Prevent UI Overlap in Bubble Tea
**Learning:** Standard string concatenation with Lipgloss styles can cause visual artifacts and style leakage. Adding vertical padding can also cause terminal height overflow.
**Action:** Use `lipgloss.JoinVertical(lipgloss.Center, ...)` instead of concatenation, and restrict padding to horizontal (`Padding(0, 1)`) to avoid exceeding terminal heights.
