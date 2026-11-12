# Plan: Defenses against mutable project-index task references

## Context

Vikunja PR [go-vikunja/vikunja#2700](https://github.com/go-vikunja/vikunja/pull/2700) - which would presumably add a stable, immutable, API-friendly task reference - may not be accepted upstream. If that's the outcome, the only human-readable task identifier visible in the UI and mobile app remains `Project.identifier + "-" + Task.index` (e.g. `CUST-21`), or bare `#21` when no identifier is set on the project.

That identifier is **mutable**:

- Indices are allocated as `MAX(current indices in project) + 1` (`repos/vikunja/pkg/models/tasks.go:860`).
- A task moving between projects gets a fresh `MAX + 1` in the destination - it does not carry its old index.
- Emptying a project resets `MAX = 0`, so the next task created reuses index `1`.
- Live observed in `docs/vikunja-task-identifiers.md` lines 64-72: `TAL-1` rotated to a different task within minutes of moving + recreating.

Today the `/tal` skill already emits only global `id` values and full URLs, but users will increasingly see `PROJ-N` forms - in the Vikunja UI heading, in the mobile app, when receiving a task reference from someone else - and will paste them back. The skill currently has no logic to handle this safely. There is also one existing footgun: `complete-and-label.md:113-119` and `sync-slack.md:368` use bare `#N` notation to mean **global ID**, which collides with Vikunja UI's `#N` notation for **project index**. Same shape, different semantics.

A `GET /api/v1/projects/{project}/tasks/by-index/{index}` endpoint landed in Vikunja `main` on 2026-04-11 (verified at `repos/vikunja/pkg/routes/api/v1/task_by_index.go`), but is not yet released to Vikunja Cloud. Note: that endpoint is keyed on numeric project ID + index - **it is not a `PROJ-N` resolver.** Clients still have to tokenize and look the project up first. The resolver design is therefore the same before and after release; only the inner lookup shape changes.

**Critical platform constraint (Vikunja Cloud, observed 2026-05-11):** Vikunja Cloud enforces `Project.identifier` uniqueness **globally across all users on the platform**, not just within a user's own projects. The model-level uniqueness check at `repos/vikunja/pkg/models/project.go:992-1004` reads as user-scoped, but the production constraint is platform-wide. Confirmed empirically: `INBOX` and `PER` were both rejected (HTTP 400 / code 3007) on the user's `cloud` slug because other users had already claimed them. This raises the collision rate at auto-derive time from "rare" to "frequent on common short prefixes" and motivates a personal-namespace convention (see Phase 5). Self-hosted Vikunja may differ - do not assume global uniqueness universally.

This has been reported upstream as [go-vikunja/vikunja#2745](https://github.com/go-vikunja/vikunja/issues/2745) (filed by the user, 2026-05-11). The proposed fix is to scope the uniqueness check to `(owner_id, identifier)` and enforce it as a DB-level unique index. If accepted and released to Vikunja Cloud, the `prefix_namespace` defense becomes optional rather than necessary. Given the multi-month uncertainty, we ship the defense now and treat the upstream fix as the eventual relaxation path.

**Current state (2026-05-11):** The user has already set prefixes on every existing project in their `cloud` slug. The Phase-1 "warn on prefix-less projects" feature is therefore lower urgency in practice, though still worth shipping as a defensive convention for the framework and for future projects. Phase 6 (CSS retirement) becomes more urgent rather than less - the user already has prefixes the hidden `.title.task-id` heading would now display usefully.

The intended outcome is a small, defensive set of conventions and skill changes that let users freely encounter `PROJ-N` references in the wild without any chance of those references being silently misinterpreted as durable handles.

## User decisions (locked)

1. **Existing prefix-less projects**: warn on each interaction. No auto-migration, no force-migration, no docs-only. Users migrate when they choose.
2. **PROJ-N as input**: resolve to global ID immediately, but echo back as `PROJ-N (URL)` in user output for click-to-browser convenience. Never use `PROJ-N` as if it were a durable handle.
3. **CSS rule** (`docs/vikunja-ui-tweaks.md`, Stylish/Stylus recipe only): retire / deprecate as prefixes spread.
4. **Auto-create new projects**: derive a prefix from the title, propose it in the create paraphrase, allow user override before confirm. Apply uniqueness conflict handling.

## Strategy: four layers of defense

1. **Auto-set a prefix on new tal-managed projects** (derived from title, propose+confirm+override). Warn but do not block on existing prefix-less projects.
2. **Treat `PROJ-N` as input only.** Resolve once on receipt via API, immediately use the global ID for all storage / API calls / persistence. Echo `PROJ-N (URL)` in user-facing output where the prefix exists.
3. **Disambiguate skill output.** Never use bare `#N` to mean global ID anywhere in skill output - the existing collisions at `complete-and-label.md:113-119` and `sync-slack.md:368` are the precedent to fix.
4. **Documentation policy.** Explicit "never persist `PROJ-N` anywhere" rule across `CLAUDE.md`, `docs/task-model.md`, `docs/vikunja-task-identifiers.md`, and the sync references. The `tal-meta` block does NOT gain a `prefix:` field - `Project.identifier` is the source of truth.

## Phased implementation

The change order matters: docs and existing-collision fixes first, then additive resolver, then output-policy cascade, and finally the auto-prefix behavioural change. Each phase is independently revertible.

### Phase 1 - Documentation (no behaviour change yet)

**`/Users/brettrandall/src/task-a-llama/CLAUDE.md`** - "Task ID system" section (lines 132-161):

- Reaffirm "global `id` is canonical."
- Add the never-persist rule: `PROJ-N` may appear in user-typed inputs and in user-facing output, but must never be written to: `tal-meta` blocks, `tal-linear-meta` / `tal-slack-meta` / `tal-gmail-meta` blocks, `MEMORY.md`, comments, descriptions, or any cache file under `~/.config/task-a-llama/`.
- **Fact correction**: the merged endpoint is `GET /projects/{id}/tasks/by-index/{index}` (numeric project ID + index), not `/tasks/by-ref/PROJ-N`. The current text refers to PR #2694's proposed shape, which is not what landed. Update the reference accordingly and link to PR #2700 status.
- Document the auto-prefix policy for new projects (forward-pointer; see Phase 5).

**`/Users/brettrandall/src/task-a-llama/docs/vikunja-task-identifiers.md`**:

- Update "The proposed by-ref endpoint" section (lines 78-87) with the same fact correction. The merged endpoint is `by-index` keyed on numeric project ID, not `by-ref` keyed on `PROJ-N`.
- Add a "Defensive policy" section at the end summarising the four layers above.
- Add a new "Vikunja Cloud: global prefix uniqueness" subsection documenting the platform-wide uniqueness constraint observed 2026-05-11, with the `INBOX` / `PER` rejections as evidence. Note that the model-level check appears user-scoped but Cloud enforces wider. Note self-hosted may differ. Recommend the personal-namespace convention (Phase 5) for Cloud users. Link to the upstream issue [go-vikunja/vikunja#2745](https://github.com/go-vikunja/vikunja/issues/2745) and note that if the fix lands, `prefix_namespace` becomes optional.
- Add prefix-lifecycle notes:
  - Renaming a project does not change its identifier - the prefix becomes the durable human handle independent of title.
  - Archiving does not free the identifier - the uniqueness constraint applies regardless of archived status. Clear the identifier on the archived project if you want the prefix back.
  - Two projects with the same title under different parents still collide on identifier (uniqueness is global per slug, and platform-wide on Cloud).
- Single sentence on mobile: the same `#N` confusion applies in the Vikunja mobile app since it mirrors web UI display.

**`/Users/brettrandall/src/task-a-llama/docs/task-model.md`** - "Task identifiers - stability warning" section (lines 58-90):

- Add the never-persist rule.
- Add an "Output format" subsection: `PROJ-N (URL)` for prefixed, `[Project Title] #N (URL)` for prefix-less, never bare `#N` alone in skill output.
- Reaffirm: the `tal-meta` block does NOT carry a `prefix:` field. `Project.identifier` is the source of truth.
- Cross-reference the new `references/resolve-task-ref.md` (Phase 3).

### Phase 2 - Existing collision fixes (small, isolated)

**`~/.claude/skills/tal/references/complete-and-label.md`** - lines 113-119:

Replace the `#42 #43 #44` example with the new output format. For a project with prefix `MLI`:

```
Mark these 5 tasks done in project "MoneyLion - Ingestion":
  1. MLI-42 follow up on ingestion config
     https://app.vikunja.cloud/tasks/398757
  2. MLI-43 draft security questionnaire response
     https://app.vikunja.cloud/tasks/398758
  ...
Apply this change? (y/N)
```

For a prefix-less example (informative for both cases), use `[Project Title] #N` plus URL.

**`~/.claude/skills/tal/references/sync-slack.md`** - line 368:

`WARN: trigger 177793... is a duplicate of an existing task (task #42).` -> change to either `(task <URL>)` or `(existing task: $WEB_BASE/tasks/42)`. The bare `#42` here means global ID and collides with Vikunja UI notation.

### Phase 3 - New resolver reference (additive)

**`~/.claude/skills/tal/references/resolve-task-ref.md`** (new file):

Specification for tokenising user input into a Vikunja global task ID. Inputs accepted:

| Input | Action |
|---|---|
| `https://<host>/tasks/N` | Extract `N` as global ID. Use directly. |
| Bare numeric `N` (no `#`) | Treat as global ID. |
| `PROJ-N` | Tokenise; resolve `PROJ` -> `project_id`; resolve `(project_id, N)` -> global ID. |
| Bare `#N` (with hash, no prefix) | Ambiguous. Ask the user "which project?" or to paste the URL. Do not guess. |

`PROJ-N` resolution flow:

1. Per-turn cache `prefix_to_project: { "CUST": 47, ... }`. Populate lazily from `GET /api/v1/projects` (already fetched during cwd resolution by `capture.md`; reuse).
2. Tokenise: `PROJ-N` -> uppercase prefix part, integer index part.
3. Look up `project_id`. If prefix not in the cache, the input is not a known Vikunja ref - return "could not resolve `PROJ-N` as a Vikunja task" and stop. **Do not fall through to Linear or any other namespace.**
4. Resolve `(project_id, N)` -> global ID:
   - **Released path** (when Vikunja Cloud has the by-index endpoint): `GET /api/v1/projects/{project_id}/tasks/by-index/{N}`.
   - **Fallback path** (current Vikunja Cloud): `GET /api/v1/projects/{project_id}/tasks?per_page=250` and scan for `task.index == N`. Note: `index` is **not** in Vikunja's filter language vocabulary (`task_collection_filter.go`), so server-side filter is unavailable. Default sort is not guaranteed to be by `index` - do not rely on early-exit. Walk pagination only if `len(response) == 250` and no match yet.
   - Detection: try by-index first; on 404 with body indicating "route not found" (not "task not found"), fall back to scan-and-find. Cache the answer per slug per process.
5. Cache `(project_id, N) -> global_id` for the rest of the turn.

**Linear `ENG-N` namespace separation**: this is the highest-risk failure mode. `tal-linear-meta.linear_identifier: ENG-42` is stored verbatim per `sync-linear.md:114, 304, 458, 460` and printed in sync tally lines. If a user types `complete ENG-42`, the resolver must NOT silently dispatch to whatever Vikunja project happens to have prefix `ENG`. Defenses:

- The resolver only matches `PROJ-N` against the **explicit set of Vikunja prefixes for the current slug** (the `prefix_to_project` cache). If `ENG` is not in that set, return "not a Vikunja task" and stop.
- Linear identifiers in user input are not auto-resolved by the skill - there are no Linear-side mutating operations.
- At auto-prefix derivation time (Phase 5), proactively detect overlap: scan recent task descriptions for `tal-linear-meta` blocks with `linear_team_key` matching the proposed prefix, and warn the user before they confirm.
- Reserve a small set of common Linear prefixes as "do not auto-derive without warning": `ENG`, `INFRA`, `DOCS`, `OPS`, `DESIGN`, `BACK`, `FRONT`, `PROD`. When the derived prefix is in this set AND the user has Linear sync configured, force the user to override or accept with an explicit ack.

### Phase 4 - Output policy (touches several files)

Output-format rule (canonical, to be quoted in `SKILL.md`):

- **Tables / lists**: URL is its own column. PROJ-N (or `[Title] #N` for prefix-less) is the row label. One row, one URL.
- **Prose**: first mention of a task in the response gets `PROJ-N (URL)` (or `[Title] #N (URL)`). Subsequent mentions in the same response use bare `PROJ-N` if a URL appeared within roughly the last 10-15 lines; otherwise repeat the URL.
- **Tally lines** (sync output, paraphrase blocks): bare `PROJ-N` is fine when a URL appears on the same line or in the same logical block.
- **Confirmation paraphrase** (about-to-create state, no global ID exists yet): bare title is fine; no IDs.
- **Error messages**: always include the URL. Errors are when users most need click-through.
- **Never bare `#N` alone** to mean global ID. Always either the URL alone, or the bare numeric (no `#`).

**`~/.claude/skills/tal/SKILL.md`**:

- Add a "Task reference output format" section quoting the rule above.
- Reference `references/resolve-task-ref.md` from the safety-contract section.
- Add the never-persist-PROJ-N rule to "Dual persistence" (lines ~148-170). Confirm the existing MEMORY.md example (line 165) is URL-only; reinforce.

**`~/.claude/skills/tal/references/list-and-filter.md`** - "Presenting results" section (lines ~110-119): show the new column shape with prefix + URL.

**`~/.claude/skills/tal/references/status.md`**: no per-task references currently emitted, but add a count of prefix-less projects so the user has a single number to drive down to zero (this is the audit channel; we don't add a new `bin/` script).

**`~/.claude/skills/tal/references/customer-report.md`**: include `PROJ-N` plus URL on task lines. The user has the option of keeping this view as-is (compact title-only). Flag this in Phase 4 review for confirmation.

**`~/.claude/skills/tal/references/sync-linear.md`, `sync-gmail.md`, `sync-slack.md`, `sync-all.md`**: tally lines must keep source-system identifiers (`[ENG-42]`, gmail thread, slack ts) followed by a Vikunja URL on the same line. No standalone `[ENG-42]` references. Reaffirm: no `vikunja_index` or `vikunja_prefix_id` field is added to the meta blocks.

### Phase 5 - Auto-prefix on new project creation (largest behavioural change)

**`~/.claude/skills/tal/references/capture.md`** - "Project resolution" / "Auto-create" (lines 145-235):

**Personal-namespace convention (Vikunja Cloud)**: because Cloud enforces global identifier uniqueness across all users, plain short prefixes are frequently taken. Recommend (and support in overlay) a `prefix_namespace` token - typically the user's initials, 2-3 chars - that is prepended to every auto-derived prefix on the active slug. Example: `prefix_namespace: BR` -> `BRCUST` instead of `CUST`. This uses 2-3 of the 10-char DB cap and dramatically reduces collision odds on Cloud. Self-hosted slugs can leave it empty.

**Overlay schema addition** (per-slug, optional):

```yaml
# In ~/.config/task-a-llama/overlay.yml
projects:
  # Existing keys: aliases, customer_default
  prefix_namespace: BR     # 0-3 chars; prepended to auto-derived prefixes on this slug
```

If unset, auto-derivation uses the bare topic prefix (suitable for self-hosted). If set, the derived prefix becomes `<namespace><topic>`, truncated to 10 chars.

**Prefix derivation algorithm** (target 4-char topic base, plus optional 0-3 char namespace prefix, leaving room for collision suffix within the 10-char DB cap):

1. NFKC-normalise title; strip whitespace; ASCII-fold (best-effort): `cafe au lait` -> `CAFE AU LAIT`.
2. Tokenise on whitespace and `- _ / .` (so `task-a-llama` -> 3 tokens, not 1).
3. Drop pure-digit tokens unless that empties the list. (`2026 retro` -> `[RETRO]`.)
4. Drop pure stop-word tokens (`THE A AN OF AND FOR TO IN ON AT BY`) unless that empties the list (then restore).
5. If 1 token remains: take first 4 letters; pad with `X` if shorter.
6. If 2+ tokens: take initials, up to 4 letters.
7. Strip non-`[A-Z0-9]` after derivation.
8. If first char is a digit, prepend `P`.
9. Ensure at least 2 chars; pad with `X`.
10. Truncate to 4 chars.

Worked examples (include in the spec):

| Title | Prefix |
|---|---|
| Personal | PERS |
| Customers | CUST |
| MoneyLion - Ingestion | MI -> padded MIXX, or take longer initial -> MLI |
| task-a-llama | TAL |
| The Quick Brown Fox | QBF |
| 2026 retro | RETR |
| cafe au lait | CAL |
| X | XXXX |

Choose between `MIXX` and `MLI` style: prefer the longer-initial variant when 2 tokens give a 2-char result (read better). Codify in the spec.

**Collision handling** (HTTP 400, code 3007, `ErrCodeProjectIdentifierIsNotUnique`, `repos/vikunja/pkg/models/error.go:325`):

- **Pre-flight is unreliable on Vikunja Cloud**: `GET /projects` only returns the caller's own projects, but Cloud enforces uniqueness platform-wide. A pre-flight pass against the caller's own list is still worth doing (it catches the common "I already have a project with this prefix" case for free) but it does NOT prove the identifier is acceptable. The PUT may still 400 with code 3007 on the first try.
- **Trial-and-error loop**: attempt PUT with `BASE`. On 400/3007, retry with `BASE2`, `BASE3`, ... up to `BASE5`. Cap at 5 attempts (each is an HTTP round trip; don't hammer). Show progress to the user (each rejection becomes part of the next paraphrase).
- **User-supplied override**: bounce collisions back to the user with the rejection reason. Do not silently auto-suffix user input - that's the kind of mutation-without-notice the whole defense exists to prevent. Cap at 3 user attempts, then offer "skip prefix for this project (can be set later in Vikunja Settings)".
- **Cloud constraint surfacing**: on first 400/3007 in a session, surface the global-uniqueness explanation so the user understands why their preferred prefix was rejected and how `prefix_namespace` helps. Once per session.
- **Race condition**: between any retry and the eventual successful PUT another client could claim a prefix. The 400 path must still handle - retry with next suffix up to the cap, then surface.

**Linear-collision warning** (Phase 3 detail; trigger here): when the derived prefix matches a known Linear team identifier (`ENG`, `INFRA`, `DOCS`, `OPS`, `DESIGN`, `BACK`, `FRONT`, `PROD`, plus any seen in `tal-linear-meta.linear_team_key` from existing tasks), warn before confirm:

> Note: prefix `ENG` matches a Linear team identifier in your sync history. References like `ENG-42` would be ambiguous. Continue with `ENG`? (y/N)

**Updated PUT body** (line 213):

```json
{
  "title": "T",
  "identifier": "<derived>",
  "description": "<pre># --- tal-meta ...</pre>"
}
```

**Updated paraphrase** (line 208):

> I will create a new Vikunja project named "T" with prefix `XYZ`. Type a different prefix, or `y` to accept, or `n` to skip.

### Phase 6 - CSS retirement

**`/Users/brettrandall/src/task-a-llama/docs/vikunja-ui-tweaks.md`**:

- Add a deprecation notice to "Hide the project-scoped task index" (lines 8-31).
- Rationale: with auto-prefix on new projects and warnings on legacy ones, the heading will increasingly read `PROJ-N` rather than `#N`. Hiding `.title.task-id` then hides useful information. (User has already set prefixes on every existing project in `cloud` as of 2026-05-11, so on that slug the rule is already actively hiding wanted info.)
- **Can land first / immediately**: independent of any skill changes. Recommend doing this in the first PR so the user sees their newly-set prefixes in the UI without waiting.
- Add an audit subsection: paste a `curl` recipe to list projects with empty identifier so users can see what they would gain by removing the rule.

### Phase 7 (optional, deferred)

- A `tal prefixes` operation (read-only) that lists prefix-less projects and shows the auto-derived suggestion for each. Lets users opt in to bulk migration without us writing a migration script. Defer unless the user asks for it.
- Equivalent `bin/` script (`bin/tal-audit-prefixes.sh`): also deferred, lower priority than the in-skill view.

## Critical files to modify

| File | Phase | Change |
|---|---|---|
| `/Users/brettrandall/src/task-a-llama/CLAUDE.md` | 1 | Task ID system section: never-persist rule + by-index endpoint correction |
| `/Users/brettrandall/src/task-a-llama/docs/vikunja-task-identifiers.md` | 1 | Endpoint correction; defensive policy section; lifecycle notes |
| `/Users/brettrandall/src/task-a-llama/docs/task-model.md` | 1 | Output format subsection; `tal-meta` no-prefix-field reaffirmation |
| `~/.claude/skills/tal/references/complete-and-label.md` | 2 | Fix `#42 #43 #44` example (lines 113-119) |
| `~/.claude/skills/tal/references/sync-slack.md` | 2 | Fix `task #42` collision (line ~368) |
| `~/.claude/skills/tal/references/resolve-task-ref.md` | 3 | NEW - resolver spec, Linear separation, by-index probe |
| `~/.claude/skills/tal/SKILL.md` | 4 | Output policy section; never-persist in dual-persistence |
| `~/.claude/skills/tal/references/list-and-filter.md` | 4 | Output format alignment |
| `~/.claude/skills/tal/references/status.md` | 4 | Prefix-less project counter |
| `~/.claude/skills/tal/references/customer-report.md` | 4 | Output format alignment (subject to user confirmation) |
| `~/.claude/skills/tal/references/sync-linear.md` | 4 | Tally line format; reaffirm no PROJ-N persisted |
| `~/.claude/skills/tal/references/sync-gmail.md` | 4 | Same |
| `~/.claude/skills/tal/references/sync-slack.md` | 4 | Same (in addition to Phase 2 fix) |
| `~/.claude/skills/tal/references/sync-all.md` | 4 | Same |
| `~/.claude/skills/tal/references/capture.md` | 5 | Auto-prefix derivation, propose/confirm/override, collision handling |
| `/Users/brettrandall/src/task-a-llama/docs/vikunja-ui-tweaks.md` | 6 | Deprecation notice; audit recipe |

## Existing utilities to reuse

- The per-turn `project_id` cache in `capture.md` step 5 - extend with `prefix_to_project` and `(project_id, index) -> global_id` entries.
- The `GET /projects` call already done in cwd resolution - reuse for prefix lookup, no extra HTTP.
- The curl-error-handling pattern in `CLAUDE.md` "curl error handling for Vikunja API calls" - apply to the by-index probe and pagination scan.
- `references/endpoints.md` URL patterns and the `tal_get` / `tal_put` helpers - keep using.
- `endpoints.md` line 31 warning ("title required even on partial updates") - quote inline in the prefix-less project warning so the user sees the safe `POST /projects/N` recipe with `title` included.

## Open issues to flag with the user

1. **`prefix_namespace` default**: should the overlay schema make `prefix_namespace` mandatory for the `cloud` slug (or any slug with `cloud` in its name), and optional elsewhere? Given the user has already hit `INBOX` / `PER` rejections, it is the high-value defense on Cloud. Suggested default: empty (opt-in), with the skill emitting a one-time prompt when the first auto-derive collides on a slug pointing at `app.vikunja.cloud` ("you may want to set a `prefix_namespace` in your overlay to reduce collisions"). Track [go-vikunja/vikunja#2745](https://github.com/go-vikunja/vikunja/issues/2745); if the upstream fix lands and reaches Vikunja Cloud, this whole question may become moot.
2. **`MoneyLion - Ingestion` -> `MI` vs `MIXX` vs `MLI`**: prefix derivation has multiple defensible answers for short multi-word titles. Locking the spec to "prefer the longer-initial variant when 2 tokens give a 2-char result" is one choice. Worth a quick check before Phase 5 lands.
3. **`customer-report.md` output format change**: today the customer report is title-only (no IDs). Adding `PROJ-N (URL)` per line is a real visual change. Confirm before edit.
4. **Reserved-prefix list**: the `ENG INFRA DOCS OPS DESIGN BACK FRONT PROD` set was Plan-agent-suggested but is opinionated. With `prefix_namespace` in play (e.g. `BR-ENG` rather than `ENG`), the Linear-collision risk is also lower. Worth user review.
5. **CSS retirement timing**: now recommended for the first PR (independent of skill changes), since the user has already set prefixes on every project in `cloud` and the existing rule is currently hiding wanted info. Their `/tal` will tell them about `CUST-21` while their UI shows nothing.

## Verification

End-to-end checks the user can run after each phase. Paste in a fresh session:

**After Phase 1-2**:

- `cat ~/src/task-a-llama/CLAUDE.md | grep -A 30 "Task ID system"` - confirm the by-index endpoint shape is corrected and the never-persist rule appears.
- `grep -nE '#[0-9]+' ~/.claude/skills/tal/references/{complete-and-label,sync-slack}.md` - should produce zero hits for bare `#N` used as global ID.

**After Phase 3-4**:

- `/tal mark CUST-3 done` (with a project that has prefix CUST and a task at index 3): verify resolution to global ID, mutation, output format `Marked CUST-3 done: <URL>`.
- `/tal mark ENG-42 done` (with no Vikunja project having prefix ENG, but a Linear `ENG-42` exists in sync history): verify "could not resolve `ENG-42` as a Vikunja task" and stop. No silent dispatch.
- `/tal mark 21 done` (bare numeric): verify treated as global ID.
- `/tal mark #21 done` (bare hash, ambiguous): verify the skill asks for clarification.
- `/tal status`: verify the prefix-less project count appears.

**After Phase 5**:

- `cd ~/src/some-new-test-repo` and `/tal capture: x, y, z`: verify the create paraphrase shows the proposed prefix; type a different prefix as override; confirm; check `GET /projects/<id>` shows `identifier` set as overridden.
- Repeat with a title whose derived prefix collides with an existing one (caller's own project): verify auto-suffix `BASE2` is proposed.
- On the `cloud` slug, deliberately attempt a likely-taken prefix (e.g. `TEST`, `WORK`, `TODO`, `NOTES`): verify the global-uniqueness explanation fires once per session, the auto-suffix loop attempts up to 5 times, and the surface-to-user fallback offers `prefix_namespace` as a remedy.
- With `prefix_namespace: BR` set in the overlay for the slug: verify auto-derive produces `BRCUST` / `BRPERS` etc. and that they go through cleanly on first try.
- Repeat with a title whose derived prefix is `ENG` (e.g. "Engineering" project) when Linear sync is configured: verify the collision warning fires.
- After capture, scan `tal-meta` block in the new project: confirm NO `prefix:` field was added (Vikunja `Project.identifier` is sole source of truth).

**After Phase 6**:

- `cat ~/src/task-a-llama/docs/vikunja-ui-tweaks.md` - confirm deprecation notice present and audit recipe is correct.

**Cross-cutting audit (after all phases)**:

- After mixing PROJ-N input with sync runs and bulk mutations, dump every `tal-meta`, `tal-linear-meta`, `tal-slack-meta`, `tal-gmail-meta` block plus `~/.config/task-a-llama/<slug>/sync-state.json`, plus the session's `MEMORY.md` output. Grep for `^[A-Z]+-[0-9]+$` strings - should find ZERO Vikunja PROJ-N persisted anywhere. Linear `ENG-42` style strings ARE expected (they live in `tal-linear-meta.linear_identifier`); make sure none have leaked into other meta blocks.
- Trigger a bulk-complete with 5 tasks across two projects (one with prefix, one without): confirm output uses `CUST-N` for the prefixed one, `[Title] #N` for the prefix-less one, with URLs, and the prefix-less project warning fires once per project per turn.
