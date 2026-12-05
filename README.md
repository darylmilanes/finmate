# FinMate v1.0
Foundation release. Upload the contents of this directory to the root of your GitHub repository and enable Pages from the main branch/root. No build step. Firebase project finmate-69687 is configured. Firebase client configuration is public by design; security relies on authentication and rules.

1. Confirm Email/Password is enabled and publish firestore.rules (same rules already supplied).
2. In Authentication > Settings > Authorized domains, add your actual hosting domain (e.g. darylmilanes.com or darylmilanes.github.io) for auth email flows.
3. Open the HTTPS deployment. Create account, set profile, sign out and sign back in. Test password reset. On iOS Safari use Share > Add to Home Screen; Android use browser install menu.
4. Verify a second account cannot read/write the first account's UID path using the rules simulator or emulator.

This release permits separate private accounts, not a single UID allowlist. No financial data is imported or embedded. Expenses, income, debt and forecast tabs are explicitly marked as future modules. No financial calculations yet. Profile data is cloud-stored; only welcome preference is local. Offline shell is cached, but Firebase modules and authentication require connectivity; full offline use is not supported. No live Firebase, device or deployment testing performed. Rules are unchanged from the previously supplied dedicated-project rules. Future releases should add field validation, account deletion/export and migration. Do not enter banking credentials.

Commit: Initial FinMate v1.0 PWA foundation
