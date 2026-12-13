# Git and pull request policy

## Classify the change

Classify the actual changes before each Git step. If more than one row applies, use the highest impact. If the impact is unclear, use the high-impact row. Authorization does not lower the impact.

| Impact | Changes | Git authorization |
| --- | --- | --- |
| Low | Documentation, typo fixes, and chores that change no product behavior and do not meet a higher-impact row. | For authorized work, create a task branch, commit only the task's changes, push the branch, and open a proposal PR without asking. |
| Medium | Product or behavior changes, including user-facing changes, that do not meet the high-impact row. | Follow an explicit proposal PR mandate for the agreed scope. Without that mandate, use the high-impact approval steps. |
| High | Changes to authorization policy, CI or deployment configuration, credentials, authentication or data access, architecture or schema, or changes that directly affect `main` or production. | Show the diff and verification before requesting commit approval. Get separate approval for the commit, the push, and PR creation. Commit on the current branch unless I authorize another branch. |

## Follow the proposal PR mandate

- For medium-impact work, a request to implement an agreed scope and open a PR authorizes the task branch, commits, push, and proposal PR. A request for full autonomy also counts if it explicitly includes publication. Plan approval alone grants no Git authorization.
- After opening a PR under that mandate, fix only CI failures introduced by the change and push the fixes. Stop when all required CI checks pass on the latest PR commit.
- If a CI failure is unrelated to the change, stop and ask. Also stop and ask if the fix would expand the scope, raise the impact, change a required check, or require a product decision.
- I review each proposal PR and decide whether to merge it. Never merge it or enable auto-merge.

## Apply Git safeguards and project conventions

- Always get separate explicit approval before you force-push, rewrite history, drop uncommitted work, or push directly to `main`. Apply the [destructive operations rules](../AGENTS.md#destructive-operations).
- Before each commit and publication step, pass every check required at that step. Checks that run only after publication must pass on the latest PR commit before merge. Follow the [verification policy](verification.md).
- Follow the project's branch naming convention. If none exists, use `<commit-type>/<topic>` for low-impact work or a proposal PR mandate. Otherwise, ask for the format.
- Do not add co-author or AI-attribution footers. Follow the project's commit convention and PR template.
