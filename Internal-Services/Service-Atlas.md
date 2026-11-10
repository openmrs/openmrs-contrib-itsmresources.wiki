# License
MPL 2.0. The code is at <https://github.com/openmrs/openmrs-contrib-atlas>.

# Description of the service
The [OpenMRS Atlas](https://atlas.openmrs.org) is a world map of OpenMRS implementations. Anyone can browse it, search and filter it, and download its public data. People who sign in with their OpenMRS ID can add a site, keep it up to date, share it, and claim a site that has no owner. Owners are reminded by email when a site hasn't been confirmed for 12 months or more.

Atlas 3.0 went live in November 2026 and replaced Atlas 2.0, an Express and MySQL app that ran on goba from 2014. The 2.0 code is kept, unmaintained, on the repository's `2.x` branch.

Atlas runs entirely on Google Cloud and Firebase. There are no OpenMRS VMs or Docker containers to look after.

# How to access it

| | Production | Staging |
|---|---|---|
| Site | <https://atlas.openmrs.org> | <https://atlas-stg.openmrs.org> |
| Google Cloud project | `openmrs-atlas` | `atlas-stg-513316` |
| Firebase Hosting site | `openmrs-atlas` | `atlas-stg-513316` |
| Cloud Run service | `atlas-service` (`us-central1`) | `atlas-service-stg` (`us-central1`) |
| Public bucket | `gs://openmrs-atlas` | `gs://openmrs-atlas-stg` |
| Keycloak | `id.openmrs.org`, realm `openmrs` | `id-stg.openmrs.org`, realm `openmrs` |
| Data | "OpenMRS Atlas" sheet in the OpenMRS Google Drive | "OpenMRS Atlas (staging)" sheet |

- **Admins** are the members of the Keycloak group `atlas-administrators` in that environment's realm. Admins can edit any marker in the Atlas and review claims. They need edit access to the sheet to make direct edits.
- **Cloud access:** the [Google Cloud console](https://console.cloud.google.com) and [Firebase console](https://console.firebase.google.com), with an account that has a role on the project. Locally, use `gcloud` with the matching `--project`.
- **Public data:**
  - `/data/atlas.json`, `/data/markers.csv` and `/data/markers.geojson`, with no contact details
  - `/rss`, a feed of recent changes
  - `/marker/<id>`, a permalink for each marker, with a link preview

# Architecture

The code, specifications and detailed docs are in [openmrs-contrib-atlas](https://github.com/openmrs/openmrs-contrib-atlas). The [README](https://github.com/openmrs/openmrs-contrib-atlas#readme) gives the overview, and [`infra/README.md`](https://github.com/openmrs/openmrs-contrib-atlas/blob/main/infra/README.md) covers the environments.

```
 Visitors ──► Firebase Hosting (map site, static) ──/api/**, /marker/**──► Cloud Run service
                    │                                                    │   │   │
                    └── /data/*, /rss ──► Cloud Storage bucket ◄─publish─┘   │   └──► Mandrill (email)
                                                                             │
 Admins ──► Google Sheet (source of truth) ◄──── reads/writes ───────────────┤
              └─ Apps Script ── "publish" ──► Cloud Run service              └──► Keycloak (sign-in,
 Cloud Scheduler ── nightly publish, daily reminders ──► Cloud Run service          account lookups)
```

## The parts

| Part | What it does | Where it runs |
|---|---|---|
| **Map site** (`web/`) | A static React and MapLibre GL JS site. Map tiles come from OpenFreeMap. It reads the published data and nothing else directly, and calls the service for anything signed in. | Firebase Hosting. `firebase.json` sends `/api/**` and `/marker/**` to Cloud Run, and `/data/*` and `/rss` to the bucket. |
| **Service** (`service/`) | A Node 24 and Hono HTTP service. It checks the sheet and publishes the public files, saves every change people make on the site, serves permalink pages and social cards, sends reminder and notice emails, and handles claims. | Cloud Run, running as `atlas-service@<project>.iam.gserviceaccount.com`. Images are in Artifact Registry repository `atlas`. |
| **Sheet** | The source of truth. Public fields are on the `markers` tab. Private data is on separate tabs (`private`, `pending`, `claims`, `reminders`, `unsubscribed`) that are never published. `changes` logs every edit, and `problems` lists rows that fail validation. | Google Sheets, shared with the service account as an Editor. |
| **Apps Script** (`apps-script/`) | Bound to the sheet. It logs direct edits and asks the service to publish, at most once a minute. It adds an **Atlas** menu with _Publish now_ and _Force publish_. | Inside the sheet. |
| **Public bucket** | `atlas.json`, `markers.csv`, `markers.geojson` and `rss.xml`; `history/` (every snapshot, kept 90 days); `cards/` (social card images); `logos/`. | Cloud Storage, readable by everyone. |
| **Scheduled jobs** | `atlas-nightly-publish` (03:00 UTC) publishes and redraws any missing social cards. `atlas-daily-reminders` (14:00 UTC) sends due reminders, at most 50 emails a day. Both sign in as `atlas-scheduler@`. | Cloud Scheduler, `us-central1`. |
| **Sign-in** | The public client `atlas` handles sign-in for the site. The confidential client `atlas-service` gives the service read-only account lookups (role `view-users`), to check OpenMRS IDs and find reminder addresses. | OpenMRS Keycloak. |
| **Email** | Reminders, "still current" links, claim decisions, and notices of new markers and claims to `infrastructure@openmrs.org`, sent from `atlas-noreply@openmrs.org`. | Mandrill, with Atlas's own API key. |
| **Analytics** | Page views and a few events. Production only. | Google Analytics, with the OpenMRS measurement ID. |
| **DNS** | `atlas.openmrs.org` and `atlas-stg.openmrs.org` are CNAMEs to their Firebase sites, with the Cloudflare proxy off so Firebase can renew the certificates. | Cloudflare, managed in [openmrs-contrib-itsm-terraform](https://github.com/openmrs/openmrs-contrib-itsm-terraform), `manual-dns/openmrs-org.tf`, `atlas_firebase_sites`. |

## Secrets and keys

All secrets are in **Secret Manager** in each project. Only `atlas-service@` can read them, and the service gets them as environment variables when it is deployed. None of them are ever sent to the browser.

| Secret | What it is | How to rotate it |
|---|---|---|
| `atlas-publish-secret` | Shared secret that the Apps Script sends when it asks for a publish | Add a new version, then update the Apps Script's `PUBLISH_SECRET` script property. |
| `atlas-keycloak-service-secret` | Client secret of the `atlas-service` Keycloak client | Regenerate it in Keycloak, then add a new version. |
| `atlas-mandrill-api-key` | Atlas's own Mandrill key, allowed only Messages › Send | Create a new key in Mandrill, add a new version, then delete the old key. |
| `atlas-link-signing-key` | Signs the "still current" and unsubscribe links in emails | Add a new version. Links already sent stop working. |

After adding a secret version, redeploy so the service picks it up. Run the deploy workflow again for that environment (see below).

Add values with `gcloud secrets versions add <name> --project=<project> --data-file=-`, paste the value, and press Ctrl-D. That keeps the value off the command line and out of shell history.

There are no long-lived deploy keys. GitHub Actions deploys as `atlas-deploy@` through Workload Identity Federation. Each project trusts only its own GitHub environment: staging trusts pushes to `main`, and production trusts approved release tags.

The other settings, such as Keycloak URLs, the site URL and the email allowlist, are variables in the GitHub environments `staging` and `production` (repository Settings › Environments). None of them are secret.

# How to deploy it

Both environments are deployed by GitHub Actions in [openmrs-contrib-atlas](https://github.com/openmrs/openmrs-contrib-atlas/actions). There is nothing to deploy by hand.

## Staging: every push to `main`

1. The `check` job runs formatting, type checks, lint, unit tests and a build. The `e2e` job runs the Playwright browser tests.
2. If both pass, `deploy-staging` builds the service image, deploys it to Cloud Run, builds the map site and deploys it to Firebase Hosting.

## Production: a release tag, approved by a maintainer

1. Tag a commit on `main` with a `<major>.<minor>` version and push the tag:
   ```sh
   git tag -a 3.2 -m "Atlas 3.2" && git push origin 3.2
   ```
2. `check` and `e2e` run on the tagged commit. `release-guard` then confirms the tag is a release and the commit is on `main`.
3. `deploy-production` waits for a required reviewer. Approve it in the run: _Review deployments_.
4. After the deploy, a GitHub Release is created with generated notes. Rewrite them for humans.

Release tags can be created only by admins and maintainers, and they can't be moved or deleted. Other tags, such as `3.2.1` or `v3.2`, run the tests but deploy nothing.

**Rolling back:** Actions › CI › _Run workflow_, choosing the older tag. It runs the same checks and needs the same approval. Rolling back doesn't touch the sheet or the published data.

**Infrastructure** (buckets, service accounts, secrets, scheduler jobs) is created by [`infra/setup.sh`](https://github.com/openmrs/openmrs-contrib-atlas/blob/main/infra/setup.sh), which is safe to run again. `infra/README.md` has the full checklist for setting up an environment.

# Troubleshooting

Start with the Cloud Run logs: Cloud console › Cloud Run › the service › Logs. The service logs one JSON line per publish (`"event":"publish"`), per email and per error. Email addresses are never logged.

```sh
gcloud logging read 'resource.type="cloud_run_revision" AND severity>=WARNING' --project=openmrs-atlas --limit=20 --freshness=1d
```

**The map is up but a change isn't showing**
- A change saved on the site is published straight away. A direct sheet edit is published by the Apps Script about a minute later. If a trigger was missed, the nightly publish catches up.
- Check the sheet's `problems` tab. Rows that fail validation are left off the map, with the reason given.
- Browsers and Firebase cache the data files for up to 5 minutes.
- To publish now, use the sheet's **Atlas › Publish now** menu, or:
  ```sh
  gcloud scheduler jobs run atlas-nightly-publish --location=us-central1 --project=openmrs-atlas
  ```

**"Publish refused" in `problems`**
- The safety check refuses to publish if the number of markers would drop below 80% of what is currently published. This guards against an accidental mass delete or a broken sheet.
- Fix the sheet. If the drop is intended, use **Atlas › Force publish (skip safety check)**.

**Bad data was published**
- Every publish is kept in `history/` for 90 days. Copy a good snapshot back over `atlas.json`, as described in [`service/README.md`, Rolling back a bad publish](https://github.com/openmrs/openmrs-contrib-atlas/blob/main/service/README.md#rolling-back-a-bad-publish).
- Fix the sheet first, or the next publish will put the bad data back.

**The site is down or shows a certificate error**
- Check the service with `curl https://<cloud run url>/health`, which should return `{"ok":true}`. `gcloud run services list --project=openmrs-atlas` shows the URL.
- Check Firebase Hosting in the Firebase console. Its custom domain status shows certificate problems.
- Check that DNS is still a CNAME to `openmrs-atlas.web.app` with the Cloudflare proxy **off**: `dig atlas.openmrs.org`. If someone turns the proxy on, Firebase can't renew the certificate.

**People can't sign in**
- In Keycloak's `atlas` client, `https://atlas.openmrs.org/` must be in **Valid redirect URIs** and **Valid post logout redirect URIs**, and `https://atlas.openmrs.org` in **Web origins**.
- If the site says the session has ended, that is Keycloak's session length, which other OpenMRS services share.
- A `503` from `/api` means the service is missing its Keycloak settings. Check the GitHub environment variables and redeploy.

**Adding an editor says an OpenMRS ID doesn't exist, or reminders aren't sent**
- The `atlas-service` Keycloak client's secret may have changed or expired. Compare it with `atlas-keycloak-service-secret`, add a new version if needed, and redeploy.

**Reminder emails aren't arriving**
- Check that `atlas-daily-reminders` is enabled: `gcloud scheduler jobs describe atlas-daily-reminders --location=us-central1 --project=openmrs-atlas`.
- The `reminders` tab records the outcome of each reminder.
- If `EMAIL_ALLOWLIST` is set in the GitHub environment, only those addresses get email. Staging always has one.
- Check Mandrill's activity log for rejections or bounces, and check that the API key is still valid.
- A person who used the unsubscribe link is listed in `unsubscribed`. They can turn reminders back on in My markers.

**Link previews show the generic world image**
- Each marker's card is drawn when it is published. Publishes after edits draw at most 10 cards, and the nightly publish draws the rest. Run the nightly job to draw them now.
- LinkedIn and Facebook keep the first preview they see for days. Their own tools can refresh it: [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/), [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/).

**A deploy failed**
- Open the failed run in GitHub Actions. A deploy fails straight away if a required GitHub environment variable is empty.
- Tests failing on a tag mean the commit needs fixing. Fix it on `main` and tag a new version. Tags can't be moved.

# Support and logs
- Code, issues and docs: <https://github.com/openmrs/openmrs-contrib-atlas>
- Logs: Cloud Run service logs in the project's Cloud console (see Troubleshooting above).
