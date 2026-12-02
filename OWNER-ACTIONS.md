# Owner actions — the go-live list

The build is complete. What is left is the owner's: accounts, hosts, keys, signatures, legal review and the decisions only the owner can take. Nothing here blocks code or CI; it blocks going live. Work **top to bottom**: the order is the safe order, and a later line often needs an earlier one.

- Operators' commands (build, secrets, migrations, start, backup) are **not** repeated here: the platform's [`Docs/go-live-checklist.md`](coldmail-platform/Docs/go-live-checklist.md) is the one ordered list of all 60 steps, owner and operator (the number in brackets below is its item), and [`Docs/runbook.md`](coldmail-platform/Docs/runbook.md) holds the procedures. Row ids **G\*** (module 1), **M2-GL-\*** (module 2) and **M3 §n** (module 3) point into the modules' own checklists.
- Work that is **not** a launch gate and was decided to wait is in each repository's `Docs/future-work.md` (the platform's is [`future-work.md`](coldmail-platform/Docs/future-work.md)); the accepted risks are the `ACCEPTED` rows of [`security-review.md`](coldmail-platform/Docs/security-review.md).
- L is the first real send. Tick a box only with the evidence in hand; write the date beside it.
- Updated 2026-11-29 (Phase 8, the final phase). The earlier long version of this file is in git history (`git log -- OWNER-ACTIONS.md`).

## 1. Accounts, hosts and settings that only the owner can make

- [ ] **Supabase project on a paid plan** (point-in-time recovery needs it); give the operator the direct connection string of the role `postgres` and the session-pooler one. [1]
- [ ] **Supabase Auth:** email and password on, **public sign-up off** [2]; **TOTP enrolment and verification ON** (every administrator signs in with a code) [3]; **JWT expiry 900 seconds** [4]; Site URL and the one allowed redirect URL = the app's public address [5]; `public` removed from the exposed API schemas, and none of `platform`, `verify`, `send_managed`, `send_byo` ever added [6].
- [ ] **Supabase Auth rate limits raised** (sign-in, token refresh, verify, recovery) well above the sum of the platform's own limits for the customers you expect, because the sign-in service counts the platform as one client (security review SR-16). Self-hosted: the `GOTRUE_RATE_LIMIT_*` settings.
- [ ] **Point-in-time recovery on, retention at least 7 days.** [7]
- [ ] **A domain name for the public edge**, its A (and AAAA) record at the VPS, and a contact address for certificate notices. [8]
- [ ] **The VPS:** Linux, Docker with Compose v2, more than 4 GB of memory, inbound 80 and 443 only (SSH by key). [9]
- [ ] **The port-25 host for module 1's verifier node,** vetted on a **refundable** trial before it is paid for (V1 to V5: port 25 open, settable PTR, a clean dedicated IP); DNS (A, PTR, SPF) for the verifier domain; WireGuard between the VPS and the node. [10, 11] (G1.1 to G1.8; `coldmail-verify/Docs/install-and-deploy.md`, `coldmail-platform/deploy/m1-node/`)
- [ ] **The verification vendor, only if the fallback will be used:** the account, the data-processing agreement **signed**, the due-diligence list finished, the real price per check and the rate-limit behaviour read from the account. If it will not be used, write "not used". [12] (G2.1, G2.2, G2.4; `coldmail-verify/Docs/vendor-zerobounce.md`)
- [ ] **For the smoke tests:** a real account at a real sending provider for module 2's pool; a real mailbox and its SMTP details for module 3; two recipient addresses you control at two different mail providers. [13]
- [ ] **An alert receiver** (an `https` address that checks the signature, and a signing secret of 32 to 256 characters) **and an uptime monitor** on `/healthz` that phones a person. [14, 36]
- [ ] **The backup target and the key pair:** an off-host bucket whose credential for the backup host can write and list but **not delete**; an `age` key pair made on a laptop that is **not** the backup host; the private key held offline by **two named people**. [15]

## 2. Keys, money and signatures

- [ ] **The irreplaceable secrets copied off the VPS to two independent places on the day they are made:** `deploy/secrets/m2/kms-master.key`, `deploy/secrets/m3/kms-master.key`, `M1_PEPPER`; each module's `ca.key` moved off the machine. Fill in the "where it lives" tables. [18, 28] (M2-GL-8, M3 §8)
- [ ] **Hold the exported key bundle in two places** and export it again after every rotation. [28]
- [ ] **Set the five unit costs;** replace the vendor price's placeholder of 2 after reading the real price. [27]
- [ ] **Sign** `coldmail-send-byo/Docs/accepted-risk-master-key.md` (master key without rotation, accepted for version 1). [29]
- [ ] **Decide, once, on the module 3 credential break-glass and write it down.** Leave `ADMIN_BREAK_GLASS` **unset** unless you accept that an operator can then read one customer's SMTP password (audited before the reveal). The console shows a banner and raises an alert if it is on. [30]
- [ ] **The first two administrators enrol their authenticator at once** (the one-time code lasts 30 minutes); the second before the first is ever needed for recovery. [21]

