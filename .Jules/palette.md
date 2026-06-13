## 2024-05-18 - TUI Keyboard Shortcut Hints
**Learning:** TUI users often feel trapped when interactive components lack explicit keyboard shortcut hints. Furthermore, when combining styled elements in `lipgloss` (Go), standard string concatenation causes styles to bleed or overlap unintentionally.
**Action:** Always provide explicit exit/action hints (e.g., 'Press q or ctrl+c to quit') in TUIs. Combine distinct styled strings using layout functions like `lipgloss.JoinVertical(lipgloss.Center, ...)` rather than standard string concatenation.
