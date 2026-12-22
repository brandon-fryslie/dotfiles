---
name: gh-address-comments
description: Help address review/issue comments on the open GitHub PR for the current branch using gh CLI; verify gh auth first and prompt the user to authenticate if not logged in.
metadata:
  short-description: Address comments in a GitHub PR review
---

# PR Comment Handler

Guide to find the open PR for the current branch and address its comments with gh CLI. Run all `gh` commands with elevated network access.

Prereq: ensure `gh` is authenticated (for example, run `gh auth login` once), then run `gh auth status` with escalated permissions (include workflow/repo scopes) so `gh` commands succeed. If sandboxing blocks `gh auth status`, rerun it with `sandbox_permissions=require_escalated`.

## 1) Inspect comments needing attention
- Run scripts/fetch_comments.py which will print out all the comments and review threads on the PR

## 2) Judge and address the feedback
- Separate the problem from the proposed fix. Fix concrete bugs in scope even if the fix adds code. On passes 1–2, weigh other improvements against their cost. From pass 3, bug fixes only. Honor the user's explicit choices.
- Summarize the numbered threads and ask which ones to address when the user hasn't already given that direction.
- Group selected fixes and verify affected behavior. `NO MAJOR FINDINGS` or no accepted majors ends review of this work, even after edits or handoff. Otherwise re-review only substantial fixes to accepted majors that need independent verification.

Notes:
- If gh hits auth/rate issues mid-run, prompt the user to re-authenticate with `gh auth login`, then retry.
