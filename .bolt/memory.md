# Project memory

## Product intent & audience

- Wallet/security app ("TTK Wallet"), live at `ttkwallet.bolt.host`. User communicates in Portuguese (pt-BR).
- App depends on Supabase (database + `user-progress` edge function) for user progress data.

## Brand personality & voice

- Not yet established beyond assistant language (pt-BR).

## Visual design & UX direction

- Loading state via `useUserProgress` hook; must handle backend failure gracefully (a missing function/404 previously caused an infinite loading screen — avoid indefinite `loading` states; add error handling/timeouts).

## Decisions, constraints & rationale

- Correct Supabase project is `efnqhafrfbplmfsntgrn` (has app migrations + `user-progress` function). Project `bkeiwsihfjhgeztwkihx` is old/incorrect — do not use.
- Env credentials must belong to the same Supabase project; keep keys in env/secure storage only, never hardcode or store in memory.
- RESOLVED diagnosis of the 401 password screen: the site was published as an anonymous **Netlify Drop** (no logged-in account). Netlify's policy since 2024 locks unclaimed drops behind a temporary password until claimed by an account. The gate page's internal "claimed-gate" markup confirms this. Neither Bolt's visibility setting nor a personal Netlify account's password protection is the cause.
- Fix path (given in order): (1) Project settings → Domains & Hosting → set Hosting Provider to Bolt Cloud, then Publish; (2) if Netlify integration is selected/stuck, disconnect it under Applications → Netlify → Disconnect and republish; (3) alternatively claim the orphaned site via a Netlify account; (4) if hosting selector is locked, escalate to Bolt support with the URL and diagnosis.
- Earlier hypotheses (Bolt visibility, user's Netlify access control) were ruled out — user confirmed visibility was Public and site was already hosted on Netlify.
- Build, credentials, and database verified healthy; app code is fine — the block is purely hosting-related.

## Open questions & assumptions

- User reported "não funcionou, já está hospedado aqui" — ambiguous whether they tried the Bolt Cloud provider switch or the disconnect; the claim-gate may still be active. Current hosting state (Bolt Cloud vs Netlify drop) unconfirmed.
- End-to-end data flows after resolving hosting still unverified (only the build was verified).