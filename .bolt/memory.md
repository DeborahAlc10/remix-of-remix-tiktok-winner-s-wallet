# Project memory

## Product intent & audience

- Wallet/security app ("TTK Wallet"), live at `ttkwallet.bolt.host` (renamed from `walletsecurity.bolt.host`, which is defunct). Netlify headers in responses may indicate actual Netlify hosting, not just Bolt's underlying infra.
- App depends on Supabase (database + `user-progress` edge function) for user progress data.
- User communicates in Portuguese (pt-BR).

## Brand personality & voice

- Not yet established beyond assistant language (pt-BR).

## Visual design & UX direction

- Loading state via `useUserProgress` hook; must handle backend failure gracefully (a missing function/404 previously caused an infinite loading screen — avoid indefinite `loading` states; add error handling/timeouts).

## Decisions, constraints & rationale

- Correct Supabase project is `efnqhafrfbplmfsntgrn` (has app migrations + `user-progress` function). Project `bkeiwsihfjhgeztwkihx` is old/incorrect — do not use.
- Env credentials must belong to the same Supabase project; keep keys in env/secure storage only, never hardcode or store in memory.
- Site URL/visibility are controlled in the Bolt Publish menu; visibility changes only take effect when Publish/Update is clicked.
- RESOLVED root cause of the 401 password screen: the site is actually hosted on the **user's own Netlify account** (not Bolt hosting), protected by Netlify's password/access control. Bolt's visibility setting has no effect on it — user confirmed visibility was already Public, which is why it wasn't the issue. Password screen footer read "This site is powered by Netlify" (claimed-gate page).
- Fix options given: (A, recommended) Project settings → Domains & Hosting → Switch to Bolt hosting; or (B) in app.netlify.com → Site configuration → Access control, remove password protection (paid Netlify feature) and check team "private by default" setting.
- Build, credentials, and database verified healthy; code is fine.

## Open questions & assumptions

- User has not yet confirmed whether they applied Option A (switch to Bolt hosting) or Option B (unlocked in Netlify), or whether the 401 is gone.
- End-to-end data flows after the credential fix still unverified (only the build was verified).