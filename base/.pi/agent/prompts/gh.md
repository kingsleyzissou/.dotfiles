---
description: Pull all review comments from a GitHub PR
argument-hint: "<PR-number>"
---
Fetch all review comments from PR $1 and present them as a structured summary.

Use these commands:
- `gh pr view $1 --comments` for the PR description and general comment thread
- `gh api "repos/$(gh repo view --json nameWithOwner -q .nameWithOwner)/pulls/$1/comments"` for inline review comments on code

Group the inline comments by file, and for each include: author, location (path + line), and the comment text. Then list the general discussion comments with author and text. Finish with a short summary of the main themes across all reviews.
