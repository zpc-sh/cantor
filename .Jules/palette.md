## 2024-05-14 - TUI Keyboard Shortcut Hints
**Learning:** Interactive terminal applications (TUIs) must provide explicit keyboard navigation and exit hints. Without clear visual indicators like 'Press q to quit', users often feel trapped because standard terminal escape sequences might not work in alternate screen buffers.
**Action:** Always include a persistent, low-contrast footer hint with essential keyboard shortcuts in all TUI views, combining it securely with `lipgloss.JoinVertical` to prevent style bleed.
