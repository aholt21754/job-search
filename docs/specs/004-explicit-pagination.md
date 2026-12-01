# Paginate GitHub REST calls explicitly

Issue: #4
Related ADRs: [ADR-0002](../adr/0002-spec-driven-workflow-with-github-issues.md)

## Problem / Goal
The GitHub client (`scripts/workflow/github.py`) lists issues, sub-issues and timelines with
`gh api --paginate --slurp`. In some environments, including Claude Code cloud sessions, `--paginate` can stop
after the first page without an error. Past 100 items (tasks, a feature's sub-issues, or a task's timeline
events), `report.py` and `check_backlog.py --github` would then undercount without saying so, and the
report's numbers could not be trusted. The `/sync-backlog` skill has the same problem in its own `gh api` call.

Goal: every list call fetches every page, or fails loudly. Never return a partial list.

## Requirements
1. WHEN the client lists a collection THEN the system SHALL request it page by page with `per_page=100&page=N`,
   starting at `page=1`, and SHALL NOT pass `--paginate` or `--slurp` to `gh api`.
2. WHEN a page holds fewer than 100 items (including an empty page) THEN the system SHALL stop and return the
   items of all pages fetched, in order.
3. WHEN a page holds exactly 100 items THEN the system SHALL request the next page.
4. WHEN the issues list is filtered to exclude pull requests THEN the system SHALL decide whether to stop
   based on the raw page size, before filtering.
5. WHEN a page's response is not a JSON list THEN the system SHALL raise an error naming the endpoint and page.
6. WHEN a collection would need more than 100 pages THEN the system SHALL raise an error naming the endpoint,
   instead of returning a partial list.
7. WHEN a `gh api` call fails on any page THEN the system SHALL raise an error, as it does today.
8. WHEN the `/sync-backlog` skill lists features THEN its instructions SHALL fetch pages explicitly the same way
   (stop at a page with fewer than 100 items), with no `--paginate`.
9. WHEN `--paginate` appears in `scripts/` or `.claude/commands/` THEN the tests SHALL fail.

## Out of Scope
- Other `gh api` calls that fetch a single object (for example `issue(n)`).
- Retries, rate-limit handling or caching.
- Moving `/sync-backlog`'s manual comparisons into code (a possible separate feature).
- Changing what the report or the checks compute.

## Design
- `scripts/workflow/github.py`:
  - `PER_PAGE = 100`, `MAX_PAGES = 100`.
  - `_list(path)` adds `&page=N` (or `?page=N` if the path has no query) and calls `_api(path)` without
    `--paginate`/`--slurp`, once per page. Each response must be a list (otherwise `RuntimeError`).
    It stops at the first page with fewer than `PER_PAGE` items, and raises `RuntimeError` if it passes `MAX_PAGES`.
  - The callers (`issues`, `sub_issues`, `timeline`) keep `per_page=100` in their paths and are otherwise
    unchanged. `issues()` still drops pull requests after `_list` returns, so the stop rule sees raw page sizes.
- `tests/test_github.py`: replace the `--paginate`/`--slurp` assertions. Use a runner that returns a scripted
  page per call, with made-up items. Cover: one short page, exactly 100 then empty, 100 then short, a page
  full of pull requests, a non-list page, the page limit, and a failure on page 2.
- `.claude/commands/sync-backlog.md` step 2: fetch `...&per_page=100&page=1`, then `page=2`, and so on, until a
  page has fewer than 100 items.
- A test that scans `scripts/**/*.py` and `.claude/commands/*.md` for `--paginate` (requirement 9).
- `CLAUDE.md` Gotchas: one line saying `gh api --paginate` can stop after one page in cloud sessions; page explicitly.
- No new libraries; no ADR needed (the change is internal to one module and easy to reverse).

## Tasks
- #TBD Explicit page-by-page fetching in the GitHub client, with tests
- #TBD Explicit paging in /sync-backlog, a no-`--paginate` guard test, and a CLAUDE.md gotcha

## Acceptance Criteria
- [ ] `scripts/workflow/github.py` makes no `--paginate` or `--slurp` calls, and its tests cover requirements 1–7.
- [ ] A made-up 250-item collection is returned in full over 3 calls; a 100-item collection over 2 calls.
- [ ] A malformed page and the page limit both raise errors naming the endpoint.
- [ ] `/sync-backlog` pages explicitly, and the guard test fails if `--paginate` is added back.
- [ ] `python -m unittest discover -s tests -t . -v`, `check_backlog.py --github` and `check_personal_data.py` pass.

## Open Questions
- None.
