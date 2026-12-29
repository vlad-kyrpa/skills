---
name: architecture-brainstorm
description: Brainstorm and agree on the architecture of a change before implementing it, then write the result to ./plan.md. Use this skill before any fix, feature or refactor that touches several layers, modules or services, and for new projects, data models, integrations and migrations. Use it when the user asks "how should I design this?", "X or Y?", "what's the best approach?", "let's plan this" or "brainstorm", and also when they ask directly for a change that spans several layers without mentioning design. Focused on TypeScript projects. Skip it for changes contained in one place and for work whose design is already agreed.
---

# Architecture brainstorm

Settle the constraints and decisions before writing code. A decision counts only when a real alternative was rejected for a stated reason.

Don't write implementation code while this skill is active. Short type or schema sketches are fine. The only file to create is `./plan.md`.

## Workflow

1. **Check the code.** Do this before asking or proposing anything.
2. **Ask about requirements and constraints**, one question at a time.
3. **Confirm the framing**: goal, constraints, non-goals. Wait for corrections.
4. **Compare options** neutrally, without recommending one. Wait for the user's decision.
5. **Stress test** the chosen option. If it fails, go back to step 4.
6. **Write `./plan.md`** and ask the user to review it. Start implementing only when they say so.

## Check the code

- Trace the current flow through every layer the change touches: entry point, validation, domain logic, storage, external calls, UI.
- Find existing patterns, helpers and types that solve a similar problem.
- Read `package.json`, `tsconfig.json`, schemas, migrations and project docs for constraints already in place.
- Find the callers and consumers that the change could break.

In a new project, read whatever exists and move on to the questions.

## Ask questions

- Ask one question at a time, and let each answer shape the next. Ask all at once only if the user wants that.
- Never ask what the code already answers. State what you found and ask about the gap.
- Offer 2-4 concrete answers where possible, with what each one implies. Don't mark a preferred one.
- Ask the questions that could change the design first. Stop when the remaining answers wouldn't change it.
- If the user doesn't know, propose an assumption and record it as one. Never invent load numbers, deadlines or requirements.

Areas to draw from, not a checklist to recite:

- **Behaviour:** the required outcome, edge cases, what must not change, what is out of scope.
- **Data:** volume, growth, ownership, consistency, existing records to migrate.
- **Compatibility:** public APIs, stored data, other consumers.
- **Operations:** latency, availability, security, privacy, deployment, rollback.
- **Delivery:** deadline, team, budget, allowed dependencies.

## Design principles

Shape every option by these, in this order:

1. **Use the project's existing patterns first.** Name the pattern and where it is used. If it doesn't fit, say why.
2. **Otherwise use a well-known design pattern that suits the problem**. Name the problem it solves here. Don't add a pattern for its own sake.
3. **Reduce coupling.** Give each module one clear responsibility and a small interface, keep its internals private, and depend on contracts where parts are likely to change separately.
4. **Allow for extension.** Show how the likely next requirement would be added, ideally without editing unrelated code. Leave room for it, but don't build it now.
5. **Don't create technical debt.** If an option can't avoid it, list it in that option's drawbacks: what the debt is, what it will cost later, and what it takes to remove.

Look for clean solutions first: ones that fix the cause, in the layer where it belongs. A workaround treats the symptom, bypasses a layer, duplicates logic or special-cases one caller. Offer one only when it has a real use, such as an urgent fix, and never as the only option unless nothing else is possible. In that case, explain why.

## Compare options

Offer 2-4 options that differ in structure, not only in library. Include extending what exists whenever it could work.

| Option | Core idea | Fits constraints | Main cost | Hard to undo? |
| --- | --- | --- | --- | --- |
| A. Extend `orders` module | Add a status step to the existing flow | all | module grows | no |
| B. Queue and worker | Process orders asynchronously | all but C2 | new infrastructure | yes |
| C. **Workaround:** filter cancelled orders in the UI | Hide the symptom, leave the API as is | all | debt: rule missing from the API | no |

Below the table, give the user enough to weigh the options themselves. For each one, list:

- **Gains:** what it makes easier, now and later.
- **Costs:** effort, complexity, new things to run and maintain.
- **Design fit:** which existing or new pattern it uses, what it couples together, and how it would be extended.
- **Technical debt:** what it adds and what removing it takes, or "none".
- **Risks:** what could go wrong, and how hard it is to recover.
- **Best when:** the conditions under which it is the right choice.
- **Behaviour changes:** what clients and users will notice, when the option touches an export, API or UI.

Then name the trade-offs that separate the options, and any unknown that could tip the choice.

- **Don't recommend an option unless the user asks.** Don't hint at one through order, wording or uneven detail either. End by asking which option they want, or what else they need to know to decide.
- List clean solutions first and workarounds last, with `Workaround` in the name. This is the one exception to neutral order. Say what the workaround leaves unsolved and which clean solution should replace it.
- State facts plainly even when they count against an option, such as breaking a constraint. That is information, not a recommendation.
- When the user asks for a recommendation, pick one, favouring clean solutions over workarounds, tie the reasons to their constraints, and say what would change your mind. The decision is still theirs.
- Say which constraint any extra complexity serves, or that none requires it.
- Spend effort in proportion to how hard the decision is to undo.
- Point out any new pattern, layer or dependency explicitly. It needs the user's approval.

