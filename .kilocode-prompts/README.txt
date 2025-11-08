# Kilo Code Auto-Prompt Folder

This folder is used by Kilo Code's idle detection feature.

How it works:
1. When Kilo Code becomes idle after completing a task
2. All .txt files in this folder are automatically read
3. Their contents are combined and sent to the AI as a new task

To use this feature:
- Create .txt files in this folder with your task descriptions
- Enable idle detection in VSCode settings (search for "kilo-code idle")
- When Kilo Code becomes idle, your tasks will be automatically processed

Example: Create a file named "review-code.txt" with content like:
"Review the authentication module for security issues"

For more information, see: IDLE_DETECTION_FEATURES.md in the project root.
