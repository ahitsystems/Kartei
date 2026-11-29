---
title: Administrator manual
lang: en
role: admin
other: /de/admin.html
---

# Administrator manual

This manual is for the IT administrators who install, configure and run Kartei. It covers the Docker setup, operation (updates, backup, logs) and every page of the *Settings*. Everyday work with contacts (searching, editing, reviews, proposals, the recycle bin) is described in the [user manual](user.html).

## Overview

Kartei is the central contact directory for persons and companies. Admins define the fields, contacts are maintained in the web app, and Kartei passes the data on to other systems:

| Target | How | Configured under |
|---|---|---|
| Phones with an Exchange Online mailbox (iPhone and Android) | contact folder in each mailbox, stored on the phone by the Outlook app | *Settings → Outlook / Exchange* |
| Desk phones (Yealink, Snom, Grandstream) and the caller display of phone systems | remote phonebook (XML) and number lookup | *Settings → Phones & CardDAV* |
| Phones without a mailbox (e.g. shared phones), or without Microsoft 365 | read-only CardDAV address book (iPhone; Android needs a CardDAV app) | *Settings → Phones & CardDAV* |
| Systems that read contacts from Active Directory (e.g. caller ID of a phone system, address books of communication clients) | AD contact objects in one OU | *Settings → Active Directory* |
| Scripts, other applications, spreadsheet users | CSV/XLSX files in a directory | *Settings → Exports* |
| Other systems (e.g. intranet, phone system) | REST API with tokens (read only, or read and write) | *Settings → API* |

### Services

Kartei runs as three Docker containers (Compose project `kartei`):

