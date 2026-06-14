## 2024-06-14 - TUI Explicit Exit Hints
**Learning:** Users can feel trapped in full-screen terminal user interfaces if keyboard shortcuts for quitting are not explicitly visible. Additionally, combining styles in `lipgloss` requires using layout functions like `lipgloss.JoinVertical` instead of string concatenation to prevent styles from unintentionally overlapping.
**Action:** Always add visible, styled keyboard shortcut hints (like 'Press q or ctrl+c to quit') to interactive TUI components and use `lipgloss.JoinVertical` or similar layout functions to combine them with the main view.
