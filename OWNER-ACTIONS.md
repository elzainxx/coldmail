# Owner actions

Only real-world actions are listed. Decisions are made and recorded in each repository's `Docs/`; the earlier long version of this file is in git history (`git log -- OWNER-ACTIONS.md`).
Row ids point at a module's `Docs/go-live-checklist.md` (**G\*** = verify, **M2-GL-\*** = send-managed, **M3 §n** = send-byo). L = launch day.
Updated 2026-11-28 (Phase 7). Nothing here blocks code or CI; it blocks going live.

## Before go-live

**Accounts**
- [ ] ZeroBounce: create the account, sign the DPA, finish the due-diligence list (G2.1, G2.2). `coldmail-verify/Docs/vendor-zerobounce.md`
- [ ] Read the real price per check and the rate-limit behaviour from the account, then set `TM_EXTERNAL_RATE_CEILING`, the daily spend cap and the `m1_vendor` platform price (G2.4).
- [ ] Supabase project: direct (session) connection string for the migrator; remove `public` and `platform` from the exposed API schemas. `coldmail-platform/Docs/install.md`
- [ ] Supabase Auth, Authentication, URL configuration: the Site URL and the allowed redirect URL are the public address of the app (invite and password-recovery links open the app there); no public sign-up.
- [ ] Supabase Auth, Multi-factor: TOTP enrolment and verification are ON (every administrator signs in with a code; the admin console refuses a session without one). Keep the service-role key for the platform's invitations only (it lives in the host's secret store).
- [ ] A real sending account at a real provider, and two recipient addresses you control at different providers (for the smoke test).
- [ ] A domain name for the public edge and its DNS records (the edge file is built in P8).

