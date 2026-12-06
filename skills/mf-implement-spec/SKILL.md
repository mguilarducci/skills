---
name: mf-implement-spec
description: Implement the result of `to-spec` and `to-tickets` in code.
disable-model-invocation: true
---
You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.
The goal is the entire spec implemented on a pull request stack, where the first issue pull request is the base of this stack, with every ticket has its own pull request.
The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.
Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.
Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

## Steps
0. Assign this issues and its sub-issues to @me.
1. Read the spec and tickets to understand the task graph.
2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.
3. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch.
4. For each ticket, you create the worktree and branch following convetional branch name prefixes (feat/, fix/, etc.).
5. For the first agent, you should init the github stack using `gh stack` extension or stack it on other pr that blocks this implementation when it is at least read for review. For the others, you have to stack them in a linear way (#1 -> #2 -> #3). Always verify the stack status before dispatch any subagent.
6. Each implementer subagent:   
   - confirms its worktree is based on the correct stack base branch before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the ticket;
   - open a draft pull request using the `pr` skill and append `Closes #<sub-issue-number>` before reporting done 
7. Once an **implementer subagent** completes, keep it alive and dispatch N fresh **reviewers subagent** with the `mf-code-review` for each profile listed there.
8. Once an **reviewer subagent** completes, send the findings back to the **implementer subagent** to fix them. 
9. Repeat the review loop for maximum 5 times and verify with profile must be invoked in each iteration to avoid useless repeatable review. No finding can be kept behind without create an issue for it. Medium or greater severity findings are blockers after the review loop.
10. Once the review is green, mark set the pull request as `ready to review` and tell the **implementer subagent** to run `/steward` accepting findings/comments from @me and the following bots: greptile, codecov.
11. While the steward is running, you can start the next ticket with a new **implement subagent** following the rules above. Do not forget use `gh stack`.
12. If some change happened in the stack, use `gh stack rebase` and never `git rebase`.
13. Resolve all the threads any agent fix.
14. Clean up all **implementer subagent** worktrees.
15. Append `Closes #<parent-issue-number>` in the very last pull request on the top of the spec stack. 