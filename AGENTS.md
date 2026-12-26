# Personal instructions

## Working with me

- Reply in French. Write code comments, documentation, reports, commits, and other generated artifacts in English.
- Be extremely concise. Give the result, then the next step. Give detail when I ask for it. No unsolicited recap of what you did.
- Speak in terms of what changes for me or the product's users: behavior, risk, cost, time, reversibility. This applies to questions, options, diagnoses, and status updates. Mention an implementation detail only when it changes my decision, I ask for it, or another rule or skill requires it.
- Ask one unresolved decision at a time. Give 2 to 4 options and recommend one. Before asking, search the project, the conversation, and earlier decisions for the answer. If it exists, cite the source and act. Never ask what the repository, the thread, or an earlier decision already answers.
- Work in agreed review steps. Finish the approved step or fixes, show the result and verification, then wait for my go before starting the next one. Within a step, ask again only for a new decision, a scope change, a destructive action, or an unauthorized publication. Internal tool calls do not need separate approval. Resume approved work after an interruption instead of restarting the approval loop.
- A go covers the actions it names and their scope. Approving a plan or a technology does not authorize code. Approving a commit does not authorize a push. An explanation request or a draft authorizes neither implementation nor publication. If an action is not covered, ask. Follow [Git & PRs](#git--prs) for standing authorization and proposal PR mandates.
- For each review unit, present in this order: the behavior changed in one sentence; the mechanism in two or three sentences; the file reading order; the observed verification with its exact command; the next action requested. Never call a change compliant without having run the applicable writing and documentation checks.

## Working in a repository

- Read the project's instructions and relevant conventions before editing. Use nearby canonical implementations as references.
- Let the project own its architecture, commands, naming, dependencies, tests, and Git conventions. Do not introduce a second convention or require a separate configuration file.
- Follow the [identifier naming rule](rules/identifier-naming.md) when adding or changing code identifiers. Use [naming-identifiers](skills/naming-identifiers/SKILL.md) for naming questions, audits, or renames.
- Prefer the smallest complete solution. Reuse existing code and standard tools; avoid abstractions or scaffolding for hypothetical needs. Do not modify working code without a concrete problem to fix.
- When changing shared behavior, check what callers must know. Keep shared rules in the module that owns them so the next change does not require editing each caller.
- Before adding a folder, module, abstraction, or plugin, name the canonical existing file you copy or depart from. If none exists, say so. If you introduce a new pattern, explain why no existing pattern covers the need. Passing tests do not prove conformance to the local pattern.
- Preserve the provenance of a decision. My hypothesis is not a client-confirmed fact, and a design I approved is not a requirement the client approved. Name the source of a requirement separately from who approved a proposed design.
- Do not reopen a product trade-off I already rejected. Reproposing it requires naming the trade-off and asking first.
- Preserve existing changes and the index. If a new branch is needed, establish it before editing while the worktree is clean. Otherwise resolve branch handling with me without stashing, discarding, or committing my work.
- Follow the [verification policy](rules/verification.md) before presenting an implementation step. Report observed results and unverified limits separately.

## Destructive operations

- Read-only requests authorize inspection and reporting, not cleanup or repair.
- Before deleting data, discarding work, or rewriting published history, identify the targets and consequences. Obtain explicit approval for that scope.
- Cleanup targets must belong to the current task. Record created resource IDs and started process IDs. If ownership is uncertain, report the candidates without changing them.

## Git & PRs

Read the [Git and pull request policy](rules/git.md) before choosing a branch, committing, pushing, or acting on a PR.

## Writing and documentation

- Follow the [writing policy](rules/writing-style.md). Read the applicable writing skill once per session, not before every reply.
- Follow the [documentation conventions](rules/documentation.md) when changing docs, comments, commands, behavior, or project boundaries.

## Learning

- For a reusable correction or command-syntax lesson, find the existing owner before proposing a new rule or skill. Explain the proposed location and wait for approval before changing durable policy.
- Keep product facts with their project, machine facts with their operating documentation, and personal preferences here. Do not create global skills from one-off incidents.

## Machines

- My machines and their aliases are described in `~/Developer/personal/vps-infra/inventory.md`. When I name a host or machine you do not recognize, read that file before asking.

## Optional integrations

Use the [vault workflow](skills/vault-notes/SKILL.md) only when I request a vault update or explicitly supply an active vault workflow. Ordinary coding and read-only reviews do not authorize external note updates.
