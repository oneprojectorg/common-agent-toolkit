---
name: component-file-structure
description: "React component conventions for apps/app .tsx: file order, useSuspenseQuery + APIErrorBoundary, RSC single-fetch via createServerUtils, nuqs URL state, 'use client' limits, props, skeletons, mutation UX. Use when creating/splitting a component, fetching data in a component, or adding a hook."
---

Conventions for React components in `apps/app`. Common's `CLAUDE.md` owns the basics: file order, suspense over `useEffect`, error boundaries. This skill adds to it.

Other owners (link, do not restate):
- Naming, types, errors, guards, logging, composition: `code-conventions`.
- Cache refresh after a mutation: `realtime-channels`.
- Strings: `i18n-strings`. Tokens, a11y, `@op/sense`: `sense-conventions`.
- React performance (waterfalls, bundles, re-renders, memo, effects): `vercel:react-best-practices`.

Past review incidents, one line each: [references/lessons.md](references/lessons.md).

## File layout

- Order: types, then the main export, then private sub-components and helpers.
- Never declare a component inside another component's body. React remounts it on every render, so state resets and focus drops. Move it to module level and pass what it closed over as props.
- Do not put logic used in one place in its own file. Exception: a small pure module that a unit test imports without the client component.
- `import * as React from 'react'` when you reference `React.*`. Do not rely on the UMD global.
- No `<style>` or `@keyframes` in JSX. Put animation CSS in `@op/styles` `theme.css`.
- Name a component that calls `useSuspenseQuery` / `useSuspenseQueries` with a `Suspense` suffix (`OrganizationSearchScreenSuspense`).
- Keep JSDoc in sync with behaviour when you widen what a component does.

## Data fetching

- Use `useSuspenseQuery`, or `useSuspenseQueries` for several reads at once. Use react-query, not raw `fetch` with `try`/`catch`.
- Every suspending subtree has `<Suspense>` plus `<APIErrorBoundary>` (`@/utils/APIErrorBoundary`). Scope both to the optional region (a tab, a map view, a decorative suffix). Ask: if this query alone fails, how much of the page should disappear?
- `APIErrorBoundary` matches `error.data?.httpStatus`, then `default`, and otherwise re-throws. Use `{ default: () => null }` to drop a widget silently.
- An error boundary around a non-suspense `useQuery` catches nothing (`throwOnError` defaults to false). Handle the settled error state instead.
- "State unknown" is `data === undefined`, not `isError`. Otherwise a pending first fetch renders controls that look settled and are interactive.
- Cached data is not an answer for a gate while the query refetches or after it failed. A gate that skips a warning or a send also checks `isFetching` and `isError`. An unknown count is not zero.
- Choose a loading default that matches the settled state, or suspend. A flag computed from `undefined` data flashes.
- Two async results folded into one state track status per request. One success must not hide the other's failure.
- A query that shapes another query's input (filter terms) renders the error state when it fails. It never falls through to the unfiltered result.
- Never filter or sort a paged list on the client. Put the filter in the endpoint's input schema (`api-endpoints`).
- Do not override global query defaults (`retry`, `staleTime`) without a reason specific to that call.
- Before you add an `invalidate()`, check whether the query and the mutation already share a channel (`realtime-channels`).

### RSC single fetch

The server fetch seeds the dehydrated cache, and the client `useSuspenseQuery` hydrates from it. That is one network call.

```tsx
// page.tsx (server)
import { HydrationBoundary, createServerUtils, dehydrate } from '@op/api/server';

const { utils, queryClient } = await createServerUtils();
await utils.decision.getInstance.fetch({ instanceId });

return (
  <HydrationBoundary state={dehydrate(queryClient)}>
    <DecisionOverviewSuspense instanceId={instanceId} />
  </HydrationBoundary>
);
```

