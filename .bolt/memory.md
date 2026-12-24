# Project memory

## Product intent & audience

- Live site: `walletsecurity.bolt.host` — a wallet/security app hosted on Bolt (Bolt's hosting runs on Netlify infrastructure under the hood; the Netlify connection is normal, not a problem).
- App depends on Supabase (database + `user-progress` edge function) for user progress data.

## Brand personality & voice

- Not yet established; assistant communicates with the user in Portuguese (pt-BR).

## Visual design & UX direction

- App has a loading state via `useUserProgress` hook; must handle backend failure gracefully (a missing function/404 previously caused an infinite loading screen — avoid indefinite `loading` states; add error handling/timeouts).

## Decisions, constraints & rationale

- Correct Supabase project is `efnqhafrfbplmfsntgrn` (contains app migrations and the `user-progress` function). Project `bkeiwsihfjhgeztwkihx` is old/incorrect — do not use it.
- Env credentials must be consistent: URL and anon key must belong to the same Supabase project. Keep keys in env files / secure storage only; never hardcode.
- Site visibility (public/private) lives ONLY in the Bolt **Publish** menu on the user's account — no code-level control exists; assistant cannot change it. Selecting "Public" alone does nothing; the Publish/Update button must be clicked to apply.
- If the toggle reverts to Private, likely cause is a Bolt team setting ("Published site visibility") enforced by the team admin; publishing from an individual account may be needed.
- If publishing errors or nothing changes, next step is Bolt support (help center "Still stuck"), providing the site URL.
- Build and credentials verified healthy (as of latest investigation); site responds with 401/password screen for all visitors while Private.

## Open questions & assumptions

- UNRESOLVED: site still password-protected (401 confirmed via server headers). User must apply Public + click Publish/Update; if it stays locked, suspect team-enforced visibility.
- Not yet confirmed whether all data flows work end-to-end after the credential fix (only build was verified).
- User's earlier "Netlify" mentions were confusion about hosting; resolved — hosting is Bolt-native over Netlify infra.