**Keys and secrets** (only in the host's secret store, never in a repository)
- [ ] Master KMS key backed up off-host in two places; "where it lives" table filled in (M2-GL-8, M3 §8). `Docs/operator-runbook.md`
- [ ] Recovery drill run on staging with your key, to a completed send.
- [ ] `PLATFORM_JWKS_URL` or `PLATFORM_JWT_SECRET`, and `PLATFORM_JWT_ISSUER`; `PLATFORM_M1_KEY_SECRET`; the three module URLs and service tokens (`coldmail-platform/Docs/config-reference.md`).
- [ ] `PLATFORM_UNSUBSCRIBE_SECRET` (at least 32 random bytes) and `PLATFORM_PUBLIC_BASE_URL` (the https address of the edge): without them a send job cannot be confirmed.
- [ ] The user app and its sign-in (Phase 7): `PLATFORM_WEB_DIR` (the built app, baked into the image at `/srv/web`), `PLATFORM_GOTRUE_URL` (where the SERVICE reaches Supabase Auth; the browser no longer talks to it, and `PLATFORM_PUBLIC_SUPABASE_URL` is gone) and `PLATFORM_PUBLIC_SUPABASE_ANON_KEY` (the public anon key, used by the service only): the service refuses to start with the first set and either of the others missing. `PLATFORM_PUBLIC_BASE_URL` must be the https address of the edge (the sign-in cookie and its CSRF check read it).
- [ ] The admin console: `PLATFORM_GOTRUE_SERVICE_KEY` (invitations), `PLATFORM_M2_ADMIN_TOKEN` (module 2's operator key; `PLATFORM_M3_ADMIN_TOKEN` exists) and, in each of modules 2 and 3, `ADMIN_API_KEY_HASHES` (the console drives their operator routes: without it their screens say the module is not configured). Optional dials with defaults: `PLATFORM_IMPERSONATION_MINUTES` (30), `PLATFORM_ADMIN_MFA_FRESH_SECONDS` (120), `PLATFORM_STUCK_JOB_MINUTES` (30), `PLATFORM_SESSION_MAX_DAYS` (30).
- [ ] ZeroBounce key in the variable named by `TM_EXTERNAL_ZEROBOUNCE_KEY_ENV`.
- [ ] KMS key policy: Decrypt for the Control's runtime role only; record who checked it (M2-GL-4, M3 §4).

**Hosts**
- [ ] A port-25 host for the verifier node, vetted on a refundable trial: V1 to V5, short hostname, egress firewall, IMDSv2, DNS, PTR (G1.1 to G1.8). `coldmail-verify/Docs/install-and-deploy.md`
- [ ] Production database: apply the platform migrations first, then each module's; run `db/install/preprovision.sql` (step 2) and `db/install/postmodule1.sql` (step 3b: it now also creates the read-only `platform.m1_nodes()` the console shows module 1's nodes through; run it again after upgrading) as `postgres`. `coldmail-platform/Docs/install.md`
- [ ] Diff the real `public.users` and `public.job_items` against the assumed shape; confirm the advisory-lock bands are unused by the platform (M2-GL-2/3, M3 §2/3).
- [ ] Real workers provisioned, monitoring and a received test alert, logs with retention (M2-GL-5, M2-GL-10, M3 §5, §10).
- [ ] Module 3 `smtp_host_allow_cidrs` stays empty in production.

**Signatures**
- [ ] Sign `coldmail-send-byo/Docs/accepted-risk-master-key.md` (master key without rotation, accepted for V1).
- [ ] Decide, once, on the module 3 credential break-glass (ADR-0024 of module 3, checklist row 4a): the route exists but is OFF unless module 3's Control is started with `ADMIN_BREAK_GLASS=enabled`. Switching it on lets an operator, with a fresh second factor and a typed reason, read ONE user's plaintext SMTP password once (audited before the reveal). Leave it unset unless you accept that the operator can then read a credential.
- [ ] First administrator: after `platform-migrate create-first-admin`, sign in once and enrol the authenticator (the screen shows a QR code); a second administrator should be created and enrolled before the first is ever needed for recovery.
- [ ] Approve the terms and the disclosure wordings (ZeroBounce egress with opt-out, "your sends train our accuracy") when P8 drafts them (G2.6, G3.5).

## Launch day
- [ ] `govulncheck ./...` in every module and the platform; re-resolve pinned image digests (M2-GL-9, M3 §9, G0.4).
- [ ] Full harness green against the images you deploy; SIGTERM grace at least `shutdown_drain_timeout_sec`; `/readyz` green (M2-GL-PF, M3 pre-flight).
- [ ] First audit green on the verifier node; warm-up cap 50 (G1.9, G1.10); acceptance proofs on the real IP (G1.12).
- [ ] Real shared pool and accounts, one real `quote, run, report` to `sent` (M2-GL-1); self-serve path as a throwaway user (M3 §1); pre-warm the sending accounts (M2-GL-7, M3 §7).
- [ ] Real-provider smoke test, then restore `daily_limit` and diff against the baseline (M2-GL-11, M3 §11). Check that the one-click unsubscribe works in the real inbox.
- [ ] Switch the vendor on last: `TM_EXTERNAL_DPA_CONFIRMED=true`, `TM_FALLBACK_MODE=enabled` (G2.5). Remove `PLATFORM_M1_VENDOR_REACHABLE` from the deployment if it is still set.
- [ ] First admin: `platform-migrate create-first-admin` (install step 4).

## After launch (dates relative to L; read the shadow count first, one change at a time)
- [ ] L+14: `retention_mode` to `enforce` in module 2 and module 3 (M2-GL-12, M3 §14).
- [ ] L+14: `autoquarantine_mode` and `autopause_mode` (both senders) and `campaign_expiry_mode` (module 3) to `enforce` if the shadow rows show no false positive; otherwise tune and look again at L+21 (M2-GL-6, M3 §6).
- [ ] L+28: `account_purge_mode` to `enforce` in module 3 (irreversible per row).
- [ ] G3.6 and G2.8, G2.9: real accuracy numbers; the standing vendor controls and the periodic deletion request.
- [ ] Observe one real greylist round trip and the two-box reputation test when a second IP exists (G1.16, G1.17).

## Workstation
- [ ] Re-enable virtualisation in the BIOS (Intel VT-x) so Docker can start; then list and remove this project's leftover images and volumes (names in git history of this file).
- [ ] Exclude the repository folder from Norton real-time scanning.
- [ ] Raise WSL memory in `%USERPROFILE%\.wslconfig` to 10 GB, then `wsl --shutdown`; keep several GB free on `C:`.
- [ ] GitHub, Settings, Emails: tick **Keep my email addresses private** and **Block command line pushes that expose my email**.
- [ ] Archive `github.com/zexSites/codmailling-module-3` (never touched by us).
- [ ] Optional: delete the three deploy keys and their three Actions secrets (the workflows clone the public modules anonymously).
- [ ] Optional: delete the reference folder `coldmail-send-managed/Docs/history/mailflow-worker (Sender Inspiration)/` if you no longer want it; retire the older `coldmail` tree after checking it for unpushed work.
