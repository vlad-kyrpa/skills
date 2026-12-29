---
name: typescript-quality
description: Standards for writing stable, maintainable, extendable TypeScript. Use this skill for ANY implementation work in a TypeScript project - load it before writing or editing the first line of .ts, .tsx, .mts or .cts code, whatever the size of the change. Covers new features, modules, services, API handlers, React components, scripts, tests, bug fixes and refactors, as well as reviewing TypeScript and setting up tsconfig or lint rules. Use it even if the user only says "add", "implement", "build" or "fix" and never mentions quality or TypeScript. Skip it only when no TypeScript will be written or reviewed.
---

# TypeScript quality

Code should read like a well-written poem: each line follows from the last, names carry the meaning, and nothing is there without a reason.

## General rule: respect what exists

- Before writing, read neighbouring files and search for existing helpers, types and constants. Reuse them.
- Don't break existing patterns. When a project pattern conflicts with a rule below, the project wins.
- **Ask before introducing any new pattern**: a library, an architectural layer, an error-handling style, a folder convention. Say what it is, why the existing patterns fall short, and wait for an answer.
- Keep the change focused. Don't restyle code the task doesn't touch.

## Functions

- Write pure functions. Avoid side effects, and never mutate arguments. 
- Pass I/O dependencies (database, clock, API client) in as arguments, so functions can be tested without mocking modules. Import pure helpers directly. If the project wires dependencies another way, follow that.
- Make names understandable at a glance and no short words out of context: `getOverdueInvoices`, not `processData`.
- Use one word per concept. Don't mix `fetchUser`, `getUser` and `loadUser` for the same kind of operation. Follow the word the project already uses.
- Prefix booleans with `is`, `has`, `can` or `should`, and keep them positive: `isEnabled`, not `isNotDisabled`.
- If a name needs `And` or `Or`, the function does too much. Refactor it or rename.
- State return types explicitly. Inline callbacks may rely on inference.
- With more than 2 parameters, take a single options object.
- Extract options types into named types. Don't inline them in the signature.
- Don't use boolean flag parameters: `createUser(data, true)` can't be read at the call site. Use a named options field, or two functions when the flag switches behaviour.
- Return early. Handle the edge cases first and leave the main path unindented.
- Don't nest.  Three or more layers is a sign to refactor.
- Don't oversplit into spaghetti. A long function is fine when it is fairly linear.
- Move low-level logic into helpers so the main function reads as a story. Don't overextract: a one-liner that isn't reused stays where it is.

## Control flow and data

- Use `{}` on every `if`, even for one line.
- Use array methods instead of loops: `.map()`, `.filter()`, `.find()`, `.some()`, `.flatMap()`, and `.forEach()` for effects only, where possible.
- Never pass an async callback to `.forEach()`, because nothing awaits it. When async steps must run in order, use `for...of`.
- Use `await Promise.all(items.map(...))`. when more that 5-10 calls - use batching.
- Use `await` instead of `.then()` where possible.
- Use dispatch maps and const lists instead of `switch` or repetitive branches. Type maps as `Record<SomeEnum, ...>` so a missing member fails to compile, or use partials.
- When branches need the narrowed fields of a discriminated union, use early-return `if`s, since a dispatch map would need a cast there.
- Use `Set` and `Map` lookups to avoid N^2 work, such as `.find()` or `.includes()` inside `.map()`.
- Don't use `let`. The exception is a value assigned across `try`/`catch` with no easy way around it. Try extracting a function that returns the value first.
- Split long boolean conditions into named consts.
- Use `??` rather than `||` for defaults when `0`, `""` or `false` are valid values.

## Constants

- No magic numbers or strings, except error and log messages.
- Put constants at the top of the file (after any enums they use as keys), or in the dedicated constants file if the project has one.
- Include units in names where they matter: `REQUEST_TIMEOUT_MS`.

## Types