For TypeScript, settle these when they apply:

- where types live, and which one is the source of truth: schema, database or hand-written type
- where external data is validated and becomes typed
- how invalid states are ruled out, for example with discriminated unions
- how errors cross layers: thrown or returned
- module boundaries and the direction of imports, without cycles
- how dependencies are passed in, so the code can be tested

## Behaviour changes

For every change to an export, API or UI, explain what becomes different for the people and code that use it:

- **Exports:** functions, types, components and constants other modules or packages import, and files or data the product exports. Cover signatures, return values, thrown errors, defaults and formats.
- **APIs:** endpoints, events, webhooks and CLI commands. Cover requests, responses, status codes, errors, permissions, ordering, limits and timing.
- **UI:** what users see and do. Cover flows, defaults, wording, loading, empty and error states, and accessibility.

For each change:

- Describe the behaviour before and after from the client's or user's side, not the code that causes it.
- Name who is affected. Search for callers in the repo, and say when there may be external ones you can't see.
- Mark it `breaking`, `visible` (noticeable, but nothing stops working) or `additive` (new, and existing use is unaffected).
- Say what they must do, and what happens if they do nothing.

Watch for silent breaks, where the types still match but the meaning changed: a new default, a different order, a new enum value, `null` where a value was guaranteed.

If an export, API or UI is touched but behaves the same, say so in one line.

## Stress test

Check the chosen option against:

- each dependency failing, timing out or returning malformed data
- the same operation running twice or in parallel
- realistic growth in data and traffic
- old and new code or data coexisting during deployment
- rollback after new data has been written
- the most likely next requirement

Report only the checks that reveal a problem or change the design.

## Sources

- Back every factual claim about the code with a `path/to/file.ts:42` reference.
- Back every claim about a library, service, limit or practice with a link to a page you opened. Prefer official docs, and check that they match the version the project uses.
- Never cite from memory or invent a link. If you can't verify a claim, mark it `unverified` or leave it out.
- Your own judgement needs no source, but word it as a judgement.

## plan.md

Write to `./plan.md` in the project root. If the file already exists, read it: update it when it covers the same change, otherwise ask before replacing it.

- Constraints and decisions always come first.
- Write steps as instructions for action: "Add `status` to `Order`", not "We should consider adding a status".
- Cut every word that doesn't help someone carry out the plan.
- Include key points and code decisions, not the full implementation.
- Put extra information in `> Notes:` blocks of 1-5 short sentences.
- Use lists, tables and Mermaid diagrams where they explain faster than text. Add a diagram when the flow crosses several layers.
- Order the steps so the project works after each one.
- Leave out sections that would be empty.

Template:

````markdown
# <Change name>

## Constraints

| # | Constraint | Source |
| --- | --- | --- |
| C1 | Existing API response fields stay unchanged | user |
| C2 | Orders are stored in Postgres | `src/db/schema.ts:12` |
| C3 | Fewer than 1,000 orders a day | assumption |

**Out of scope:** <list>

## Decisions

| # | Decision | Why | Rejected |
| --- | --- | --- | --- |
| D1 | Extend the `orders` module | Meets C1 and C2 with no new infrastructure | Queue and worker: C3 doesn't justify it |

## Approach

<1-3 sentences>

```mermaid
flowchart LR
  Route --> Service --> Repository --> Postgres
```

## Behaviour changes

| Surface | Before | After | Affects | Type | Action needed |
| --- | --- | --- | --- | --- | --- |
| API `PATCH /orders/:id` | Cancelled orders can be edited, returns `200` | Returns `409` | Mobile app, partner clients | breaking | Handle `409` |
| UI order page | "Edit" always shown | "Edit" hidden on cancelled orders | Support staff | visible | none |
| Export `getOrderStatus` | - | New function | Internal modules | additive | none |

## Code changes

### 1. <Action>

- `src/orders/types.ts`: add `OrderStatus` as a discriminated union (D1)
- `src/orders/service.ts`: reject transitions from `cancelled`

**Verify:** <test or command that proves the step works>

> Notes: <1-5 short sentences, only if needed>

## Risks

| Risk | Mitigation |
| --- | --- |

## Accepted technical debt

| Debt | Why accepted | How and when to remove it |
| --- | --- | --- |

## Open questions

- <question, and the step it blocks>

## Sources

- [Page title](https://example.com): <the claim it supports>
````

## Before finishing

- Every decision names the constraint or reason behind it and a rejected alternative.
- Every constraint is respected by the steps, and every assumption is marked.
- Every new pattern has a reason why the existing ones don't fit.
- Any workaround is labelled as one, and any debt it leaves is recorded and was accepted by the user.
- Every factual claim has a source.
- Every changed export, API and UI has its behaviour explained before and after, and every breaking change has an action for those affected.
- Each step names its files and how to verify it.
- Nothing the user hasn't agreed to appears as a decision.

When implementation starts, load `typescript-quality`, and `test-quality` for the tests. If the code forces a different decision, stop, ask, and update `plan.md`.
