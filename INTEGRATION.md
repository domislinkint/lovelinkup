# LoveLinkUp recovery and integration

Follow the [shared delivery roadmap](https://github.com/amaechiu-del/Domislink-Linkups/blob/feature/mc01-mc04-digital-city-loader/LINKUPS-ROADMAP.md) in [Linkups PR #1](https://github.com/amaechiu-del/Domislink-Linkups/pull/1). Access to the companion repository may be required. Record local evidence here if the shared roadmap is unavailable.

LoveLinkUp owns matchmaking and private profile preferences. Linkups owns cities, communities, listings and advertising. Reuse central SSO, OneLink and Pay. Keep the applications separate and share only the data required for a consented feature.

- [ ] LK-06. Inspect current branches and dependencies. The 17 December 2026 review found Firebase client and server authentication code, but could not locate root index.html, src/App.jsx or backend/server.js on main. Verify the actual entry points and Firebase dependencies before restoring missing pieces. Demonstrate a clean build, app launch, protected routes and PWA installation.
- [ ] LK-07. Preserve existing sign-in while testing central SSO and verified account linking. Cover recovery, logout, expiry, cross-tenant rejection and rollback. Avoid automatic account linking based only on email.
- [ ] LK-08. Reuse city identifiers. Require explicit opt-in and test withdrawal, blocking and reporting. Keep private profile details out of public city results.
- [ ] LK-09–10. Link to existing property and service channels where appropriate. Reuse shared advertising and central Pay. Test only in the approved sandbox until release authorization.

For each change record the date, commit, test evidence, open risks and next action. Keep credentials and personal information out of commits and PRs.
