## 2024-03-20 - Adding help text in Bubble Tea
**Learning:** Adding vertical padding (like `Padding(1)`) to styled help text in a Bubble Tea terminal UI can cause unintended scrolling or layout shifts if it exceeds the terminal height.
**Action:** Avoid vertical padding for help text. Use `lipgloss.JoinVertical` to combine strings with distinct styles instead of standard string concatenation to prevent styles from unintentionally overlapping.
