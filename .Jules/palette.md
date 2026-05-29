## 2024-05-29 - Cantor TUI Navigation Constraints
**Learning:** Terminal User Interfaces built with bubbletea lack inherent visual cues for keyboard-driven navigation, which can leave users feeling trapped if exit/quit commands aren't explicitly visible on the main view.
**Action:** Always render explicit keyboard shortcut hints ('Press q or ctrl+c to quit') in the main TUI loop, applying subtle styling via lipgloss to keep them secondary but legible.
