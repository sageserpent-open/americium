# Americium Agent Guide

This file provides instructions and tips for agents working on the Americium project or using it in other projects (like Plutonium).

## Contributing to Americium

### Project Layout
Americium is a multi-module `sbt` build (`root`) aggregating four subprojects:
- `americium-utilities` (`utilities/`) — shared internal utilities.
- `americium` (`core-library/`) — core Scala & Java property-based testing library.
- `americium-junit5` (`junit5-integration/`) — JUnit 5 integration.
- `external-tests` (`external-tests/`) — tests isolated to break pseudo-cyclic dependencies.

### Build & Test
- **Tool**: Use `sbt` (SBT 2; inspect `build.sbt` for exact Scala versions, compiler flags, and dependencies).
- **Cross-building**: Americium targets Scala 2.13 and Scala 3. Sources are split between:
  - `src/main/scala`: Shared Scala code.
  - `src/main/scala-2.13` / `src/main/scala-3`: Version-specific Scala code.
  - `src/main/java`: Java code (often used for Java client APIs).
- **Moment-to-moment feedback**: Run targeted compilation or single test suites while iterating:
  - Compile: `sbt "; project root ; Test/compile"`
  - Single test suite: `sbt "; project americium ; testOnly *TrialsSpec*"`
  - Single ScalaTest case (pass `-z` after `--`):
    `sbt "; project americium ; testOnly *TrialsSpec -- -z \"Trials.reject\""`
  - Single JUnit 5 test method (`sbt-jupiter-interface` matches **bare** glob patterns after `--` against `package.ClassName.methodName`; do **not** use `#method`, `.method` before `--`, or Gradle's `--tests=` flag, which silently runs 0 tests or the entire class):
    `sbt "; project americium ; testOnly *TrialsApiTests -- *rejectInValueExpressions*"`
  - **Verify tests actually executed**: `build.sbt` configures `-q` for JUnit and redirects forked stdout to `nullOutputStream`, so a mismatched `testOnly` filter still exits `0` quietly. Always confirm `[info] passed: total N, ...` appears in the output.
- **Full verification**: Verify changes across both Scala versions with `sbt "; project root ; +test"` (uses SBT 2 test caching) or `sbt "; project root ; +testFull"` (uncached, as run in GitHub CI). Note that `TrialsApiTests.customCasesLimitStrategy` uses a 1-second wall-clock budget and can occasionally flake under heavy parallel load; re-running `sbt "; project root ; +test"` re-checks failed suites against cached passing ones.
- **Persistent `sbt` server gotchas**:
  - `sbt` retains the active subproject and ad-hoc `set` overrides across invocations. Always prefix commands with an explicit project (e.g., `sbt "; project americium ; testOnly *TrialsSpec*"` or `sbt "; project root ; +test"`).
  - The persistent server does not pick up per-command shell environment variables via `sys.env(...)`; pass literal paths in `set` expressions instead.
  - To format only modified Scala files without touching unrelated code, run `scalafmtOnly` scoped to each subproject using paths relative to that subproject, e.g.:
    `sbt "; project americium ; Compile / scalafmtOnly src/main/scala/com/sageserpent/americium/Trials.scala"`

### Code Style & Formatting
- **Style**: Pure functional Scala is preferred, but keep it accessible. Pragmatic "Scala-as-a-better-Java" or out-and-out Java is acceptable in the Java sub-packages if it serves the client API better.
- **Formatting**: **Mandatory**. Refrain from reformatting code that is otherwise untouched.
  - Scala: Use `scalafmt` with the root `.scalafmt.conf` configuration (prefer subproject-scoped `scalafmtOnly`).
  - Java: Use the IntelliJ Java formatter (`IntellijCodeStyle.xml`).
- **Verification**: Ensure all changes pass cross-built tests (`sbt "; project root ; +test"`).

### Agent Workflow & Attribution
- Before editing files, read the relevant source files and tests to understand existing abstractions.
- Breaking work into incremental commits that make sense in isolation is fine (including red-green-refactor sequences).
- **AI Attribution (`Assisted-by`)**: Include a Git `Assisted-by: <AGENT_NAME>:<MODEL_VERSION>` trailer on every commit you create (for example, `Assisted-by: Antigravity-CLI:gemini-4-neon-high`). Do **not** use `Co-authored-by:` for AI assistance. When running under Antigravity, the workspace `PreInvocation` hook in `.agents/hooks.json` automatically tracks the active agent surface and orchestrating model (including mid-session model switches) and injects the exact `Assisted-by:` trailer to use.
- **History rewrites**: Before rewriting branch history (e.g., rebasing or amending existing commits), create a local backup branch pointing at the current `HEAD` (e.g., `git branch backup/<branch>-pre-<change> HEAD`), verify tree parity after the rewrite, update the remote with `git push --force-with-lease` (never bare `--force`), and leave the backup branch in place for the user to tidy up.
- **GitHub (`gh`)**: When opening a pull request or posting PR/issue comments and review replies with `gh`, pass `--repo sageserpent-open/americium` explicitly (no default `gh` repo is configured on local clones), structure PR bodies with an introductory summary and a commit-by-commit walkthrough aligned with the branch commits, and identify the acting agent in the PR body or comment using the same `<AGENT_NAME>:<MODEL_VERSION>` convention as the `Assisted-by:` commit trailer so agent-authored messages are clearly distinguished from the repository owner's.

### Release Workflow (`checkTheLibrary`)
- **Important**: There is a special branch `checkTheLibrary` used to validate published artifacts.
- **Action**: It takes merges from `master`, deletes all non-test sources, and updates `build.sbt` to point to the latest release.
- **CRITICAL**: **Never merge `checkTheLibrary` back into `master`**.

---

## Using Americium

### Core Concepts
- **`Trials<Case>`**: The central interface. It's a "fountain" of test data.
- **Limits**: You **must** specify a limit (e.g., `.withLimit(100)`) before supplying cases to a test.
- **Shrinkage**: Integrated and automatic. No separate shrinkers are needed. It uses:
  - **Distance Shrinkage**: Moving values toward a target (usually zero).
  - **Complexity Shrinkage**: Reducing structure size/nesting (degrees of freedom).

### Advanced Techniques
When standard `.map` and `.flatMap` aren't enough, consider these patterns:
- **Forcing Duplicates**: Nest flat-maps to pick from a generated pool of values to guarantee duplicates.
- **Unique IDs**: Generate sequences of IDs that are readable and shrink predictably.
- **Permutations**: Use index permutations to test order-dependent logic.
- **Complexity Budgeting**: Use a budget (passed through recursion) to prevent exponential growth in recursive structures.
- **Alternate Picking**: Merge multiple streams of data while maintaining relative order.

### Quick Reference
- `Trials.api().integers(lower, upper)`: Standard integer range.
- `trials.immutableLists()`: Collection of varying sizes.
- `api().delay(() -> ...)`: Use for recursive trials to avoid `StackOverflowError`.
- `trials.filter(predicate)`: Use sparingly; synthetic construction via `.map`/`.flatMap` is usually better for performance.
