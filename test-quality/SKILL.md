---
name: test-quality
description: Standards for writing, validating and reviewing automated tests, built around a coverage matrix of every branch, outcome and edge case. Use this skill whenever writing or changing tests, reviewing existing tests or a PR that contains them, checking whether code is properly tested, finding missing cases, or adding a regression test for a bug fix. Load it before writing the first test, even if the user only says "add tests", "cover this", "are these tests good?" or "what's missing?". Examples use TypeScript, but the rules apply to any language and test runner. Use it alongside typescript-quality when the tests are in TypeScript.
---

# Test quality

A test earns its place by failing when the behaviour breaks. Coverage percentage only shows that a line ran, not that anything checked the result. The standard here is stricter: **every condition is covered, and removing any condition fails at least one test.**

## Workflow

1. **Read the code under test**, its callers and its types. Work out the intended behaviour from names, docs and requirements, not only from what the code does now.
2. **Read the existing test setup**: neighbouring tests, testutils, factories, fixtures, database setup, runner config. Reuse them. Ask before introducing a new test library or pattern.
3. **Build the coverage matrix** and map existing tests to it.
4. **Writing:** fill the gaps. **Reviewing:** report them, and don't change files unless asked.
5. **Prove the tests** with the condition removal check.
6. Run the tests and report the results with the final matrix.

If the code looks wrong, don't write a test that locks in the bug. Report it and ask which behaviour is intended.

## Coverage matrix

List every branch and possible outcome, one row each:

| # | Condition or branch | Test | Status |
| --- | --- | --- | --- |
| 1 | `lines.length === 0` | `when the order is empty > costs nothing` | covered |
| 2 | `subtotal >= THRESHOLD`, exactly at the limit | - | missing |
| 3 | `price === undefined` | `when a product is unknown > rejects the order` | weak: any error passes |

Keep the matrix to these columns. Inputs and expected results belong in the tests, so test names must make the case clear. When one condition needs several rows, add a few words to tell them apart, as in row 2.

