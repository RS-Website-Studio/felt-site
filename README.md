# get-felt.com

The public site for Felt, served by GitHub Pages.

- `index.html`: the waitlist page. Hand-made here. Signups go to the
  `waitlist_signups` table in Felt's production Supabase (insert only,
  see `migrations/2026_11_29_waitlist_signups.sql` in the app repository).
- `privacy/` and `terms/`: generated from the app's own legal text with
  `pnpm legal:site` in the app repository and copied here unchanged. Do not
  edit them here.
- `fonts/`: Fraunces, Spectral and Inter (SIL Open Font License), cut to
  Latin and served from this site so no visitor data goes to a font service.
