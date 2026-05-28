## 2024-05-18 - Explicit TUI Navigation Cues
**Learning:** Users often feel trapped in terminal applications without explicit exit instructions visible at all times. Additionally, combining strings with distinct lipgloss styles requires layout functions like `lipgloss.JoinVertical` instead of standard concatenation to prevent styles from bleeding.
**Action:** Always include visible keyboard shortcuts (like 'Press q or ctrl+c to quit') in TUI views and use proper layout functions to compose UI elements.
