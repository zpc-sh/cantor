## 2024-05-24 - Missing TUI exit instructions
**Learning:** Users of the Go-based TUI can feel trapped if explicit keyboard shortcut hints for exiting the application are omitted. Without visual indicators like "Press q or ctrl+c to quit", standard terminal conventions might not be obvious to all users.
**Action:** Always include styled, visible keyboard shortcut hints (e.g., using `charmbracelet/lipgloss`) for interactive components and global actions like quitting.
