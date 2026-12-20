---
name: code-conventions
description: "Cross-cutting TypeScript rules for oneprojectorg/common: naming (get/assert/is, no acronyms), no as/any/!, Common errors (NotFoundError, ValidationError, UnauthorizedError), fail closed, guard every arm, logging, comments. Use when writing, refactoring or reviewing any code here."
---

Rules that apply to every file in `oneprojectorg/common`. Common's `CLAUDE.md` is the base layer. This skill adds to it and does not repeat it.

Other owners (link, do not restate):
- Scope discipline, one task per PR, stacking: `branch-and-pr`.
- Drizzle query syntax and migrations: `drizzle-migrations`.
- Cache refresh and channels: `realtime-channels`.
- UI strings: `i18n-strings`. Components: `component-file-structure`. Styling: `sense-conventions`.

Past review incidents, one line each: [references/lessons.md](references/lessons.md).

## Naming

| Prefix | Means | Example |
|---|---|---|
| `get*` | Returns a value | `getReviewsGroupedByRecommendation` |
| `list*` | Paginated or multi-row read | `listProposals` |
| `create*` / `update*` / `delete*` | Mutation | `createProposal` |
| `assert*` | Throws on failure, can return the loaded value | `assertProfileAccess` |
| `is*` / `has*` / `can*` | Boolean | `isAdmin`, `canEdit` |
| `resolve*` | Computes or disambiguates a value | `resolvePhaseWindow` |

- Write the word: `authorization` not `authz`, `organization` not `org`, `response` not `res`, `description` not `desc`. The only single letters are `i`/`j` for a loop index and `t` for translation.
- Use the vocabulary the neighbouring code uses (`isLoading`, not a new `isBusy`). Code you move inherits no excuse for an odd name.
- Name by meaning, not by location: `heroImage`, not `backgroundImage`. One concept gets one name everywhere.
- A generic name promises a generic scope. Widen the shape to match the name, or narrow the name to match the shape.
- Do not coin words (`rail`) or use qualifiers a reader must guess at (`foreign`, `raw`, `real`). Use the word the UI and the team use. Do not invent a suffix the codebase does not use (`phasesOnWire`).
- A local name does not reuse an input's name for a different value. A function that takes a lock says so: `writePhasesWithLock`.
- The current behaviour is unprefixed: `DecisionHeader` and `LegacyDecisionHeader`, never `NewDecisionHeader`.
- Destructure-local names (`rest`, `others`) do not survive past the spread. Rename: `const { config, ...savedFieldsWithoutConfig } = savedFields`.
- An `assert*` name says what it asserts (`assertPhaseSettingsValid`, not `assertPhaseSettings`). A verb says what the function does (`sendText`, not `smsText`).
- Do not use `load*`: it hides whether the function returns, checks or mutates. Use `get*` for a read and `assert*` for a check. A noun or a question names a value, not an action: `getBallotProposalFilter`, not `ballotProposalFilter`; `sendBallotNeedsDecisionMessage`, not `ballotNeedsDecision`.
- Domain names over generic ones: `ProposalReviewCard`, not `Item` or `Card`. Exception: `@op/sense` primitives.
- A file's name matches its primary export. In any module, the order is types, then the main export, then helpers.
- Consistency over brevity: `maxVotesPerMember`, not `maxVotes`.
- Code uses US spelling, including table, column and key names: `enrollment`, not `enrolment`; `color`, not `colour`.
- Name a column, constant or endpoint for the concept, not for its first consumer: `short_code`, not `sms_code`. An endpoint does not name the UI that calls it: `createInstance`, not `createInstanceFromWizard`.
- Do not build one customer's concept into the platform. Common has no districts; a district is a taxonomy term. Model the generic rule, and keep a process without it working.
- A `get*` op is named for the type it returns: `getSmsDecisionDescription` returns `SmsDecisionDescription`.
- Two handlers in one scope say which event each handles (`handleModalSubmit`, `handleModalOpenChange`). Never `handleSubmit` next to `handleFormSubmit`.

## Types

| Do not | Do |
|---|---|
| `as Foo` | A type guard, a refined input, or a Zod parse at the boundary |
| `any` | `unknown` and narrowing |
| `Record<string, unknown>` for a JSON column | A Zod schema for the column, narrowed once in the service layer |
| `x!` | `if (!x) throw ...`, or restructure so `x` is not optional |

