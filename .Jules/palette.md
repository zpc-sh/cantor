## 2024-05-16 - Visible Exit Hints in Full-Screen TUIs
**Learning:** In full-screen TUI applications (like those built with Bubbletea using `tea.WithAltScreen()`), users can easily feel trapped if they don't know the specific keybinding to exit. Standard terminal shortcuts don't always apply, making visible, explicit exit instructions a critical accessibility and usability feature.
**Action:** Always include a clearly visible, albeit subtly styled, hint for the exit command (e.g., 'Press q or ctrl+c to quit') in full-screen terminal interfaces to provide an immediate escape hatch.
