---
description: Run ocr review over a commit range
argument-hint: "[branch-or-commit]"
---
Run an `ocr review` using these rules.

If an argument was provided and it is a commit SHA (hex string), run exactly:
`ocr review --commit <sha>`

Otherwise:
- Base branch is `upstream/main` if no argument was given, else the provided branch name.
- Find the merge base: `git merge-base <base> HEAD`
- Run: `ocr review --from <merge-base-sha> --to HEAD`

State which command you ran, then summarize the review output.
