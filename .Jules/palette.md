## 2024-05-18 - Added keyboard shortcut hints to Cantor TUI
**Learning:** For Bubble Tea/lipgloss terminal UIs without an obvious close button, users can easily feel trapped if interactive elements don't provide explicit keyboard shortcut hints.
**Action:** Always ensure interactive TUI components include visible instructions (like "Press q or ctrl+c to quit") using an unobtrusive style, joining styles securely with `lipgloss.JoinVertical` to prevent terminal layout shifts or overlapping text styles.
