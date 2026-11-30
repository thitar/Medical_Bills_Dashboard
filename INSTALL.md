# Installation

## Prerequisites

- Docker and Docker Compose installed on your server
- A running Paperless-NGX instance
- A Paperless-NGX API token (found in **Settings → API Token** inside Paperless-NGX)

## Files

```
medical-bill-dashboard/
├── docker-compose.yml          # Runs nginx in a container on port 8020
├── nginx.conf                  # Serves the dashboard + proxies API calls to Paperless-NGX
├── html/
│   └── index.html              # The dashboard
├── README.md                   # User documentation
└── INSTALL.md                  # This file
```

## Setup

### 1. Clone and prepare

```bash
git clone <your-repo-url> medical-bill-dashboard
cd medical-bill-dashboard
mkdir -p html
```

`index.html` should already be in `html/` from the repo — if you're
copying it in from elsewhere instead:

```bash
cp medical-bill-dashboard.html html/index.html
```

### 2. Configure the Paperless-NGX address

Edit `nginx.conf`'s `location /api/` block. Two settings need to match
your setup:

```nginx
location /api/ {
    resolver               127.0.0.11 valid=10s;
    set                    $paperless_upstream paperless.docker.lab:8000;   # ← change this
    proxy_pass              http://$paperless_upstream$request_uri;
    proxy_set_header       Host paperless.docker.lab;                       # ← change this too
    proxy_set_header       X-Real-IP $remote_addr;
    proxy_set_header       X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

**`$paperless_upstream`** is where nginx actually connects — use the
**local/LAN address** of your Paperless-NGX server where possible.
Using a domain name that goes through an external reverse proxy can
cause DNS and SSL issues inside Docker containers (see the Tailscale
note below). The `resolver` + variable form (rather than a bare
`proxy_pass http://...`) makes nginx re-resolve this address
periodically instead of caching it for the life of the worker process —
needed if it's a hostname behind a dynamic IP.

**`Host`** is independent of the address above and must match whatever
hostname Paperless-NGX itself expects — i.e. its `PAPERLESS_URL` /
`PAPERLESS_ALLOWED_HOSTS` setting. Paperless-NGX (Django) rejects any
request whose `Host` header doesn't match with a bare `400 Bad Request`,
**even over a plain LAN connection** — this isn't only an HTTPS/domain
concern. So you can dial the LAN address in `$paperless_upstream` while
still sending the public hostname Paperless expects as `Host`:

```nginx
proxy_set_header       Host paperless.example.com;
```

If you're unsure what Paperless expects, check its container's
`PAPERLESS_URL` env var, or test directly:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H "Host: paperless.example.com" http://<lan-address>:8000/api/
```

A 200/302 means that Host is accepted; a 400 means it isn't.

### 3. Start

```bash
docker compose up -d
```

The dashboard is now available at `http://<your-server-ip>:8020`.

### 4. Create tags in Paperless-NGX

Create these tags (exact names matter):

**Type tags:**
`type:classic`, `type:pid`, `type:non-cns`, `type:cns-report`, `type:dkv-report`

**Status tags:**
`status:cns-to-send`, `status:cns-pending`, `status:dkv-to-send`,
`status:dkv-pending`, `status:dkv-reimbursed`, `status:complete`

> **Note:** there is no `status:cns-reimbursed` tag anymore. Classic and
> PID bills now close out directly once CNS's report arrives, since the
> report is a separate document (`type:cns-report`) that owns the entire
> DKV leg on its own. If you're migrating from an older version of this
> dashboard and have documents still tagged `status:cns-reimbursed`,
> retag them to `status:complete` **before** deploying this version —
> otherwise they'll silently stop appearing on the dashboard, since it
> only fetches documents matching a status tag it knows about.

### 5. Create custom fields in Paperless-NGX

Go to **Settings → Custom Fields** and create:

| Field name | Type | Purpose |
|---|---|---|
| `Completed Date` | Date | Written automatically when a document is advanced to Complete. Powers the 15-day retention window on the Complete column. |
| `Related Document` | Document Link | Set manually — links a CNS/DKV report back to the bill(s) it covers. Checked by the dashboard's Audit panel. |

The dashboard's **Tag Reference** section (bottom of the page) shows
which tags and custom fields are missing.

## How it works

The dashboard is a single static HTML file served by nginx. It talks to
the Paperless-NGX API to read documents and update tags/custom fields.
The nginx reverse proxy forwards all `/api/` requests to your
Paperless-NGX instance, which avoids CORS issues entirely — the browser
only ever talks to one origin.

```
Browser  ──→  nginx:8020
                ├── /           →  serves index.html (the dashboard)
                └── /api/*      →  proxies to Paperless-NGX
```

Credentials (URL and API token) are stored in the browser's localStorage
so you don't need to re-enter them each time.

## Changing the port

Edit `docker-compose.yml` and change `8020:80` to your preferred port:

```yaml
ports:
  - "9090:80"   # now available on port 9090
```

## Docker DNS issues with Tailscale

If you run Tailscale on the Docker host, containers may fail to resolve
external domain names. Fix this by setting explicit DNS for Docker in
`/etc/docker/daemon.json`:

```json
{
  "dns": ["192.168.188.1", "1.1.1.1"]
}
```

Then restart Docker: `sudo systemctl restart docker`.

Alternatively, use the local IP address of Paperless-NGX in
`$paperless_upstream` (see above) instead of a domain name to avoid DNS
resolution entirely — just remember to still set `Host` to the hostname
Paperless-NGX expects, or you'll get a 400 instead.

## `./html` permission errors (nginx 403)

If nginx logs a 403 or can't read `index.html`, check that the `html/`
directory and `index.html` file are traversable/readable by others:

```bash
chmod o+x ./html
namei -l ./html/index.html   # confirm every path segment is at least o+rx
```

nginx's worker process drops privileges on startup and loses
supplementary group membership in the process (`initgroups()` behavior),
so `group_add` in `docker-compose.yml` alone won't fix a permissions
issue — the `chmod o+x` above is the reliable fix.