- Don't use `any` or `as`. Use `unknown` and narrow it with type guards or the project's schema library. `as const` is allowed, since it isn't a cast.
- Avoid `!` and `@ts-ignore` for the same reason: they hide problems from the compiler.
- Validate external data (responses, request bodies, env vars, `JSON.parse`) once, where it enters. Trust the types after that.
- Use string enums instead of unions of string literals: `enum OrderStatus { Paid = "paid" }`, not `"paid" | "pending"`. Give every member an explicit string value, and don't use `const enum`.
- Turn external strings into enum members through validation (a type guard or the schema library), not a cast.
- Model states as discriminated unions with an enum as the discriminant, not as groups of optional fields that can contradict each other.
- Derive types that must change together with `typeof`, `Pick`, `Omit` or `z.infer`.

## Errors and async

- Handle every promise: await it, return it or attach a `.catch`.
- Run independent async work in parallel. Limit concurrency for large lists.
- Catch only to recover, add context or translate the error. Never swallow one silently.
- Include relevant IDs in error messages so failures can be traced. Never put secrets or personal data in logs or errors.
- Consider what happens when an external call fails or hangs.

## Documentation and comments

- Document exported functions and types with TSDoc. Say what the name and types can't: purpose, constraints, errors thrown.
- Otherwise comment only on non-obvious decisions. If code needs a comment to be understood, refactor it.

## Extending code

- Write the direct version first. Don't add options or abstractions for needs nobody has stated.
- Export only what other modules use. Check all callers before changing an exported signature.
- Don't create circular imports. They cause load-order crashes, especially with enums and top-level constants. Move the shared piece into its own module.
- Delete dead code your change leaves behind: unused exports, unreachable branches, commented-out blocks. Mention unrelated dead code instead of removing it.
- Test behaviour through public functions, in the project's existing test style. Start a bug fix with a failing test.

## Example

```ts
/** Shipping method offered at checkout. */
export enum ShippingMethod {
  Standard = "standard",
  Express = "express",
}

const FREE_SHIPPING_THRESHOLD_CENTS = 5_000;

const SHIPPING_RATE_CENTS: Record<ShippingMethod, number> = {
  [ShippingMethod.Standard]: 499,
  [ShippingMethod.Express]: 1_299,
};

/** Product data needed to price an order. */
export type Product = { id: string; priceCents: number };

/** One product line in an order. */
export type OrderLine = { productId: string; quantity: number };

/** Input for {@link calculateOrderTotal}. */
export type OrderTotalOptions = {
  lines: readonly OrderLine[];
  products: readonly Product[];
  shippingMethod: ShippingMethod;
};

/**
 * Calculates the order total in cents, including shipping.
 * An empty order costs nothing.
 */
export function calculateOrderTotal(options: OrderTotalOptions): number {
  const { lines, products, shippingMethod } = options;

  if (lines.length === 0) {
    return 0;
  }

  const priceByProductId = new Map(products.map(({ id, priceCents }) => [id, priceCents]));
  const subtotal = sumValues(lines.map((line) => getLineTotal(line, priceByProductId)));

  const isStandardShipping = shippingMethod === ShippingMethod.Standard;
  const hasReachedFreeShipping = subtotal >= FREE_SHIPPING_THRESHOLD_CENTS;

  if (isStandardShipping && hasReachedFreeShipping) {
    return subtotal;
  }

  return subtotal + SHIPPING_RATE_CENTS[shippingMethod];
}

function getLineTotal(line: OrderLine, priceByProductId: ReadonlyMap<string, number>): number {
  const price = priceByProductId.get(line.productId);

  if (price === undefined) {
    throw new Error(`Unknown product: ${line.productId}`);
  }

  return price * line.quantity;
}

function sumValues(values: readonly number[]): number {
  return values.reduce((total, value) => total + value, 0);
}
```

## Before finishing

1. Run the project's typecheck, lint and tests. Report what ran and what failed. Don't silence failures.
2. Reread the diff from top to bottom. Fix anything that makes a reader stop or jump around.
3. Confirm that no new pattern slipped in without approval.

When reviewing code, apply these same rules. Report bugs first, then rule violations, each with its location and a fix.

For a new project, or when asked to change compiler or lint settings, read `references/tooling.md`.
