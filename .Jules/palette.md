## 2024-05-24 - TUI Keyboard Shortcut Hints
**Learning:** Users can feel trapped in terminal interfaces without explicit exit instructions. When adding help text in Go Bubbletea, combining styled blocks requires `lipgloss.JoinVertical` instead of string concatenation to avoid style bleed, and vertical padding should be avoided to prevent terminal height overflow.
**Action:** Added explicit 'Press q or ctrl+c to quit' help text to the main view, using `lipgloss.JoinVertical` and horizontal-only padding (`Padding(0, 1)`).
