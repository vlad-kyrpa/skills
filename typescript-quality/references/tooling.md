# TypeScript tooling

Read this when starting a project or changing compiler or lint settings. In an existing project, do not tighten settings as a side effect of other work: propose it separately.

## Compiler options

Start with these, then set `target`, `module`, `moduleResolution`, `lib` and `types` for the runtime and bundler in use. Check the installed TypeScript version first, because defaults differ between major versions.

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true
  }
}
```

| Option | Why |
| --- | --- |
| `strict` | Null safety, no implicit `any`, `unknown` in catch clauses |
| `noUncheckedIndexedAccess` | Array and record lookups include `undefined` |
| `exactOptionalPropertyTypes` | Distinguishes a missing property from one set to `undefined`. Drop it if library types fight it |
| `verbatimModuleSyntax` | Makes type-only imports explicit. Awkward in projects that emit CommonJS |

Typical module settings: `"module": "nodenext"` for code Node runs directly or published libraries, and `"module": "esnext"` with `"moduleResolution": "bundler"` for bundled apps. Frameworks often ship a base config. Extend it.

The skill uses enums, which emit runtime code. They don't work with `erasableSyntaxOnly` or with Node's built-in type stripping, so compile with `tsc` or a bundler. If an existing project relies on either, ask before choosing an alternative.

## Lint rules

Use typescript-eslint with type information, since its most valuable rules need it. Start from its `recommendedTypeChecked` config. If the project uses another linter, enable the equivalents there. These rules catch real bugs:

- `no-floating-promises` and `no-misused-promises`: lost errors and async callbacks where none are expected
- `no-explicit-any` and the `no-unsafe-*` family: `any` spreading through the code
- `only-throw-error`: thrown values without a stack trace

These enforce the style rules in `SKILL.md`:

- `curly: "all"`, `prefer-const`, `no-param-reassign`
- `max-params` with a maximum of 2, and `max-depth` with a maximum of 2
- `@typescript-eslint/explicit-function-return-type` with `allowExpressions`, so inline callbacks stay inferred
- `@typescript-eslint/consistent-type-assertions` with `assertionStyle: "never"`, which still permits `as const`
- `@typescript-eslint/no-magic-numbers`, ignoring 0 and 1. It is noisy, so consider leaving it off for tests

Leave formatting to a formatter, not to lint rules.

## Scripts and CI

Provide `typecheck` (`tsc --noEmit`), `lint` and `test` scripts, and run all three in CI. Many bundlers and runtimes strip types without checking them, so a passing build does not mean the types are correct. Commit the lockfile.

## Tightening an existing project

1. Enable one option at a time and count the errors.
2. Fix them in small, behaviour-preserving changes, starting with shared modules.
3. If there are too many, apply the stricter config to selected folders and expand from there.
4. Do not clear errors with blanket casts or `any`. That hides the problems the option was meant to reveal.
