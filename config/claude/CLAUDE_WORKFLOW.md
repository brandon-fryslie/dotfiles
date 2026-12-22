## Git workflow, for ticketed code changes

This road is for ticketed work that changes code. Changes that are only docs, or only agent guidance (CLAUDE.md, skills, prompts, agent definitions), don't take it.

1. **Start.** `git fetch origin`, then work in a worktree cut from `origin/master`, never on master. Lanes and claims follow `lit quickstart`.
   - Woke holding a message in a bottle? Start no new work. Go to the worktree and step it names, and `git pull --rebase` there first.
2. **Work.** Commit the finished work as its own commit and leave the tree clean.
3. **Push** to a branch and open a PR.
4. **Bottle.** `/memento:message-in-a-bottle`, naming the branch, the PR, and `resume at step 5`. A review run in the context that wrote the code reads its own intent instead of the diff. Rest; the road goes on tomorrow.
5. **Review.** Check prior results before invoking `/laws:law-review <pr> <n>`. Count passes from 1 across sessions. `NO MAJOR FINDINGS` or no accepted majors ends review of this work, even after edits or handoff. Otherwise re-review only substantial fixes to accepted majors that need independent verification. Fix concrete bugs in scope even if the fix adds code. On passes 1–2, weigh other improvements against their cost. From pass 3, bug fixes only. Batch and test accepted fixes. Record the outcome on the PR and ticket.
6. **Arrive.** Merge, close the ticket, and keep the worktree, since your lit claim is tied to it. Then send a bottle with `/next`.