Statuses are `covered`, `weak` (a test runs it but wouldn't catch a break), `missing`, and `unreachable` (explain why; it may be dead code).

Look for rows in:

- **Branches:** both sides of every `if`, ternary, `&&`, `||`, `??`, `?.` and default value, every dispatch map entry and enum member, and every early return.
- **Negative cases:** give every positive row its opposite. If something is accepted, sent, saved or allowed under a condition, add a row where the condition isn't met and it is rejected, not sent, not saved or denied. Cover each reason for refusal separately: invalid input, missing permission, wrong state, not found, already done.
- **Compound conditions:** for `a && b`, a case where only `a` is false and one where only `b` is false. Otherwise one half can be deleted unnoticed.
- **Outcomes:** every return shape, thrown error, rejected promise and side effect.
- **Boundaries:** just below, exactly at and just above each limit.
- **Edge cases:** those the types and callers allow: empty, one and many items, duplicates, zero, negative, `null` and `undefined`, empty string, unicode, time zones, ordering.
- **Failures:** each dependency failing, timing out or returning malformed data, and partial failure in batches.
- **Repeats and concurrency:** the same call twice or in parallel, when the code writes state.

Skip inputs the type system rules out, unless they arrive from outside. Don't test the framework, the language or third-party libraries.

## Mocking

- Don't overmock. Mock only the network and what testutils can't recreate.
- If the project has a database setup, use it. Don't mock the database, repositories or queries.
- Use real implementations of the project's own modules. A test that mocks them checks the mocks, not the code.
- Mock the network at its edge, with the project's existing tool, so request building and response parsing still run.
- Don't use real timers. Control time with fake timers or a passed-in clock, and restore them after each test. Never sleep or wait for real time to pass. Control randomness the same way.
- Give mocks realistic, correctly typed data.
- Assert on results and state. Assert on calls only when the call is the outcome, such as an email being sent.
- Check mock calls by call count and a strict deep comparison of the arguments, not with `calledOnce`, `toHaveBeenCalled` or similar yes/no checks. A failure then shows how many calls happened and which values and types were passed, not just "expected true, got false":

```ts
expect(sendEmail.mock.calls.length).toBe(1);
expect(sendEmail.mock.calls[0]).toStrictEqual([{ to: "ann@example.com", attempt: 1 }]);
```

  Use the project's equivalent: `callCount` and `args` with `deepStrictEqual` in Sinon, `mock.callCount()` and `mock.calls[0].arguments` in `node:test`. For several calls, compare the whole list of calls at once.

## Covering many values

Generate one `it` per value with a loop inside `describe`, so each case is reported by name and one failure doesn't hide the others. Never loop inside a single `it`. This is the accepted exception to preferring array methods over loops.

Use a `Map` from a readable test name to its values:

```ts
describe("when the subtotal is near the free shipping threshold", () => {
  const cases = new Map([
    ["charges shipping just below it", { subtotal: 4_999, expectedTotal: 5_498 }],
    ["ships for free exactly at it", { subtotal: 5_000, expectedTotal: 5_000 }],
    ["ships for free just above it", { subtotal: 5_001, expectedTotal: 5_001 }],
  ]);

  for (const [behaviour, { subtotal, expectedTotal }] of cases) {
    it(behaviour, () => {
      const options = buildOrderOptions({ priceCents: subtotal });

      expect(calculateOrderTotal(options)).toBe(expectedTotal);
    });
  }
});
```

For enums, use a `Record` and loop over the enum, so a new member without an expectation fails to compile:

```ts
describe("when the order is below the free shipping threshold", () => {
  const expectedTotalByMethod: Record<ShippingMethod, number> = {
    [ShippingMethod.Standard]: 1_499,
    [ShippingMethod.Express]: 2_299,
  };

  for (const method of Object.values(ShippingMethod)) {
    it(`adds the ${method} shipping rate`, () => {
      const options = buildOrderOptions({ priceCents: 1_000, shippingMethod: method });

      expect(calculateOrderTotal(options)).toBe(expectedTotalByMethod[method]);
    });
  }
});
```

Write expected values out literally. Computing them with the same logic or constants as the code repeats its bugs. Keep cases that need different setup or assertions as separate tests, not as flags in the table.

## Writing tests

- Test behaviour through the public interface, not private helpers or internal calls.
- Name tests as `describe("when ...")` for the situation and `it("does something")` for the behaviour, so together they read as a sentence: `when the token is expired > rejects the request`. This applies to mapped tests too.
- Keep names obvious to someone who hasn't read the code. Don't use function names or raw inputs: not `validateToken`, `works` or `returns 5498 for 4999`. An outer `describe` naming the module is fine if the project does that.
- Check one behaviour per test. Several assertions are fine when they describe one outcome.
- Separate setup, action and assertion with blank lines. Keep `if`, `try` and calculations out of tests.
- Make the setup obvious. A reader should see what makes this case special without leaving the test, so set the values that matter in the test itself, even if they match a factory default.
- Use factories when building the data by hand would bury those values. Reuse the project's factories first. Each call returns a fresh object, with overrides for what the test cares about. Small objects can stay inline.
- Don't hide assertions in helpers, `beforeEach`, `afterEach` or factories. Keep every `expect` in the `it` it belongs to. If a group of assertions repeats, prefer comparing one whole object.
- Assert precisely: the exact value, or the specific error type and message. Compare objects and arrays whole with strict deep equality (`toStrictEqual`, `deepStrictEqual`, Chai's `deep.equal`), so the failure diff shows every wrong field and type. Node's legacy `assert.deepEqual` is loose and treats `1` and `"1"` as equal. Avoid `toBeTruthy`, `toBeDefined` and a bare `toThrow()`.
- In negative tests, check both the refusal and that nothing else happened: the specific error, zero calls (`expect(sendEmail.mock.calls.length).toBe(0)`), and unchanged stored data. Make only one thing wrong per test and keep the rest valid, otherwise the test can pass for a different reason.
- Await every async assertion. An unawaited `expect(...).rejects` can pass without checking anything.
- Don't share state between tests. No `let` reassigned in `beforeEach`, no mutable module-level fixtures, no test relying on what another one left behind. Each test creates its own data and passes in any order, alone or in parallel.
- Keep `beforeEach` and `afterEach` for infrastructure only, such as database cleanup, fake timers and resetting mocks.
- Use snapshots only for small, stable output that someone will really review.

## Condition removal check

Check statically first, then ask user to proceed. For every condition in the matrix, ask which test fails if it is removed. Then prove it by running:

1. Start from passing tests, and copy the source file somewhere outside the repo.
2. Make one change: delete the condition, force it to `true` or `false`, drop one half of a compound condition, or shift a boundary (`>=` to `>`).
3. Run the related tests. At least one should fail on an assertion about that behaviour, not on a compile error or unrelated crash.
4. Restore the file from the copy before the next change. Don't use `git checkout` or `git restore`, which would also wipe uncommitted work.
5. If nothing failed, mark the row `weak` or `missing` and add or tighten a test. If no possible test could fail, the condition may be redundant, so report it.

At the end, confirm that the source matches the copy and the tests pass. If the project already has a mutation testing tool, such as Stryker, use it instead.

In a large codebase, start with the changed code and the riskiest conditions. During a review, make these edits in a temporary copy or worktree. If the tests can't be run, reason through each condition and say clearly that the result is unproven.

## Review report

Use this structure:

1. **Verdict:** whether the tests can be trusted, in one or two sentences.
2. **Coverage matrix:** all rows, with gaps marked.
3. **Findings, most serious first:** bugs in the code, then conditions that can be removed unnoticed, then missing cases (negative ones are the most often forgotten), overmocking, and flaky or unclear tests (real timers, shared state, hidden setup or assertions). Give each a location, what could break unnoticed, and a fix.
4. **Condition removal results:** what was removed, which test caught it, and what was only reasoned about.

If the tests are good, say so. Don't invent findings.
