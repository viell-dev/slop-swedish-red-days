# Swedish Red Days — Repository

AI agents write and maintain this project, including its code, tests, documentation, issues,
deployments, and releases; no person reviews the code.

See [README.md](README.md) for project description, holidays list, setup, and usage.

## Scope and Status

The project is a single Cloudflare Worker that serves Swedish public holidays (allmänna helgdagar)
as an iCalendar feed. Version 1.0.0 is considered final: the holiday rules are historically accurate
for every year the API can emit, so no further feature work is expected. Expected maintenance is:

- Changes to Swedish public holiday law; `docs/legal-background.md` says what to update.
- Security updates to dependencies.
- Compelling issues opened by users.

Frontends, databases, non-public-holiday observances, and other countries are out of scope unless a
scope decision recorded in an issue says otherwise.

## Tech Stack

- **Runtime:** Cloudflare Workers
- **Language:** TypeScript (strict, ESNext)
- **Date handling:** `temporal-polyfill` (TC39 Temporal API)
- **iCal generation:** `ical-generator`
- **Package manager:** pnpm
- **Bundler:** Wrangler (Cloudflare's bundler for Workers)

## Code Layout

```
src/
  main.ts               # Worker entry point (fetch handler)
  config.ts             # Env type + year range from YEARS_BACK/YEARS_FORWARD
  holidays/
    types.ts            # Holiday interface
    easter.ts           # Easter Sunday via Anonymous Gregorian algorithm
    swedish-red-days.ts # All 13 Swedish public holidays per year
  calendar/
    ical.ts             # Converts Holiday[] to iCal string
tests/                  # Mirrors src/ with *.test.ts files
docs/                   # Holiday date math and legal background
```

Test files live in `tests/`, mirroring the `src/` layout (e.g. `src/config.ts` is tested by
`tests/config.test.ts`).

## Conventions

- Linting: oxlint runs first (fast), then eslint with oxlint-covered and prettier-covered rules
  disabled.
- Prettier: all defaults except `printWidth: 100`.
- All source imports use `.js` extensions (ESM).
- Holiday dates use `Temporal.PlainDate`, converted to `Date` only at the iCal boundary.

## Public API Rules

- The Worker is public at `https://swedish-red-days.me-cloudflare-447.workers.dev/`.
- Query params override environment variables.
- `lang` is permissive: unsupported values fall back to `both`.
- `years_back` and `years_forward` are strict public inputs: they must be integers in `0..25`.
- Invalid `years_back` or `years_forward` values must return `400 Bad Request`, not silently fall
  back.
- Boolean query params may be valueless, for example `?skip_weekends`.

## Behavior Expectations

- Holiday output must be chronologically ordered before iCal generation.
- `SKIP_WEEKENDS` supersedes `INCLUDE_SUNDAYS`.
- Avoid changing holiday names or date rules without updating tests and README examples.

## CI and Workflows

- `.github/workflows/ci.yml` runs lint, typecheck, and tests on every push and pull request.
- `.github/workflows/smoke.yml` verifies the live endpoint on a weekly schedule: correct
  `Content-Type`, expected events for the current year, and `400` on invalid input. It can also be
  run manually from the GitHub Actions tab or with `gh workflow run smoke.yml`.
- `pnpm run format` applies Prettier to the whole repo; CI checks do not enforce or apply
  formatting.

## Working Rules

- Update co-located tests with every behavior change.
- Run `pnpm run lint`, `pnpm run typecheck`, and `pnpm test` before considering work complete.
- Keep `README.md` in sync with the public API, deployment URL, and configuration behavior.
- Keep `README.md` end-user facing (subscribers and self-hosters). Contributor and operational
  notes such as CI details, workflow dispatch, and tooling internals belong in this file instead.
- Keep release-facing docs such as `COPYING.md`, `CHANGELOG.md`, and `.dev.vars.example` in sync
  when relevant.
- Do not edit generated or dependency directories such as `.wrangler/` or `node_modules/`.
- Ignore unrelated local changes unless the task explicitly requires them.

## Deployment and Releases

- Every merge to `main` deploys production through Cloudflare's GitHub integration; its "Workers
  Builds" check on the merged commit reports the result. Treat merging as releasing to every
  subscriber, and confirm the check and the live endpoint afterwards (run `smoke.yml` manually).
- Keep the Worker name, the live URL, and the event UID format stable: subscribers' calendars depend
  on them.
- Releases use SemVer tags without a `v` prefix (for example `1.0.0`), a matching `CHANGELOG.md`
  section moved out of `## Unreleased`, and a GitHub release titled `<version> — Swedish Red Days`
  with that section as its notes. Tag only a commit on `main` whose CI passed.
- Before merging a change that substantially alters the feed's events, parameters, or calendar
  behavior, have a person try a candidate build in their own calendar app and record the result in an
  issue.

## Repository Workflow

- `main` is protected: changes land through pull requests with passing CI, and nobody bypasses the
  rule. Branch from `main` with a short kebab-case name.
- Merge with **rebase and merge** to keep history linear; the repository allows only that method.
- Every issue and pull request gets one `Type:` label and at most one `Status:` label.
  `Needs: Owner` marks requests only the repository owner can answer and `Needs: Human` marks
  requests any suitable person can answer; assign the person asked. `.github/labels.json` defines
  the labels; when it changes, update the repository's labels to match.
- `.github/dependabot.yml` enables security updates only; version-update pull requests are disabled.
