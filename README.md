# Bokklubben

A website for our book club, in Swedish. One container, SQLite persistence, passwordless email login.

## Features

- Members are created by an admin (name + email). Login is passwordless: a 6-digit code is emailed to the member's address (via your SMTP server, e.g. postfix on the same host).
- A spinning wheel (with each member's profile picture on its segment) picks who gets to choose the next 3 book candidates.
- Only the person the wheel picked (the chooser) can add the 3 book candidates from the overview — not even admins (admins can still edit candidates retroactively in the admin panel). The club votes on the candidates: the chooser's vote counts 1.5 points, everyone else's 1 point. A member who hasn't read a book loses voting power until they mark that they have read one.
- After the vote, the club picks a meeting date. When the meeting has come, each member marks whether they read the book; those who didn't lose voting power until they read a book in the club.
- **Wheel suspension rule:** if a member has *not* read the last 2 books (two "inte läst" marks in a row on decided rounds), they automatically lose their place on the wheel (`wheel_suspended`) until they mark a book as read again — even across wheel resets. Admins can also toggle it manually per member, and every change is written to the audit log.
- The wheel only contains members who haven't chosen yet in the current cycle. When the pool is empty it resets and everyone is a candidate again. New members become wheel candidates after the next reset (but do have voting power from the start).
- Admins can retroactively fix mistakes: edit members, wheel pool, round state, chooser, candidates, votes, winner, meeting date and read marks. Every change (and every spin/vote/read mark) is written to an **audit log** (`/admin/audit`, "Ändringslogg") so mistakes can be traced and reverted.
- **History & stats**: admins can backfill books read before the site existed ("tidigare böcker", with read date and which members read them). The *Statistik* page shows totals, books per year, most-read authors, per-member read counts and a list of all books (both from rounds and backfilled).
- **Autosave without navigation**: edit forms (member, round state/chooser/meeting/winner, candidates, votes, read marks, past books, club name, meeting date, avatar upload) save in the background via fetch when a field changes — the page does not reload, a "Sparar… / Sparad ✓" toast confirms each save, and you only navigate when you click a link/button yourself. "Add new entry" and delete forms keep their explicit buttons (full submit).
- Profile pictures are uploaded by each member and stored in the persistent data volume.

## Run with Podman (quadlet) on Ubuntu

The image is published to GHCR by the GitHub Actions workflow in `.github/workflows/container.yml` on every push to `main` (and can be triggered manually via *Run workflow*).

1. Install the quadlet (it uses a named volume `bokklubben-data`, which podman creates automatically — a bind-mount source like `/srv/bokklubben/data` must exist beforehand or the service fails with `statfs ... no such file or directory`):

   ```bash
   cp deploy/bokklubben.container ~/.config/containers/systemd/bokklubben.container
   ```

   The data (SQLite DB, uploaded avatars, secret key) then lives in the named volume at `~/.local/share/containers/storage/volumes/bokklubben-data/_data` and survives container recreation. If you prefer a bind mount for easy backups, replace the `Volume=` line with `Volume=/srv/bokklubben/data:/data:Z` and `mkdir -p /srv/bokklubben/data` first.

2. Edit `~/.config/containers/systemd/bokklubben.container` and set at least `SMTP_FROM` (and `SMTP_HOST`/`SMTP_PORT` if your postfix is not reachable as `host.containers.internal:465`). The shipped quadlet uses **implicit TLS (SMTPS, port 465)**: `SMTP_SSL=true`, `SMTP_PORT=465`. For STARTTLS on 587 or plain 25 instead, set `SMTP_SSL=false`, the port, and `SMTP_STARTTLS=true` as needed. Optional: `SECRET_KEY`, `SMTP_USERNAME`/`SMTP_PASSWORD`, `SMTP_TLS_VERIFY` (set `false` only if your postfix uses a self-signed cert). On the postfix side, SMTPS/465 needs the `smtps` service enabled in `master.cf` with `-o smtpd_tls_wrappermode=yes`, and the container subnet (e.g. `172.16.10.0/24`) in `mynetworks` if it should relay to external recipients.

3. Start it:

   ```bash
   systemctl --user daemon-reload
   systemctl --user enable --now bokklubben.container
   ```

   The site is then available on `http://127.0.0.1:8080` (change `PublishPort` if you like; it is pinned to IPv4 `0.0.0.0` because pasta's dual-stack bind can reset connections arriving via `::1` — use `127.0.0.1`, not `localhost`, if you ever see `Connection reset by peer`).

Data (SQLite database, uploaded avatars, secret key) lives in the mounted `/data` volume and survives container recreation.

### Troubleshooting `podman pull ghcr.io/bananmellan/bokklubben:latest`

- The image only pulls anonymously if the **package** (not just the repo) is public: open https://github.com/bananmellan/bokklubben/pkgs/container/bokklubben → *Package settings* → *Change visibility* → **Public**. A private package makes ghcr return `401 unauthorized` for the anonymous token.
- If you ever ran `podman login ghcr.io` on the server (e.g. with an expired token), podman sends those stale credentials and ghcr rejects them with `invalid username/password: unauthorized` — even for public images. Fix: `podman logout ghcr.io` (add `sudo` if you pull with `sudo`; root and your user have separate auth files), then pull again.
- To pull with authentication instead (required when the repo/package is private): create a classic PAT at GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) with scope **`read:packages`**. With 2FA enabled the account password is never accepted — the PAT *is* the password. Then, on the server:
  ```bash
  podman login ghcr.io -u bananmellan --password-stdin < /path/to/tokenfile
  podman pull ghcr.io/bananmellan/bokklubben:latest
  ```
  Keep the token in a `chmod 600` file or env var; never commit it. Note that podman stores credentials per user: for a rootless quadlet (`systemctl --user`) log in as your user; for a root quadlet, use `sudo podman login ...`, or set `Environment=REGISTRY_AUTH_FILE=/path/to/auth.json` in the `.container` file to share one auth file.

## Data safety (migrations & backups)

- All data lives in the `/data` volume (named volume `bokklubben-data` per the quadlet). Image updates and container restarts keep the volume — **never run `podman volume rm bokklubben-data`**.
- **Backups:** on every container start, a consistent snapshot of the SQLite database (via the SQLite backup API, safe with WAL) is written to `backups/bokklubben-<timestamp>.db` inside the volume; the 50 newest are kept. Admins can also create a backup or download one from the admin panel (*Backup*). Copy the `backups/` directory off the server regularly (e.g. rsync/scp from `~/.local/share/containers/storage/volumes/bokklubben-data/_data/backups`) — backups inside the volume do not protect against volume loss.
- **Migrations:** schema changes are applied as ordered migrations listed in `MIGRATIONS` in `app/db.py`, tracked in the `schema_migrations` table. Never delete rows or tables in a migration — only add (`CREATE TABLE IF NOT EXISTS`, `ALTER TABLE ADD COLUMN`, copies into new tables). The current schema is migration `001_base`; existing databases are detected and marked without touching data.
- **Restore:** stop the service (`systemctl --user stop bokklubben`), copy a backup over `~/.local/share/containers/storage/volumes/bokklubben-data/_data/bokklubben.db` (remove `bokklubben.db-wal`/`-shm` if present), then start the service again.

## Configuration (environment variables)

| Variable | Default | Description |
|---|---|---|
| `DATA_DIR` | `/data` in the container | Where the SQLite DB, uploads and secret key live (mount a volume here) |
| `SECRET_KEY` | generated and stored in `DATA_DIR` | Flask session signing key |
| `SMTP_HOST` | `localhost` | SMTP server for login codes |
| `SMTP_SSL` | `false` | Implicit TLS (SMTPS) — use port 465 |
| `SMTP_PORT` | `465` if `SMTP_SSL` else `25` | SMTP port |
| `SMTP_TLS_VERIFY` | `true` | Verify the server certificate (set `false` for self-signed) |
| `SMTP_FROM` | `bokklubben@localhost` | Sender address |
| `SMTP_USERNAME` / `SMTP_PASSWORD` | unset | Optional SMTP auth |
| `SMTP_STARTTLS` | `false` | STARTTLS upgrade on plain connection (not with `SMTP_SSL`) |
| `SMTP_TIMEOUT` | `10` | SMTP timeout (s) |
| `DEV_MODE` | `false` | If `true`, login codes are shown on the verify page instead of emailed (for local testing) |
| `MAX_AVATAR_BYTES` | `2097152` | Max profile picture size |

## Local development

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
DEV_MODE=true DATA_DIR=./data python run.py   # http://127.0.0.1:8000
```

## Build the container image locally

```bash
podman build -t ghcr.io/bananmellan/bokklubben:latest -f Containerfile .
podman push ghcr.io/bananmellan/bokklubben:latest
```
