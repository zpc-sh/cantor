## 2025-03-12 - Lipgloss Styling Constraints
**Learning:** When combining strings with different visual styles in the Go TUI using charmbracelet/lipgloss, standard string concatenation causes styles to unintentionally overlap or override.
**Action:** Always render strings with distinct styles separately and combine them using layout functions like `lipgloss.JoinVertical` to preserve their intended styling.
