GRADUATE v11 — Guest Loading Optimization

Deploy website files:
1. Back up the current index.html.
2. Extract this ZIP at the root of the existing GRADUATE GitHub repository.
3. Replace index.html and upload the included assets/ folder next to it.
4. Keep all other existing repository files; do not replace the repository wholesale.
5. Commit and push to main.

Do not upload index.html alone: this version references ./assets/media/.

The supabase/functions/ folders included here are source-sync copies for the two Edge Functions already deployed to Supabase:
- shared-memory-list v7
- guest-session v9

They are included so the repository matches the deployed backend. Do not redeploy unless you are syncing from the repository.

Existing invitation features, including outfit suggestion, separate Little Note and Album note, location map, pinning, RSVP, invitation snapshots, guest management, and the existing intro are retained.
