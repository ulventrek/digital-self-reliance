# Keeping AI-assisted engineering coherent with Git

*All examples are fictional; adapt the practices to the project's actual risk and workflow.*

AI coding agents can make useful changes quickly. The difficult part is keeping a series of useful changes aligned with the same goal, especially when work spans multiple agents, repositories, and sessions. A successful test suite does not tell you that the agent worked on the right system, solved the right problem, or preserved a working implementation.

One practical approach is to use Git as the durable coordination layer, give different kinds of engineering records distinct responsibilities, and keep the owner in control of consequential changes. This article describes an operational pattern developed through real iterative engineering work; it is not a benchmark, security certification, or claim that one process fits every team.

## 1. Establish what is authoritative

The first question is not “Which model should handle this?” It is “Where does the relevant work belong?”

For a small project, one repository may be sufficient. For a collection of independent devices and projects, assign each meaningful responsibility to an owner repository. The infrastructure overview describes relationships between systems; the device repository owns that device's deployment and recovery; a separately maintained application owns its source, tests, and contracts. Avoid duplicating exact state across several repositories.

For a multi-repository workspace, a compact registry can identify the active implementation and historical predecessors:

| Repository | Role | Authority |
|---|---|---|
| example-app | Application source | Canonical |
| example-host | Deployment and recovery | Canonical |
| old-app-prototype | Earlier preserved experiment | Historical |

A plausible README in the historical repository is not a reason to use it as the current implementation. Check the registry, the remote repository's actual lifecycle, and the intended checkout before writing. A branch or worktree is a working context, not a new product.

## 2. Separate facts, decisions, and unfinished work

A recurring failure mode is allowing chat summaries, reports, and task lists to become competing sources of truth. Instead, make it easy for any new session to locate the authoritative information.

| Record | Purpose |
|---|---|
| README | Stable entry point, purpose, links |
| Current-state document | What has actually been observed or accepted |
| Architecture / decision record | Accepted structure and why it was chosen |
| Remaining-work document | Open tasks, deferred items and blockers |
| Runbook and recovery guide | Normal operation and restoration |
| Session report | Evidence, decisions made in that session, validation, unresolved gaps |
| Git history | Exact changes and provenance |

When a task is done, move the confirmed result into its authoritative document and remove the completed task from the active backlog. Keep the evidence in history. Explicitly mark the difference between implemented, tested, operational, accepted, proposed, and unknown.

A human can still brainstorm freely in chat. The useful outcome is transferred into the proper record instead of making a conversation a permanent dependency.

## 3. Use narrow, owner-controlled agent instructions

A root agent-instruction file can tell an assistant which repository it is in, where to find its procedures, and which actions are outside the task. Read it before making changes. In a shared workspace, use a central policy for genuinely shared practices and repository-specific additions for real local constraints.

Treat changes to the agent's own controlling instructions as a separate review decision. An assistant should be able to suggest a better rule without silently making that rule mandatory.

Keep the policy short enough to be useful. Do not turn every prior incident or implementation detail into a permanent instruction. Exact commands, deployment state, and historical evidence belong in the corresponding operational documents. The owner's current, explicit goal remains the reason for the work.

## 4. Start by protecting the working baseline

Before changing a functioning system:

1. Identify the correct repository, branch, and target.
2. Inspect the applicable instructions and the existing implementation.
3. Check for unrelated worktree changes and concurrent writers.
4. Define the smallest useful change and how to verify it.
5. Choose a review path appropriate to the risk.

For example, suppose a small service works but fails to reconnect after a brief network interruption. The first question is whether the existing reconnect behavior can be corrected. It is not automatically a mandate to build a new service supervisor, replace the protocol, or rewrite the application.

A change in scope is not necessarily bad; it just needs to be explicit. If the smallest reasonable correction proves impossible, describe the alternative, tradeoffs, and expected additional work before proceeding.

## 5. Review scope as well as correctness

Code review answers whether a change is correct. Scope review asks whether the change should exist at all.

For a larger assignment, keep a compact record of the original goal, working baseline, approved changes, non-goals, new dependencies, cumulative source growth, user-visible capability delivered, and remaining effort.

At a meaningful checkpoint, ask a reviewer unfamiliar with the implementation's momentum:

- Are we still solving the actual problem?
- Is the complexity proportionate to the functionality delivered?
- Have optional ideas turned into requirements?
- Is the proposed new component genuinely necessary?
- Can we stop with a smaller, useful outcome?

Example:

> Goal: reconnect the existing service after temporary loss of connectivity.
>
> Delivered: a bounded retry and recovery test.
>
> Scope finding: the new scheduling subsystem is unnecessary; retain the retry correction and defer the rest.

A compact independent review is useful for consequential changes or growing projects, not necessarily every typo. A failing scope review should change the plan even if the code is technically excellent.

## 6. Preserve continuity without forcing a single tool

The next agent does not need to use the previous agent's model, provider, or conversation interface. It needs to know exactly what has been done and what remains open.

For substantive work, keep a short report tied to a Git branch and commit. A useful record contains:

- The requested outcome and the changes actually made.
- Starting and ending revision, affected files, and validation.
- What was observed, what was inferred, and what was not checked.
- Outstanding work and the safe resumption point.

For a simple, routine backlog update, a meaningful commit can constitute the durable record. A separate report is not intrinsically necessary. Reserve longer reports for work where the evidence would otherwise be lost.

On remote systems, a persistent shell or appropriate detached job runner can make long-running work independent of a phone, browser, or laptop connection. Record how to inspect progress, determine completion, and stop a job; a running process is not a completed result.

## 7. Automate objective checks, not judgment

A lightweight reporting-only workspace checker can help identify patterns that are easy to verify mechanically:

- Repository identity and expected branch.
- Required documentation.
- Tracked filenames that match obvious secret or generated-state exclusion patterns.
- Missing internal documentation links.
- Unregistered or duplicate backlogs.
- Historical repository relationships that fail declared lifecycle rules.

These checks identify reviewable findings; they are not a substitute for secrets scanning, live-system testing, source rights review, or owner acceptance. A path-based exclusion checker cannot establish that no secrets exist in arbitrary files. A clean report does not prove semantic correctness. A registry check does not prove that the hosting service's current state matches the registry.

Keep configuration explicit, use synthetic fixtures, and start with a narrow read-only checker. Only add a blocking gate when the team understands its coverage and failure modes.

## 8. Keep public examples separate from private operations

Useful lessons do not require publishing your actual network, client information, credentials, raw logs, private configuration, or conversation history. Prepare standalone examples with fictional repositories, data, and hosts.

Before releasing source code, confirm that you have the rights to distribute it, preserve necessary notices, inspect the intended files and relevant history for secrets and private metadata, and test the smallest reproducible example. Publishing only a reviewed export can reduce accidental exposure relative to changing a private repository's visibility, but does not remove the need for review.

## Putting the pattern into practice

Try one small project before adopting the entire approach. Write a short README, one active backlog, a current-state note and a compact agent entrypoint. Give an assistant a bounded correction, validate the actual behavior, and leave a clear Git record. Start a fresh session and see whether it can resume accurately without the previous conversation.

If that works, add only the cross-repository registry, validators, independent reviews, or persistent execution practices that solve problems you actually encounter.

The point is not to make AI-assisted work more bureaucratic. It is to let the owner and future contributors understand what the system is doing, why changes exist, and how to continue without starting over.