- `as const` is a const assertion, not a type assertion. Keep it.
- A Zod schema is the source of truth for its shape. Derive the type with `z.infer`. Do not keep a hand-written twin of the same shape.
- Export a symbol only when another module imports it. An unused exported type is dead code that is hard to remove later.
- A symbol has one home module. Do not re-export it from a second module. Importers use the home module.
- A schema or type that more than one package uses lives in `@op/types`, with its `z.infer` type. Not in a `services/db` table file, and not in `@op/core`.
- Cast once, at the DB boundary, never at each consumer. Fix the source type (for example, a hook returns `RefCallback<T>`) so call sites need no cast.
- One type guard (`isRecord`) at the boundary beats one `as` per property hop. Do the same in tests.
- API types come from `@op/api/encoders`, never `RouterOutput['x']['y']`.
- Compare across a library boundary with explicit casts: `String(active.id) === String(over.id)`.
- Return a tagged union for success or failure: `{ ok: true } | { ok: false; errors }`, not `undefined` on success. Use `useClaimAccount` as the model.
- More than two outcomes: a string union (`'recovered' | 'record-gone'`), not a set of booleans.
- `prop?: T`, not `prop: T | undefined`, and no alias like `type Cap = number | undefined`.
- Use `== null` for optional numbers and versions, so a real `0` is not treated as missing.

## Function shape and control flow

- A multi-argument function takes all-named params: `assertProfileAccess({ user, profileId, permissions })`. Never mix positional and named. A single argument can stay positional.
- Type params precisely (`user: User`, not `user: { id: string }`).
- No nested ternaries. Use `if`/`else` into a named variable, sibling components, or a lookup map.
- Do not add flag params or flag props (`includeDrafts?`, `forAdmin?`) to fork behaviour. Compose at the call site.
- Domain strings that cross a boundary use an enum or a Zod literal union. Extract unclear numbers (`MILLISECONDS_PER_DAY`).
- A value the deployment can configure is config with a default, not a constant (`AUTH_EMAIL_OTP_LENGTH` in `packages/core/src/config.ts`). Find every copy of the old assumption, including UI copy.
- A feature flag is decided by PostHog, and forced on only in development and E2E (`areFeatureFlagsForcedOn()`). Do not add an env-var override. It needs a redeploy and is one more variable to maintain.
- Derive lists from their source (locales, slugs, entity types). Do not retype them. Derive the union type from the same `const` array: `(typeof SUPPORTED_LOCALES)[number]`, not a hand-written literal union.
- No `if (x) foo();`. Always use braces.

## Composition and reuse

- First copy is fine. Second copy: extract, or comment on why not. Third copy: blocks the merge.
- Prefer `children` composition over slot props with branches.
- Grep before you write a helper. Look in `packages/common/src/services/<feature>/`, `services/api/src/encoders/`, `@op/common/client` (for example `isSafeRedirectPath`) and `apps/app/src/utils/`.
- Proposal data and document fields already have parsers: `parseProposalData` and `resolveDocumentFieldValues`. A second parser drifts, and then the UI and the server disagree on a value.
- A parse helper does not return its raw input when the parse fails. The caller cannot tell a failure from a value. Throw a `ValidationError` or return a tagged result.
- No map whose keys equal its values. Use the values directly.
- Use the platform. Node 24: `Set.prototype.difference` / `intersection` / `union` / `isSubsetOf`.
- A workspace imports only packages its own `package.json` declares. Add the dependency and the lockfile change in the same PR.
- Runtime code holds no test machinery: no test-only provider, store, env switch or DB wrapper. Put the seam in the test setup (see `test-conventions`).
- Delete code that your change made unused, and comments that describe a mechanism you removed.
- Do not wrap a helper only to rename it (`assertVoteAccess` around `assertProfileAccess`). Call the helper directly.
- When you re-add something the repo deleted, start from the deleted commit.
- Keep complexity measurable. Run `pnpm test:coverage`, then `pnpm health --base origin/dev`. If a function you touched gets over the threshold, split it in the same PR.

## Errors

Common errors live in `packages/common/src/utils/error/index.ts`:

