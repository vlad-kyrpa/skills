---
name: explain-code
description: Explain an unfamiliar area of a codebase as a short, visual overview - data flow from entry point to leaves, how data changes shape, main logic branches and key decisions, with a file reference next to every function. Use this skill whenever the user wants to understand existing code, such as "explain this", "how does X work?", "what happens when...?", "where does this data come from?", "walk me through", "give me an overview of" or "I'm new to this repo", and for follow-up questions that go deeper into a part already explained. Use it even if they only name a file, function, feature or folder and ask what it does. Skip it for reviewing code, fixing bugs, designing changes and general programming questions not tied to a codebase.
---

# Explain code

Give the reader a map of one area, not a tour of every file. They are new to this domain but know software engineering, so explain local terms and skip general ones like "middleware" or "queue".

Only read and explain. Don't change code or suggest improvements unless asked.

## Workflow

1. **Set the scope.** Pick the area from the request. If it has several unrelated flows, list them in one line each, explain the main one and offer the rest. Ask first only when you can't tell which area is meant.
2. **Find the entry points**: route, event handler, job, CLI command, UI action or exported function. If the user named a function in the middle, search for its callers to find where the flow starts.
3. **Trace to the leaves**: database, external API, queue, file, response or rendered UI. Open each function on the path. Names can mislead, and so can docs.
4. **Track the data** along the same path: its shape at the start, where fields are added, dropped, renamed or merged, and its shape at the end.
5. **Sort what you found.** Main path, branches that change the outcome, and decisions go in the overview. Utils and small functions go in the "Ask later" list.
6. **Write the overview.**

## Writing style

- Use simple, direct sentences: `<something>` does `<something>` when `<condition>`.
- One fact per sentence. No filler, no introductions, no praise for the code.
- Keep paragraphs to 4 sentences at most. Beyond that, use a list or a table.
- Explain a local term where it first appears, in 1-2 short sentences. A local term is a domain word, an internal service or a project-specific name.
- Use the names from the code, so the reader can search for them.
- Simplify conditions. Write short ones with logic operators: `isPaid && !isRefunded → ship`. If you leave out part of a condition, say so.

Too wordy:

> The `submitOrder` function is responsible for handling the process of order submission, and it makes sure that the cart is validated before proceeding.

Better:

> `submitOrder` (`src/orders/service.ts:42`) validates the cart, then saves the order. It throws `EmptyCartError` when the cart has no items.

## References

- Put the reference right next to the function name: `submitOrder` (`src/orders/service.ts:42`). Don't collect references at the end.
- Use paths relative to the project root, and the line where the function is defined. Take line numbers from the file, never from memory.
- For a branch or a decision, point to the line where it happens.
- In diagrams, use function names only. The steps table holds their references.

## Assumptions

Mark every claim you didn't check in the code with `(assumed)`, right after the claim. The reader can't tell a guess from a fact, and will build on both.

- It applies everywhere: text, tables, diagram labels and follow-up answers.
- Typical cases: behaviour guessed from a name or type, a file you didn't open, an external service or library, config or data set at runtime, and the reason behind a decision.
- Check first if the code is available. The mark is for what you can't or didn't check, not a replacement for reading.
- Mark the exact claim, not the whole section: `chargeCard` calls Stripe and retries 3 times (assumed).
- Don't mark what you read in the code.

## Overview format

Use these sections in this order. Leave out any that would be empty: a small area may need only the summary and the flow.

````markdown
# <Area>

<1-3 sentences: what it does, what starts it, what comes out.>

## Terms

- **Hold**: stock reserved for an unpaid order. It expires after 15 minutes.

## Flow

```mermaid
flowchart TD
  A["POST /orders"] --> B[createOrder]
  B --> C[submitOrder]
  C --> D{stock available?}
  D -->|yes| E[insertOrder]
  E --> F[(orders table)]
  C -->|after saving| H["chargeCard: Stripe"]
  D -->|no| G[409 OutOfStock]
```

| # | Function | Does | Calls next |
| --- | --- | --- | --- |
| 1 | `createOrder` (`src/api/orders.ts:18`) | Validates the body | `submitOrder` |
| 2 | `submitOrder` (`src/orders/service.ts:42`) | Checks stock, saves the order | `insertOrder`, `chargeCard` |

## Data

| Stage | Shape | What changed |
| --- | --- | --- |
| Request | `{ items, couponCode }` | - |
| After `priceCart` (`src/orders/pricing.ts:10`) | `{ items, discount, total }` | `couponCode` → `discount`, `total` added |
| Saved row | `{ id, items, total, status }` | `discount` dropped, `status = "pending"` |

## Main branches

| Condition | Result | Where |
| --- | --- | --- |
| `total === 0` | Skips payment, order is `paid` | `src/orders/service.ts:57` |
| Card declined | Order is `failed`, hold is released | `src/orders/service.ts:71` |

## Key decisions

- **The order is saved before payment** (`src/orders/service.ts:63`). A crash during payment leaves a `pending` row to retry. (comment in code)
- **Prices are recalculated on the server** (`src/orders/pricing.ts:10`). Client prices are ignored. Prevents tampering (assumed).

## Ask later

- `roundMoney` (`src/utils/money.ts:5`): rounds to cents
- Refund flow, starts at `refundOrder` (`src/orders/refund.ts:20`)
````

## Section rules

- **Flow:** show the main functions and the calls between them, not every call. A main function moves the flow forward, changes the data or decides what happens next. Don't assume the code has layers. Group functions by layer, module or service only when the code is really split that way. Keep a diagram under about 12 nodes, and split it when it grows. Use `sequenceDiagram` when the order of messages between services matters, and `stateDiagram-v2` when the area is about status changes.
- **Async steps:** mark events, queues and callbacks in the flow. The caller doesn't wait for them, and the next function is often in another file.
- **Data:** show only the fields that matter to the flow, and write `...` for the rest.
- **Main branches:** include those that change the result, stop the flow or pick another path. Skip null checks and logging.
- **Key decisions:** include choices that would surprise a newcomer or that other code depends on. Give the source of the reason: comment, docs or commit. When there is none, mark the reason `(assumed)`.
- **Ask later:** one line per item, 3-7 items. Name what was skipped so the user can ask for it.

## Follow-up questions

- Answer only what was asked, in the same style. Don't repeat the overview or its template.
- Say where the part sits in the flow: "This is step 2, between `createOrder` and `insertOrder`".
- For one function, give its input, output, branches and side effects. Quote at most 10-15 lines of code, and only when the code is clearer than words.

## Before finishing

- The flow connects from an entry point to its leaves with no gaps. If you couldn't follow a step, such as a dynamic call or an external service, say where the trail stops.
- Every function outside the diagrams has a reference on first mention, and you opened the file it points to.
- Every local term is explained.
- Every claim you didn't check in the code is marked `(assumed)`.
- Mermaid labels with brackets, slashes or other punctuation are wrapped in quotes: `A["getUser(id)"]`.
- Nothing remains that the reader could skip without losing the map.
