# Project memory

## Product intent & audience

- Live site: `walletsecurity.bolt.host` — a wallet/security app hosted on Bolt (not Netlify; user initially assumed Netlify was involved).
- App depends on Supabase (database + `user-progress` edge function) for user progress data.

## Brand personality & voice

- Not yet established; assistant communicates with the user in Portuguese (pt-BR).

## Visual design & UX direction

- App has a loading state via `useUserProgress` hook; must handle backend failure gracefully (a missing function/404 previously caused an infinite loading screen — avoid indefinite `loading` states; add error handling/timeouts).

## Decisions, constraints & rationale

- Correct Supabase project is `efnqhafrfbplmfsntgrn` (contains app migrations and the `user-progress` function). Project `bkeiwsihfjhgeztwkihx` is an old/incorrect project — do not use it.
- Env credentials must be consistent: URL and anon key must belong to the same Supabase project (they were previously mixed, breaking all DB communication). Keep keys in environment files / secure storage only; never hardcode.
- Site visibility issue persists: user reports the password-protection screen was NOT fixed ("nao corrigiu"). Site was still Private despite instructions. Only code fixes are possible from the assistant side; visibility is a Bolt Publish-menu setting the user must change, and requires clicking Update/Publish to apply (toggling alone is insufficient).
- If the visibility toggle appears locked or reverts to Private, likely cause is a Bolt team setting ("Published site visibility") enforced by the team admin — user may need to publish from an individual account.
- Deployment/hosting is Bolt-native; investigate Bolt-side causes before assuming external hosts like Netlify.

## Open questions & assumptions

- UNRESOLVED: site still password-protected. Verify whether user applied Public + Update correctly; check for team-enforced visibility if it stays locked.
- Not yet confirmed whether all data flows work end-to-end after the credential fix (only build was verified).
- User's actual intent regarding "Netlify" unclear — possibly confusion about hosting; clarified it's Bolt-hosted.