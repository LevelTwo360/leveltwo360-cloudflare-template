# Install LevelTwo360 on your agency’s Cloudflare account

Start with the [first-day checklist](PILOT.md#first-day-with-your-test-site). It covers sign-in, test rooms, guest links, and a backup. Use the [agency safety check](../docs/compliance/agency-packet.md) before you add real photos.

A full restore cleans old photos and opens with all tours in draft and old guest links revoked. Check the staff list and all past withdrawals before sharing again. Old archives and the old installation keep their original data.

## Before you start

Your agency site owner sets this up once. Start at the [LevelTwo360 install button](https://deploy.workers.cloudflare.com/?url=https%3A%2F%2Fgithub.com%2FLevelTwo360%2Fleveltwo360-cloudflare-template). GitHub keeps a private copy of the app code for updates. Cloudflare runs the site. Choose a name for your agency's new copy. If the screen asks you to build from an empty folder, stop. Your site needs the files from the LevelTwo360 template.

When the build passes, choose **Visit**. Use your saved temporary password to create your first Administrator. Staff can then sign in on the agency site. Your agency owns the site and its photos. Keep photos, passwords and backups out of GitHub. For help, give your site owner the build number and the step that stopped. Ask your backup contact to save and test an encrypted backup.

Choose an installation owner authorized to manage the agency’s GitHub organization and Cloudflare account. Give a second authorized agency employee recovery access to both. Everyday staff sign in to LevelTwo360 separately.

Cloudflare manages your subscription. LevelTwo360 supports Workers Free and Workers Paid and requires access to Workers Builds, Worker assets, D1, KV, and SQLite Durable Objects. Setup never checks your subscription, upgrades it, or adds a payment method. On Free, usage limits can interrupt service. On Paid, usage and builds may incur charges. Your agency monitors usage and costs.

## Deploy from the official button

Use the deployment link provided for this approved release. Review eligibility and licensing in the [template overview](../README.md).

Enter the permanent Administrator password only on the agency’s deployed LevelTwo360 site. The official button supports configuration values and persistent Worker secrets. Cloudflare documents no single-use password field with guaranteed disposal on deployment success, failure and retry. Hashing in a migration or Worker would leave the original provider-side input outside the application’s control.

1. Open **Deploy to Cloudflare**. Sign in and check the agency account name.
2. Connect GitHub. Choose the agency as the owner. Let Cloudflare make a **new private copy** of LevelTwo360. If GitHub asks for access, choose just the copy it needs. If you cannot choose it, ask the agency’s GitHub owner for help. Stop if the screen points to an empty folder or a different project.
3. Name the project. Pick **Create new** in both storage boxes. Use the project name for both. Keep the build and deploy commands as shown.
4. Use your password manager to make and **save** a temporary password before you click **Deploy**. Use 24 to 128 letters, numbers or common keyboard symbols, with no spaces. Paste it into **TEMPORARY_ADMIN_PASSWORD**. You will use it to create your Administrator on the next screen.
5. Click **Deploy** once. If you close the tab, go back to **Workers & Pages**, open the same project, and check **Builds**. If the build failed, save its number and the first error. Ask the site owner to check that GitHub can read the private copy. Keep the same project and both stores when you retry.
6. When the build says **Success**, choose **Visit**. Save this website address. Enter your saved temporary password. Choose your Administrator username and a different, permanent password. Sign in and look for the **Apartment Gallery**. If the page closed after you submitted the form, reopen the same address. Sign in if setup has finished.
7. The setup password works for one hour after the database setup and stops working when the first Administrator is created. A retry keeps the same deadline. If time runs out or you lose it, open **I lost my temporary password or setup expired**. Only the site owner needs the recovery steps. Keep passwords and recovery codes private.

The site owner keeps a record of the website, the GitHub copy and the two stores. Cloudflare keeps the setup secret until the owner removes it. Everyday staff only need the agency website and their own staff login.

A failed build may leave resources provisioned. Review **Builds** and the selected bindings, fix the reported service or permission issue and retry on the existing Worker. Cloudflare's documented standard new Builds token does not list D1 Edit. If the migration reports an authorization error, use **Settings → Builds → API token** to select an agency-owned user token with the required Worker deployment and D1 Edit permissions for that account. Configure it through Cloudflare and retry the existing build. Hosted acceptance must establish what the button actually grants. An unconfigured site closes staff and guest access. If the app reports an address mismatch after a rename, use the agency recovery procedure. Keep that original Worker and domain available until the new installation is verified.

## Backups and recovery

Use the existing [encrypted apartment export](../BACKUPS.md) for routine content backups. A complete infrastructure backup contains application data, password verifiers, guest-link configuration and ready image bytes. That operation is for an agency infrastructure operator with Node.js 24. Never share the encrypted backup and private key together. Use an access-controlled location outside the checkout with approved Windows ACLs or equivalent host controls.

Provide a short-lived agency Cloudflare API token through the process environment as `LT360_CLOUDFLARE_TOKEN`. Scope it to the intended Cloudflare account, with access to read Worker settings and the account’s Workers subdomain and to edit D1 and Workers KV. Confirm the exact permission labels during hosted acceptance. GitHub and staff credentials are separate.

Run these commands from the agency’s own source copy. Uppercase values are placeholders. The key files and backup file must use new paths.

```text
npm run agency:maintenance -- keys PRIVATE_KEY_FILE PUBLIC_KEY_FILE
npm run agency:maintenance -- inspect ACCOUNT_ID WORKER_NAME
# Compare the active version, D1 and KV identifiers with your installation record.
# In PowerShell, set the receipt printed by inspect for this source.
$env:LT360_MAINTENANCE_TARGET = "SOURCE_TARGET_RECEIPT"
npm run agency:maintenance -- backup ACCOUNT_ID WORKER_NAME BACKUP_FILE PUBLIC_KEY_FILE
npm run agency:maintenance -- inspect TARGET_ACCOUNT_ID TARGET_WORKER_NAME
# Verify the destination identifiers and use its own receipt before restoring.
$env:LT360_MAINTENANCE_TARGET = "DESTINATION_TARGET_RECEIPT"
npm run agency:maintenance -- restore TARGET_ACCOUNT_ID TARGET_WORKER_NAME BACKUP_FILE PRIVATE_KEY_FILE TRUSTED_SHA256
```

- **Backup** pauses staff and guest access. The database blocks writes already in flight. Backups cover every ready image listed in D1, even when a KV listing omits it. The tool authenticates and decrypts the encrypted file locally for a restore check before reporting the SHA-256. Store that reference separately with the backup date, app revision and Worker configuration receipt. Store a separate copy of the agency repository and its dependency lockfile. Reserved uploads, sessions and transient diagnostic counters are recreated or require sign-in again.
- **Restore** first deploys the matching reviewed revision to a new Worker with independent D1 and KV resources. Leave its Administrator unclaimed and its setup code unset. Run restore against that Worker. The tool checks the trusted digest, database schema and required image bytes, restores staff accounts and guest-verification state, and pins the new URL only after copying and verifying records. Then sign in again and verify the recovered apartments and policies. Give guests the new site address and reissue invitations when needed. Restore refuses to overwrite an initialized installation.
- **Interrupted operations** are recoverable. Inspect the destination and retry the same restore with the same file and digest after the tool exits. If the process was killed, confirm it is stopped before clearing its exact owner marker with `unlock-restore ACCOUNT_ID WORKER_NAME MARKER OWNER`. This keeps the unfinished site closed. If a backup was killed, inspect and use `unlock-backup ACCOUNT_ID WORKER_NAME MARKER` only after confirming it stopped. Never unlock a job still running. Treat any file without a verified backup receipt as incomplete.
- This is a logical backup. Keep install configuration and the source revision separately. A restore targets the same reviewed schema before subsequent migrations. Back up before upgrades and periodically verify that a second agency operator can restore without the original installer.

## Updates and redeployment

The agency owns when its production branch changes. The official Git integration can build and deploy a production-branch push. Restrict writes/merges or disable automatic builds if the agency cannot enforce an approved promotion. Disable preview builds or give them isolated resources before testing with branches. This template disables public version preview URLs.

1. Review the proposed revision, dependency changes and additive migrations. Verify provenance through the approved release channel and rotate credentials if a known incident requires it.
2. Make a verified infrastructure backup. Preserve the tested previous Worker deployment and its source revision. Use a separate synthetic installation for testing the upgrade.
3. Approve and promote the exact reviewed commit in the agency repository. Keep the Worker, D1 and KV bindings. Workers Builds applies only pending migrations. Re-running against the same bindings preserves accounts, drafts, images and configuration.
4. Confirm the installed version in staff diagnostics, sign in, and verify access and playback with an approved synthetic or private sample. If code needs recovery, select the retained compatible Worker version in Cloudflare. D1 changes survive a code rollback. For data loss, restore the pre-change backup into fresh resources and switch over only after verification.

## Acceptance evidence and limits

A successful build prints the website address. Open it and finish Administrator setup. Verify staff sign-in and a private draft before sharing tours. Keep an agency copy of the verified source revision and installation summary.

[Cloudflare’s official button](https://developers.cloudflare.com/workers/platform/deploy-buttons/) · [GitHub authorization](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/github-integration/) · [Build token configuration](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/#api-token) · [Build limits and pricing](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/)