| Error | Status | When |
|---|---|---|
| `NotFoundError` | 404 | No resource for the id |
| `ValidationError` | 400 | Invalid input that Zod did not catch |
| `UnauthorizedError` | 403 | Authenticated but not permitted |
| `AccessTierError` | 401/403 | Below the procedure's tier (middleware) |
| `ConflictError` | 409 | State conflict: exists, locked |
| `ModerationError` | 422 | Rejected by moderation |
| `RateLimitError` | 429 | Rate limit |
| `NotImplementedError` | 501 | Not built yet |
| `CommonError` | 500 | Base class. Do not throw it directly |

- Services never throw a raw `Error`. Wrap library exceptions (for example `AccessControlException`) as Common errors.
- Routers do not `try`/`catch`. The tRPC formatter maps Common errors.
- Catch narrowly. Catch only the one expected error (for example `NotFoundError`) and re-throw all others. Never `.catch(() => null)`.
- A validation message names the field (never an array index). If the cause is a misconfiguration, it blames the configuration, not the user's input.
- Classify a transient error by its source, not by its code alone. A retry must drop any per-request cache that the failed attempt read.
- The retry unit matches the side-effect unit. Use one `step.run` per batch, or a counted, logged gap with a follow-up. Never re-send to recipients who already got the message.
- In a durable step, re-read a precondition for a side effect in the step that performs it. A provider result of `rejected` is a failure: throw. Do not only log it.
- A retried step reaches the same result as the first attempt. Don't write the state the step branches on before its result is recorded; clear it in a later step. If a retry finds its write already applied, still run the follow-ups.
- A deploy can resume a run on step results that the old code saved. Do not rename a step or add a required field to its result in place. Keep the old step id and shape, or add a new step and keep a path that still reads the old result. The same holds for an event schema and a stored record: a new event field is optional, with a path for events queued before the deploy, and a stored enum keeps every value that live records hold.
- An Inngest event id names the occurrence that caused it (the inbound message), not the row it changes. Inngest drops a repeated id, so `vote-revised-${voteSubmissionId}` loses the second revision.
- Add PostHog events when the task asks for them. Not every feature needs events.
- Analytics never delays a reply: race its flush against a short deadline. Flush in a `finally`, so a request that fails still sends what it captured. An analytics event sent from a step that can retry carries a dedupe key from the occurrence, so a retry does not count twice.
- A promise you start early and `await` later gets its rejection handler when you create it. A rejection before the `await` is an unhandled rejection.
- When an optional part of a result fails (a signed URL, a locale lookup), return the main result without it. Log the failure, and time-box the read if the caller has a deadline. Fail closed is for security and gating values, not for decoration.

## Guards and inputs

- A guard covers every arm. Before you push, list them: both ends of a join, both graph directions, the set branch and the clear branch, both halves of a both-or-neither contract, every input that changes the output, the JS check and the DB constraint, a read and its write sibling, and the client's offer and the server's acceptance.
- Delete a branch that the guard above makes unreachable by construction.
- Do not add a guard for a failure nobody has seen in this repo. Name the failure you reproduced, or remove the guard.
- Fail closed. Unparseable or ambiguous input to a security decision is denied.
- Order destructive multi-step cleanup so that a partial failure leaves the safer residue. Delete what a write replaces (a ballot draft) only after the write succeeds. Schedule the expiry of a stored file right after its upload, before any later status write that can fail.
- Fix the encoding, not the symptom. Make the representation unambiguous at the source. Reject an invalid value at the write, not with a render-side default.
- Store a state as an explicit field. Never infer it from text a person can edit (a display name that matches `Participant N`).
- A `??` fallback cannot tell "cleared" from "not resolved". Return a tagged result. A lookup that failed and a lookup that found nothing return different values, or the failure takes the "none" branch.
- A `switch` over a union ends with a `never` check, so a new variant fails typecheck instead of rendering nothing.
- A uniqueness fallback loops (`while (used.has(name))`), because the generated name can collide too.
- Do not change the case of text that a person wrote.
- A confirmation applies to what you showed. Store the target id when you prompt, and compare it at confirm. If it changed, prompt again.
- Amount arithmetic does not round to a scale that the schema does not enforce. Sum at the finest precision of the inputs, or reject extra precision at the write.
- `{ ...a, ...b }` is shallow. Patch at the leaf, or merge nested objects explicitly.
- Normalize an identifier that crosses two systems once, at the parse boundary (for example the `+` on a phone number). Reject a missing external id. Do not default it to `''`.
- A persisted value is untrusted input to `Intl.*`, `new URL` and date parsers. Guard it in the shared helper and degrade to a displayable value.
- URL hosts: parse with `new URL(x)` and compare `hostname` exactly. Never `url.includes(host)`.
- A regex on untrusted input has no adjacent or nested unbounded quantifiers (`\s*` next to `\s+`). CodeQL blocks polynomial backtracking.
- Untrusted redirect paths go through `isSafeRedirectPath`. Check any extra structure (for example a locale segment) separately.