| Service | Purpose |
|---|---|
| `web` | Django backend and the web app on port 8000 (gunicorn). On every start it runs the database migrations and creates the initial admin from `.env` if needed. |
| `exporter` | Runs all background jobs in a loop (see below). Same image as `web`. |
| `db` | PostgreSQL 18. The data lives in the Docker volume `pgdata`. Not started if Kartei uses a [dedicated PostgreSQL server](#dedicated-postgresql). |

Both `web` and `exporter` mount the export directory of the host as `/export`.

Optionally, a fourth container, the CardDAV relay, runs on a separate host in the DMZ (`compose.relay.yaml`); see [Relay in the DMZ](#relay-dmz).

### Background jobs

The `exporter` service runs one pass every *Export interval* (*Settings → General*, default 15 minutes):

| Job | Runs |
|---|---|
| Exports with schedule *automatic* | every pass; a file is only rewritten when its content changed |
| Recycle-bin purge | every pass, if a retention period is set |
| Reviews: start scheduled reviews, send review emails, reminders and proposal emails | every pass |
| Outlook sync | every pass if enabled; *Sync now* is picked up within about 10 seconds |
| AD contact sync | every pass if enabled; *Sync now* is picked up within about 10 seconds |
| Push to the CardDAV relay in the DMZ | every pass if enabled; *Sync now* is picked up within about 10 seconds |
| AD user import | once every 24 hours, if an LDAP server and at least one role group are set |

If a pass fails, the error is written to the log and the next pass starts after 5 minutes.

> Tip: Settings changes take effect immediately. You never need to restart a container after changing something in the web app.
{: .tip}

## Installation

### Requirements

- A Linux host with Docker and the Docker Compose plugin.
- A DNS name for Kartei (e.g. `kartei.example.de`) and a TLS certificate for it.
- A reverse proxy for HTTPS (e.g. nginx, Apache, Traefik). HTTPS is required: session cookies are only sent over HTTPS, and the web app can only be installed as an app (PWA) over HTTPS.
- Optional: a network share for the exports, mounted on the host.

### Configure `.env`

Only a few bootstrap values come from the environment. Everything else is configured in the web app and stored in the database.

```sh
cd /opt/kartei            # the checked-out repository
cp .env.example .env
```

| Variable | Meaning |
|---|---|
| `SECRET_KEY` | Long random string. Signs sessions and **encrypts the stored passwords** (LDAP, AD writing account, Outlook client secret, SMTP). Never change it later (see [Security](#security)). |
| `ALLOWED_HOSTS` | Host names under which Kartei is reached, comma-separated, without scheme: `kartei.example.de,localhost`. |
| `CSRF_TRUSTED_ORIGINS` | Full origins including scheme (and port, if not standard): `https://kartei.example.de`. |
| `POSTGRES_PASSWORD` | Password of the database user `kartei` in the bundled `db` container. |
| `DATABASE_URL`, `COMPOSE_FILE` | Only for a [dedicated PostgreSQL server](#dedicated-postgresql). |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | Initial local admin. Created at start only if there is no active admin at all and the username is not taken yet. |
| `EXPORT_HOST_DIR` | Host directory mounted as `/export` (default `./export_out`). |
| `WEB_PORT` | Published port of `web` (default `127.0.0.1:8000`: on the loopback interface only, for a reverse proxy on the same host). For a proxy on another host `0.0.0.0:8000`, plus its address in `TRUSTED_PROXIES`. |
| `SECURE_COOKIES` | `1` (default). Set to `0` only for local tests over plain HTTP. |
| `PROXY_HEADERS` | `1` (default): the client address (rate limits, audit log, monitoring allowlist) is taken from the last `X-Forwarded-For` entry, which the reverse proxy appends. Set to `0` if Kartei is reached without a reverse proxy. |
| `TRUSTED_PROXIES` | Addresses or networks whose `X-Forwarded-For` and `X-Forwarded-Proto` count, comma-separated. Default `auto`: loopback and the container's own Compose network, where a proxy on the same host connects from. For a proxy on another host, set its address, e.g. `10.0.5.10/32` (`auto,10.0.5.10/32` if there is also one on the same host). Outside Docker, always set it explicitly. Anyone else's headers are ignored, so they can't fake their address. |
| `LOG_LEVEL` | Log level of `web` and `exporter` (default `INFO`). |
| `KARTEI_SOURCE_URL` | Link to the source code at the bottom of the user menu (default: the Kartei repository). If you run a modified version, point it to your code: the AGPL requires offering it to the users. |

Generate the secret like this:

```sh
python3 -c "import secrets; print(secrets.token_urlsafe(50))"
```

> Warning: Store `.env` in your password safe or backup. Without the same `SECRET_KEY`, a restored database loses its stored passwords.
{: .warn}

### Export directory

Exports are only written below `/export` inside the containers, which is `EXPORT_HOST_DIR` on the host. The containers run as user ID 1000, so this directory must be writable for UID 1000.

The directory can be a local directory or a network share that you mount on the host, for example:

```sh
# .env
EXPORT_HOST_DIR=/srv/kartei-export
```

> Warning: If the directory is a mount point, it must be mounted before the containers start. If it is mounted later (or remounted), restart the containers with `docker compose restart web exporter`, otherwise they keep writing into the directory below the mount point.
{: .warn}

### Dedicated PostgreSQL server (optional) {#dedicated-postgresql}

By default the stack starts its own PostgreSQL 18 container (`db`). If your organization runs PostgreSQL centrally, as a single server, a cluster or a managed cloud database, Kartei can use it instead.

**What the database needs**

- PostgreSQL 14 or newer (Kartei is tested with 18).
- An empty database with UTF-8 encoding, owned by a login role for Kartei. No superuser rights and no extensions are needed: Kartei creates and updates its tables itself on every start of `web`.

  ```sql
  CREATE ROLE kartei LOGIN PASSWORD 'a-long-random-password';
  CREATE DATABASE kartei OWNER kartei ENCODING 'UTF8';
  ```

- Network access from the Docker host to the server, and a `pg_hba.conf` entry for this role (preferably `hostssl … scram-sha-256`).
- Connections: each Kartei installation keeps up to about 15 connections open (`web`: 3 processes with 4 threads, plus `exporter`); idle ones are closed after 10 minutes.

**Configure Kartei**

Add two lines to `.env`:

```sh
DATABASE_URL=postgres://kartei:a-long-random-password@pg.example.de:5432/kartei?sslmode=verify-full&sslrootcert=system
COMPOSE_FILE=compose.yaml:compose.external-db.yaml
```

Then start (or restart) as usual with `docker compose up -d`. `compose.external-db.yaml` leaves out the `db` container and passes `DATABASE_URL` to `web` and `exporter`; `POSTGRES_PASSWORD` is not used.

| Part of `DATABASE_URL` | Notes |
|---|---|
| `kartei:password@` | Role and password. Percent-encode special characters in the password, e.g. `@` as `%40`, `:` as `%3A`, `/` as `%2F`. |
| `pg.example.de:5432` | Host and port of the server or of the cluster's write endpoint. |
| `/kartei` | Database name. |
| `?sslmode=…` | TLS: `verify-full` checks the certificate and the host name (recommended), `require` only encrypts, `disable` turns TLS off. |
| `&sslrootcert=…` | The CA for `verify-full`/`verify-ca`: `system` uses the CAs trusted by the container (public certificates, e.g. cloud databases); for an internal CA, give the path of a mounted file (see below). |

Further PostgreSQL connection parameters can be appended the same way, e.g. `connect_timeout=5` or `application_name=kartei`.

**Internal CA:** mount the CA certificate into both containers with a small extra file, e.g. `compose.local.yaml`:

```yaml
services:
  web:
    volumes: ["/etc/kartei/pg-ca.pem:/certs/pg-ca.pem:ro"]
  exporter:
    volumes: ["/etc/kartei/pg-ca.pem:/certs/pg-ca.pem:ro"]
```

and use it in `.env`: `COMPOSE_FILE=compose.yaml:compose.external-db.yaml:compose.local.yaml` and `…?sslmode=verify-full&sslrootcert=/certs/pg-ca.pem`.

**Clusters:** Kartei connects to one address. Point `DATABASE_URL` at the cluster's write endpoint: a virtual IP or DNS name that follows the primary (e.g. with Patroni), HAProxy, or the endpoint of a managed database. After a failover, Kartei checks each reused connection before using it and reconnects, so at most the requests running at that moment fail. PgBouncer works in session and transaction pooling mode.

**Moving from the bundled container to a dedicated server**

1. Create the role and the empty database on the new server (see above).
2. Stop Kartei and copy the data:

   ```sh
   cd /opt/kartei
   docker compose stop web exporter
   docker compose exec -T db pg_dump -U kartei --no-owner kartei \
     | docker run --rm -i postgres:18 psql -q "postgres://kartei:PASSWORD@pg.example.de:5432/kartei?sslmode=require"
   ```

3. Set `DATABASE_URL` and `COMPOSE_FILE` in `.env` as above and run `docker compose up -d`. The old `db` container is no longer started; once everything works, remove it and its data with `docker compose -f compose.yaml rm -s db` and `docker volume rm kartei_pgdata`.

Backup and restore of a dedicated server are usually done by its operators. For your own dumps, see [Backup](#backup).

### Start

```sh
docker compose up -d --build
docker compose ps          # web should become "healthy"
```

On the first start, `web` creates the database tables, a few default fields and the initial admin from `ADMIN_USERNAME`/`ADMIN_PASSWORD`.

### Reverse proxy

Put the TLS reverse proxy in front of port 8000. It must pass the `Host` header and `X-Forwarded-Proto`, append the client address to `X-Forwarded-For` (used for the rate limits), and it must not filter the WebDAV methods (`PROPFIND`, `REPORT`) or the `Authorization` header, which CardDAV and the API need. Example for nginx:

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name kartei.example.de;
    ssl_certificate     /etc/ssl/kartei/fullchain.pem;
    ssl_certificate_key /etc/ssl/kartei/privkey.pem;
    client_max_body_size 20m;            # CSV import

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 120s;
    }
}

server {
    listen 80;
    server_name kartei.example.de;
    return 301 https://$host$request_uri;
}
```

Port 8000 is only published on `127.0.0.1` by default, so with the proxy on the same host it is not reachable from the network. Clients that could reach port 8000 directly could otherwise fake their address in `X-Forwarded-For`. With the proxy on another host, set `WEB_PORT=0.0.0.0:8000`, `TRUSTED_PROXIES` to the proxy's address, and let the firewall allow port 8000 from the proxy only. If you run Kartei without a reverse proxy, set `PROXY_HEADERS=0`.

### Network and firewall {#network-and-firewall}

Without configuration, Kartei makes no outbound connections: no telemetry, no update check, no content loaded from the internet. Each target below only comes into play once you set up the feature, or for push, once a user allows notifications. *Test* buttons in the settings connect from the `web` container; everything else runs in the `exporter` container.

**Microsoft 365 and Entra ID** (HTTPS, port 443):

| Target | Purpose | Container |
|---|---|---|
| `login.microsoftonline.com` | Tokens for Microsoft Graph; single sign-on with Entra ID (discovery and token) | `exporter`, `web` |
| `graph.microsoft.com` | Outlook sync (contacts into the mailboxes) and sending email through Microsoft 365 | `exporter`, `web` (test email) |

With single sign-on, Kartei also sends the **browser** to the Microsoft sign-in page. SCIM works the other way round: Entra ID calls Kartei.

**Other internet targets** (HTTPS, port 443):

| Target | Purpose | Container |
|---|---|---|
| `fcm.googleapis.com`, `*.push.apple.com`, `*.push.services.mozilla.com`, `*.notify.windows.com` | Notifications (push); Kartei accepts no other addresses | `exporter`, `web` (*Send test*) |
| The addresses under *Settings → Webhooks* | Changes to other systems | `exporter`, `web` (ping) |
| Another OpenID Connect provider (e.g. Okta, Authentik) | Single sign-on | `web` |

**In your own network:**

| Target | Protocol | Container |
|---|---|---|
| PostgreSQL (`db` or your own server) | 5432 | `web`, `exporter` |
| Domain controller / LDAP server | LDAP 389 or LDAPS 636 | `web` (sign-in, test), `exporter` (user import, AD sync) |
| SMTP server | 25, 465 or 587 | `exporter`, `web` (test email) |
| [Relay in the DMZ](#relay-dmz) | HTTPS (`…/push`) | `exporter` |
| Syslog server or SIEM | UDP, TCP or TLS, port as configured | `web`, `exporter`; with `compose.logging.yaml` also `fluent-bit` |

On top of that come DNS queries through the Docker host's resolver. The `db` container and the relay make no connections of their own. The relay only accepts connections, from Kartei (`/push`) and from the phones.

**Proxy:** the HTTPS targets use `HTTPS_PROXY` and `NO_PROXY` from `.env`. Internal HTTPS targets such as the relay then belong in `NO_PROXY`. LDAP, SMTP and syslog don't go through an HTTP proxy and need direct access.

**The browser** only talks to Kartei itself; the Content Security Policy allows nothing else. The exceptions are the notification sign-up, which the browser does directly with its push service, and links such as the map link, which only open on click.

### First sign-in

1. Open `https://kartei.example.de` and sign in with `ADMIN_USERNAME` and `ADMIN_PASSWORD`.
2. Open the user menu (person icon, top right) → *My account* and change the password.
3. Remove `ADMIN_PASSWORD` from `.env`. It is not needed any more: Kartei only uses it while there is no active admin.

You reach the admin area through the user menu → *Settings*.

![User menu with Settings](../img/en/user-menu-admin.png)

## Operation

### Updating

1. Make a backup (see below).
2. Fetch the new version and rebuild:

   ```sh
   cd /opt/kartei
   git pull
   docker compose up -d --build
   ```

3. Check that `web` is healthy again: `docker compose ps`. Migrations run automatically when `web` starts; `exporter` waits for it.

### Backup {#backup}

Kartei backs up its database itself: every day at the time set under *Settings → Backup* (default 02:30), kept for the days set there (default 14; the newest backup always stays). The database contains everything: contacts, photos, fields, users, settings, history and audit log. Export files can be recreated at any time with *Run now*.

![Backup page](../img/en/settings-backup.png)

- **Where:** the `exporter` writes the files (`kartei-<date>-<time>.dump`, PostgreSQL's compressed custom format) to `/backup`. By default that is the Docker volume `backups`, which works without further setup but lives on the same disk as the database. Better: a directory on other storage, e.g. a NAS mount, set as `BACKUP_HOST_DIR` in `.env` (owner uid 1000: `chown 1000 /mnt/backup/kartei`). The backup files are readable by this owner only (0600), since they contain password hashes and sessions. Don't use the export share: everyone who reads exports would get the whole database.
- **Checked:** every file is read back (`pg_restore --list`) before it counts. The restore test restores the newest backup into a scratch database (`kartei_restore_test`), counts contacts, fields, users and audit entries, compares them with the live database and deletes the scratch database again. It runs automatically right after the nightly backup, at the interval set in *Automatic restore test: interval (days)* (default 7; 0 = on request only), and any time with *Test restore*. With a dedicated PostgreSQL server, the database user needs the right to create databases for this (`CREATEDB`); without it the test fails and monitoring warns. Grant it, or set the interval to 0 and test the backups with your own tooling.
- **Watched:** the [monitoring status](#monitoring) reports `backup` as *warn* after 26 hours without a backup and *crit* after 50 hours or on an error, and `restore_test` as *warn* when the last test failed or the last successful one is older than the interval plus two days (also if there never was one).
- **Back up now** writes one immediately (also with the daily backup switched off).
- **Also back up `.env` once** (it holds `SECRET_KEY`), and copy the backup directory off the host if it isn't already on other storage.

Kartei doesn't encrypt the files; protect the backup directory like the database itself.

With a [dedicated PostgreSQL server](#dedicated-postgresql), the built-in backup works the same way (the `exporter` connects with `DATABASE_URL`). You can also use your usual PostgreSQL tooling instead and switch the daily backup off.

### Restore

Restore a backup with the `pg_restore` in Kartei's image. This works for the bundled database and a dedicated server alike:

```sh
cd /opt/kartei
docker compose stop web exporter
docker compose run --rm --no-deps exporter \
  sh -c 'pg_restore --clean --if-exists --no-owner --dbname="$DATABASE_URL" /backup/kartei-20261107-023000.dump'
docker compose start web exporter
```

`docker compose run --rm --no-deps exporter ls -l /backup` lists the available files. Use the same `.env` (same `SECRET_KEY`) as the system the backup came from. Older backups made with a cron job (`.sql.gz`) are restored as before: `gunzip -c file.sql.gz | docker compose exec -T db psql -q -U kartei -d kartei` into an empty database.

### Logs

```sh
docker compose logs -f web          # requests, sign-in errors
docker compose logs -f exporter     # exports, syncs, reviews, user import
docker compose logs --since 1h exporter
```

The `exporter` writes one line per export, sync and user import. Their results are also shown in the respective settings page (*Last run*).

Log lines are JSON, one object per line (`ts`, `level`, `logger`, `msg`, plus details such as `http` for requests or `audit` for audit events), so log shippers and SIEMs can parse them. For plain text lines set `LOG_FORMAT=text` in `.env`; `LOG_LEVEL` (default `INFO`) sets the detail. To forward logs to a SIEM, see [Monitoring and logging](#monitoring).

### Health check

- `docker compose ps` shows the health of `web` (it polls `/healthz` every 10 seconds) and of `db`.
- For external monitoring use `/readyz` and the detailed status, see [Monitoring and logging](#monitoring).

### Command line

Some tasks are also available as management commands. Without `--commit` they only show what they would do.

```sh
docker compose exec web python manage.py import_csv /export/contacts.csv [--mapping m.json] [--commit]   # CSV import
docker compose exec web python manage.py normalize_phones [--commit]                    # phone numbers
docker compose exec web python manage.py changepassword admin                           # reset a local password
docker compose exec web python manage.py reset_2fa admin                                # switch off a user's 2FA
```

`reset_2fa` is for a lost authenticator without recovery codes, above all when it is the only admin (otherwise an admin resets it under *Users*). The user then signs in with the password and sets up two-factor sign-in again, at once if it is required. Changes made on the command line appear as user *system* in the audit log.

## First steps

*Settings* (user menu → *Settings*, admins only) has a navigation on the left with five groups: *Basics* (General, Fields, Users, Review, Email), *Sign-in* (LDAP / AD, Single sign-on), *Distribution* (Outlook / Exchange, Phones & CardDAV, Active Directory, Exports), *Data* (Import, API) and *Operations* (Backup, Monitoring & logging, Audit log). It opens on *General*. On a phone you pick the page from a list at the top.

After installing, work through *Settings* in this order:

1. **LDAP / AD:** server, service account, one group per role, then *Save & test* and *Save & import users now*. The users then exist before you import data, so user fields in the imported data can be matched.
2. **Fields:** define the fields you need, or *Import fields* from a JSON file (e.g. `examples/fields-example.json`), then adjust labels, visibility and order.
3. **Import:** if you migrate from another system, upload its CSV export, check the column mapping and the *Dry run*, then *Run import*.
4. **General:** default language, *Public URL*, recycle-bin retention, export interval, phone-number normalization (*Check existing numbers* once after the import).
5. **Exports:** set up the files other systems need, check paths and columns, enable the exports and *Run now* once.
6. **Active Directory:** target OU and mapping, *Save & dry run*, then enable.
7. **CardDAV** (optional, for phones without a mailbox): enable, generate the password, set up the phones.
8. **Outlook / Exchange** (phones with an Exchange Online mailbox): app registration in Entra ID, *Save & test*, enable.
9. **Email** and **Review:** SMTP server or Microsoft 365 with a test mail, the email texts, then the review mode.
10. **API:** create tokens for other systems if needed.

## Users and roles

### Roles

Kartei has three fixed roles:

| Role | Can |
|---|---|
| Read only | view, search and export lists; confirm own reviews; propose changes and deletions |
| Maintainer | also create, edit, bulk-edit, delete (to the recycle bin) and restore contacts; accept or reject proposals; merge duplicates; see *Data quality* and recent changes |
| Admin | also delete permanently from the recycle bin, request reviews for single contacts, and everything under *Settings* |

In addition, each field can be restricted to *Maintainer & Admin* or *Admin only*, separately for viewing and editing (see [Fields](#fields)).

### Local and LDAP users

| | Local user | LDAP user |
|---|---|---|
| Created by | an admin (*Local user*) or `.env` (initial admin) | the user import or the first sign-in |
| Password | in Kartei (at least 10 characters) | in Active Directory |
| Role | set in the list | derived from the AD groups at every sign-in and import |
| Active | checkbox in the list | AD decides: membership in a role group and an enabled account |
| Name and email | set by the admin | taken from AD (`givenName`, `sn`, `mail`) |

Local users remain available as a fallback when the directory is unavailable. A local user always takes precedence: an AD account with the same username cannot sign in.

A third kind, *SCIM users*, is created and managed by an identity provider; see [Single sign-on](#sso).

![Users page](../img/en/settings-users.png)

### Manage local users

*Settings → Users*:

- **Create:** *Local user* → enter *Username*, *Password* (at least 10 characters), optionally first and last name, *Email* and *Role* → *Create*. Users need an email address to receive review emails.
- **Change role:** select it in the *Role* column; it takes effect at once.
- **Reset password:** key icon (*Set password*) → enter the new password → *Save*.
- **Deactivate:** clear *Active*. The user can no longer sign in, but stays in the list and in user fields of contacts (marked as inactive) until you [hand them over](#leavers). Prefer this to deleting.
- **Two-factor sign-in:** users switch it on themselves under *My account*; the list marks them **2FA**. If someone lost phone and recovery codes, the shield symbol (*Reset two-factor sign-in*) switches it off after a confirmation, so the password alone works again (verify the request first). Works for local and LDAP users. To make it mandatory, see *Two-factor sign-in required for* under [General settings](#general-settings).
- **Delete:** trash icon, then confirm in the dialog. The account can no longer sign in, and its own saved filters (shared ones too) are deleted; only possible once no contact names the user any more ([hand them over](#leavers) first). AD users come back with the next user import while they are in a role group. You cannot delete yourself.

> Note: The last active admin cannot be demoted, deactivated or deleted (*The last admin cannot be removed*). The initial admin from `.env` is a superuser (tooltip *Main administrator (superuser) – always admin*); its role cannot be changed in the list.
{: .tip}

### LDAP users

For LDAP users (*Source* `LDAP`), *Role*, *Active* and the password are greyed out. Change them in AD:

- add or remove the user in the role groups,
- disable or enable the AD account.

The change takes effect at the next sign-in or at the next user import (daily, or *Save & import users now*). Users who are no longer in any role group are **deactivated, not deleted**, so their name still appears in the contacts they are responsible for. If they are added to a group again, they are reactivated.

### When someone leaves {#leavers}

Deactivate them (local users) or remove them from the role groups (LDAP users; the next user import deactivates them). They can't sign in any more; an open session ends with their next request.

- **History stays complete.** Every audit and history entry keeps the name of who made the change, even after the account is deleted.
- **Hand over their contacts.** The user list marks people who left but are still named in contacts (*N contacts to hand over*). *Hand over …* (arrows icon) shows how many contacts and open reviews are affected; pick a successor and confirm. The successor takes their place in every user field (person responsible, internal contacts); open reviews follow the new responsible. Each change is in the contact's history, marked as a handover. This also works for active users, e.g. after a change of jobs.
- **Open reviews** of someone who left stay open until the handover; Kartei no longer mails them.
- **Proposals** they made stay open; maintainers decide as usual.
- **API tokens and webhooks** belong to Kartei, not to the admin who created them, and keep working.
- **Deleting** an account is only possible once no contact names it any more (*hand them over first*).

![Handing over the contacts of someone who left](../img/en/settings-handover.png)

## LDAP / AD sign-in

*Settings → LDAP / AD* connects Kartei to Active Directory. Users then sign in with their AD username and password. With an empty *Server*, LDAP is off and only local users can sign in.

![LDAP / AD page](../img/en/settings-ldap.png)

### Connection

| Setting | Example | Notes |
|---|---|---|
| *Server* | `ldaps://dc01.example.local` | LDAPS on port 636, or `ldap://dc01.example.local` together with *StartTLS*. |
| *StartTLS* | | Only with `ldap://`. Do not combine with `ldaps://`. |
| *Service account (bind DN)* | `CN=svc-kartei,OU=Service,DC=example,DC=local` | A normal domain user is enough; it only reads. |
| *Service account password* | | Stored encrypted. The field stays empty after saving; leave it empty to keep the stored password. |
| *User search base* | `OU=Users,DC=example,DC=local` | All users who should sign in must be below it. |
| *User filter* | `(sAMAccountName=%(user)s)` | Must contain `%(user)s`. The attribute in the filter is also the Kartei username. |
| *CA certificate (PEM, optional)* | `-----BEGIN CERTIFICATE-----…` | The root CA of your domain controllers' certificates, if they come from an internal CA. If set, the server certificate is always verified against it. |

> Warning: Do not use unencrypted `ldap://` without *StartTLS*: the users' passwords would cross the network in plain text.
{: .warn}

### Groups and roles

Under *Groups → roles*, enter the distinguished name of one AD group for each role (*Admin*, *Maintainer*, *Read only*). Fields left empty are not used.

- **Nested groups count:** a user who is a member of a group inside the role group gets the role as well.
- **The highest role wins** if a user is in several groups.
- **No group, no access:** AD users who are in none of the groups cannot sign in.
- The role is re-derived at every sign-in, so changes in AD take effect at the next sign-in at the latest.

### Save & test

1. Enter the settings.
2. Optionally enter a username under *Test user (optional)*.
3. Click *Save & test*.

The result shows whether the connection and the bind of the service account worked, and for the test user the DN and the role Kartei would assign (*none – sign-in would be refused* if no group matches). Nested groups are resolved, exactly as at sign-in.

### Import users in advance

*Save & import users now* creates all members of the three groups (including nested groups) as LDAP users, so they can be selected as *Internal contact* before their first sign-in. The import runs automatically once a day.

- Disabled AD accounts are skipped (and thereby deactivated in Kartei).
- Users who have left all groups are deactivated, not deleted.
- A renamed AD account (new `sAMAccountName`) stays the same Kartei user: Kartei recognises it by its `objectGUID` (or `entryUUID`), takes over the new name and updates the contacts that name the user. Users are matched by name only until their directory id is known (the first import or sign-in after the update).
- If the directory gives a user name to a different account (another `objectGUID`), the existing Kartei user still belongs to the previous holder: Kartei renames it to `<name>-<first 8 characters of the old id>` and deactivates it, and the new holder gets a new Kartei user. Nothing carries over, neither single sign-on nor two-factor sign-in nor favourites.
- Local users are never touched; an AD account with the same name as a local user is counted as *local skipped*.
- If no members are found at all (e.g. wrong search base), nothing is changed and an error is shown, so a typo cannot deactivate everybody.
- *Deactivate at most (% of directory users per run)* (default 20): if more users would be deactivated, e.g. after a role group was renamed, the run stops without changing anything and shows how many. Up to two users may always leave. Raise the limit for one run if the change is intended.

The box below the button shows the last run: *new · updated · deactivated · local skipped*, or the error.

## Single sign-on (SCIM and OpenID Connect) {#sso}

*Settings → Single sign-on* connects Kartei to an identity provider such as Entra ID, Okta, Authentik or Keycloak (with a SCIM plugin). The provider **creates the users in advance via SCIM** (with their groups) and they **sign in with OpenID Connect**, so the provider's multi-factor authentication and policies apply and no password reaches Kartei. Local users and LDAP keep working alongside.

![The Single sign-on page](../img/en/settings-sso.png)

### Provisioning (SCIM 2.0)

1. Under *Provisioning (SCIM 2.0)*, copy the *SCIM base URL* (`https://kartei.example.com/scim/v2`) and click *Generate token*. The token is shown **once**; a new token replaces the old one. Next to the button, *Last contact from the identity provider* shows when it last called Kartei — a quick check that provisioning runs.
2. In the identity provider, set up provisioning for the app with this URL and the token as bearer token (Entra ID: *Enterprise application → Provisioning → Automatic*, *Tenant URL* and *Secret Token*). Assign the users and groups that should get Kartei.
3. Once the first groups have arrived, map them under *Roles from groups* to *Admin*, *Maintainer* and *Read only*, and save.

- A SCIM user is **active** when the provider says so and one of its groups has a role; the highest role wins. Users in no mapped group are inactive.
- Name, email, role and *Active* of SCIM users (*Source* `SCIM`) are greyed out in the user list; the provider decides. They have no Kartei password.
- Leavers: when the provider deactivates or deletes a user, Kartei **deactivates** it and never deletes it, so the history and the contacts it is responsible for keep its name.
- When the provider renames a user (`userName`), the contacts that name the user follow automatically.
- SCIM only sees users it created itself: local and LDAP users are never changed, and a SCIM user cannot take a name that already exists.
- The last active admin is never deactivated or demoted by SCIM.
- Every change by the provider is in the audit log as *SCIM*.

Endpoints: `/Users` and `/Groups` with `GET` (filter `userName eq`, `externalId eq`, `displayName eq`), `POST`, `PUT`, `PATCH` and `DELETE`, plus `/ServiceProviderConfig`, `/ResourceTypes` and `/Schemas`.

### Sign-in (OpenID Connect)

| Setting | Notes |
|---|---|
| *Issuer URL* | Kartei reads the endpoints from `<issuer>/.well-known/openid-configuration`; the issuer there must be exactly this URL. |
| *Client ID*, *Client secret* | From the app (client) registered in the provider, as a confidential web client. The secret is stored encrypted. |
| *Scopes* | Default `openid profile email`. |
| *Claim for the first sign-in* | `preferred_username` (default), `upn` or `email`. |
| *Button text on the login page* | Empty = *Sign in with single sign-on*. |
| *Redirect URI* | Register it in the provider: `https://kartei.example.com/api/oidc/callback` (needs the *Public URL* under *General*). |

Issuer URLs of common providers:

| Provider | Issuer URL |
|---|---|
| Entra ID | `https://login.microsoftonline.com/<tenant id>/v2.0` (the tenant ID, not `common` or `organizations`) |
| Keycloak | `https://id.example.com/realms/<realm>` |
| Authentik | `https://id.example.com/application/o/<application slug>/` |
| Okta | `https://<org>.okta.com` (or a custom authorization server) |

Who can sign in:

- Only **active SCIM or LDAP users**, never local users or superusers. Nobody is created at sign-in.
- The first time, the chosen claim must equal the user name of exactly one SCIM user (or the directory email of an LDAP user). There is no partial matching.
- Kartei then stores the account's issuer and subject (`sub`); from then on only these count, so a renamed account still gets in and another account with the same name does not.
- With Entra ID, guests from other directories are refused.
- The sign-in uses the authorization code flow with PKCE; Kartei checks issuer, audience, expiry and nonce of the ID token. Each sign-in is in the audit log.

**Two-factor sign-in and single sign-on:** the provider's multi-factor authentication doesn't replace Kartei's own. If an account has two-factor sign-in switched on (or it is [required](#general-settings)), Kartei asks for the code after the provider. SCIM users have no Kartei password: to switch two-factor sign-in on, they need a single sign-on in the last 10 minutes instead. If the provider enforces MFA for every sign-in to Kartei (e.g. a conditional access policy), switch on *The provider's multi-factor authentication counts*: Kartei then asks for no code after single sign-on, and *Two-factor sign-in required for* doesn't apply to those sessions. Password sign-ins still need Kartei's code.

### Windows sign-in (Kerberos) {#kerberos}

Browsers on Windows computers in the Active Directory domain sign in to Kartei without a password: the login page asks the browser for a Kerberos ticket once when it opens. Other devices just see the login page; there is also a button *Sign in with your Windows account*. After signing out, a tab only signs in again by that button.

Who can sign in: only **active LDAP users** that Kartei already knows (from the [user import](#ldap-users) or one sign-in with the password), never local users or superusers. Kartei keeps each LDAP user's `sAMAccountName`, the name in the ticket, so this works whatever the sign-in filter uses (`sAMAccountName`, `userPrincipalName` or `mail`). Accounts from other domains or forests are refused. Kerberos doesn't count as two-factor sign-in: accounts with a code are asked for it, also with *The provider's multi-factor authentication counts*.

Set it up (example host `kartei.corp.example.com`, domain `CORP.EXAMPLE.COM`):

1. **DNS:** an A record for Kartei's host name. With a CNAME, the service name below must be the name the CNAME points to.
2. **Service account:** a user in AD only for this, e.g. `svc-kartei-http`, with *Password never expires* and *This account supports Kerberos AES 256 bit encryption*. Not the LDAP bind account: the next step resets its password.
3. **Service name and keytab** (on a domain controller, as a domain admin):
   ```
   setspn -S HTTP/kartei.corp.example.com svc-kartei-http
   ktpass /princ HTTP/kartei.corp.example.com@CORP.EXAMPLE.COM /mapuser CORP\svc-kartei-http /crypto AES256-SHA1 /ptype KRB5_NT_PRINCIPAL /pass * /out kartei.keytab
   ```
   `setspn -Q HTTP/kartei.corp.example.com` must list exactly one account. Running `ktpass` again makes the previous keytab invalid.
4. **Kartei:** under *Single sign-on* upload `kartei.keytab`, switch on *Sign in domain computers automatically*, save. LDAP must be set up. The keytab is stored encrypted; whoever has the file can sign in to Kartei as anyone in the domain, so delete the copy afterwards. *Remove keytab* deletes the stored one (and switches the sign-in off).
5. **Browsers** (group policy): for Edge and Chrome, the policy *AuthServerAllowlist* with the host name, e.g. `kartei.corp.example.com` (Edge: *Administrative Templates → Microsoft Edge → HTTP authentication*). The *Local intranet* zone alone isn't always enough: in a test with Edge on Windows 11, a sign-in dialog appeared despite the zone entry. Firefox: `network.negotiate-auth.trusted-uris` (policy *Authentication → SPNEGO*).

The clocks of the Kartei host and the domain controllers may differ by 5 minutes at most. The reverse proxy must pass the `Authorization` header (see [Reverse proxy](#reverse-proxy)). The audit log shows these sign-ins as *Windows sign-in (Kerberos)*, refusals with their reason (e.g. *NTLM instead of Kerberos*: the computer got no ticket, usually because it isn't in the domain or the address doesn't match the service name).

## Fields

Apart from the core fields (first and last name, company name, company link and image), all contact fields are defined by admins under *Settings → Fields*.

![Fields page](../img/en/settings-fields.png)

### Field list

- The chips *All*, *People*, *Companies* filter the list; *Show archived* also shows archived fields.
- The list is grouped by **section**, in the order of the sections; fields without a section are listed under *Other* at the end.
- Drag a row by its handle to change the order, also into another section (drop it on a field or on a section heading). The order applies to the forms and the detail view.
- Click a row to open the editor on the right; *New field* opens an empty editor.
- The small grey text under the label is the field's **key**. It is generated from the English label when the field is created and does not change afterwards. The API, exports and the import refer to fields by this key.

### Sections

Sections group the fields in the contact form and the detail view. **Sections** in the toolbar opens the section manager on the right:

![Section manager](../img/en/settings-sections.png)

- Rename a section by editing its German or English label; the change is saved when you leave the box.
- The arrows change the order of the sections. The form and the detail view show the sections in this order, and the fields within a section in field order.
- Add a section with the boxes at the bottom (one language is enough; the other one gets the same text).
- The small grey text is the section's **key**. Like a field key it is generated when the section is created and does not change; field files refer to sections by it. The section with the key `person` (or `company`) is shown in the header block of the person (or company) form, next to the name.
- A section that active fields still use can't simply be deleted: choose a section (or *Other*) to move its fields to, then *Move and delete*. Archived fields of a deleted section move to *Other*.

Every change to a section is recorded in the audit log.

### Field settings

| Setting | Meaning |
|---|---|
| *Label* (DE/EN) | Both are required. |
| *Help text* (DE/EN) | Shown below the input and as a tooltip in the detail view. |
| *Type* | See below. |
| *Applies to* | *People*, *Companies* or *People & companies*. |
| *Minimum*, *Maximum*, *Decimal places* | For *Integer* and *Decimal*. |
| *Options* | For *Single select* and *Multi select*: *Value* (stored) and the labels DE/EN; order with the arrows. |
| *Editors may add new options while typing* | Select fields: editors can add new options directly in the form (e.g. keywords). |
| *Offer in the list's quick filter* | Choice and user fields: the field appears in the field filter (funnel) above the contact list. Switch it on only for fields people really filter by (e.g. keywords, internal contacts); every field is still available in the advanced filter. |
| *Allow free text (a name without its own contact)* | *Contact* fields: also accepts a typed name. |
| *Format (regular expression)* | For *Text*, *Long text*, *Phone*, *Email* and *URL*: the whole value must match. Buttons insert common patterns (*ZIP (DE)*, IBAN, …); a test value shows *matches* or *no match*. Checked in the form, on the server and by the import. Empty values are not checked. |
| *Section* | Groups fields in the form and detail view. Choose an existing section, or type a new name and pick *Create section …*; empty = *Other*. |
| *Visible to* | *Everyone*, *Maintainer & Admin* or *Admin only*. |
| *Editable by* | *Maintainer & Admin* or *Admin only*. |
| *Required* | The field must be filled when saving. |
| *Searchable* | The value is found by the search. |
| *vCard mapping* | Where the value goes in vCards (CardDAV, Outlook sync, vCard download). Mappings with a custom label (e.g. *Phone with custom label*) also need *vCard type / label*, e.g. `Zentrale`. |
| *Import column names* | Further column headers that the CSV import maps to this field, comma-separated (e.g. `Tel.`, `Business phone`). |
| *Copy from company field* | Persons only: when a company is assigned, the form offers to copy this value from the selected company field (e.g. address, website). Also used when company changes are carried over to the employees. |

![Field editor](../img/en/settings-field-editor.png)

> Warning: Only fields visible to *Everyone* reach the phones (CardDAV, Outlook sync) and the API. Exports and the AD sync are configured separately and can contain any field.
{: .warn}

### Field types

| Type | Use |
|---|---|
| *Text*, *Long text* | Free text; *Long text* is multi-line. |
| *Integer*, *Decimal* | Numbers with optional limits. |
| *Single select*, *Multi select* | Fixed options, searchable list in the form. |
| *Phone*, *Email*, *URL* | Validated, clickable; phone numbers are normalized (see [General](#general-settings)). |
| *Date*, *Yes/No* | Real date and checkbox values (also typed correctly in Excel). |
| *User* | One Kartei user, e.g. the internal person responsible. The **first** *User* field of a contact determines who reviews it. Administrators and inactive users are not offered; a value set earlier stays. |
| *Multiple users* | Several Kartei users, e.g. internal contacts. Here too, administrators and inactive users are not offered. |
| *Contact (person of the company)* | Links a person of the same company, e.g. the managing director. The linked person lists the contact under *Linked from*. With the vCard assignment *Relation: manager* (`related_manager`) the field means "reports to": companies then get an **Org chart** tab built from it (the example field set has it as *Manager*). |

Exports, vCards and the AD sync show the names of users and linked persons, not their IDs.

### Changing the type

As long as no contact has a value in the field, any type change is possible. With data, only these changes are allowed:

- *Text* ↔ *Long text*
- *Phone*, *Email*, *URL* → *Text*
- *Integer* → *Decimal*
- *Single select* → *Multi select* and *User* → *Multiple users* (existing values are converted to lists)
- *Text* → *Contact* (free text is switched on so the old values stay valid)

Other changes are refused with *Type change not possible because data exists*.

### Archive and delete

- *Archive* hides the field everywhere (forms, contact view, search, filters, CardDAV, Outlook, imports) after a confirmation. The data is kept, and *Restore* brings it back.
- *Delete* is only offered for archived fields and asks first (*Delete the field … permanently?*). It only works if no contact, including those in the recycle bin, has a value in it; otherwise *Field contains data – archive it instead*. Deleting cannot be undone. Old values stay in the contacts' history; only administrators see the values of deleted fields there.

### Export and import field definitions

Field definitions can be saved and loaded as a JSON file, for example to copy them from a test to a production installation, to keep them under version control, or to start from an example.

- **Export fields** downloads all field definitions (archived ones too) as `kartei-fields.json`.
- **Import fields** uploads such a file and first shows a **preview** on the right. New or changed sections are listed first; each field of the file is listed as *new*, *changed* (with the changed settings), *unchanged* or *invalid* (with the reason). *Apply* creates and changes the fields; *Cancel* discards the import.

Rules:

- Fields are matched by their **key**. Fields that exist in Kartei but not in the file stay unchanged; nothing is deleted.
- Sections are matched by their key as well: new ones are added in the order of the file, existing ones get the labels from the file and keep their position. A field that refers to a section that is neither in the file nor in Kartei is *invalid*.
- Files of the older format version 1 (section labels per field) can still be imported: each section is found by its German or English label, or created.
- Type changes follow the same rules as in the editor: an incompatible change of a field that contains data is reported as *invalid* and not applied.
- The order of new fields follows the file; *Copy from company field* refers to fields by key and may point to a field in the same file.
- Every created or changed field gets an entry in the audit log.

### Example files

The `examples` folder of the Kartei repository contains starting points (see `examples/README.md` there):

| File | Content |
|---|---|
| `fields-default.json` | The few fields a fresh installation starts with: job title, email, phone, mobile, main phone, main email, website. |
| `fields-example.json` | A fuller, neutral field set: person details (salutation, academic title, department, private contact data, assistant, manager, …), company details (short name, main phone/email/fax, managing director), business address copied from the company, home address, *Internal contact* (*User*, required, the reviewer), *Internal contacts*, keywords, customer and contract number, notes. All with German and English labels, vCard mapping and common German and English CSV column names as import column names. |
| `ad-mapping.json` | An AD attribute mapping for these fields (see [Active Directory](#active-directory)). |

On the first start, Kartei loads `examples/fields-default.json`. The environment variable `INITIAL_FIELDS` points to another file (path inside the container); an empty value starts without fields. This only happens once, on a fresh database.

To use the fuller set, choose *Import fields* → `fields-example.json`, check the preview and *Apply*. Afterwards archive or adapt what you do not need.

## Import

*Settings → Import* imports persons and companies from a CSV file, for example when you migrate from another system or take over a list. You decide per column where its values go.

![Import page](../img/en/settings-import.png)

### Run the import

1. If the file contains users (e.g. an internal contact), create or import the users first (see [Import users in advance](#import-users-in-advance)) so they can be matched.
2. Make sure the fields you need exist (see [Fields](#fields)). Import column names on the fields help the automatic suggestion.
3. *Choose CSV file*. Kartei reads the header and shows the **column mapping**.
4. Check the mapping and the kind rules (see below).
5. Click *Dry run*. Nothing is saved; you see the number of rows, new and updated persons and companies, and the warnings.
6. Adjust the mapping or the source data if needed and repeat the dry run.
7. Click *Run import* (only possible after a dry run).

**File format:** UTF-8 (with or without BOM) or Windows-1252; comma, semicolon or tab as delimiter (detected automatically); the first row contains the column headers.

### Column mapping

For every column, the table shows the header, examples from the first rows and two targets: one *for people* and one *for companies*. The same column can mean different things, e.g. a "Name" column that is the last name of a person and the name of a company. Targets:

| Target | People | Companies |
|---|---|---|
| *Legacy ID* | ✓ | ✓ |
| *First name*, *Last name* | ✓ | – |
| *Company (linked by name)* | ✓ | – |
| *Name* | – | ✓ |
| a field (only fields that apply to the kind) | ✓ | ✓ |
| *New field …* | ✓ | ✓ |
| *(ignore)* | ✓ | ✓ |

Kartei suggests a target for each column: common names of the core data (e.g. `Vorname`/`First name`, `Firma`/`Company`, `ID`), then the field whose key, label or **import column names** match the header (case, accents and punctuation are ignored). For columns no name matches, Kartei looks at the values and picks the first field not used yet whose type fits: email addresses, phone numbers (starting with `0`, `+` or `(`), web addresses, dates, options of a select field, or Kartei users. These columns are marked *by content*. Check the suggestion; empty means the column is ignored.

*New field …* opens the same field editor as under *Fields*, next to the mapping. It is prefilled with the column header as label and import column name, the side you picked under *Applies to*, and a type suggested from the values: email, phone, URL, date, long text (line breaks), whole or decimal number (no leading zeros, so postcodes stay text), or a select/multiselect with the values found as options when a few values repeat. Adjust everything (section, visibility, vCard mapping, …) and save: the field is created right away and becomes the column's target.

![New field from the import](../img/en/import-new-field.png)

*Export mapping* downloads the mapping (including the kind rules) as JSON; *Import mapping* loads it again for the next file with the same columns.

### Person or company?

Kartei decides the kind of each row in this order:

1. **Column with the kind:** if set, values like `Person`/`Kontakt`/`Contact` mean person and `Firma`/`Company`/`Organisation` mean company. Other values produce a warning and fall back to the next rules. A column named `Type`, `Art` or `Kind` is preselected if at least half of its values are such kinds; otherwise any column whose values are almost all kinds.
2. **ID prefixes:** *ID starts with … → company* and *ID starts with … → person* look at the column mapped to *Legacy ID*, e.g. `F-` and `P-`.
3. **Otherwise:** rows with a last name are persons; rows without a last name but with a company name are companies.

### What the import does

- **Matching:** if a column is mapped to *Legacy ID*, each row is matched with the contact of the same kind and legacy ID, and importing the file again **updates** those contacts. Without a legacy ID, every import creates new contacts.
- **Company link:** persons are linked to the company with the name in the column mapped to *Company (linked by name)*. Unknown companies are created. Companies are imported before persons.
- **User fields** (*User*, *Multiple users*) are matched against active Kartei users by username, full name or unique initials; administrators are not assigned. Unknown names and administrators produce a warning and are left out.
- **Select fields:** unknown values are added as new options. Several values in one cell are separated by comma or semicolon.
- **Invalid values** (e.g. a wrong email address, a value that does not match the field's format) are skipped with a warning; the rest of the row is imported. Empty cells do not overwrite field values (but an empty first name, last name or company name column does clear that name).
- Rows without a name are skipped. Rows whose legacy ID belongs to a contact that was merged into another one are skipped too.
- Every created or changed contact gets an *Imported* entry in its history.

> Warning: Importing the same file again overwrites values that were changed in Kartei in the meantime with the values from the file. Do not re-import old data once your team works in Kartei.
{: .warn}

### Command line

The same import runs on the command line, for example for large files. The file must be readable inside the container (e.g. below `/export`). Without `--commit` it is a dry run; without `--mapping` the suggested mapping is used.

```sh
docker compose exec web python manage.py import_csv /export/contacts.csv --mapping /export/mapping.json
docker compose exec web python manage.py import_csv /export/contacts.csv --mapping /export/mapping.json --commit
```

## Exports

*Settings → Exports* writes CSV and Excel files to the export directory, for example for scripts and other applications that import contacts, or for colleagues who open the list in a spreadsheet program. Each export is a profile with its own columns and format.

![Exports page](../img/en/settings-exports.png)

The list shows each profile with *Format*, *Target file*, *Schedule* and *Last run* (status, time and message). *Run now* writes the file immediately.

### Create or edit an export

1. *New CSV export* or *New Excel export*, or click an existing profile.
2. **General:**
   - *Name*.
   - *Target file*: absolute path below `/export` with the matching extension (`.csv` or `.xlsx`), e.g. `/export/kontakte_export.csv`. `{date}` is replaced with the current date (`2026-10-24`). Missing folders below `/export` are created automatically.
   - *Contains*: *People & companies*, *People* or *Companies*.
   - *Schedule*: *automatic* (every export interval) or *manual only*.
   - *Max. drop (%)*: the shrink guard (see below).
   - *Only entries with field* and *Values*: optional filter on a select field, e.g. only contacts with a certain keyword.
   - *Export enabled*: automatic exports only run when this is ticked.
3. **Columns:** *Column* adds an empty column, *Add all fields* adds one column per field. For each column, set the *Column header*, the *Value for people* and the *Value for companies*. Sources are core fields, fields and computed values (*UID*, *Legacy ID*, *Legacy ID, else UID*, *Display name*, *Company name (of person)*, *Type (person/company)*, *Created at*, *Changed at*). The `“”` button switches a column to *Fixed text*. Drag the handle to change the order.
   - *One row per value* (branch icon): the column gets several sources, e.g. *Phone* and *Mobile*. Kartei then writes one row per filled source, in the given order; contacts without any value are left out. At most one such column per profile.
   - *Name column* (tag icon): the source's *suffix* is appended here, e.g. " (Mobile)", so that every row has a unique name. If a name still occurs more than once, the export runs and its status gives the number of rows with a duplicate name.
4. **Format options:** see below.
5. *Preview* shows the first 20 rows and the total row count.
6. *Save*.

*Save as file* saves the profile as a JSON file to share it. *Import profile* in the list opens such a file in the editor; the profile is created when you *Save*. The target file is put below your own export directory, and the filter field is matched by its key. If a field a column uses doesn't exist here, *Save* names the invalid source.

![Export editor](../img/en/settings-export-editor.png)

> Warning: *Delete* in the editor removes the profile after a confirmation; it cannot be undone. The last written file stays in the export directory.
{: .warn}

### CSV options

| Option | Default |
|---|---|
| *Delimiter* | `;` (also `,`, tab, pipe) |
| *Quoting* | *only when needed* (also *always*, *all but numbers*), *Quote char* `"` |
| *Encoding* | *UTF-8 + BOM (Excel)* (also UTF-8, Windows-1252). With Windows-1252, characters it doesn't have (e.g. in Polish or Turkish names) are written as `?`; the export status then says how many values are affected. |
| *Line ending* | CRLF (Windows) |
| *Line breaks in values* | *keep* (in quotes) or *replace with space* — use the latter for scripts that read line by line |
| *Multi-select separator* | `, ` |
| *Date format*, *Decimal separator* | `31.12.2026`, `1234,56` |
| *Yes / No as* | `Ja` / `Nein` |
| *Write header row* | on |
| *Phone numbers* | *as stored* or *canonical*: `+49 511 1000-12` becomes `+49511100012` (the format phone systems use). Applies to fields of type phone. Numbers that aren't international (e.g. extensions) are written unchanged; the status gives their number. |
| *Protect against spreadsheet formulas* | on: values Excel would run as a formula (starting with `=`, `@`, or `+`/`-` followed by text) get a leading `'`. Phone numbers and numbers stay as they are. Switch off only if a program reads the file and needs the raw values. In Excel exports, formulas are always written as text. |

### Example: phonebook for a phone system (Swyx)

Swyx imports a CSV file into its global phonebook with one number per row and unique names, e.g. `"Mustermann, Max";"+4923112345";"Production planning";"Show"`. A matching CSV profile:

| Column | People | Companies |
|---|---|---|
| Name (*name column*) | *Display name* | *Name* |
| Number (*one row per value*) | *Phone*, then *Mobile* with suffix " (Mobile)" | *Main phone* |
| Description | *Department* | (empty) |
| Show | Fixed text `Show` | Fixed text `Show` |

For an occasional import by hand, the ready-made phonebook `…/phonebook/swyx.csv` is enough (see [Phonebook for desk phones](#phonebook)); the export profile is for a file Kartei writes regularly, with your own columns and filters.

Also set *Quoting: always*, *Write header row* off and *Phone numbers: canonical*. People who are Swyx users themselves can be left out with *Only entries with field*. Kartei only writes the file; you import it with the Swyx wizard *Import phonebook*.

### Excel options

*Sheet name*, *Date format* and *Number format* (Excel format codes), plus *Header row*, *Bold header*, *Autofilter*, *Freeze header row* and *Auto column width*. Dates and numbers are written as real Excel values, not as text. The font is Tahoma.

### The shrink guard

An empty or truncated export can delete contacts in downstream systems. Kartei therefore refuses to write:

- an export with **0 rows** (*Empty export – not written …*),
- an export whose row count dropped by more than *Max. drop (%)* compared with the last successful run, or with the existing file on the first run (*Row count dropped from … to …*).

In both cases the old file stays as it is and the status turns to *error*. If the drop is intended (e.g. after a large cleanup), click *Force* next to *Run now*: the file is written once without the check.

Further behaviour:

- If the content has not changed, the file is not rewritten (*Unchanged – not rewritten*).
- Files are written to a temporary file first and then replaced, so readers never see a half-written file.
- With `{date}` in the path, a new file is created each day; old files are not deleted.

## Active Directory

*Settings → Active Directory* writes all contacts as AD contact objects (`objectClass: contact`) into one OU. Every system that reads contacts from Active Directory can use them, for example the caller ID of a phone system or the address book of a communication client.

![Active Directory page](../img/en/settings-ad.png)

### How the sync works

- **Marker:** every object Kartei creates carries `kartei:<UID>` in `adminDescription`. Objects without this marker are never changed or deleted.
- **Name:** `cn` and `displayName` are the contact's display name. If the name is taken, Kartei adds ` (2)`, ` (3)` and so on.
- **Changes:** only changed attributes are written; renamed contacts are renamed in AD; contacts that were deleted in Kartei are deleted in AD. Empty values remove the attribute.
- **Guard:** the sync writes nothing if Kartei has no contacts, or if more than *Max. deletions (%)* of the marked objects would be deleted (*100* switches the guard off).
- **Schedule:** every export interval while *AD sync enabled* is ticked, or within seconds after *Sync now*.

### Prepare AD

1. Create a new, empty OU, e.g. `OU=Kartei,OU=Kontakte,DC=example,DC=local`.
2. Choose the writing account: the LDAP service account or a separate account.
3. Delegate on the OU to this account (*Delegate Control* → *Create a custom task to delegate* → *Only the following objects in the folder*: contact objects, *Create selected objects in this folder* and *Delete selected objects in this folder* → permissions *Full Control*).

### Configure

| Setting | Notes |
|---|---|
| *AD sync enabled* | Requires an LDAP server under *LDAP / AD* and a target OU. |
| *Target OU (DN)* | Kartei only looks at objects directly in this OU. |
| *Account for writing (bind DN, optional)*, *Password of the writing account* | Empty = the service account from *LDAP / AD*. Server, StartTLS and CA certificate always come from *LDAP / AD*. |
| *Contains* | *People & companies*, *People* or *Companies*. |
| *Max. deletions (%)* | Default 10. |
| *AD attributes* | One row per AD attribute: *AD attribute*, *Value for people*, *Value for companies*, sources as in the exports, `“”` for fixed text. `cn`, `name`, `displayName`, `objectClass`, `adminDescription` and `distinguishedName` are set by Kartei and cannot be mapped. |

The mapping starts empty. Add a row with *Attribute* for each AD attribute the reading systems need, typically `givenName`, `sn`, `title`, `department`, `company`, `telephoneNumber`, `mobile`, `mail`.

*Export mapping* downloads the mapping as JSON, *Import mapping* loads one (then *Save*). `examples/ad-mapping.json` is a ready mapping for the fields of `examples/fields-example.json`; adapt it if your field keys differ.

### Dry run and first sync

1. Enter OU, account and mapping, then click *Save & dry run*. Nothing is written. You see the counts (*new · changed · renamed · deleted · unchanged*), up to 20 examples per action (*Would create*, *Would rename*, *Would change*, *Would delete*), and a note if the guard would stop the sync.
2. If the result looks right, tick *AD sync enabled* and click *Save*.
3. Click *Sync now*. The box *Last run* shows the result and any objects that failed.
4. Check that the systems reading the contacts find them. If they search a fixed OU, add the target OU there.

> Warning: Use an OU that only Kartei writes to. Kartei never touches objects without its marker: if another tool or script also creates contacts there, they appear next to Kartei's contacts, and Kartei's objects get names with ` (2)` where a name is already taken.
{: .warn}

## CardDAV

Kartei includes a read-only CardDAV server with one address book that contains all persons and companies. All phones use the same account.

> If every phone user has an Exchange Online mailbox, the [Outlook / Exchange sync](#outlook-sync) covers iPhones and Android phones alike, and CardDAV can stay disabled. CardDAV is for phones without a personal mailbox (shared or pool phones, users outside the sync group), for installations without Microsoft 365, and when one central read-only address book is preferred over a copy in every mailbox. It also keeps iPhone-specific details such as custom phone labels, phonetic names and relations, which Outlook contacts only hold as notes.
{: .tip}

![CardDAV page](../img/en/settings-carddav.png)

### Set up

1. *Settings → Phones & CardDAV*: tick *Built-in CardDAV server enabled* and click *Save*.
2. Optionally change the *Username* (default `carddav`).
3. Click *Generate password*. The password is shown **only now**; copy it to your password safe.
4. Check the server address under *Phone setup*. It is built from the *Public URL* (*Settings → General*): `https://kartei.example.de/carddav/`.

![CardDAV password shown once](../img/en/settings-carddav-password.png)

*Generate new password* replaces the password at once; every phone then needs the new password.

### On the iPhone

1. *Settings → Contacts → Accounts → Add Account → Other → Add CardDAV Account*.
2. *Server*: `kartei.example.de` (the iPhone finds `/carddav/` by itself) or the full address.
3. *User Name* and *Password* from Kartei, then *Next*.

The contacts appear as a separate account in the Contacts app and are updated automatically. Changes on the phone are not possible.

### What is synced

- Only fields visible to *Everyone* that have a *vCard mapping*.
- Photos of persons and logos of companies.
- Names of users and linked persons (e.g. *Internal contact*) as text.
- Deleted contacts disappear from the phones.
- **Address books from saved filters:** a saved filter published as an address book appears as an extra book (`/carddav/f-<id>/`) in the same account, for all phones. DAVx⁵ (Android) shows each book separately; whether and how the iPhone shows additional books of one account depends on the iOS version, so try it on one device first. Only filters shared with everyone, with the list *All contacts* and fields everybody sees qualify; if a field is restricted later, the book disappears. When contacts enter or leave the filter, phones load that book again. The relay serves these books too (relay from this version on).
- Phones that support it (iPhone, DAVx⁵ and most other clients) only fetch what changed since their last sync (`sync-collection`), which keeps syncs fast with many contacts. After a change to the vCard mapping, the *Public URL* or contacts deleted permanently from the recycle bin, each phone does one full sync on its own.

If CardDAV is disabled, the address returns "not found" and the phones keep their last state until the account is removed. Android has no built-in CardDAV; use the [Outlook / Exchange sync](#outlook-sync) or a CardDAV app.

### Relay in the DMZ (optional) {#relay-dmz}

If phones must not reach the internal network, run a small **CardDAV relay** in the DMZ. Kartei pushes the finished vCards there; the phones read them from the relay.

| | Built-in server | Relay in the DMZ |
|---|---|---|
| Phones connect to | Kartei (`https://kartei.example.de/carddav/`) | the relay (`https://carddav.example.de/carddav/`) |
| Connection inside ↔ DMZ | none | Kartei (`exporter`) → relay, HTTPS only; the relay never connects anywhere |
| Data on the DMZ host | none | the rendered vCards (iOS and Android variant), the CardDAV username and the password **hash**: nothing else, no database or LDAP access. Deleted cards are kept as empty markers for 30 days so phones learn about the deletion; phones that haven't synced for longer do one full sync. |

The relay is the same image started with other settings (`docker build --target relay`, no frontend). It stores the cards in its own SQLite file, serves the same read-only CardDAV as Kartei (address `/carddav/`, discovery `/.well-known/carddav`, rate limit for wrong passwords) and has no other pages: no admin, no sign-in, no listing.

**Firewall:** allow only *Kartei host → relay host, TCP 443* (or the port of the relay's reverse proxy), plus *phones/internet → relay, 443*. Nothing from the DMZ to the inside.

**Set up**

1. On the DMZ host, copy the repository (or just `Dockerfile`, `backend/`, `compose.relay.yaml`), then `cp .env.relay.example .env.relay` and set `SECRET_KEY` and `ALLOWED_HOSTS` (the host name the phones use).
2. In Kartei, *Settings → Phones & CardDAV → External relay (DMZ)*: enter the *Relay URL* (`https://carddav.example.de`, HTTPS only; Kartei follows no redirects, so enter the address the relay answers at) and click *Generate token*. Kartei keeps the push token encrypted and shows only its SHA-256 value. Copy that value into `.env.relay` as `RELAY_PUSH_TOKEN_SHA256`. The DMZ host never sees the token itself.
3. Start the relay: `docker compose -f compose.relay.yaml up -d --build`. It listens on `127.0.0.1:8080` (`RELAY_PORT`); put a TLS reverse proxy on the same host in front of it (for one on another host: `RELAY_PORT=0.0.0.0:8080` and `TRUSTED_PROXIES` with its address in `.env.relay`), configured like the one for Kartei (pass `Authorization`, `PROPFIND`/`REPORT`, `X-Forwarded-For`, `client_max_body_size 20m`). The SQLite file lives in the volume `relaydata`.
4. *TLS*: with *Verify TLS certificate* on (default), Kartei checks the relay's certificate against the system CAs or, if given, the *CA certificate* (PEM) of your internal CA. Switch verification off only for tests.
5. Click *Save & test*: Kartei reaches the relay and checks the token. Then tick *Push to the relay*, set *Max. deletions (%)* and *Save*.
6. Untick *Built-in CardDAV server enabled*. Kartei's own `/carddav/` then answers "not found", so phones can't use the inside server by mistake. (Leaving both on is possible, e.g. during a migration.)
7. Set up the phones with the relay address. Username and password are the ones from this page; *Generate new password* reaches the relay with the next push.

**How the push works:** at every export interval (and within about 10 seconds after *Sync now*), the `exporter` asks the relay which cards it has (uid and version), sends the new and changed cards in requests of about 2 MB and the uids to delete, and always sends the current username and password hash. Every run compares against the relay's real state, so cards lost or added on the relay are corrected on the next run. *Last run* shows the result.

**Guards:** nothing is pushed if Kartei has no contacts, or if more than *Max. deletions (%)* of the cards on the relay would be deleted in one run (100 = off). The run is then reported as an error and the relay keeps its state. If the deletions are intended, raise the limit for one run.

**Troubleshooting**

| Status / symptom | Cause |
|---|---|
| *The relay rejected the push token* | `RELAY_PUSH_TOKEN_SHA256` on the relay host doesn't match the value in Kartei (restart the relay after changing `.env.relay`). |
| `certificate verify failed` | The relay's certificate isn't trusted: add the CA certificate, or check the host name in the URL. |
| `timed out`, `Connection refused`, `Name or service not known` | Firewall rule inside → DMZ, DNS name or reverse proxy of the relay. |
| `HTTP 301`, `HTTP 302`, `HTTP 307`, `HTTP 308` | The relay URL redirects (e.g. another host name or path). Kartei doesn't follow redirects, so the push token never goes elsewhere: enter the final address. |
| `HTTP 400` / `HTTP 413` | The reverse proxy in front of the relay limits the request size (set `client_max_body_size 20m`) or changes the request. |
| Phones get 401 | Wrong password, or the relay hasn't received the login yet (see *Last run*). 20 wrong passwords from one address lock it out for 15 minutes. |
| Relay answers 400 for everything | The host name isn't in `ALLOWED_HOSTS` in `.env.relay`. |

The relay logs every request to the container log (`docker compose -f compose.relay.yaml logs`). To start over, stop it and remove the volume `relaydata`; the next push fills it again.

## Phonebook for desk phones {#phonebook}

Desk phones load the contacts as their *remote phonebook*, and phone systems ask Kartei who is calling. Like CardDAV, it contains what *Read only* users see, and only fields with a phone vCard assignment (work, mobile, home, assistant, custom; no fax).

![Phonebook settings](../img/en/settings-phonebook.png)

1. *Settings → Phones & CardDAV*, section *Phonebook for desk phones*: **Create password** (shown once) and note the user name (default `telefon`).
2. Optionally restrict it to the phones' network under *Allowed addresses*, e.g. `10.0.5.0/24`.
3. Tick *Phonebook and number lookup on* and **Save**.
4. Enter the address for your phone brand, with user name and password, as the remote phonebook (provisioning or the phone's web interface):

| Phones | Address | Note |
|---|---|---|
| Yealink | `https://kartei.example.com/phonebook/yealink.xml` | for large lists the search URL `…/yealink.xml?q=#SEARCH` (the phone sends what was typed) |
| Snom | `…/phonebook/snom.xml` | one entry per number: *Name – Company (Mobile)* |
| Grandstream | `…/phonebook/grandstream.xml` | first name, last name, company, numbers by type |
| SwyxWare | `…/phonebook/swyx.csv` | file for the Global Phonebook import, see below |

All three accept `?q=` with a name, company or number part. Without it the whole phonebook is sent; with tens of thousands of contacts that's several MB, too much for most phones: use the search URL then. Phones that read LDAP instead (e.g. Gigaset) can use the [Active Directory sync](#active-directory).

**SwyxWare.** Swyx shows caller names from its *Global Phonebook*, on every SwyxIt! client and Swyx phone. `swyx.csv` is the phonebook in Swyx's import format: one line per number (`"Name";"Number";"Description";"Show"`, all quoted, numbers in canonical format like `+49511100012`; extensions without an area code stay as they are), names in Swyx style (`Muster,Erika`) and unique, as Swyx requires (with the number's label for contacts with several numbers, e.g. `Muster,Erika (Mobil)`); the description holds company and label. Download it in the browser with the phonebook login, then in *Swyx Administration → Global Phonebook → Import* choose the file and the update mode *Update existing entry*. Choose *Delete existing entries* only if the Global Phonebook holds nothing but Kartei's contacts. The file is UTF-8; for an older SwyxWare that shows umlauts wrongly, use `swyx.csv?charset=windows-1252`. `?q=` works here too, e.g. for one company. Swyx offers no documented automatic import, so repeat the import after larger changes. If the file should be written to a directory regularly, have its own columns or leave contacts out (e.g. Swyx users), create an export profile instead, see [Exports](#exports), example *Phonebook for a phone system (Swyx)*.

**Number lookup** for phone systems (3CX, Starface, Asterisk …): `GET /phonebook/lookup?number=+495111000` with the same login returns `Name · Company` as text, or with `&format=json` `{"found": true, "name", "company", "kind", "uid"}`. Unknown numbers give `404`. Numbers are compared in any notation (`+49…`, `0049…`, `0…`); if the exact number is unknown, the longest stored number it starts with wins, so an unknown extension still shows the company. An unencoded `+` in the URL is understood too.

Kartei builds the phonebook in memory and checks for changes at most once a minute, so a lookup takes under a millisecond even with 50 000 contacts; a new or changed number shows up within a minute. Failed sign-ins appear in the audit log (channel *phonebook*) and count towards the usual lockout.

## Outlook / Exchange sync {#outlook-sync}

Kartei writes all contacts through Microsoft Graph into a contact folder (default `Kartei`) in the mailbox of every member of an Entra group. The Outlook app for iOS and Android stores this folder in the phone's address book, which gives caller ID on iPhones and Android phones without CardDAV.

Requirements: Exchange Online mailboxes (Microsoft 365) and an app registration in Entra ID.

![Outlook / Exchange page](../img/en/settings-outlook.png)

### Register the app in Entra ID

1. Entra admin center → *App registrations* → *New registration*, e.g. name "Kartei Contacts", single tenant, no redirect URI.
2. *API permissions* → *Add a permission* → *Microsoft Graph* → *Application permissions*: `Contacts.ReadWrite`, `GroupMember.Read.All` and `User.Read.All` (without `User.Read.All`, Graph returns the group members without an email address and the sync finds 0 mailboxes). Then *Grant admin consent*.
3. *Certificates & secrets* → *New client secret*. Copy the value and note the expiry date.
4. Note the *Directory (tenant) ID* and the *Application (client) ID* on the overview page.
5. Create (or choose) the group of users whose phones should get the contacts and note its object ID. Nested groups are resolved.

### Limit access to the group

`Contacts.ReadWrite` as an application permission allows access to **all** mailboxes of the tenant. Limit it in Exchange Online to the group's mailboxes, either with RBAC for Applications or with an application access policy (requires a mail-enabled security group):

```powershell
Connect-ExchangeOnline
New-ApplicationAccessPolicy -AppId <client-id> -PolicyScopeGroupId kartei-sync@example.de `
  -AccessRight RestrictAccess -Description "Kartei contact sync"
Test-ApplicationAccessPolicy -AppId <client-id> -Identity someone@example.de
```

### Configure Kartei

1. *Settings → Outlook / Exchange*: enter *Tenant ID*, *Application (client) ID*, *Client secret* and *Group ID (object ID of the Entra group)*. The secret is stored encrypted; the field stays empty after saving.
2. Optionally change the *Contact folder name (all contacts)*. To also give every user personal folders, enter names under *Folder: my contacts (responsible)* and *Folder: my internal contacts* (empty = off).
3. *Save & test*: Kartei signs in and lists the group members with a mailbox (*Sign-in successful – n mailboxes in the group*, plus up to five addresses). Nothing is written.
4. Tick *Outlook sync enabled* and click *Save* (only possible when all four values are filled in).
5. *Sync now* starts the first run. *Last run* shows mailboxes, new, changed and removed contacts, photos and duration, plus failures.

On the phone (iPhone or Android), users install the Outlook app, sign in with their work account and enable *Save contacts* (*Settings* → account → *Save contacts*). With Intune you can enforce this setting.

> The account built into iOS (*Settings → Mail → Accounts → Exchange*) usually syncs only the default *Contacts* folder, not Kartei's own folder. Use the Outlook app and check with one test phone before rolling out.
{: .tip}

### Behaviour

- Only fields visible to *Everyone* are synced, according to their vCard mapping. Values Outlook has no field for (fax, assistant phone, custom relations, more than three email addresses) go into the notes.
- Photos are synced too.
- The folder belongs to Kartei: contacts that users add there themselves are removed at the next run.
- Members who leave the group lose the folder at the next run.
- **Personal folders** exist only in the user's own mailbox, so nobody else sees them:
  - *my contacts*: contacts where the user is entered in a single-user field (the responsible person);
  - *my internal contacts*: contacts where the user is entered in a multi-user field.

  Kartei matches a mailbox to a Kartei user by email address or UPN, else by the part before the `@` (the AD account name); the latter only if that user has no email address or one of the mailbox's. Mailboxes without a matching active Kartei user get only the folder with all contacts; personal folders they got earlier (e.g. before the user was deactivated) are deleted.
- **Folders from saved filters:** maintainers can publish a saved filter as an Outlook folder (see the user manual, *Saved filters*). Each mailbox owner who sees the filter gets a folder named after it (preceded by the *Prefix for filter folders*, default “Kartei: ”), with the contacts the filter shows them (their own *Responsible*/*Internal* lists, only fields their role sees). When a filter is unpublished, renamed or no longer shared with someone, its folder is removed at the next run. A filter can't use the name of the main or a personal folder. Kartei remembers the folders it created and only touches those: if someone already has their own folder with the same name (e.g. “Private”), it is left alone and the sync status reports the conflict. When the prefix is changed, the filter folders are created under the new name at the next run and the old ones are removed. At most 10 filters can be published (Outlook folders and address books together).
- Throttling by Microsoft is handled with automatic retries; a large first run can take a while.

> Warning: If you rename a folder or clear a personal folder's name, Kartei creates a new folder and leaves the old one in the mailboxes. Choose the name before the first sync.
{: .warn}

## Reviews

The responsible user of each contact (the first field of type *User*, e.g. *Internal contact* in the example field set) is asked from time to time to check that the contact is still correct. How reviewers answer and how maintainers decide on proposals is described in the [user manual](user.html).

![Review page in rolling mode](../img/en/settings-review-rolling.png)

### Review mode

| Mode | Reviews start |
|---|---|
| *Manual only* | only through the buttons below, or for a single contact with *Request review* (admins) |
| *Rolling (per contact)* | automatically for each contact whose last review (or, if never reviewed, its creation) is older than *Due … months after the last review* |
| *Yearly on a set date* | for all contacts once a year on the *Date (every year)* |

Each contact has at most one open review. Contacts without an active responsible user cannot be reviewed.

> Tip: Imported contacts count as created on the day of the import, so in *Rolling* mode they become due only after the interval. Use *Review all contacts* if you want a first round right away.
{: .tip}

### Start and monitor

- *Review due contacts now* (only in rolling mode) and *Review all contacts* save the settings and start the reviews at once. The message shows how many were started, already open, or have no internal contact.
- **Status** shows the open reviews, how many have not been emailed yet, how many were reminded, the due contacts (rolling) or the next date (yearly), and up to 20 contacts without an internal contact with links. Assign a responsible user to them (e.g. with bulk edit).
- *Remind after … days (0 = never)*: reviewers with open reviews get a reminder every N days until they are done.

### Emails

Reviewers get one digest email per export interval with links to their contacts, in their own language. Requirements:

- email sending is set up (*Settings → Email*),
- the reviewer has an email address,
- the *Public URL* is set (*Settings → General*), otherwise the links in the emails are incomplete.

Without an email address or a configured email transport, the reviews are still visible in the app (list *To review*). The texts of all emails can be changed under [Email](#email).

### Proposal emails

Under *Proposals*, *Email maintainers about new and edited proposals* sends maintainers a digest of new and edited proposals. *Recipients*: comma-separated addresses; empty = all active maintainers and admins with an email address (nobody gets mail about their own proposals).

### Notifications (push)

Users also get new reviews, waiting proposals and decisions on their proposals as notifications on their phone or in the browser (see the user manual, *Notifications*). There is nothing to set up: Kartei makes its own key (VAPID) on first use and stores it encrypted. No Apple or Google account is needed. Requirements:

- Kartei runs over **HTTPS**. Browsers only allow notifications there (except `localhost`).
- The `exporter` container reaches the browsers' push services over HTTPS (port 443): `fcm.googleapis.com` (Chrome, Edge on Android), `*.push.apple.com` (Safari, iPhone), `*.push.services.mozilla.com` (Firefox), `*.notify.windows.com` (Edge on Windows). Through a proxy: set `HTTPS_PROXY` in `.env` (see [Network and firewall](#network-and-firewall)).
- The *Public address* (*Settings → General*) should be set. Apple requires contact details and gets this address (otherwise the email sender address).

Kartei sends only a count and a link, no contact data. The message is encrypted all the way to the device, so the push service can't read it. Notifications go out independently of email, also when proposal emails are off; reminders are email only. If `SECRET_KEY` changes, Kartei makes a new key, and devices subscribe again the next time the app is opened.

## Email

*Settings → Email* sets how Kartei sends its emails (new reviews, reminders, proposals) and what they say. As long as no transport is complete, Kartei sends no emails.

![Email page](../img/en/settings-mail.png)

### Sending

Under the hint, choose one of two transports:

**SMTP server**

| Setting | Notes |
|---|---|
| *SMTP server*, *Port* | e.g. `smtp.example.de`, 587 |
| *Encryption* | *STARTTLS* (port 587), *SSL/TLS* (port 465) or *none* |
| *Username (optional)*, *Password* | only if the server requires authentication; the password is stored encrypted |
| *Sender* | e.g. `Kartei <kartei@example.de>`; required |

**Microsoft 365 (Exchange Online, OAuth2)**

Kartei sends through Microsoft Graph (`sendMail`) with OAuth2 – no password, no basic authentication. It uses the app registration entered on the [Outlook / Exchange](#outlook-sync) page (tenant ID, client ID, client secret); the Outlook sync itself does not have to be enabled.

1. In the app registration, add the Microsoft Graph application permission `Mail.Send` and grant admin consent.
2. Limit the permission to the sending mailbox, e.g. with an application access policy for a mail-enabled security group that contains only this mailbox (as shown for the Outlook sync), or with RBAC for Applications. Without a restriction, the app may send as any mailbox of the tenant.
3. Enter the *Sending mailbox*, e.g. `kartei@example.de`. Emails are sent from this mailbox and are not stored in its sent items.

### Test

Enter an address under *Recipient for the test email* and click *Save & send test*. Errors are shown as the SMTP server or Microsoft 365 returns them.

### Email texts

Under *Email texts* you can adapt subject and text of each email, per language:

1. Choose the *Email* (*New reviews*, *Reminder*, *New proposals (to maintainers)*) and the *Language*.
2. Edit *Subject* and *Text*. Parts you leave empty use the default text.
3. Click *Save*.

Placeholders:

| Placeholder | Is replaced with |
|---|---|
| `{name}` | the recipient's first name (or username); for fixed proposal recipients a general greeting |
| `{n}` | the number of contacts or proposals |
| `{items}` | the list of contacts or proposals with their links |
| `{url}` | the link to the list in Kartei (*To review* or *Proposals*) |

Each recipient gets the text in their own language (the default language if they have not chosen one). Texts with an unknown placeholder or a single curly brace are rejected when saving (*Unknown placeholder or a single curly brace*). If a stored text cannot be used anyway, Kartei sends the default text. *Default text* discards your changes for the selected email and language.

> Tip: The links in the emails are built from the *Public URL* under *General*. Set it before the first emails go out.
{: .tip}

## General settings {#general-settings}

![General page](../img/en/settings-general.png)

| Setting | Meaning |
|---|---|
| *Default language* | Language for users who have not chosen one in *My account*, and for emails to fixed recipients. The sign-in page follows the browser language. |
| *Two-factor sign-in required for* | *Nobody (voluntary)*, *Administrators* or *Everyone*. Affected users without it see only the setup right after signing in (authenticator app, password, recovery codes) and can't switch it off; it applies to you as well. Everyone else can still switch it on under *My account*. |
| *Public URL* | e.g. `https://kartei.example.de`. Used for links in emails, in vCards (`SOURCE`) and for the CardDAV address. |
| *Map link* | Link next to addresses in the contact view. `{address}` is replaced by street, postcode, city and country. Default: Google Maps (`https://www.google.com/maps/search/?api=1&query={address}`); e.g. `https://www.openstreetmap.org/search?query={address}` for OpenStreetMap. Kartei only builds the link and never contacts the map service itself; the browser opens it when someone clicks. Empty: no link. The address fields are found by their vCard assignment (work and home address). |
| *Logo on the phone list* | *Kartei logo* (default), *Own logo* or *No logo*: shown at the top of the phone list, in the PDF and when printing. *Upload logo …* takes a PNG or JPEG (at most 512 KB) and selects it; *Remove* goes back to the Kartei logo. |
| *Empty recycle bin automatically after (days)* | Contacts in the recycle bin are deleted permanently after this many days. *0* = never (default). |
| *Retention (months)* | Contacts nobody has changed or reviewed for this long appear under *Data quality → Retention expired*, where maintainers keep them or move them to the recycle bin. Nothing is deleted automatically. *0* = off (default). A common value is 36. |
| *Anonymise the history when deleting permanently* | On (default): a contact deleted permanently also loses its name and values in its history and the audit log; see [Data protection](#data-protection). |
| *Export interval (minutes)* | Interval of all background jobs (see [Background jobs](#background-jobs)). Default 15, minimum 1. |

### Phone numbers

With *Normalize phone numbers on save*, national numbers are stored in international form with the *Default country code*:

- `0511 1000-12` → `+49 511 1000-12`; `0049 …` and `+49 (0)…` are converted as well.
- The grouping the user typed is kept; brackets and slashes become spaces.
- Internal extensions without a leading 0 or + stay as they are.

Phones and caller-ID systems can then match incoming calls reliably.

To convert numbers saved before (e.g. after the import):

1. Click *Check existing numbers*. The settings are saved, and Kartei shows how many contacts would change, with examples.
2. Click *Normalize n contacts now*. Each changed contact gets a history entry.

![Result of the phone-number check](../img/en/settings-general-phones.png)

#### Dialling through the phone system

Clicking a phone number opens a `tel:` link that the softphone or phone system dials. If the phone system needs an outside-line prefix or doesn't understand "+", set it here:

- *Outside line for dial links*, e.g. `0`: put in front of external numbers.
- *Replace "+" with*, e.g. `00`.

With both, `+49 511 1234567` becomes `tel:000495111234567`, and a number stored nationally, `0511 1234567`, becomes `tel:005111234567`. Extensions without a leading 0 stay as they are, so internal calls keep working. Up to four digits, `*` and `#` are allowed. Both empty (default): the number is dialled as stored. The setting applies to all users and only to the links; stored numbers, CardDAV, phonebooks and exports stay unchanged.

It also applies to the *phone view* that every user can turn on for themselves at the top right: favorites as speed-dial tiles, contacts with their phone numbers only (see the user manual). There is nothing to set up for it.

#### Opening the contact for an incoming call

Kartei opens the contact for a phone number at `https://<Kartei address>/call/<number>`. The number may come in any notation (`+49 511 1234567`, `05111234567`, `0049…`). If exactly one contact matches, it opens; the exact same number wins, so the switchboard number opens the company rather than one of its extensions. Otherwise the list shows the hits and the number is in the search box. With the *phone view* turned on, the contact opens there. Users who aren't signed in sign in first.

![A call from the main number opens the company with its people (phone view)](../img/en/phone-view-call.png)

**SwyxIt!:** the *SwyxIt! Web Extension* opens a web page on events. In the skin editor, set this URL for the *incoming call* event:

```
https://kartei.example.com/call/%SelLinePeernumberPublicFormat%
```

The exact names of events and variables differ between SwyxIt! versions; the help for your version is what counts. SwyxIt! has to run on the workstation for this. SwyxIt! opens the URL in the workstation's browser, not the phone system: Kartei only has to be reachable from the PC, as for normal work. This also works with a Swyx system in the cloud that can't reach Kartei itself.

**Yealink desk phones on their own** can't do it: their *action URL* is sent by the phone to a server; it doesn't open a browser on the PC.

## Data quality and duplicates

Admins and maintainers find *Data quality* and *Duplicates* in the user menu and on the dashboard:

- **Data quality** lists contacts without a responsible user, with invalid values (e.g. after a new format rule), persons without email and phone, persons without company, companies without persons, and contacts never reviewed or overdue.
- **Duplicates** lists pairs with the same email, phone number or name, which can be merged or dismissed.

Both are described in the [user manual](user.html). After changing a field's format rule or required flag, check *Invalid values*: existing data is not changed automatically.

Contacts deleted by maintainers go to the recycle bin (user menu → *Recycle bin*). When a company is deleted, the maintainer can choose to move its persons along. Only admins can *Delete permanently*, after a confirmation that warns it cannot be undone; otherwise the retention under *General* applies.

## API

Other systems can read the contacts through a REST API with a token and, with a write token, also create, change and delete them. Tokens see the same fields as a Read only user (fields visible to *Everyone*). The complete reference for developers (endpoints, delta sync, value types, errors, examples, OpenAPI file) is `docs/API.md` in the Kartei repository.

![API page](../img/en/settings-api.png)

### Manage tokens

1. *Settings → API*: enter a *Name* (e.g. "Phone system"), choose the *Permission* and click *Create token*:
   - *Read only* (default): the system can only read contacts.
   - *Read and write*: the system can also create, change and delete contacts.
2. The token (`kt_…`) is shown **only now**, together with its permission. Copy it into the other system.
3. The list shows each token's *Permission*, when it was *Created* and *Last used*.
4. The trash icon (*Revoke*) asks first, then deletes the token. Systems using it lose access at once.

The permission can't be changed later: create a new token with the other permission and revoke the old one.

![New API token, shown once](../img/en/settings-api-token.png)

Kartei stores only a hash of the token; a lost token cannot be shown again. Create a new one and revoke the old one.

### Endpoints

```sh
curl -H "Authorization: Bearer kt_…" https://kartei.example.de/api/v1/contacts
curl -H "Authorization: Bearer kt_…" "https://kartei.example.de/api/v1/contacts?updated_since=2026-10-24T08:00:00%2B00:00"
curl -H "Authorization: Bearer kt_…" https://kartei.example.de/api/v1/contacts/<uid>
```

| Request | Answer |
|---|---|
| `GET /api/v1/contacts` | `{"cursor", "full": true, "contacts": [...]}` with all contacts |
| `GET /api/v1/contacts?updated_since=<cursor>` | only contacts changed since then, plus `deleted` (UIDs to remove). If the cursor is older than the recycle-bin retention, the full list comes back with `"full": true`. |
| `GET /api/v1/contacts/<uid>` | one contact, or 404 |

Each contact has `uid`, `kind` (`person`/`company`), `legacy_id`, `first_name`, `last_name`, `name`, `display_name`, `company` (UID) and `company_name`, `data` (field key → value; user fields contain usernames, contact fields UIDs) and `updated_at`.

**Delta sync:** store the `cursor` of each response and pass it as `updated_since` next time. Encode `+` in the time zone as `%2B`.

With a *Read only* token only `GET` is allowed; anything else returns 403. A wrong token returns 401; after 20 failures within 15 minutes from one address, the API answers 429 for 15 minutes.

### Write tokens

A *Read and write* token works like a **Maintainer who only sees the fields visible to *Everyone***:

| Request | Effect |
|---|---|
| `POST /api/v1/contacts` | creates a person or company (`kind`, names, `company`, `data`) |
| `PATCH /api/v1/contacts/<uid>` | changes only the keys sent; `null` clears a field. With `version`, a contact changed in the meantime returns 409 instead of being overwritten. |
| `DELETE /api/v1/contacts/<uid>` | moves the contact to the recycle bin; `?with_persons=1` also moves a company's persons |

- Fields that only admins may edit return the error `forbidden`; fields not visible to *Everyone* return `unknown_field`. Values in those fields stay untouched.
- Invalid values return 400 with an error per field, like the form in the web interface.
- Every change appears in the contact's history and in the audit log with the user **`api:<token name>`**. Give tokens clear names (e.g. "CRM sync").
- Phone numbers are normalized, new options of open select fields are added, and open reviews follow a changed responsible user, just like in the web interface.
- Deleted contacts can be restored from the recycle bin as usual.

Only give a write token to systems that really need to change data, and keep it as safe as a password.

### Webhooks

Instead of asking Kartei every few minutes, other systems can be notified right away: a **webhook** sends each change to a contact as an HTTPS request to the system's address, signed with a secret.

![Webhooks on the API page](../img/en/settings-webhooks.png)

1. Under *Webhooks* enter a *Name* and the *Address (URL)* the receiving system gives you.
2. Optionally select the *Events* (created, updated, deleted, restored); none selected means all.
3. *Add webhook* shows the **secret** once. Enter it in the receiving system; it uses it to check that requests really come from Kartei.
4. *Send test event* (paper plane) sends a test request right away and shows the result.

- The content is the contact with the fields visible to *Everyone*, as in the REST API. The developer documentation (`docs/API.md`, *Webhooks*) describes the request and how to verify the signature.
- Kartei delivers within about 10 seconds. Failed deliveries are retried for about a day; the table shows the last result and how many deliveries are waiting or were given up.
- *Active* switches a webhook off without losing it; the key symbol creates a new secret (the old one stops working at once). After a change of the `SECRET_KEY` Kartei can no longer read the stored secrets: the webhooks then send nothing, the table shows *Secret can't be read*, and you create a new one for each.
- Creating, changing and deleting webhooks is recorded in the audit log.

## Audit log

*Settings → Audit log* lists every change with time, user, action, object and the changed values (old value struck through → new value).

![Audit log page](../img/en/settings-audit.png)

- **Filter** by area: *All areas*, *Contact*, *Field*, *User*, *Settings*, *Export*, *API token*, *Sign-ins*.
- **Search** in object names and usernames (*Search object or user …*).
- 100 entries are loaded at a time; *Load older* loads more.

What is logged:

| Area | Entries |
|---|---|
| Contact | create, change, delete, restore, permanent delete (also by the automatic purge), import, bulk changes, merges, proposals and decisions, reviews, phone-number normalization |
| Field | create, change, archive, delete, reorder, field import, fields created by the CSV import; new options added while typing |
| User | create, change (role, active, name), password changes (masked), delete, changes by the AD user import |
| Settings | every change (passwords and secrets masked as `***`), new CardDAV password, *Sync now*, review starts, phone-number conversion |
| Export | changes to export profiles, and every list export by a user (with row count) |
| API token | create (with permission), revoke |
| Sign-ins | sign-in (with method: password, LDAP, single sign-on), sign-out, failed sign-in (with reason), refused CardDAV or API access, denied access to an admin or maintainer function |

Every entry also records the client's IP address; only admins see it, in the *User* column.

![Sign-ins in the audit log](../img/en/audit-signins.png)

Sign-in entries contain IP addresses and are deleted after the days set under *Settings → Monitoring & logging → Keep sign-in entries* (default 90; 0 = forever). A failed CardDAV or API access is logged once per address and 15 minutes, so a phone with an old password doesn't fill the log. All other entries are kept.

Not logged: the individual runs of exports and syncs (their result is shown in the respective page, in the `exporter` log and in the [monitoring status](#monitoring)). Automatic actions appear as user *system*, changes through a write token as `api:<token name>`. To send the audit log to a SIEM, see [Syslog to the SIEM](#monitoring).

Each contact also has its own history tab, see the [user manual](user.html).

## Monitoring and logging {#monitoring}

*Settings → Monitoring & logging* shows the state of Kartei and its background jobs, gives monitoring systems access to it, and sends audit events to your SIEM.

![Monitoring & logging page](../img/en/settings-monitoring.png)

### Endpoints

| Address | Access | Answer |
|---|---|---|
| `/healthz` | open | `{"status": "ok"}`: the web process runs (no database check). For container and load-balancer checks. |
| `/readyz` | open | `{"status": "ok"}` (HTTP 200) when the database is reachable and migrated, else `{"status": "fail"}` with HTTP **503**. |
| `/api/monitoring/status` | token **and** allowed address | all checks and metrics as JSON; `?format=prtg` in the format of PRTG's *HTTP Data Advanced* sensor |

The detailed status needs both:

1. **Token:** *Generate token* shows it once (`kmon_…`); send it as `Authorization: Bearer kmon_…`. *Generate new token* replaces it.
2. **Allowed addresses:** one IP address or network per line, e.g. `10.0.5.20` or `10.0.6.0/24`. Empty means nobody. Behind the reverse proxy the address is taken from `X-Forwarded-For` (see [Security](#security)).

Missing or wrong token: HTTP 401; address not allowed: HTTP 403. Neither answer says more.

```sh
curl -H "Authorization: Bearer kmon_…" https://kartei.example.de/api/monitoring/status
```

```json
{"status": "warn", "version": "0.5.0-beta", "at": "…",
 "checks": [{"name": "database", "status": "ok", "detail": "", "age_s": null},
            {"name": "exporter", "status": "ok", "detail": "", "age_s": 42},
            {"name": "export:Telefonbuch", "status": "warn", "detail": "…", "age_s": 11000}],
 "metrics": {"persons": 1840, "companies": 412, "login_failures_1h": 0, "…": 0}}
```

`status` is the worst of all checks: `ok`, `warn` or `crit`.

| Check | warn | crit |
|---|---|---|
| `database` | – | not reachable, or migrations pending |
| `exporter` | no heartbeat for 2 export intervals | no heartbeat for 3 intervals, or never |
| `export:<name>` (automatic exports) | not run for 3 intervals | last run failed (e.g. the shrink guard stopped it) |
| `outlook`, `active_directory`, `carddav_relay` (when enabled) | not run for 3 intervals | last run failed |
| `ldap_users` (daily import) | not run for 3 days | last run failed |
| `webhook:<name>` | last delivery failed | – |
| `syslog` (when enabled) | – | sending failed within the last hour |
| `export_disk` | under 10 % free on `/export` | under 5 % free |

Metrics: contacts (`persons`, `companies`, `recycle_bin`), active users per role, open reviews and proposals, sign-ins and failed sign-ins in the last hour and day, refused CardDAV/API access, audit entries per day, the syslog counters, and from the daily data-quality snapshot the share of contacts reviewed within the interval (`reviewed_ok_percent`) and, with a retention period, the contacts past it (`retention_due`).

**Examples:**

- **Checkmk:** a *Check HTTP web service* rule for `/readyz` (expects 200), and one for the status URL with the header `Authorization: Bearer kmon_…` that searches the response for the string `"status": "ok"` (or allows `"warn"` as warning).
- **Zabbix:** an *HTTP agent* item on the status URL with the header, and dependent items with JSONPath, e.g. `$.status`, `$.checks[?(@.name=='exporter')].status.first()`, `$.metrics.login_failures_1h`. Trigger on `status <> "ok"`.
- **PRTG:** an *HTTP Data Advanced* sensor on `…/api/monitoring/status?format=prtg` with the header. Every check becomes a channel (0 ok, 1 warn, 2 crit, with limits set), every metric a channel too.
- **Uptime Kuma** and similar: an HTTP monitor on `/readyz`.

### Syslog to the SIEM

Kartei sends every audit event (see [Audit log](#audit-log)) directly to your SIEM:

![Syslog settings](../img/en/settings-syslog.png)

1. Tick *Send to syslog*, enter *Host* and *Port*, and choose the *Protocol*: UDP, TCP or TLS. For TLS, paste the CA certificate if the SIEM uses an internal CA (empty = system CAs), and keep *Verify the server certificate* on.
2. Choose the *Facility* (default `local0`) and *What is sent*: audit events only, or also the warnings and errors of the application.
3. *Save & send test event* sends a test event and shows the result.

Each event is an RFC 5424 message (TCP and TLS with octet counting, RFC 6587). The message is the JSON log line:

```text
<132>1 2026-11-06T14:36:46.215+00:00 web kartei 11 audit - {"ts": "…", "level": "WARNING", "logger": "kartei.audit",
  "msg": "login_failed session mallory", "audit": {"event": "login_failed", "area": "session", "object_id": "", "object": "mallory",
  "user": "mallory", "ip": "203.0.113.45", "changes": {"reason": [null, "invalid_credentials"]}}}
```

- MSGID is `audit` for audit events and `app` for application messages.
- Failed sign-ins, refused access and denied access have severity *warning*, everything else *info*.
- For contacts and proposals only the names of the changed fields are sent, not the values or the comment. Users, settings and sign-ins include old and new values; passwords and secrets are masked.
- Sending never slows Kartei down. If the SIEM is unreachable, events are queued (up to 10,000 per process) and sent when it is back; *Last run* in the status shows failures. A new setting is used at once by the process that saved it and by the others within a minute.

### Container logs to the SIEM (Fluent Bit)

To forward the complete container logs (requests, errors, database) as well, start the optional Fluent Bit container with the overlay `compose.logging.yaml`:

```sh
# .env
COMPOSE_FILE=compose.yaml:compose.logging.yaml
SIEM_HOST=siem.example.de
SIEM_PORT=6514
SIEM_MODE=tls        # udp, tcp or tls
SIEM_TLS=on          # with SIEM_MODE=tls
```

```sh
docker compose up -d
```

Docker passes the logs of `web`, `exporter` and `db` to Fluent Bit, which sends each line as RFC 5424 syslog; Kartei's lines arrive as JSON, the database's as text. `docker compose logs` keeps working. Further settings in `.env.example`: `SIEM_TLS_VERIFY`, your own CA (`SIEM_CA_HOST_FILE` and `SIEM_CA_FILE`), `SIEM_HOSTNAME`, `SIEM_FACILITY`.

> Kartei sends its audit events itself (previous section), so Fluent Bit skips them to avoid duplicates. If you use only Fluent Bit, set `SIEM_SKIP_LOGGERS=^$` to forward them as well.
{: .tip}

## Data protection {#data-protection}

Kartei holds personal data. Two functions help with the rights of the people in it (GDPR):

**Access report (Art. 15).** On a contact, the document symbol (*Access report*, admins only) opens a report of everything Kartei holds about the contact, including fields only admins see, the full history, proposals and reviews, and **where the data goes**: phones (CardDAV, relay), Outlook / Exchange, Active Directory, the exports that contain the contact, API tokens and webhooks, each with the fields or columns concerned. *Print / PDF* prints it or saves it as PDF for the person. Creating a report is recorded in the contact's history.

![Access report](../img/en/report.png)

**Erasure (Art. 17).** Deleting a contact first moves it to the recycle bin. *Delete permanently* (or the automatic emptying under *General*) removes it for good. With *Anonymise the history when deleting permanently* (on by default), its entries in the history and the audit log (including those of the proposal it came from) then keep only who did what and when: the name and all values are removed (shown as *(anonymised)*). Turn it off only if you need the values for a documented reason.

> Data that has already been passed on (export files, other systems via the API or webhooks) is not erased by Kartei: the next export run no longer contains the contact, phones and Outlook remove it at the next sync; other systems must delete it themselves (the webhook event `contact.deleted` tells them).
{: .tip}

## Security

- **`SECRET_KEY`:** the LDAP password, the AD writing password, the Outlook client secret and the SMTP password are stored encrypted with a key derived from `SECRET_KEY`. If the key changes, these values are lost (they read as empty) and must be entered again, and all users are signed out. Keep `SECRET_KEY` stable and in your backup.
- **Shown once:** the CardDAV password, API tokens and the monitoring token are stored only as hashes. They are shown once when created; afterwards they can only be replaced.
- **Rate limits:** after 10 wrong passwords when a signed-in user changes their password or switches on two-factor sign-in, that check is locked for the user for 15 minutes (a failed sign-in in the log). After 10 failed sign-ins for one username, after 20 different failed CardDAV logins and after 20 different invalid API tokens, the client address is blocked for 15 minutes. The same wrong login repeated (a phone or script with an old password) counts only once, so it doesn't lock out everybody else behind the same address. The counters are shared by all server processes. Behind the reverse proxy, the address is the last entry of `X-Forwarded-For`, believed only from `TRUSTED_PROXIES`; make sure the proxy appends it (without a proxy: `PROXY_HEADERS=0`).
- **Secrets at startup:** Kartei refuses to start with the example `SECRET_KEY` from `.env.example` or one shorter than 32 characters, and doesn't create the first admin with the example password or one shorter than 10 characters.
- **HSTS:** let the reverse proxy send `Strict-Transport-Security` (e.g. `max-age=31536000`), so browsers only use HTTPS.
- **OpenID Connect:** bind accounts by a claim users can't change themselves at the identity provider (Entra ID: `upn` or `preferred_username`). With the claim `email`, an address the provider marks as unverified is refused.
- **HTTPS only:** cookies are marked *Secure*. Keep `SECURE_COOKIES=1` in production.
- **Security headers:** Kartei sends a Content-Security-Policy (scripts only from Kartei itself, no framing), a Permissions-Policy and `Cross-Origin-Resource-Policy: same-origin` with every response. Your reverse proxy doesn't need to add them. If it adds its own Content-Security-Policy, browsers apply both, so the stricter one wins.
- **Two-factor sign-in:** switch it on for every admin account, especially the local one from `.env` (*My account*), or require it for administrators (*General settings*). It doesn't affect CardDAV, the REST API or webhooks.
- **Least privilege:** the LDAP service account only needs read access. Give the AD writing account rights on the target OU only, limit the Outlook app to the group's mailboxes, and limit `Mail.Send` to the sending mailbox.
- **Field visibility:** CardDAV, Outlook sync and the API only see fields visible to *Everyone*. Exports and the AD sync contain whatever you configure; protect the export share accordingly.
- **Emergency access:** Django's own admin pages (`/django-admin/`) are switched off. They sign in without the second factor, the lockout and the audit log, and changes made there bypass Kartei's checks. Only in an emergency, set `DJANGO_ADMIN=1` in `.env`, run `docker compose up -d`, do what is needed as superuser, then remove the line and run `docker compose up -d` again. For a forgotten password, `docker compose exec web python manage.py changepassword admin` is usually enough.

## Troubleshooting

| Problem | Cause and solution |
|---|---|
| *Bad Request (400)* when opening Kartei | The host name is missing in `ALLOWED_HOSTS`. Add it and run `docker compose up -d`. |
| *Forbidden (403)* / CSRF error when signing in or saving | `CSRF_TRUSTED_ORIGINS` does not match the address in the browser exactly (scheme, host, port), or the proxy does not send `X-Forwarded-Proto: https`. |
| Sign-in succeeds, but you are back on the sign-in page | Access over plain HTTP: the Secure cookie is not stored. Use HTTPS (or `SECURE_COOKIES=0` for local tests only). |
| *Too many attempts – please wait 15 minutes* | 10 failed sign-ins for this username. Wait, or restart `web` to clear the counters. |
| AD user cannot sign in | Not in any role group (check with *Save & test* and *Test user*), account disabled, or a local user with the same name exists. Check `docker compose logs web`. |
| LDAP test: *Can't contact LDAP server* | Server or port unreachable, or the certificate is not trusted: paste the root CA under *CA certificate*. |
| User import: *No users found in the groups* | The *User search base* does not contain the group members, or the group DNs are wrong. Nothing was changed. |
| Export status *error*: *Row count dropped …* / *Empty export …* | The guard stopped it. Check the data and the filter; if the drop is intended, use *Force*. |
| Export error *Permission denied* | The export directory is not writable for UID 1000, or a network share is not mounted (restart the containers after mounting). |
| Exports or syncs do not run | Is `exporter` running (`docker compose ps`)? Check `docker compose logs exporter`, the *Export interval* and *Export enabled* / *schedule*. |
| AD sync: *… contacts would be deleted (limit … %)* | The guard stopped it. Check with *Save & dry run*; raise *Max. deletions (%)* temporarily if the deletions are intended. |
| AD sync: *Insufficient access* in the failures | The writing account lacks rights on the target OU. |
| Outlook: `HTTP 401` / `invalid_client` | Wrong or expired client secret. Create a new secret and enter it. |
| Outlook: `HTTP 403` / *Access is denied* | Admin consent missing, or the mailbox is outside the application access policy. |
| Outlook: *The group has no members with a mailbox* | Wrong group ID, or the members have no Exchange Online mailbox. |
| iPhone cannot connect | CardDAV not enabled, wrong password (generate a new one), proxy blocks `PROPFIND`/`REPORT` or the `Authorization` header, or 20 failed logins (wait 15 minutes). |
| Review emails are not sent | Email transport not complete (check with *Save & send test*), the reviewer has no email address, or `exporter` is not running. Mail errors are logged by `exporter`. |
| Microsoft 365 mail: `HTTP 403` | The app lacks the application permission `Mail.Send` (with admin consent), or the sending mailbox is outside the application access policy. |
| Changed email text is not used | A broken stored text (e.g. after an update) falls back to the default text; the `exporter` log shows a warning. Open *Email texts* and save the text again. |
| Links in emails or the CardDAV address are wrong | Set the *Public URL* under *General*. |
| Saved passwords suddenly do not work | `SECRET_KEY` changed. Enter the LDAP, AD, Outlook and SMTP passwords again. |
| CSV import fails with *413* | The reverse proxy limits the upload size (`client_max_body_size`). |
| Admin password lost | `docker compose exec web python manage.py changepassword <username>` |
