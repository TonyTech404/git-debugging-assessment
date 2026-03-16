# Task 1: History Inspection Findings

## Issue 1: Mixed Unrelated Changes
- **Commit:** `2ee27fa` — "quick fix"
- **Problem:** This single commit contains three unrelated changes:
  1. Added Features section to README.md
  2. Created a new config.txt file
  3. Updated notes.txt with project status
- **Impact:** Makes it difficult to understand, review, or revert individual changes

## Issue 2: Incorrect Content Introduced
- **Commit:** `4a0530f` — "refactor: Update todo list with progress"
- **Problem:** Added the line "This line should not be here - it was added by mistake." to todo.txt
- **Impact:** Corrupts the todo list with erroneous content

## Issue 3: Leaked Sensitive Information
- **Commit:** `f6cd227` — "feat: Add configuration file"
- **Problem:** Hardcoded API key (`API_KEY=REDACTED_API_KEY`) in secrets.txt
- **Impact:** Exposes sensitive credentials in version control history