## Logging

Common's `CLAUDE.md` owns the basics: `@op/logging` on the server (`ctx.logger` in a tRPC procedure), `@op/logging/client` in the browser, and never `console.*`.

- Log a caught error as `logger.error('What failed', { error, proposalId })`. Pass the error object under the `error` key.
- Choose the level by severity: `error` for an unexpected state, `warn` for an expected or recoverable gap, `info` for normal flow. Do not convert `console.*` 1:1.
- Do not put personal identifiers in your own fields: email, phone, IP, token, request body, a raw request URL, a storage path (it holds the uploaded filename). Log a stored id (`requestId`, `messageSid`) or a count instead. The logger redacts emails and phones in attributes, but that is a backstop, not permission.
- Committed files (`CLAUDE.md`, config) hold no team member's name, email or phone. Keep a person-specific rule in a routine outside the repo.
- A job that gives up after its last retry logs `logger.error` and sets a span attribute that an alert keys on (`outbox.exhausted`). A give-up nobody is alerted to loses the event.
- Import the logger singleton. Do not pass it through params.
- `console` is correct only outside the app runtime: `scripts/`, `services/db` migrate and seed entry points, test helpers.

## Comments

- Avoid comments. Code that already says what it does gets no comment that says it again. Write one only when the reason is not visible in the code and you cannot rewrite the code to show it: a why, an external constraint, a real footgun.
- A comment you keep is one sentence, two at most. No banners, no commented-out code, no history (`// was previously X`).
- A better name beats a comment. Rename the prop (`cardTranslation`) instead of explaining `ownTranslation`.
- A decision you made goes in the PR body, not a comment.
- Doc blocks on components, hooks, modules, schemas, stories and specs are comments too. The default is none. Do not open a PR that only adds comments.
- A doc comment you keep documents the symbol and its params. It does not narrate your change.
- A prop or param doc is one line: what it is, and what leaving it out does (`/** Translated hover content naming recent likers. Omit for no tooltip. */`). Why the package is built that way does not go there.
- Do not import charged or neighbouring-domain terms into a general mechanism.
- A schema or column comment does not quote current UI copy (the `Participant N` display name). The copy changes and the comment goes stale.
- Before you push, reread each comment. If the line below says the same thing, delete the comment.
- A migration that moves code is the time to fix carried-over debt (debug logs, lost guards), or to say in the PR that you kept it on purpose.
- Prose style: `technical-writing`.

## Review checklist

- [ ] Names use the prefix table, full words, the vocabulary of nearby code, and no `New` prefix
- [ ] No `as` (except `as const`), `any`, `!`, `Record<string, unknown>` or `RouterOutput`
- [ ] Multi-argument functions take all-named params. No nested ternaries, no flag params
- [ ] Services throw Common errors. Routers have no `try`/`catch`. No broad `.catch(() => null)`
- [ ] Every guard covers all its arms. Unreachable branches are deleted
- [ ] Security checks fail closed. Hosts are compared exactly. Redirects go through `isSafeRedirectPath`
- [ ] Persisted values are guarded before `Intl`/`URL`/date parsing. External ids are normalized at the parser
- [ ] `logger.error(msg, { error })` for caught errors. No `console.*` in runtime code. No PII in fields
- [ ] Retries match the side-effect unit. Durable steps re-read preconditions and treat `rejected` as failure
- [ ] Renamed or reshaped durable steps, events and stored records still read what was saved before the deploy
- [ ] Switches over a union end in a `never` check; a failed lookup is not read as "none"
- [ ] No exported symbol without an importer. Zod-backed types use `z.infer`
- [ ] No test-only code paths in runtime modules
- [ ] No duplicated logic (third copy). No new helper that already exists. Undeclared imports are added to package.json
- [ ] Configurable numbers come from config. Lists are derived from their source
- [ ] Comments are rare, at most two sentences, and current. None restates the code below it. No change narration
- [ ] semgrep reports no new finding against `origin/dev`
- [ ] Dead code and stale comments from removed mechanisms are deleted
