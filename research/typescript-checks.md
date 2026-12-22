# Architecture checks and test-quality checks for TypeScript, Express and React

Research date: 2026-12-21. Question: which tools can fail CI when an agent breaks the architecture, and which can show whether tests catch bugs? Context: a small web app with a UI, database and login, written almost entirely by AI agents, in a public repo on GitHub Actions.

**How to read this**

- **acc.** = page read on 2026-12-21 with no useful date of its own. Other dates are release or publication dates.
- **npm** = version, date, licence and supported-version range from the package registry on 2026-12-21.
- **Vendor claim** = the maker's own performance or quality claim. Feature descriptions also come from the makers' docs. I ran none of these tools.
- **Inference** = my judgement, not a sourced fact.
- All tools below are free and open source unless a price is given.

## Bottom line

1. **Start with five things:** strict ESLint, dependency-cruiser written as an allowlist, StrykerJS, generated API and database contracts compared in CI, and GitHub rules that stop agents editing any of these. Details are in [Recommended starting set](#recommended-starting-set).
2. **The protection layer matters as much as the tools (inference).** Every tool here can be switched off by editing its config, and most by a comment in the code.
3. **Pin TypeScript 6.0.x for now (inference);** the newest is [6.0.3](https://www.npmjs.com/package/typescript/v/6.0.3) (npm, 2026-04-16). The current release is 7.1.2, but several of these tools do not accept version 7 yet. See [Compatibility](#compatibility-typescript-7-is-the-main-trap).
4. **Mutation testing is the only tool here that directly tests the tests.** It shows that tests react when code changes. It does not show that the code is right.
5. **No tool found can judge whether business logic sits in the right layer, or whether a requirement was missed.** See [What no tool found can check](#what-no-tool-found-can-check).

## Compatibility: TypeScript 7 is the main trap

[TypeScript 7.1.2](https://www.npmjs.com/package/typescript) (npm, 2026-12-17) is the default install. [ESLint 10.17.0](https://www.npmjs.com/package/eslint) (npm, 2026-12-11, MIT) is the current ESLint. typescript-eslint is also MIT.

| Tool | TypeScript 7 | ESLint 10 |
| :- | :- | :- |
| [typescript-eslint 8.77.0](https://www.npmjs.com/package/typescript-eslint) (npm, 2026-12-21) | Declared range stops below 6.1. An opt-in [experimental backend](https://github.com/typescript-eslint/typescript-eslint/pull/12803) for 7.1 merged 2026-11-10 | Yes |
| dependency-cruiser | [Yes from 7.1](https://github.com/sverweij/dependency-cruiser/releases/tag/v18.8.0) (2026-11-16). On 7.0 it [acts as if no compiler is installed](https://github.com/sverweij/dependency-cruiser/blob/main/doc/faq.md) (acc.) | Not applicable |
| StrykerJS | Core [handles version 7 config files](https://github.com/stryker-mutator/stryker-js/releases/tag/v10.2.0) (2026-12-18). Type-checker plugin support for 7.1 is [still an open pull request](https://github.com/stryker-mutator/stryker-js/pull/6393) (acc.) | Not applicable |
| [Nx ESLint plugin 24.1.1](https://www.npmjs.com/package/@nx/eslint-plugin) (npm, 2026-12-03) | No: 5.8+ or 6 | Yes |
| [Sheriff 0.21.1](https://www.npmjs.com/package/@sheriff-arch/sheriff-core) (npm, 2026-11-21) | No: below 7 | Yes |
| [ArchUnitTS 2.6.0](https://www.npmjs.com/package/archunit) (npm, 2026-12-21) | Bundles its own 5.9 | Not applicable |
| [eslint-plugin-import 2.32.0](https://www.npmjs.com/package/eslint-plugin-import) (npm, 2025-06-20) | Not checked | Not in the release. Support is [merged but unreleased](https://github.com/import-js/eslint-plugin-import/blob/main/CHANGELOG.md) (acc.) |

Microsoft's [side-by-side setup](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) (2026-07-08) runs version 7 for fast type checks and version 6 for tools. For a small app, one pinned version is simpler (inference).

## Part A: architecture rules

### The gap that matters: new folders and unusual imports

A rule such as "routes must not import the database" says nothing about a new `src/helpers2/` folder. For agents, prefer **default deny**: list the permitted dependencies and fail everything else (inference). The tools differ on this:

| Tool | Default deny? | Easy-to-miss default |
| :- | :- | :- |
| dependency-cruiser | Yes, with [`allowed` rules](https://github.com/sverweij/dependency-cruiser/blob/main/doc/rules-reference.md) (acc.) | `allowedSeverity` is `warn`; set it to `error` |
| eslint-plugin-boundaries | Yes, [unmatched dependencies are disallowed](https://www.jsboundaries.dev/docs/rules/dependencies/) (acc.) | Files in unknown folders and external packages are skipped unless `checkUnknownLocals` and `checkAllOrigins` are on |
| ArchUnitTS | You write each rule | [Re-exports, `require()` and dynamic `import()` are not counted](https://github.com/LukasNiessen/ArchUnitTS#extended-dependencies) (acc.) unless `extendedDependencies: true` |
| ESLint `no-restricted-imports` | No, it is a ban list | [Static imports only](https://eslint.org/docs/latest/rules/no-restricted-imports) (acc.) |

### dependency-cruiser (recommended)

- **Can enforce:** allowed, forbidden and required imports between folders, circular imports, orphan files, undeclared packages, and [indirect reach](https://github.com/sverweij/dependency-cruiser/blob/main/doc/rules-reference.md) such as "UI code must never reach database code through any chain" (acc.).
- **Cannot enforce:** what code does inside a file. It also [cannot follow imports whose path is computed](https://github.com/sverweij/dependency-cruiser/blob/main/doc/faq.md) (acc.), so ban those with ESLint.
- **Upkeep:** [18.9.1](https://github.com/sverweij/dependency-cruiser/releases/tag/v18.9.1), 2026-12-08, MIT. Very active.
- **Speed:** no CI timing in the pages read; I did not search for it separately. The maker [offers a cache](https://github.com/sverweij/dependency-cruiser/blob/main/doc/cli.md) (acc.), and recent releases made cycle detection faster (vendor claim).
- **How an agent could dodge it:** edit the config, widen `exclude`, or add to the [known-violations baseline file](https://github.com/sverweij/dependency-cruiser/blob/main/doc/cli.md) (acc.). I found no inline disable comment in the docs, which is a real advantage here.
- **Prevention:** start with no baseline, protect the config, and pass `--no-ignore-known`.

Example (untested sketch). It permits only the listed directions:

```js
// .dependency-cruiser.cjs
module.exports = {
  allowedSeverity: "error", // default is only "warn"
  allowed: [
    { from: { path: "^src/server/routes/" },   to: { path: "^src/(server/services|shared)/" } },
    { from: { path: "^src/server/services/" }, to: { path: "^src/(server/repositories|shared)/" } },
    { from: { path: "^src/server/repositories/" }, to: { path: "^src/(server/db|shared)/" } },
    { from: { path: "^src/web/" },             to: { path: "^src/(web|shared)/" } },
    // plus explicit entries for app start-up files, src/shared, same-folder imports, npm packages and Node built-ins
  ],
  forbidden: [
    { name: "web-never-reaches-server", severity: "error",
      from: { path: "^src/web/" }, to: { path: "^src/server/", reachable: true } },
    { name: "only-data-layer-uses-db-driver", severity: "error",
      from: { path: "^src/", pathNot: "^src/server/(db|repositories)/" },
      to: { path: "node_modules/(pg|drizzle-orm)/" } },
    { name: "no-cycles", severity: "error", from: {}, to: { circular: true } },
  ],
  options: { tsPreCompilationDeps: true }, // also see type-only imports
};
```

### Alternatives that overlap with it

Pick one import-rule engine as the gate. Running several duplicates config and gives agents more files to edit (inference).

| Tool | Example rule | Limits | Upkeep and licence | Ways around it |
| :- | :- | :- | :- | :- |
| [eslint-plugin-boundaries](https://www.jsboundaries.dev/docs/overview/) (acc.) | Only `repository` elements may import the database package | Needs correct folder classification. Works per file, so no "through any chain" rule found | [7.4.5](https://github.com/javierbrea/eslint-plugin-boundaries/releases/tag/v7.4.5), 2026-11-25, MIT. Declares ESLint 6 or later | ESLint comments, config, `boundaries/ignore` |
| [eslint-plugin-import-x](https://github.com/un-ts/eslint-plugin-import-x) (acc.), a fork of eslint-plugin-import | `no-restricted-paths`: files in `client` may not [import from `server`](https://github.com/un-ts/eslint-plugin-import-x/blob/master/docs/rules/no-restricted-paths.md) (acc.) | Ban list, not default deny | [4.20.4](https://github.com/un-ts/eslint-plugin-import-x/releases/tag/v4.20.4), 2026-12-19, MIT. Declares ESLint 8.57, 9 and 10 | ESLint comments, config |
| [Nx module boundaries](https://nx.dev/docs/technologies/eslint/eslint-plugin/guides/enforce-module-boundaries) (acc.) | Projects tagged `scope:web` may depend only on `scope:shared` | Works between Nx projects, not folders inside one. Heavy for a small app (inference) | [24.1.1](https://www.npmjs.com/package/nx) (npm), 2026-12-03, MIT. The separate conformance rules are [promoted with the Enterprise plan](https://nx.dev/pricing) (acc.) | Retagging a project, ESLint comments, the `allow` list |
| [ArchUnitTS](https://github.com/LukasNiessen/ArchUnitTS) (acc.) | A test asserting `src/routes` does not depend on `src/db`; also file size and class cohesion | See the defaults table above. Rules live in test files, which agents edit all day | [2.6.0](https://github.com/LukasNiessen/ArchUnitTS/releases/tag/v2.6.0), 2026-12-21, MIT | Skip or edit the test, or allow empty matches |
| [ts-arch](https://github.com/ts-arch/ts-arch) | Same style as above | Published on npm as `tsarch` | Last release [2024-12-23](https://github.com/ts-arch/ts-arch/releases/tag/v5.4.1), MIT. Avoid for new work (inference) | As above |
| [Sheriff](https://sheriff-arch.github.io/sheriff/docs/dependency-rules) (acc.) | Modules tagged `type:ui` may not reach `type:data`; other code may use only a module's `index.ts` | The CLI [starts from entry files](https://sheriff-arch.github.io/sheriff/docs/cli) (acc.), so code not reached from them may go unchecked (inference). Starter config lets untagged modules reach each other | [0.21.1](https://github.com/sheriff-arch/sheriff/releases), 2026-11-21, MIT. Recently renamed: the old `@softarc` packages are deprecated | Config; untagged modules |
| [Biome](https://biomejs.dev/linter/rules/no-private-imports/) (acc.) | Exports marked `@package` stay inside their folder | That rule ignores dynamic `import()` and `require()`. [`noRestrictedImports`](https://biomejs.dev/linter/rules/no-restricted-imports/) accepts path patterns (acc.), so per-folder settings could approximate layer bans (inference). Fuller boundary rules need a [third-party or custom plugin](https://biomejs.dev/linter/plugins/) (acc.) | [2.6.11](https://github.com/biomejs/biome/releases), 2026-12-12, MIT or Apache-2.0 | [`biome-ignore` comments](https://biomejs.dev/analyzer/suppressions/) (acc.), which need only a reason |

Published CI timing: none in the pages read. I did not search for it separately.

### ESLint and custom rules (recommended)

ESLint covers what import graphs cannot see: patterns inside a file.

- **Express example:** use [`no-restricted-syntax`](https://eslint.org/docs/latest/rules/no-restricted-syntax) (acc.) to ban computed `import()` calls, or to ban `res.json()` outside the routes folder.
- **React example:** ban direct `fetch` in components so all calls go through one typed API client.
- **Complexity:** the built-in [`complexity`](https://eslint.org/docs/latest/rules/complexity) rule defaults to 20 paths per function, and [`max-lines`](https://eslint.org/docs/latest/rules/max-lines) to 300 lines per file (both acc.). They limit size, not bad design. An agent can satisfy them by splitting code pointlessly (inference).
- **Cannot enforce:** meaning. A renamed or wrapped call can slip past a pattern (inference).
- **How an agent could dodge it:** `eslint-disable` comments, config edits, or the [bulk suppressions file](https://eslint.org/docs/latest/use/suppressions) (acc.).
- **Prevention:** run with [`--no-inline-config` and `--max-warnings 0`](https://eslint.org/docs/latest/use/command-line-interface) (acc.), and fail CI if `eslint-suppressions.json` exists. With inline config off, an exception needs a change to a protected file.
- **Other tools' comments:** the built-in [`no-warning-comments`](https://eslint.org/docs/latest/rules/no-warning-comments) rule can ban chosen phrases anywhere in a comment (acc.). Point it at `Stryker disable`, `v8 ignore`, `istanbul ignore`, `@public` and `@lintignore` (inference; test it first).

### Dead code and duplication (second wave)

| Tool | What it catches | What it misses | Upkeep, licence, speed | Ways around it |
| :- | :- | :- | :- | :- |
| [knip](https://knip.dev/reference/issue-types) (acc.) | Unused files, exports and dependencies, for example an abandoned second API client. Cycles are found but [only warn by default](https://knip.dev/reference/issue-types) | Not a layer checker. Code that is used but in the wrong place | [6.57.0](https://github.com/webpro-nl/knip/releases), 2026-12-19, ISC. No timing in the pages read. No ESLint or TypeScript range declared | A [`@public` tag](https://knip.dev/reference/jsdoc-tsdoc-tags) (acc.) hides an unused export; config ignores |
| [jscpd](https://github.com/kucherenko/jscpd) (acc.) | Copied blocks, for example the same validation in two routes. Can [fail only on new copies compared with the base branch](https://github.com/kucherenko/jscpd/blob/master/docs/rust.md) (acc.), with no baseline file to tamper with | Same idea written differently, apart from an experimental mode | [5.4.4](https://github.com/kucherenko/jscpd/releases/tag/v5.4.4), 2026-12-17, MIT. [84 ms on a 547-file sample](https://github.com/kucherenko/jscpd#benchmark) (vendor claim, acc.) | Config thresholds and ignore patterns |

### API and database contracts (recommended)

These stop a quiet change to the shape of the system, which import rules cannot see.

**API**

1. Generate an OpenAPI file from the route schemas, for example with [zod-to-openapi 9.3.0](https://www.npmjs.com/package/@asteasolutions/zod-to-openapi) (npm, 2026-12-15, MIT).
2. Commit it, regenerate it in CI, and fail if the two differ.
3. Compare it with the base branch using [oasdiff](https://github.com/oasdiff/oasdiff) ([1.46.0](https://github.com/oasdiff/oasdiff/releases/tag/v1.46.0), 2026-12-16, Apache-2.0). Its [GitHub Action](https://github.com/oasdiff/oasdiff-action) (acc.) can fail on breaking changes; an approval gate is a paid extra.

- **Example:** removing a field from `GET /api/tasks/{id}` fails CI.
- **Limits:** it checks the description, not the running server. Test real responses against it with [express-openapi-validator 5.9.0](https://www.npmjs.com/package/express-openapi-validator) (npm, 2026-12-21, MIT). A route missing from the spec needs a small custom test that lists registered routes (inference).
- **Ways around it:** [ignore files](https://github.com/oasdiff/oasdiff/blob/main/docs/IGNORING-CHANGES.md) and severity settings (acc.). Protect both, plus the committed spec.

**Database**

- **Drizzle:** [`drizzle-kit generate`](https://orm.drizzle.team/docs/drizzle-kit-generate) writes a migration when the schema and last snapshot differ, so CI can run it and fail if files change (inference). [`drizzle-kit check`](https://orm.drizzle.team/docs/drizzle-kit-check) tests only the consistency of the migration history (both acc.). Latest stable is [0.31.11](https://www.npmjs.com/package/drizzle-kit) (npm, 2026-09-21, MIT).
- **Prisma:** [`migrate diff`](https://www.prisma.io/docs/cli/migrate/diff) compares two schema sources, but does not show features Prisma lacks, such as views and triggers (acc.). The registry's default Prisma version was [a release candidate, 8.0.0-rc.45](https://www.npmjs.com/package/prisma) (npm, 2026-12-17), so pin it deliberately.
- **Postgres migrations:** [Squawk](https://www.squawkhq.com/docs/rules) flags risky statements such as dropping a column (acc.). [2.75.0](https://www.npmjs.com/package/squawk-cli) (npm, 2026-12-07), Apache-2.0 or MIT. A [`squawk-ignore` comment](https://www.squawkhq.com/docs/cli) turns it off (acc.), so scan for that text.
- **Atlas:** migration checks are listed under the [Pro plan, $9 per developer per month plus usage](https://atlasgo.io/pricing) (acc.). Not needed at this size (inference).
- **Limit of all of these:** they show that the schema changed, not whether the change was wise. Route schema changes to the owner.

## Part B: do the tests catch bugs?

### StrykerJS mutation testing (recommended)

Stryker plants small faults, such as turning `>` into `>=`, and checks that some test fails.

**Evidence.** A [study of almost 15 million mutants](https://arxiv.org/abs/2103.07189) (2021-03-12) found that mutants were linked to real faults, and that developers shown them wrote more and better tests. It studied human developers, not agents.

**Upkeep.** [10.2.0](https://github.com/stryker-mutator/stryker-js/releases/tag/v10.2.0), 2026-12-18, Apache-2.0. Use 10.1 or later with Vitest 5: on 10.0.0, [nested tests were not run against mutants](https://github.com/stryker-mutator/stryker-js/issues/6263), so mutants wrongly survived (closed 2026-10-23).

**What it can enforce.** A build fails when the score drops below [`thresholds.break`](https://stryker-mutator.io/docs/stryker-js/configuration/) (acc.). That setting is off by default. Example: if a login service's expired-session check can be reversed with no test failing, the mutant survives and lowers the score.

**What it cannot do:**

- Run Playwright tests, according to [Sentry's report](https://blog.sentry.io/mutation-testing-js-sdks/) (2024-08-23). Vitest [browser mode](https://stryker-mutator.io/docs/stryker-js/vitest-runner/) is also unsupported (acc.). Browser-only coverage therefore counts for nothing.
- Find related tests that reach the server only over HTTP, unless [`vitest.related` is set to false](https://stryker-mutator.io/docs/stryker-js/vitest-runner/) (acc.).
- Reach 100% in general. Some mutants [behave identically to the original](https://stryker-mutator.io/docs/stryker-js/disable-mutants/) (acc.).

**Running cost.** The best published figure found is Sentry's, from 2024: [20 to 25 minutes for larger packages, and 35 to 45 minutes for a full CI run](https://blog.sentry.io/mutation-testing-js-sdks/) (2024-08-23). They judged that too slow for each pull request and ran it weekly. Their repo is far larger than a new small app. Moving one package from Jest to Vitest cut its run from 60 to 25 minutes.

**Incremental mode.** Stryker [reuses earlier results](https://stryker-mutator.io/docs/stryker-js/incremental/) and tests only mutants affected by code or test changes. Vitest and Jest have full support. It does not notice changed dependencies, environment variables, snapshots or other files (all acc.).

Suggested set-up (inference):

1. On pushes to `main`, run incremental mode and save the result file to the Actions cache.
2. On pull requests, restore that cache and run incremental mode over the full source set. Do not mutate only the changed source files: that would miss a pull request that only weakens tests.
3. Run a full `--force` pass nightly or weekly.
4. Never commit the result file. GitHub [stops pull-request runs writing to the main branch's cache](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) (acc.), so an agent cannot alter it that way.
5. Add a small script that compares the JSON report with the one from `main` and fails on any new surviving, uncovered or ignored mutant, anywhere in the repo. Checking only changed files would miss weakened tests, and a repo-wide average can hide one badly tested feature.
6. Use `--force` on pull requests that touch shared test helpers, set-up files, snapshots, the lockfile or test config. Incremental mode could otherwise reuse results that are no longer true.

**How an agent could dodge it.** [`// Stryker disable` comments](https://stryker-mutator.io/docs/stryker-js/disable-mutants/), excluded mutators and ignore plugins (acc.). Ignored mutants do not lower the score. I found no setting that forbids the comments, so ban them with a lint rule and count ignored mutants. Other routes are lowering the threshold or narrowing `mutate`.

### Supporting checks

| Check | What it adds | What it misses | Status | Ways around it |
| :- | :- | :- | :- | :- |
| [Vitest ESLint plugin](https://github.com/vitest-dev/eslint-plugin-vitest) (acc.) | Fails tests with [no assertion](https://github.com/vitest-dev/eslint-plugin-vitest/blob/main/docs/rules/expect-expect.md), focused tests and disabled tests. Set disabled tests to `error`; the recommended config only warns | `expect(true).toBe(true)` passes the no-assertion rule | [1.6.28](https://www.npmjs.com/package/@vitest/eslint-plugin) (npm), 2026-10-22, MIT. Declares ESLint 8.57+ and TypeScript 6+ | ESLint comments unless inline config is off |
| Coverage on changed lines with [diff_cover](https://github.com/Bachmann1234/diff_cover) (acc.) | Fails if, say, under 90% of changed lines ran. Reads LCOV reports | A line can run with nothing checked | [12.0.0](https://github.com/Bachmann1234/diff_cover/releases/tag/v12.0.0), 2026-12-04, Apache-2.0. A Python tool | `--exclude`, [coverage ignore comments](https://vitest.dev/guide/coverage) (acc.) |
| [Vitest coverage thresholds](https://vitest.dev/config/coverage) (acc.) | Minimums overall or per file, no extra tool | As above; not limited to changed lines | Part of [Vitest 5.1.2](https://www.npmjs.com/package/vitest) (npm), 2026-11-25, MIT | Lowering the number |
| GitHub's [coverage rule](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) (acc.) | Blocks merges on low coverage or a drop | Needs GitHub Code Quality, which [personal repos cannot enable](https://docs.github.com/en/billing/concepts/product-billing/github-code-quality) (acc.) | Public preview | Repository settings, if the agent is an admin |
| Property-based tests with [fast-check](https://fast-check.dev/docs/introduction/) (acc.) | Tries [many generated inputs](https://fast-check.dev/docs/introduction/why-property-based/). Example: any valid task, saved then loaded, comes back unchanged | Finds nothing if the stated property is weak. It cannot force agents to write good ones | [5.0.1](https://github.com/dubzzz/fast-check/releases/tag/v5.0.1), 2026-12-17, MIT. Needs Node 22.12+ | Narrow the generated inputs or cut the number of runs |

Changed-line coverage becomes less useful once Stryker runs per pull request, because Stryker already reports uncovered mutants (inference). It is a cheap fallback if Stryker gets slow.

## Part C: stopping agents switching the checks off

### What GitHub does and does not offer a personal public repo

This table assumes the repo belongs to a personal account. Under an organisation, team reviewers by file path and GitHub Code Quality on public repos also become possible, according to the pages cited here.

| Control | Useful here? |
| :- | :- |
| [Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) (acc.) | **Yes.** Free on public repos |
| [Code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) (acc.) | **Yes, the main control.** GitHub reads the file from the base branch, so a pull request cannot remove its own reviewer |
| [Workflows permission](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app) for GitHub Apps (acc.) | **Yes.** Editing `.github/workflows` needs this separate permission, so do not grant it to the agent's app |
| [Path-blocking push rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) (acc.) | No. Private and internal repos on paid plans only |
| Required workflows held in another repo | No. [Set at organisation or enterprise level](https://docs.github.com/en/enterprise-cloud@latest/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) (acc.) |
| Required reviewers by file path | No. The reviewer [must be an organisation team](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) (acc.) |

### Running config from the base branch: useful, but not enough alone

- A normal `pull_request` run uses the [workflow file from the pull request's own merge commit](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target) (acc.). An agent could change both the config and the step that loads the trusted copy.
- `pull_request_target` uses the default branch's workflow, but GitHub has [blocked it by default on public repos since 2026-12-02](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2) (2026-11-02). Do not opt out in order to run tests: doing so would run pull-request code with elevated trust.
- **So (inference):** protect the workflow with code owners first. Then have it copy each tool's config from the base branch, so a config edit takes effect only after the owner merges it. Call tools directly, not through `package.json` scripts the agent can edit.

### Required settings

1. **Give the agent its own GitHub identity,** without admin or bypass rights. [Authors cannot approve their own pull requests](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews) (acc.). If the agent uses the owner's account, the owner cannot approve its work, and the agent can change the rules (inference).
2. **Require a pull request, code-owner review and fresh approval after new commits.**
3. **Own every file that can weaken a check:** `.github/**` including the code-owners file, `package.json`, the lockfile, `tsconfig*.json`, all lint, dependency-cruiser, Vitest and Stryker config, custom rules, the committed API spec, the database schema and migrations, and any baseline or suppression file.
4. **Make one final required job** that always runs and fails unless every other job succeeded. GitHub counts a [conditionally skipped job as a success](https://docs.github.com/en/pull-requests/reference/status-checks) (acc.).
5. **Pin the required check's source to GitHub Actions.** Otherwise anyone with write access [can set a check's status](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) (acc.).
6. **Fail on suppression text** in any changed file, including `@ts-ignore`, `@ts-nocheck` and the comments listed above.
7. **Report changed and deleted tests.** Test files cannot all be owner-reviewed without defeating the goal. Highlight removed assertions, and keep a few login and permission acceptance tests in owned files (inference).

`[skip ci]` is not a loophole when checks are required: the checks [stay pending and block the merge](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/skip-workflow-runs) (acc.).

**Trade-off (inference):** new packages and schema changes will need the owner's approval. In a small app, that is the right place to spend limited review time.

### Package-name traps for agents

An agent guessing names could install the wrong thing (npm, 2026-12-21):

- [`oasdiff`](https://www.npmjs.com/package/oasdiff) is an empty placeholder. Use the project's GitHub Action.
- [`diff-cover`](https://www.npmjs.com/package/diff-cover) is a separate port in TypeScript. The tool described above is the [Python package](https://pypi.org/project/diff-cover/).
- [`atlas`](https://www.npmjs.com/package/atlas) has not been updated since 2017 and does not appear to be the database tool.

## Recommended starting set

This section is inference built on the evidence above.

| Order | Add | Gate on every pull request |
| :- | :- | :- |
| 1 | GitHub ruleset, code owners, separate agent identity, one final required job | Protected files need the owner |
| 2 | TypeScript 6.0.x in strict mode, ESLint 10, typescript-eslint, Vitest ESLint plugin | No errors, warnings, inline disables or suppressions |
| 3 | dependency-cruiser with an allowlist | No unlisted dependency direction, cycle or baseline |
| 4 | Committed OpenAPI spec and database migrations, regenerated and compared | No unexplained difference; breaking changes go to the owner |
| 5 | StrykerJS with Vitest, incremental on pull requests, full run nightly or weekly | Score floor, plus no new surviving, uncovered or ignored mutants anywhere compared with `main` |

**Start on day one.** An empty repo needs no baselines, which removes a common escape route.

**Choosing the score floor.** I found no evidence for one correct number. Measure the first few features, set the floor just below that, and only raise it. Hold login and permission code to a stricter standard.

**Prove the gates work.** Before trusting them, open test pull requests that each break one rule: a forbidden import, a new unlisted folder, a disable comment, a deleted assertion, a lowered threshold and a skipped job. Each should be blocked.

**Add later if needed:** jscpd or knip once clutter appears, fast-check for parsing and permission logic, and changed-line coverage if Stryker becomes slow.

**Leave out for now:** Nx, Sheriff, ArchUnitTS, ts-arch and eslint-plugin-boundaries, because they overlap with dependency-cruiser. Biome can format code, but it does not replace the layer rules.

## What no tool found can check

All of this section is inference.

- **Whether the tests describe the right behaviour.** If an agent writes wrong code and tests that agree with it, coverage and mutation scores can both be perfect.
- **Whether a requirement is missing.** Nothing can mutate code that was never written.
- **Business logic in the wrong permitted place.** A pricing rule inside a route handler uses no forbidden import.
- **Hidden coupling.** Two modules can share a database table, a string key or an HTTP call without importing each other.
- **A poor design that obeys every rule,** such as a second way of doing something, a needless layer or a misleading name.
- **Whether a rule change is sensible.** Tools can send it to the owner but cannot judge it.
- **Complete security.** For example, a query that forgets to check who owns a record can pass every check here unless someone writes that test.

The best partial answer is a short set of acceptance tests written or approved by the owner, in files the agent cannot change without approval, covering login, permissions and each feature's main promise.

## Not verified

- Nothing was installed or run. The config example is a sketch, and tool combinations are untested.
- Whether code-owner review still blocks when the required approval count is zero. If it does, ordinary pull requests could merge without review while protected files still wait for the owner. The [API has separate settings for each](https://docs.github.com/en/rest/repos/rules) (acc.), but I found no statement about combining them. Test this first.
- The exact refusal when an app without the Workflows permission pushes a workflow change.
- CI timing for a small Express and React app. A search found no StrykerJS figure for an app this size. I did not search separately for the other tools.
- Whether `no-warning-comments` catches every suppression form.
- How well mutation testing resists agents that write tests only to kill mutants. I did not search for studies of this.
