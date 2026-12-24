# Project memory

## Product intent & audience

- Live site: `walletsecurity.bolt.host` — a wallet/security app hosted on Bolt (hosting runs on Netlify infrastructure under the hood; Netlify connection is normal, not a problem).
- Browser tab title is currently "TTK Wallet".
- App depends on Supabase (database + `user-progress` edge function) for user progress data.

## Brand personality & voice

- Not yet established; assistant communicates with the user in Portuguese (pt-BR).

## Visual design & UX direction

- Loading state via `useUserProgress` hook; must handle backend failure gracefully (a missing function/404 previously caused an infinite loading screen — avoid indefinite `loading` states; add error handling/timeouts).

## Decisions, constraints & rationale

- Correct Supabase project is `efnqhafrfbplmfsntgrn` (contains app migrations and the `user-progress` function). Project `bkeiwsihfjhgeztwkihx` is old/incorrect — do not use it.
- Env credentials must be consistent: URL and anon key must belong to the same Supabase project. Keep keys in env files / secure storage only; never hardcode.
- Site URL and visibility are controlled only in the Bolt **Publish** menu on the user's account — no code-level control exists; assistant cannot change either.
  - Rename domain: Publish → pencil icon next to site URL → enter new subdomain (part before `.bolt.host`) → check "Republish after updating" → Save.
  - Visibility (Public/Private) only applies when the Publish/Update button is clicked; selecting "Public" alone does nothing.
- If the visibility toggle reverts to Private, likely cause is a Bolt team setting ("Published site visibility") enforced by the team admin; publishing from an individual account may be needed.
- If publishing errors or nothing changes, next step is Bolt support (help center "Still stuck"), providing the site URL.
- Build and credentials verified healthy (as of latest investigation); site responded with 401/password screen for all visitors while Private.

## Open questions & assumptions

- UNRESOLVED: site was still password-protected (401 confirmed via server headers). User was advised to set Public + Publish, and to re-check visibility when renaming the domain (rename includes a republish).
- User asked to "change the domain name" — rename is user-side via Publish menu; outcome (new URL chosen, whether republish fixed visibility) not yet confirmed.
- Not yet confirmed whether all data flows work end-to-end after the credential fix (only build was verified).