## 3. The words (before any customer signs)

- [ ] **A lawyer reviews and approves** [`terms-disclosures-draft.md`](coldmail-platform/Docs/terms-disclosures-draft.md): content monitoring by the operator, the outside vendor and its opt-out, "your sends train our accuracy" (use it only once that feed is on: `future-work.md` FW-3), unsubscribe handling, the customer's responsibility when removing a suppression, the 7-day retention and the backups, acceptable use, and the position on erasure and access requests (FW-1). Decide whether to name the vendor. [48] (G2.6, G3.5)
- [ ] **Approve the wording that replaces the placeholder lines in the app** (the vendor opt-out setting, the verify preview) and decide where the terms are shown or linked. [49]
- [ ] **Decide how a customer's acceptance of the terms is obtained and kept** (the platform records none: FW-9). [48]
- [ ] **The name.** The product is called **Cachet** only as a working name: do the trademark and domain check before a customer sees it. The name is written in one file (`coldmail-platform/web/src/brand/name.ts`, one gate keeps it there), so a rename is one edit and a build. While you are at it, decide whether to darken the form-field border: the palette's `#D6D4CF` is 1.37:1 on white, below the 3:1 that WCAG asks of a control's edge (`Docs/reskin-spec.md`, findings).

## 4. Real systems: you take part in the smoke tests

- [ ] **Module 2** on a real shared pool: one real send arrives in **both** inboxes (spam folders checked); the daily limits restored afterwards. [41] (M2-GL-1, M2-GL-11)
- [ ] **Module 3** with a real mailbox as a throwaway customer. [42] (M3 §1, §11)
- [ ] **Open a message in a real inbox of each provider and use the unsubscribe link and the one-click header;** confirm the next job leaves the address out. [43]
- [ ] **Decide each sending account is pre-warmed** (the modules have no ramp logic). [44] (M2-GL-7, M3 §7)
- [ ] **Be present for the first restore drill** on staging with the real provider (the time it took goes beside the box). [32]
- [ ] **If the vendor is used, say when it is switched on:** last, after the node is proven. [40]

## 5. The go decision

- [ ] **Calendar:** L, L+14, L+21, L+28, the quarterly restore drill, and the end dates of the module certificates (1825 days for the leaves, 3650 for the authorities). [50]
- [ ] **Re-pin the base images before the first customer** (the operator's job, go-live item 46): three HIGH advisories with fixes were published for the Alpine packages of the pinned bases after the build, so `coldmail-platform/.trivyignore` lists them until 2026-12-31 (and the image scan turns red again that day if nobody has re-resolved the digests and deleted the entries): `coldmail-platform/Docs/security-review.md`, section 7.
- [ ] **Go or no-go,** and **who is on call for the first week.** Every box above is ticked with evidence, or you have written down why one is not and what it costs; no alert is open. [51]
- [ ] **Pick the first hand-picked customers;** decide the credits each gets, whether module 3 is enabled for them and for how long; fill in the "who to call" table of the onboarding runbook. [52]

## 6. After launch (dates from L; read the shadow count first, one change at a time)

- [ ] L+14: `retention_mode` to `enforce` in module 2 and module 3 (module 2 first, read the next sweep, then module 3). [54]
- [ ] L+14 at the earliest: `autoquarantine_mode`, `autopause_mode` and `campaign_expiry_mode` to `enforce` if the shadow rows show no false positive; otherwise tune and look again at L+21. Module 1's block-rate quarantine: read and decide. [55, 56, 57]
- [ ] L+28: `account_purge_mode` to `enforce` in module 3 (**irreversible per row;** 14 days after the retention promotion really happened, never in the same sitting). [58]
- [ ] From L+28, if the vendor is used: the cumulative egress figure and a periodic deletion request; real accuracy numbers once real outcomes exist. One real greylist round trip, and the two-box reputation test when a second IP exists. [59] (G1.16, G1.17, G2.8, G2.9, G3.6)
- [ ] Every quarter: the restore drill, who holds the key bundle's private key (has someone left?), a vulnerability scan, certificate dates, a panic-switch rehearsal, a read of the audit log. [60]

## Workstation (not launch gates)

- [ ] Re-enable virtualisation in the BIOS (Intel VT-x) so Docker can start; then list and remove this project's leftover images and volumes. Local runs are rehearsal only: the GitHub runner is the evidence.
- [ ] Exclude the repository folder from Norton real-time scanning (it makes `git commit` fail at random).
- [ ] Raise WSL memory in `%USERPROFILE%\.wslconfig` to 10 GB, then `wsl --shutdown`; keep several GB free on `C:`.
- [ ] GitHub, Settings, Emails: tick **Keep my email addresses private** and **Block command line pushes that expose my email**.
- [ ] Archive `github.com/zexSites/codmailling-module-3` (never touched by us).
- [ ] Optional: delete the three deploy keys and their three Actions secrets (the workflows clone the public modules anonymously); delete the reference folder `coldmail-send-managed/Docs/history/mailflow-worker (Sender Inspiration)/` if you no longer want it; retire the older `coldmail` tree after checking it for unpushed work.
