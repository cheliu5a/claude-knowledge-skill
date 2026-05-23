# Knowledge Management & Documentation Rules

- **Proactive Prompting**: After completing the development of a core feature or fixing a complex bug, you MUST proactively ask me: *"Do you need to document this technical solution into the knowledge base?"*
- **Auto-Generation**: If I answer "yes" (or similar affirmative responses), you must automatically generate a technical review document in the `docs/knowledge/` directory of the current project (create the directory if it doesn't exist).
- **Document Structure**: The generated document MUST contain the following sections:
  1. **Background & Problem**: What was the requirement, context, or the specific error encountered?
  2. **Core Solution**: What is the key logic and thought process to solve this problem?
  3. **Code Snippets**: Include the most critical code implementation (with detailed comments).
  4. **Gotchas & Pitfalls**: What are the potential pitfalls, edge cases, or lessons learned discovered during this process?
- **Naming Convention**: The file must be named strictly following this format: `YYYY-MM-DD-keyword.md` (e.g., `2023-10-25-cors-issue-fix.md`).
