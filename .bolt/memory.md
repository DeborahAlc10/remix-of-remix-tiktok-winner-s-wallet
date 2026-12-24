# Project memory

## Product intent & audience

- Wallet/security app ("TTK Wallet"), now live at `ttkwallet.bolt.host` (rename from `walletsecurity.bolt.host` completed — old URL is defunct). Hosting is Bolt's, which runs on Netlify infrastructure under the hood; Netlify headers in responses are normal, not a user Netlify account.
- App depends on Supabase (database + `user-progress` edge function) for user progress data.
- User communicates in Portuguese (pt-BR).

## Brand personality & voice

- Not yet established beyond assistant language (pt-BR).

## Visual design & UX direction

- Loading state via `useUserProgress` hook; must handle backend failure gracefully (a missing function/404 previously caused an infinite loading screen — avoid indefinite `loading` states; add error handling/timeouts).

## Decisions, constraints & rationale

- Correct Supabase project is `efnqhafrfbplmfsntgrn` (has app migrations + `user-progress` function). Project `bkeiwsihfjhgeztwkihx` is old/incorrect — do not use.
- Env credentials must belong to the same Supabase project; keep keys in env/secure storage only, never hardcode or store in memory.
- Site URL and visibility are controlled only in the Bolt **Publish** menu — no code-level control; assistant cannot change either.
  - Rename: Publish → pencil icon next to URL → new subdomain → check "Republish after updating" → Save.
  - Visibility only applies when the Publish/Update button is clicked; changing the selector alone does nothing.
- The 401 "Password Protection" screen is Bolt's mechanism for **Private** sites — it persists across renames/republishes until visibility is set to Public + republished.
- Possible alternative cause of password screen: user connected their own Netlify account and published there — check app.netlify.com → Site configuration → Access control. Based on the `.bolt.host` domain, this is unlikely for this project.
- If the visibility selector is locked to Private or reverts, likely a Bolt team setting ("Published site visibility") enforced by the team admin; publishing from an individual account may be needed.
- If publishing errors persist, next step is Bolt support (help center "Still stuck"), providing the site URL.
- Build and credentials verified healthy; code and database are fine — the only remaining blocker is site visibility.

## Open questions & assumptions

- UNRESOLVED: site still returns 401/password screen. User advised to set Public in Publish menu, click Publish/Update, and test in an incognito window. Outcome not yet confirmed.
- Not yet confirmed whether all data flows work end-to-end after the credential fix (only build was verified).