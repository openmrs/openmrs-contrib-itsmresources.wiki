# License
MPL 2.0. The code is at <https://github.com/openmrs/openmrs-contrib-atlas>.

# Description of the service
The [OpenMRS Atlas](https://atlas.openmrs.org) is a world map of OpenMRS implementations. Anyone can browse it, search and filter it, and download its public data. People who sign in with their OpenMRS ID can add a site, keep it up to date, share it, and claim a site that has no owner. Owners are reminded by email when a site hasn't been confirmed for 12 months or more.

- **Atlas 4.0** (November 2026) moved the Atlas from Google Cloud onto OpenMRS infrastructure on Jetstream 2. It now runs as one Docker container per environment, like our other docker-compose apps.
- **Atlas 3.0** (November 2026) replaced Atlas 2.0, an Express and MySQL app that ran on goba from 2014. The 2.0 code is kept, unmaintained, on the repository's `2.x` branch.

The data still lives in a Google Sheet, and sign-in is still OpenMRS Keycloak.

# How to access it

| | Production | Staging |
|---|---|---|
| Site | <https://atlas.openmrs.org> | <https://atlas-stg.openmrs.org> |
| Host | `goba` | `gode` |
| Stack | `/root/docker/atlas` | `/root/docker/atlas-stg` |
| Compose files | [`files/atlas/`](https://github.com/openmrs/openmrs-contrib-ansible-docker-compose/tree/master/files/atlas) | [`files/atlas-stg/`](https://github.com/openmrs/openmrs-contrib-ansible-docker-compose/tree/master/files/atlas-stg) |
| Image | `openmrsinfra/atlas:production` (also `latest`) | `openmrsinfra/atlas:staging` |
| Port on the host | `8548` (nginx proxies to it) | `8548` (nginx proxies to it) |
| Data volume | `atlas_atlas-data`, mounted at `/atlas_data` | `atlas-stg_atlas-data`, mounted at `/atlas_data` |
| Keycloak | `id.openmrs.org`, realm `openmrs` | `id-stg.openmrs.org`, realm `openmrs` |
| Data | "OpenMRS Atlas" sheet in the OpenMRS Google Drive | "OpenMRS Atlas (staging)" sheet |
| Google Cloud project | "OpenMRS Atlas" (`openmrs-atlas`) | "OpenMRS Atlas Staging" (`openmrs-atlas-stg`) |
| Sheets service account | `atlas-sheets-access@openmrs-atlas.iam.gserviceaccount.com` | `atlas-stg-sheets-access@openmrs-atlas-stg.iam.gserviceaccount.com` |

- **Admins** are the members of the Keycloak group `atlas-administrators` in that environment's realm. Admins can edit any marker in the Atlas and review claims. They need edit access to the sheet to make direct edits.
- **Health check:** `curl -s localhost:8548/health` on the host, or `https://atlas.openmrs.org/health`. It answers `{"ok":true,"environment":"production","commit":"…"}`. The commit tells you which build is running.
- **Public data:**
  - `/data/atlas.json`, `/data/markers.csv` and `/data/markers.geojson`, with no contact details
  - `/rss`, a feed of recent changes
  - `/marker/<id>`, a permalink for each marker, with a link preview

# Architecture

The code, specifications and detailed docs are in [openmrs-contrib-atlas](https://github.com/openmrs/openmrs-contrib-atlas). The [README](https://github.com/openmrs/openmrs-contrib-atlas#readme) gives the overview, and [`infra/README.md`](https://github.com/openmrs/openmrs-contrib-atlas/blob/main/infra/README.md) covers the image, its settings, backups and releases in detail.

```
 Visitors ──► nginx (TLS) ──► atlas container ──► /atlas_data volume (published files, history,
                                │   │   │           cards, logos) ◄── cron-backup, nightly
                                │   │   └──► Mandrill (email)
 Admins ──► Google Sheet ◄──────┘   └──────► Keycloak (sign-in, account lookups)
              (source of truth)
              └─ Apps Script ── "publish" ──► atlas container (https://<site>/publish)
```

## The parts

| Part | What it does | Where it runs |
|---|---|---|
| **The atlas container** | One Node 24 service that does everything: it serves the map site (React and MapLibre GL JS, with OpenFreeMap tiles) and the published files, with the site's security headers. It also checks the sheet and publishes the public files, saves every change people make on the site, serves permalink pages and social cards, sends emails, handles claims, and runs the daily jobs. | `openmrsinfra/atlas` on Docker Hub, run by the stack on `goba` or `gode`. |
| **Data volume** | `atlas.json`, `markers.csv`, `markers.geojson` and `rss.xml`; `history/` (every snapshot, kept 90 days); `cards/` (social card images); `logos/`. | A named volume mounted at `/atlas_data`, owned by the container's `node` user (uid 1000). |
| **Backups** | Archives the data volume every night at 00:00. | The stack's `backup` service (`openmrsinfra/cron-backup`), writing to the host's `BACKUP_DIR` (default `/opt/backups`). |
| **Daily jobs** | The nightly publish (03:00 UTC) publishes, draws every missing social card, deletes unused logos and prunes history older than 90 days. The reminder job (14:00 UTC) sends due reminders, at most 50 emails a day. | Inside the atlas container, on its own timer. If the container is down when a job is due, that run is skipped and the next one catches up. |
| **Sheet** | The source of truth. Public fields are on the `markers` tab. Private data is on separate tabs (`private`, `pending`, `claims`, `reminders`, `unsubscribed`) that are never published. `changes` logs every edit, and `problems` lists rows that fail validation. | Google Sheets, shared as an Editor with the environment's service account. |
| **Apps Script** (`apps-script/`) | Bound to the sheet. It logs direct edits and asks the service to publish, at most once a minute. It adds an **Atlas** menu with _Publish now_ and _Force publish_. Its `SERVICE_URL` script property is the site's address. | Inside the sheet. |
| **Sign-in** | The public client `atlas` handles sign-in for the site. The confidential client `atlas-service` gives the service read-only account lookups (role `view-users`), to check OpenMRS IDs and find reminder addresses. | OpenMRS Keycloak. |
| **Email** | Reminders, "still current" links, claim decisions, and notices of new markers and claims to `infrastructure@openmrs.org`, sent from `atlas-noreply@openmrs.org`. Staging emails only the addresses in its `EMAIL_ALLOWLIST`. | Mandrill, with Atlas's own API key. |
| **Analytics** | Page views and a few events. Built into the production image only. | Google Analytics. |
| **Proxy and TLS** | Terminates TLS and forwards to port 8548. `client_max_body_size 3m` allows logo uploads of up to 2 MB. | nginx on the host, configured in [openmrs-contrib-itsmresources](https://github.com/openmrs/openmrs-contrib-itsmresources) `ansible/host_vars/<host>/vars`. Certificates come from Let's Encrypt. |
| **DNS** | `atlas.openmrs.org` is a CNAME to `goba.openmrs.org`, and `atlas-stg.openmrs.org` to `gode.openmrs.org`. | Cloudflare, managed in [openmrs-contrib-itsm-terraform](https://github.com/openmrs/openmrs-contrib-itsm-terraform). |

## Settings and secrets

Each stack's settings are in its `.env`. In openmrs-contrib-ansible-docker-compose it is encrypted with Ansible Vault (`files/atlas/.env`, `files/atlas-stg/.env`). `env.template` there lists the variables, and [`infra/README.md`, Settings](https://github.com/openmrs/openmrs-contrib-atlas/blob/main/infra/README.md#settings) explains each one. The compose file passes each setting to the container by name under `environment:`. A variable that's in `.env` but not listed there never reaches Atlas.

| Secret | What it is | How to rotate it |
|---|---|---|
| `GOOGLE_SERVICE_ACCOUNT_KEY` | The JSON key (raw, or base64 on one line) of the environment's Sheets service account | Create a new key for the account in its Google Cloud project, download as json, convert to base64 with `base64 -i openmrs-atlas.json \| tr -d '\n'; echo ""`, update `.env` using base64 string as value, redeploy, then delete the old key. |
| `PUBLISH_SECRET` | Shared secret that the Apps Script sends when it asks for a publish | Update `.env` and redeploy, then update the Apps Script's `PUBLISH_SECRET` script property. |
| `KEYCLOAK_SERVICE_CLIENT_SECRET` | Client secret of the `atlas-service` Keycloak client | Regenerate it in Keycloak, update `.env`, and redeploy. |
| `MANDRILL_API_KEY` | Atlas's own Mandrill key, allowed only Messages › Send | Create a new key in Mandrill, update `.env`, redeploy, then delete the old key. |
| `LINK_SIGNING_KEY` | Signs the "still current" and unsubscribe links in emails | Generate a new one (`openssl rand -base64 32`), update `.env`, and redeploy. Links already sent stop working. |

- **Change secrets in the vault file.** Ansible overwrites a `.env` edited by hand on the host at the next deploy.
- **Production has no `EMAIL_ALLOWLIST` line.** There, an empty value would mean "email no one", and leaving it unset means everyone. Staging's allowlist is a list of addresses separated by commas.
- **Build settings must match.** `SITE_URL`, `KEYCLOAK_ISSUER` and `KEYCLOAK_CLIENT_ID` are also GitHub environment variables (repository Settings › Environments), because they are built into the map site, along with production's `GA_ID`. Each environment's GitHub values and its `.env` must agree, or sign-in breaks.
- **GitHub Actions** pushes images with the org-level `DOCKER_HUB_USERNAME` and `DOCKER_HUB_TOKEN` secrets.

# How to deploy it

GitHub Actions in [openmrs-contrib-atlas](https://github.com/openmrs/openmrs-contrib-atlas/actions) builds the image and pushes it to Docker Hub.

> **For now, new images aren't picked up automatically.** The automatic redeploy isn't working on `gode` or `goba`. After a new image is pushed, update the stack by hand (see [How to start, stop and restart it](#how-to-start-stop-and-restart-it)) and check that `/health` reports the new commit.

## Staging: every push to `main`
1. The `check` job runs formatting, type checks, lint, unit tests and a build. The `e2e` job runs the Playwright browser tests.
2. If both pass, `deploy-staging` builds the staging image and pushes `openmrsinfra/atlas:staging`, plus `staging-<short sha>`.
3. On `gode`, pull and restart the stack.

## Production: a release tag
1. Tag a commit on `main` with a `<major>.<minor>` version and push the tag:
   ```sh
   git tag -a 4.1 -m "Atlas 4.1" && git push origin 4.1
   ```
2. `check` and `e2e` run on the tagged commit.
3. It pushes `openmrsinfra/atlas:production`, `latest` and the release number (`4.1`).
4. On `goba`, pull and restart the stack.
5. A GitHub Release is created with generated notes. Rewrite them for humans.

Release tags can be created only by admins and maintainers, and they can't be moved or deleted. Other tags, such as `4.1.1` or `v4.1`, run the tests but push nothing.

**Rolling back:**
- **Through CI:** Actions › CI › _Run workflow_, choosing the older tag. It runs the same checks and pushes that release as `production` again. Then pull and restart on `goba`.
- **In a hurry:** point the stack's image at a release's own tag, such as `openmrsinfra/atlas:4.0`, and run `docker compose up -d`. Put it back to `:production` afterwards.

Rolling back doesn't touch the sheet or the published data.

**Setting up the stack** (compose file, vault-encrypted `.env`, nginx and certificates, `docker_deployment`) follows [How to deploy new docker-compose application](How-to-deploy-new-docker-compose-application). `infra/README.md` has an example compose service and the Atlas-specific checklist.

# How to start, stop and restart it
On the host, in the stack's folder (`/root/docker/atlas` on `goba`, `/root/docker/atlas-stg` on `gode`):

```sh
docker compose ps                                  # state and health of atlas and backup
docker compose logs -t --tail 100 --follow atlas   # the service's logs with timestamp (-t)
docker compose restart atlas                       # restart, same image and same settings
docker compose up -d                               # recreate after editing .env (restart won't read it)
docker compose pull && docker compose up -d        # update to the newest image and restart
docker compose stop atlas                          # stop (the site answers 502 until started)
docker compose start atlas                         # start again
```

`deploy-compose atlas` (or `atlas-stg`) also recreates the containers. It keeps the data volume, because the stack's `deploy.env` sets `DESTROY_VOLUMES=false`. See also [How to debug docker-compose application](How-to-debug-docker-compose-application).

- **Run exactly one atlas container per environment.** Never scale it up or run a second copy against the same sheet. Sheet writes and publishes are queued in memory, so two containers would overwrite each other's changes.
- **Never delete the data volume.** Logos are kept only there and in the backups.
- **A restart is safe.** The site comes back within a few seconds, and nothing is lost: the sheet holds the data, and the volume holds the files. A restart doesn't publish. The first publish happens on the next edit, on _Publish now_, or at 03:00 UTC.

# Troubleshooting

Start with the logs, `docker compose logs --tail 200 atlas`. The service logs one JSON line per event. Email addresses are never logged. Useful events:

| Event | Meaning |
|---|---|
| `publish` | A publish ran. `caller` is `apps-script` (the sheet) or `scheduler` (the nightly run), followed by the result. |
| `job-scheduled`, `job-failed`, `job-skipped` | The daily jobs: when each runs next, a failure, or a run skipped because the last one was still going. |
| `jobs-off` | The daily jobs are turned off (`SCHEDULED_JOBS=off`). It should never appear on `goba` or `gode`. |
| `logos-swept`, `history-pruned` | The nightly clean-up of unused logos and old snapshots. |
| `email-off`, `accounts-off` | No Mandrill key, or no working Keycloak service client. Email or account lookups are off. |

**The site shows "The Atlas data could not be loaded."**
- `/data/atlas.json` hasn't been published into this volume yet, for example on a new or restored volume. Use **Atlas › Publish now** in the sheet. If the sheet can't reach the service, publish from the host instead:
  ```sh
  cd /root/docker/atlas
  (set -a && . ./.env && curl -s -X POST -H "Authorization: Bearer $PUBLISH_SECRET" http://127.0.0.1:8548/publish)
  ```
  It should answer `{"status":"published","markers":…,"problems":0}`.

**The site is down (502) or the container keeps restarting**
- `docker compose ps`: is `atlas` up and `healthy`? Then check `curl -s localhost:8548/health` on the host.
- If it keeps restarting, the last log lines say why, usually a missing or bad setting. For example, `SHEET_ID is not set`, or a `GOOGLE_SERVICE_ACCOUNT_KEY` that isn't valid JSON or base64. A staging image refuses to start with `EMAIL_ALLOWLIST=*`.
- If the container is healthy but the site isn't, check nginx: `/var/log/nginx/atlas_error.log`, and that the vhost still proxies to `127.0.0.1:8548`.
- Certificate errors: the host's Let's Encrypt certificate must list the site (`letsencrypt_cert_domains` in the host's Ansible vars).

**The map is up but a change isn't showing**
- A change saved on the site is published straight away. A direct sheet edit is published by the Apps Script about a minute later. If a trigger was missed, the nightly publish catches up.
- Check the sheet's `problems` tab. Rows that fail validation are left off the map, with the reason given.
- Browsers cache the data files for up to 5 minutes.
- Check that the Apps Script's `SERVICE_URL` is the site's address, and that its `PUBLISH_SECRET` matches `.env`. A mismatch shows in the Apps Script's executions as a `401`.

**"Publish refused" in `problems`**
- The safety check refuses to publish if the number of markers would drop below 80% of what is currently published. This guards against an accidental mass delete or a broken sheet.
- Fix the sheet. If the drop is intended, use **Atlas › Force publish (skip safety check)**.

**Publishing fails with "The caller does not have permission"**
- The sheet isn't shared, as an Editor, with the service account whose key is in `.env`. Share it, or check that `.env` has the right environment's key.

**Bad data was published**
- Every publish is kept in `history/` for 90 days. To put an earlier snapshot back:
  ```sh
  docker compose exec atlas ls /atlas_data/history | tail -5
  docker compose exec atlas cp /atlas_data/history/atlas-<time>.json /atlas_data/atlas.json
  ```
- Fix the sheet first, or the next publish will put the bad data back.

**A logo is missing, or a file was deleted**
- Restore it from the most recent backup that has it (in the host's `BACKUP_DIR`), then copy it back under the same name:
  ```sh
  docker cp <restored>/logos/<name>.webp $(docker compose ps -q atlas):/atlas_data/logos/<name>.webp
  ```
- Files copied into the volume some other way must be owned by uid 1000, or the service can't replace or delete them.

**Logo uploads fail with "413 Request Entity Too Large"**
- nginx is refusing the request before Atlas sees it. The vhost needs `client_max_body_size 3m`.

**People can't sign in**
- In Keycloak's `atlas` client, `https://atlas.openmrs.org/` must be in **Valid redirect URIs** and **Valid post logout redirect URIs**, and `https://atlas.openmrs.org` in **Web origins**.
- The site's built-in Keycloak settings (GitHub environment variables) and the stack's `.env` must name the same issuer and client. If they don't match, sign-in fails, or the browser console shows the sign-in frame blocked by the content security policy.
- If the site says the session has ended, that is Keycloak's session length, which other OpenMRS services share.
- A `503` from `/api` means the service is missing its Keycloak settings. Check `.env`.

**Adding an editor says an OpenMRS ID doesn't exist, or reminders aren't sent**
- The `atlas-service` Keycloak client's secret may have changed. Look for `accounts-off` in the logs, compare the secret with `KEYCLOAK_SERVICE_CLIENT_SECRET` in `.env`, and redeploy.

**Reminder emails aren't arriving**
- Look for the reminder job in the logs: `job-scheduled` for `reminders`, and no `job-failed`.
- The `reminders` tab records the outcome of each reminder.
- Production must have no `EMAIL_ALLOWLIST` line at all. Staging emails only its allowlist.
- Check Mandrill's activity log for rejections or bounces, and that the API key is still valid (`email-off` in the logs means there is none).
- A person who used the unsubscribe link is listed in `unsubscribed`. They can turn reminders back on in My markers.

**Link previews show the generic world image**
- Each marker's card is drawn when it is published. Publishes after edits draw at most 10 cards, and the nightly publish draws the rest. A new or restored volume has all its cards after the first night.
- LinkedIn and Facebook keep the first preview they see for days. Their own tools can refresh it: [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/), [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/).

**A deploy failed in GitHub Actions**
- Open the failed run. A deploy fails straight away if a required GitHub environment variable is empty.
- Tests failing on a tag mean the commit needs fixing. Fix it on `main` and tag a new version. Tags can't be moved.

# Google Cloud
Atlas uses Google Cloud only to reach its sheet. Each environment's project holds just that environment's Sheets service account, with the Sheets API turned on:

| | Production | Staging |
|---|---|---|
| Project | "OpenMRS Atlas" (`openmrs-atlas`) | "OpenMRS Atlas Staging" (`openmrs-atlas-stg`) |
| Service account | `atlas-sheets-access@openmrs-atlas.iam.gserviceaccount.com` | `atlas-stg-sheets-access@openmrs-atlas-stg.iam.gserviceaccount.com` |

Keep both projects: deleting one, or its service account or key, stops that environment from publishing. The 3.x hosting (Cloud Run, Firebase Hosting, the `gs://openmrs-atlas` and `gs://openmrs-atlas-stg` buckets, Secret Manager and Cloud Scheduler) was deleted in November 2026. Its snapshot history from before 4.0 was copied into each environment's `/atlas_data/history/`, where it is pruned after 90 days like any other snapshot.

# Support and logs
- Code, issues and docs: <https://github.com/openmrs/openmrs-contrib-atlas>
- Logs: `docker compose logs atlas` in the stack's folder on the host; nginx logs in `/var/log/nginx/atlas_access.log` and `atlas_error.log`.
