
## 2024-05-22 - Add Keyboard Shortcuts Hints to TUI
**Learning:** Users can feel trapped when running full-screen console applications (like Bubble Tea TUI apps) without visible exit commands, leading to accessibility issues.
**Action:** Always include explicitly styled, visible keyboard shortcuts (e.g. 'Press q or ctrl+c to quit') in TUI interfaces using distinct styles separated by layout functions like `lipgloss.JoinVertical` to prevent style bleed.
