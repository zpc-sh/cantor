## 2024-05-24 - TUI User Entrapment
**Learning:** Terminal applications that take over the alternate screen buffer without visible exit commands cause panic and frustration, especially when standard shortcuts aren't explicitly communicated.
**Action:** Always ensure interactive components have explicit keyboard shortcut hints (like 'Press q or ctrl+c to quit') visible to the user to prevent them from feeling trapped. Style these hints using `charmbracelet/lipgloss`.