- Do not refetch the same query in a child only to get types. Pass the value, or use the same query key.
- Render server-renderable rich content (TipTap or markdown) on the server and pass it down as a `ReactNode` prop.
- Do not swallow server errors. Either `try`/`catch` and render a fallback scoped to the section, or let the error reach `error.tsx`. A best-effort prefetch can catch and `logger.warn` when the client refetches under its own boundary.
- Missing resource or no access: on the server, `handleServerError(error)` (`@/utils/handleServerError`, typed `: never`). On the client, wrap in `ResourceErrorBoundary`.

## Mutations and actions

- Handle failures in the mutation's `onError`, not in a `try`/`catch` around `mutate()`.
- Show the user localized copy, not `error.message` (`i18n-strings`).
- Disable the trigger while `isPending`.
- A toggle that opens a confirm dialog keeps a pending value until confirm or cancel.
- A save sends only the fields the user edited, not a snapshot of the loaded record. A snapshot overwrites a newer value another admin saved, and drops another section's pending edit.
- Optimistic saves: `await` the query's `cancel()` before you write the cache. Never write a response over a newer optimistic value. Send saves to one row in click order, and invalidate when the last one settles.
- While a save is in flight, compare the draft with the value the save sent, not with the last saved value. When the save settles, clear the draft only if it still equals what was sent. Otherwise an edit or undo made during the save is lost.
- Close a controlled dialog through its `onOpenChange` handler, so its reset runs. Setting `open` to `false` skips it.
- A confirm dialog stays open until the user confirms or cancels when the data behind it changes. Close it only when the change itself is gone, and re-check the gate inside the save.
- Work a dialog started (a print, an upload) is cancelled when the dialog closes, or the dialog refuses dismissal until the work finishes.
- A follow-up write that must run goes in the hook-level `onSuccess` or the same `mutationFn`. A per-call `mutate(…, { onSuccess })` does not run after the component unmounts.
- An open editor stays mounted when the condition that offered it changes (an avatar upload makes the profile no longer bare).
- A selection drops ids that leave the server list once the list settles (`!isFetching`). Otherwise submit fails on a pick the user cannot see.
- Do not enable an action until its payload has loaded.
- The enablement predicate covers every condition the server rejects on. When you add a rejection to a service, update every surface that offers the action.
- Mirror a server batch cap (`max(500)`) or rate limit in the control that builds the batch. A loop of single calls counts against the rate limit. Import the constant from `@op/common`.
- An async result that arrives later (a geolocation, an upload) reads the current form state when it lands, not the value its callback captured at render.
- A preview of an editor makes no writes. Turn off uploads and other side effects of the real editor.
- The server reports a state transition (for example it returns `didPublish`). Do not infer one from cached client state.
- Announce success (toast, live region) only after the write resolves. A hook that fires a write returns its result, so the caller can show the failure copy. A write that fails after its dialog closed still reports the failure, with a toast.
- An irreversible dialog derives its counts from live data on every render. A retry submits what the list holds now.
- Build a multi-step form's submit payload from the persisted store, not from local state.
- A hook that mutates and then navigates takes a `navigateTo` / `onSuccess` callback. It does not hard-code a route. Wrap follow-up navigation in `startTransition`.
- A nested action inside a clickable card calls `stopPropagation`, not only `preventDefault`.

## URL state (nuqs)

- State that should survive a reload, be shareable, or step with Back uses `nuqs` `useQueryState`. Ephemeral UI state uses `useState`.
- A URL param is untrusted input. Clamp or validate it where you read it: `urlSearch.slice(0, PROPOSAL_SEARCH_MAX_LENGTH)`.
- A URL param never proves the user asked for a write. Replay a deferred action only when this browser stored proof of it (sessionStorage) before the redirect.
- When you rename a param value, keep the old value as an alias.
- Two tabs or lists on one page use different param keys (`reviewStatus`, `reviewSort`). A shared key makes one tab's filter change the other.
- Remove a one-shot flag (`?new=true`) on read with `history: 'replace'`.
- Let nuqs parsers serialize. Do not hand-roll separator parsing.
- Every reachable param value has an exit control at every breakpoint.
- Before you claim a new param name, grep the route for it.
- A component that reads search params sits under `<Suspense>` and has a fallback that works before hydration.
- A second surface onto a route (a sheet or a drawer) takes over the route's analytics event, its scope check and its deep-link handling.

