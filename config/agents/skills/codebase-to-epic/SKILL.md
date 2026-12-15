---
name: codebase-to-epic
description: Decide which improvements to a codebase deserve to come next, then turn the strongest coherent group into one ranked epic. Use for product and API prioritization grounded in real consumer workflows, especially when examples reveal hidden implementation knowledge. Can also give a recommendation before filing.
---

# Decide what deserves the next epic

**What should someone who understands the domain be able to do without learning how we implemented it?** Start with the work that person came to do. Put their shortest honest example on the page. Use it to choose the work. A well-written ticket can still cost weeks spent improving the wrong thing.

## Establish the priorities

Find the actual deliverable, its consumers and the user's criteria, including deliberate limits. Read the repository's guidance, public entry points, examples, tests and real call sites. State what success looks like from outside the implementation. Use the user's priorities to resolve tradeoffs. In their absence, use this order of judgment.

1. **Can people trust the result?** Give weight to plausible but wrong results, hidden failure, partial success, stale data presented as current, and surprise effects on other users. Distinguish an actual failure from a hypothetical production concern.
2. **Can an ordinary consumer do the common job directly?** Favor removing knowledge a caller shouldn't need. Look for identifiers that require translation, magic strings, manual quoting or decoding, ambiguous names, settings that must agree, setup steps that must happen in a secret order, and cleanup that depends on knowing internals.
3. **Do the pieces work together?** Follow a result into the next operation. Can it be used directly, including after a rename, reconnect or failure where relevant? Can a one-time operation and its continuous counterpart share the same concepts? Favor a small capability that makes several existing ones more useful.
4. **What becomes easier to change?** Ask how many callers would need to change together if a rule changed tomorrow. Prefer giving one owner a real responsibility. Count the concepts, dependencies, ongoing state, compatibility obligations and external effects each proposal adds.

For a library, the public contract is the deliverable. The example is a consumer and a test of that contract. **Would this work still be worth doing if the example disappeared tomorrow?** Keep display choices, application policy and specialized infrastructure with the application. Change an example only as much as needed to demonstrate a better public path or retire the workaround it replaces. A shorter demo is useful evidence when another consumer can now skip the same work. Moving the whole demo into the library can shrink it while making the product worse.

## Investigate and compare

Trace a representative task from a consumer's first call to its observable result and release of resources. Record the current calling sequence, where it forces a workaround, and a path, test or small reproducible observation that supports the diagnosis. Use an isolated experiment for a consequential uncertainty. Separate what you saw from what you infer.

Show the same task after the proposed improvement. Label proposed interfaces as proposals. Read the call aloud. If a user needs the implementation explained to distinguish two parameters, name the choices they actually make. If the caller still knows which two settings must agree, renaming them did little. If fewer calls hide a new background process or change someone else's state, include that cost.

For the strongest opportunities compare **who benefits, how often, what burden disappears, what else it enables and what it costs to keep**. Use the same test for the user's suggested feature and your own ideas. Consider deletion, existing capabilities, a smaller part of the proposal, and doing nothing. Group symptoms that one change could resolve. For the closest call, briefly explain how you weighed severity, likely frequency, and what callers would no longer need to know.

For example, a request to refresh every data source automatically may expose a more basic problem. A disconnected source still displays its last reading as current. Showing when the reading became stale helps manual and automatic users and requires no polling service. If unattended collection is the actual requirement, check whether freshness alone would leave the job undone. The priority follows the use case.

**Why this next, ahead of the strongest alternative?** Before drafting tickets, give a short ranked comparison. For each serious candidate name the change in the consumer's work, the evidence, the downside, and why it belongs now or later. Draw a boundary around the smallest group that completes a useful workflow. If the group only hangs together because all the ideas touch the same module, narrow it. Identify what evidence would change the ranking. Revisit a deferred proposal on its merits after earlier work lands. A place on an earlier list gives it no claim on the next epic.

## Turn the decision into one executable epic

If the user asks for advice or a comparison, give the ranked recommendation and stop before writing to a tracker. When asked to create the epic, proceed using the requested scope, order, count and exclusions. If a material choice would change the product's behavior and the evidence cannot decide it, bring the alternatives and your recommendation to the user. Make routine decisions yourself.

- **Parent.** Name the user outcome. Record the audience, current obstacle, priorities in order and why they won, boundaries, and one end-to-end scenario that proves the combined result. Include enough of the reasoning to decide a later review dispute without this conversation.
- **Children.** Give each a distinct observable result, concrete evidence and repository-relative pointers, the earlier capability it builds on, constraints to preserve, acceptance criteria and a practical verification method. Integrate tests and documentation with the behavior. Leave design choices open unless the evidence or user settled them.
- **Order.** Distinguish importance from implementation order. Put prerequisites first and explain what each unlocks. Prefer a useful working result at each step. Use blocking dependencies only for real prerequisites. Keep deferred ideas out of the tracker unless explicitly requested.

Read the drafts as if the conversation were gone. “Improve the API as discussed” fails. “A caller can pass the selected record directly to export, including ID zero, and a missing record leaves the destination unchanged” can be verified. Check that the children together deliver the parent's example. If no worthwhile gap survives investigation, explain why and leave the tracker alone.

## Save and check

Use the project's configured tracker in the intended repository. Create one parent, capture its ID, then append the children in order. Rank the new epic first when defining the next work unless directed otherwise. Preserve unrelated order. After any interrupted write, inspect what actually saved before retrying.

For Lit, consult installed command help. Use `lit new --type epic --topic <area> --title "<outcome>" --description-file - --top` for a top-ranked parent. Supply the body on standard input. Repeat `lit new --parent <id> --lane <shared-lane> --topic <area> --type <type> --title "<result>" --description-file -` for serial children. Verify using `lit ls --type epic`, `lit children <id>` and `lit show <id>`. Sync when configured and authorized. Use equivalent operations for another tracker. Without a tracker, deliver a Markdown epic with numbered tickets. If a requested write failed, distinguish saved records from drafts.

**Finish with the decision.** Lead with the recommended outcome, the evidence that settled its priority, and what can wait. Give the verified epic ID or draft location and ordered child titles and IDs. Leave code untouched and tickets unstarted.