## Props

- Pass the whole entity, not three or more of its fields. Pass several permission flags as one permissions object.
- A long prop list, or booleans that show or hide a region (`showScore`, `withActions`), means you should compose: let the caller pass the region.
- A public prop never silently does nothing for some callers. Rename it, document it, or make it work for everyone.
- A wrapper's props are a superset of the hook it wraps (for example `required`).
- Do not add a wrapper component that only reads a hook or context and passes the values down as props. Read them in the component that uses them.
- Do not expose two props that emit the same value.
- Make a route segment's source required at the type level (no `/decisions/undefined/...`).
- Key a label map on the enum (`Record<Status, string>`), with no `??` raw-value fallback.

## Rendering details

- Render zero. A count is either always shown or always hidden.
- A header count comes from the same array the list maps over.
- A displayed count and its limit measure the same value (for example both use `trim()`).
- When you lower a bound, it still accepts stored values.
- Recompute error state keyed on an id that can be regenerated when the draft changes.
- An editor that round-trips stored data refuses records with keywords it cannot write back. Decide renderability once, so a hidden field is also out of `required`.
- Branch on the sanitized output. An empty sanitized string is still truthy.
- A permission guard reaches every element it governs (the name and the avatar). Link each entity through one canonical route.
- `'use client'` only when the component needs state, effects, handlers, refs or browser APIs. Push it to the smallest leaf. For strings, a server component uses `getTranslations` (`i18n-strings`).

## Effects, refs, storage

- An effect that registers into a shared context uses an instance-unique key and unregisters in cleanup.
- An effect that writes imperative DOM state also clears it on the other branch. Never put a trailing `{...rest}` spread after your own `ref`.
- Observe a DOM node through a callback ref into state (`ref={setNode}`), not `ref.current` in an effect.
- A one-shot callback prop goes in a ref, not in effect deps. Normalize array or object props internally, so callers do not need to memoize. Details: `vercel:react-best-practices`.
- Wrap `localStorage` access so that a failure degrades to memory with a warning. Storage is shared across tabs, so clear it on the cross-tab auth event (`SIGNED_OUT`), not with a per-tab flag. Browser storage and cookies are shared by every account on the browser: key per-person state by the person (`form-skipped-<formId>-<participantProfileId>`).

## Skeletons

- Skeletons and above-the-fold layout are SSR-able and use only CSS. Do not gate them on a client-only library.
- A skeleton mirrors the real layout classes (sticky, height, grid) so nothing shifts. Each tab has its own `loading.tsx`.
- Match `SkeletonText lines` to the real content.

## Verify

`pnpm w:app typecheck`.

## Review checklist

- [ ] File order is correct. No component declared inside another. Suspending components have the `Suspense` suffix
- [ ] Suspense queries have scoped `<Suspense>` + `<APIErrorBoundary>`. No boundary around a non-suspense query
- [ ] RSC uses `createServerUtils()` + `HydrationBoundary`. No duplicate client fetch. No swallowed server errors
- [ ] No client-side filtering or sorting of paged data. No unexplained query-default overrides
- [ ] Mutation errors go in `onError`. Triggers are disabled while pending. The enablement predicate matches every server rejection
- [ ] A settling save clears the draft only if it still equals what the save sent
- [ ] No `toast.error(error.message)`
- [ ] URL params are read with nuqs, clamped or validated on read, and renamed values keep aliases
- [ ] No flattened entity props, no show/hide boolean props, no props that silently do nothing
- [ ] Counts render zero and come from the rendered collection. Label maps are keyed on the enum
- [ ] `'use client'` is only where needed, on the smallest leaf
- [ ] Effects clean up registrations and imperative state. No `{...rest}` after `ref`
- [ ] Skeletons are CSS-only, mirror the layout, and have the right line counts
- [ ] Every new `invalidate()` is justified against `realtime-channels`
