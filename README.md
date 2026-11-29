# Security Dashboard Migration Guide

[中文版](README-zh.md)

### Introduction

This is a vibe coding project, built entirely black-box, with MuseAI and Codex as the assistants. The dashboard covers two things: website security (attacks, bans) and host security (logins, keys).

#### Demo

[https://kkii.site/dashboard](https://kkii.site/dashboard)

#### GitHub repository

[https://github.com/sunorz/security-dashboard](https://github.com/sunorz/security-dashboard)

### Fresh deployment on a new machine

1. What's in this repository

```
security-dashboard/
├── README.md                          # This guide (English) — same content as README-zh.md
├── README-zh.md                       # This guide (Chinese)
├── dashboard-init.py.template               # Generator template (the core of the dashboard) → dashboard-init.py
├── push-host-data.py.template               # Host-2 push script template → push-host-data.py
├── refresh-security-data.py.template  # 30-minute refresh script template → refresh-security-data.py
├── dashboard.cron.template            # Two cron job templates → install into cron
├── nginx-dashboard.conf.template      # nginx config: blocklist include + dashboard site server block
├── index.html.template                # Dashboard page template → index.html in __BOARDDIR__
├── .dashboard-rules.json.template     # Rules file template → .dashboard-rules.json at __RULESFILE__
└── assets/                            # Dashboard images (6 files: goldfish, empty-tank red X, medals) → __BOARDDIR__
    ├── fish-sprite.webp
    ├── fish-zero.webp
    ├── ie-redx.png
    ├── medal-gold.png
    ├── medal-silver.png
    └── medal-bronze.png
```

Fill in the placeholders in the templates with the new host's real values, following the table in Section 3 (optional ones: leave or delete as the table says). The files cannot be run as-is until then. The templates contain no real passwords or real paths, so they are safe to keep as they are.

The state files (`.autoban-state.json`, `.autoban-7d.json`, `.dashboard-resolutions.json`) are not in this directory: on a fresh deployment they are rebuilt automatically (see Section 8); when migrating from an old host, copy them from there. The dashboard page `index.html` itself is the `index.html.template` in this directory (see Section 5, step 3). The images are already in `assets/`; no need to copy them from anywhere else.

Note: `dashboard-init.py.template` is a snapshot of the old host's `dashboard-init.py` at a point in time. If the generator is changed later, regenerate this template (or copy the new `dashboard-init.py` and change its path constants using the table in Section 3).

2. Architecture at a glance

```
nginx access logs (one <site>.log per site) ──┐
SSH logs (/var/log/secure or auth.log) ───────┼─→ dashboard-init.py ─→ s-<key>.json ─→ index.html (static page)
fail2ban logs (optional) ─────────────────┘         │                 │
                                                     ├─→ nginx blocklist.conf (autoban; the generator runs nginx -t itself, then reloads)
                                                     └─→ daily report email (SMTP, sent with the 07:00 full run)
```

- `index.html` is a plain static page that reads `s-<key>.json` via `?key=`. With no key or a wrong key it shows demo data; `?key=0` shows the error page.
- `dashboard-init.py` is the generator and uses only the Python standard library (runs on Python 3.6+). Running it directly is the 07:00 full run: it rotates the key, regenerates the data, and sends the daily report email.
- `refresh-security-data.py` runs every 30 minutes and only refreshes `s-<key>.json`; it does not rotate the key or send email.

3. Placeholder table

Use this table when filling in the templates. Placeholders are grouped by the file they appear in. **Required** means the program needs a real value. **Optional** means you may not have one — but how you leave it depends on the file: in the Python templates (`dashboard-init.py`, `push-host-data.py`) leave the placeholder as-is — the program still runs, and that entry simply never matches (network placeholders fall back to a documentation range that carries no real traffic); in the JSON rules file (`.dashboard-rules.json`) **delete the entry from its list** — a placeholder left in JSON fails validation and the board goes unknown. Never invent a value you do not have.

#### Dashboard generator script

**dashboard-init.py.template** (deploy this file on the host that shows the dashboard, `host1`)

| Placeholder | What it is | Required? | What to fill in |
|---|---|---|---|
| `__BOARDDIR__` | Dashboard directory (where `index.html` and `s-<key>.json` live) | Required | e.g. `/www/wwwroot/example.com/dashboard` |
| `__LOGDIR__` | nginx access log directory | Required | Directory holding the site logs; one `<site>.log` per site, no `.error.log` |
| `__RULESFILE__` | Rules file | Required | Actual path of the rules file (root's home directory or alongside it is fine) |
| `__BLOCKLIST__` | nginx blocklist, as the generator sees it | Required | The blocklist.conf path (the same placeholder is used in the nginx config below — fill it once) |
| `__HOST2FILE__` | Pushed data from the other host | Optional | Only if you monitor a second host: the path of the pushed file on this host, e.g. `/home/<receiver>/host-host2.json`. If you monitor only this host, comment out the host-2 lines listed under Hosts in 'Optional and repeatable items' (Section 3) |
| `__RECEIVER__` | Receiving account username on host 1 | Optional | The SSH user host 2 pushes data as (the receiving account). Only needed for multi-host push; leave it if you monitor only one host |
| `__HOSTSTATE__` | Host security state | Required | Actual path (keep it next to the generator); rebuilt on a fresh host (see Section 8) |
| `__IPBASELINE__` | Host IP baseline | Required | Same as above (rebuilt on a fresh host, see Section 8) |
| `__KEYBASELINE__` | Usual key location baseline | Required | Same as above (rebuilt on a fresh host, see Section 8) |
| `__RESOLUTIONS__` | Resolved-incident registry | Required | Actual path (keep it next to the generator) |
| `__BANSTATE__` | Ban records | Required | Actual path (keep it next to the generator) |
| `__BAN7D__` | 7-day ban counts | Required | Same as above |
| `__MAILHOST__` | Mail server host | Required | SMTP server for the daily report email (the template defaults to 465; change it if you use another provider) |
| `__MAILFROM__` | Sender mailbox | Required | Mailbox used to send the daily report email (SMTP account) |
| `__MAILTO__` | Receiver mailbox | Required | Mailbox that receives the daily report email |
| `__MAILPASS__` | Sender mailbox password | Required | Password of the sender mailbox; do not leak it |
| `__IMAPHOST__` | IMAP server host | Optional | Your mail provider's IMAP host; the generator uses it to save the sent report to the Sent folder. Leave it if you don't need that |
| `__SENTFOLDER__` | Sent folder name | Optional | IMAP name of your Sent folder (e.g. `Sent`; a non-ASCII name needs its UTF-7 encoding). Leave it if you don't need that |
| `__OWNER__` | Owner name | Required | Your name; used in the dashboard footer © line, and the generator uses it to recognise your own SSH keys (a key whose comment contains this word maps to the owner). |
| `__TAG_A__` | Luggage-tag code a | Required | Short code for the owner's tag (2–3 uppercase letters); yellow `#ffcc00` in light mode. |
| `__TAG_B__` | Luggage-tag code b | Optional | Short code for a second person's tag (2–3 uppercase letters); blue `#0071eb` in light mode. Only needed if someone else logs in with their own key; otherwise the tag never appears, leave it or set any code. |
| `__TAG_C__` | Luggage-tag code c | Optional | Short code for a third person's tag (2–3 uppercase letters); pink `#eb002f` in light mode. Same as above. |
| `__TAG_D__` | Luggage-tag code d | Optional | Short code for an automated pull/backup account's tag (2–3 uppercase letters); mint `#00c7be` in light mode. Only needed if such an account logs in; otherwise the tag never appears. |
| `__TAG_E__` | Luggage-tag code e | Optional | Short code for the LAN tag (2–3 uppercase letters); green `#34c759` in light mode. Only needed if logins come from the LAN; otherwise the tag never appears. |
| `__TAG_F__` | Luggage-tag code f | Required | Short code for the unattributable-login tag (2–3 uppercase letters); red `#eb1000` in light mode. |
| `__PUBLICIP__` | Host's own public IP | Required | The host's own public IP (a single address); the panel/SSH sometimes log a login from the host itself via its public IP, that is not a stranger |
| `__EGRESS1__` | Assistant egress network 1 | Optional | Network (CIDR) the assistant tools connect from; if there are several, fill them in order, `__EGRESS2__` the same way. Leave both if no assistant tools connect to this host |
| `__EGRESS2__` | Assistant egress network 2 | Optional | Same as above |
| `__LANNET__` | Your LAN network | Optional | Your LAN network (CIDR), the never-ban safety floor. Leave it if this host has no LAN |
| `__LANPREFIX__` | LAN IP prefix | Optional | Your LAN IP prefix (e.g. `10.20.`); the generator uses it to recognise LAN IPs and skip geolocation. Leave it if this host has no LAN |
| `__MESH1__` | Mesh network 1 | Optional | Mesh network 1 (CIDR). Leave it if you do not use mesh networking |
| `__MESH2__` | Mesh network 2 | Optional | Mesh network 2 (CIDR). Leave it if you do not use mesh networking |
| `__AGENTIP1__` | Agent A's mesh IP | Optional | Mesh IP of the Agent A node; maps SSH logins from it to the "agent_a" key label. Leave it if there is no such node |
| `__AGENTIP2__` | Agent B's mesh IP | Optional | Mesh IP of the Agent B node; maps SSH logins from it to the "agent_b" key label. Leave it if there is no such node |

#### Host-security push script for other machines

**push-host-data.py.template** (place on `host2`)

| Placeholder | What it is | Required? | What to fill in |
|---|---|---|---|
| `__PUSHKEY__` | SSH key for pushing host data | Required | Private key on host 2 that can scp to the dashboard host (host 1); put the matching public key in host 1's receiving account |
| `__SSHPORT__` | SSH port | Required | SSH port of the dashboard host (host 1) |
| `__PUSHDEST__` | Push destination | Required | Where host 2 pushes its data: `user@host1-host:filename` (scp destination on host 1, in the receiving account's home directory) |
| `__RECEIVER__` | Receiving account username on host 1 | Optional | Same as in the generator above; leave it if you monitor only one host |
| `__LANNET__` | Your LAN network | Optional | Same as in the generator above; leave it if host 2 has no LAN |
| `__LANPREFIX__` | LAN IP prefix | Optional | Same as in the generator above |
| `__MESH1__` | Mesh network 1 | Optional | Leave it if you do not use mesh networking |
| `__MESH2__` | Mesh network 2 | Optional | Leave it if you do not use mesh networking |
| `__AGENTIP1__` | Agent A's mesh IP | Optional | Leave it if there is no such node |
| `__AGENTIP2__` | Agent B's mesh IP | Optional | Leave it if there is no such node |

#### Scheduled dashboard-data refresh script

**refresh-security-data.py.template** (deploy this file on the host that shows the dashboard, `host1`)

| Placeholder | What it is | Required? | What to fill in |
|---|---|---|---|
| `__BOARDDIR__` | Dashboard directory | Required | Same as in the generator above |
| `__GENPATH__` | Generator path | Required | Actual path of `dashboard-init.py` on the new host, e.g. `/root/dashboard-init.py` |
| `__REFRESHPATH__` | This script's own path | Required | Actual path of `refresh-security-data.py` on the new host |

#### Scheduled tasks

**dashboard.cron.template** (deploy this file on the host that shows the dashboard, `host1`)

| Placeholder | What it is | Required? | What to fill in |
|---|---|---|---|
| `__LOCALDIR__` | Generator directory | Required | Directory holding `dashboard-init.py` on the new host, e.g. `/root` |
| `__REFRESHPATH__` | 30-minute refresh script path | Required | Same as above |
| `__REFRESHLOG__` | 30-minute refresh log | Required | Any writable path |
| `__DAILYLOG__` | 07:00 full-run log | Required | Any writable path |

#### Dashboard settings file

**nginx-dashboard.conf.template** (deploy this file on the host that shows the dashboard, `host1`)

| Placeholder | What it is | Required? | What to fill in |
|---|---|---|---|
| `__BLOCKLIST__` | nginx blocklist, as nginx sees it | Required | The blocklist.conf path (the same placeholder is used in the generator above — fill it once) |
| `__DOMAIN__` | Dashboard domain | Required | The new host's dashboard domain, e.g. `example.com` |
| `__SITEROOT__` | Root directory of the site hosting the dashboard | Required | The new host's site root (the dashboard is a subdirectory of it) |

#### Network whitelist

**.dashboard-rules.json.template** (deploy this file on the host that shows the dashboard, `host1`)

| Placeholder | What it is | Required? | What to fill in |
|---|---|---|---|
| `__LANNET__` | Your LAN network | Optional | Same value as in the generator. If this host has no LAN, delete this entry from the JSON list — do not leave the placeholder in the JSON (it fails validation and the board goes unknown) |
| `__EGRESS1__` | Assistant egress network 1 | Optional | Same value as in the generator. If no assistant tools connect to this host, delete both entries from the JSON list — do not leave the placeholder in the JSON (it fails validation and the board goes unknown) |
| `__EGRESS2__` | Assistant egress network 2 | Optional | Same as above (delete both entries if no assistant tools connect to this host) |
| `__MESH1__` | Mesh network 1 | Optional | If you do not use mesh networking, delete this entry from the JSON list — do not leave the placeholder in the JSON (it fails validation and the board goes unknown) |
| `__MESH2__` | Mesh network 2 | Optional | Same value as in the generator. If you do not use a second mesh network, delete this entry from the JSON list — do not leave the placeholder in the JSON (it fails validation and the board goes unknown) |

#### Optional and repeatable items

Some features are optional. If you do not have one, comment out the lines listed for it — the program still runs without them. (In the JSON rules file there are no comments, so delete the entry from its list instead; see the network whitelist in Section 3.)

- **Assistants.** The template ships with two assistant slots (`__AGENTIP1__`, `__AGENTIP2__`). You may have none, one, two, or more. If you have none, comment out the two `if ip == "__AGENTIP1__": return "agent_a"` / `if ip == "__AGENTIP2__": return "agent_b"` branches in `_key_src_class` in both scripts (each branch is an `if` line plus its `return` line), and remove the two assistant entries from `_HOST_KNOWN_IPS` in `push-host-data.py`. To add a third assistant, give it a mesh IP placeholder, add it to `_HOST_KNOWN_IPS` in `push-host-data.py`, add an `if ip == ...: return "agent_c"` branch in `_key_src_class` in both scripts, add an `agent_c` branch in `_resolve_key_letters` in both scripts (alongside the `agent_a` / `agent_b` branches), and give it a tag (see below).
- **Egress networks.** `__EGRESS1__` and `__EGRESS2__` are a list in the generator (`_HOST_KNOWN_NETS`) and a list in the rules file (`exclude_nets`). Add more entries to both lists for more networks. If you have no assistant tools, leave the Python placeholders as-is and delete the rules-file entries. (Note: `push-host-data.py` has a same-named `_HOST_KNOWN_NETS`, but there it means the LAN network, not egress — do not confuse the two.)
- **Mesh networks.** Mesh 1 is a single network (`__MESH1__`); Mesh 2 is already a list (`_HOST_MESH2_NETS`), so it takes several segments. A third mesh needs a new network constant, a branch in the display-resolution elif chain in both scripts, and a `"Mesh 3"` label alongside the hardcoded `"Mesh 1"` / `"Mesh 2"`.
- **Hosts.** The board shows Host 1 and Host 2. A single host works too — comment out three things: in the generator, the `_host2_data = _read_host2()` line and the `if _host2_data is not None: hosts["host2"] = _host2_data` block under it; in `_compute_grades`, the `"host2": _grade_host("host2", hosts.get("host2"), now),` line; and in `index.html.template`, the `(window.__SAMPLE__ ? '' : hostSection('host2', hosts.host2, ...));` line, removing the trailing `+` from the line above it. (Commenting out only the `_read_host2` call is not enough: the grades still contain a host2 entry, and the board would permanently show a missing Host 2 at grade C.) A third host needs code changes: a `_read_host3()`-style reader, a `hosts["host3"] = _read_host3()` call in the main flow, a `host3` entry in `_compute_grades`, a `hostSection('host3', ...)` call in `index.html.template`, and a host3 branch in `_grade_host_impl` (the host2 branch there says "check whether the push is working"; extend the condition to `key in ("host2", "host3")`).
- **Luggage tags.** Six slots (`__TAG_A__`–`__TAG_F__`); the middle four are optional. A seventh tag needs a new placeholder, two `--tag-...-bg`/`-ink` variable pairs (one for light mode, one for dark mode), a `.who.c-...` class, a `WHO_CLS` entry in `index.html.template`, a branch in `_resolve_key_letters`, and a source branch in `_key_src_class` if the new tag belongs to a new source.
- **Sites.** No limit: the board shows every site in the nginx logs; add domains to `SITE_DOTS`/`SITE_LABELS` in `index.html.template` to colour and name them.
- **LAN.** Only if you log in from a LAN. The LAN placeholders (`__LANNET__`, `__LANPREFIX__`) and the LAN tag (`__TAG_E__`) are for deployers whose own SSH logins come from a local network. If you log in from elsewhere (directly over the internet, or only via mesh), leave them blank: the LAN tag simply never appears, and the never-ban floor still covers the private ranges in the rules file. Decide by how you actually log in.

### index.html.template

Apart from the luggage-tag codes and the footer owner name (see the placeholder table), the only placeholder in this file is `__SAMPLE__` (demo data). It needs no change: the demo uses `example.com` sample data and random private IPs, and contains no real addresses.

### Hardcoded paths (not placeholders)

These paths are written directly in the templates, not as placeholders. Change them in the file only if your host differs:

- SSH log: both scripts read `/var/log/secure` (RHEL family). On Debian/Ubuntu, change it to `/var/log/auth.log` in both scripts.
- Panel login database: the generator reads `/www/server/panel/data/db/log.db` (Baota). Without Baota, the code tolerates it being missing and the panel-login panel will be empty.
- nginx binary: the generator calls `/www/server/nginx/sbin/nginx`. Change `_NGINX_BIN` if nginx lives elsewhere.

The mail server port does not need to change; the template already uses port 465. If you switch to a different mail provider, change `SMTP_SERVER` / `SMTP_PORT` / `IMAP_SERVER` / `IMAP_SENT_FOLDER` in the template.

### What to change in index.html.template

The sites and host names in the template are examples. Change them to your own when deploying:

- `SITE_DOTS` (site colour map): replace `example.com`, `shop.example.com`, `api.example.com`, `blog.example.com`, `docs.example.com`, `support.example.com` with the domains of the sites you monitor; keep the colours or change them.
- `SITE_LABELS` (site short-name map): replace `api.example.com` and `docs.example.com` with your own sites' domains and short names. Both tables also contain `blog-cms` and `story-cms` entries; delete them if you do not run such sites.
- Host names: the template shows the hosts as `Host 1` and `Host 2` (`var name` in `hostSection`). Change them to your real host names; do not put anything but the name there (no IPs).
- Luggage tags: each login source gets a coloured luggage tag with a short code (`__TAG_A__` to `__TAG_F__`). The six slots are generic: `__TAG_A__` is the owner and `__TAG_F__` is for logins that cannot be attributed; the middle four are for whatever other sources log in (other people, an automated account, the LAN). If you do not have one of those sources, its tag simply never appears, so you can leave its placeholder or set any code. The palette is Apple plastic (iOS candy): light mode yellow `#ffcc00`, blue `#0071eb`, pink `#eb002f`, mint `#00c7be`, green `#34c759`, red `#eb1000`; dark mode the same hues at low saturation. Change the codes in the placeholder table; change the colours in the `--tag-*-bg` variables if you want a different palette.
- Demo data needs no change: the demo (`__SAMPLE__`) uses `example.com` sample data and random private IPs, and contains no real addresses.

### Monitoring multiple sites

The board shows every site that appears in the nginx access logs it reads (see `__LOGDIR__`). There is no site list to configure in the generator. To give a site a colour and a short name on the board, add its domain to `SITE_DOTS` / `SITE_LABELS` in `index.html.template`. The generator also uses `example.com` and `blog.example.com` as example domains in its classification rules (main-site cgi-bin paths, blog category/tag feeds); replace them with your own domains where those rules apply to your sites.

4. New host prerequisites

- Python 3 (3.6+ works; the code is written for 3.6 and runs on newer versions too).
- nginx (or any web server that can serve static files) + a dashboard domain.
- nginx access logs: one file per site, named `<site>.log` (the site name is the filename minus `.log`), placed in `__LOGDIR__`. The log format must be nginx combined (the fields `_LOG_RE` needs: IP, time, method, path, status, size, UA). If the new host's log format differs, update `_LOG_RE` in the generator.
- SSH logs (needed for the host security panel): the scripts read `/var/log/secure` (see "Hardcoded paths" below).
- fail2ban (optional): without it the fail2ban stats in the host panel are 0; nothing else is affected.
- The generator and refresh script must run as a user that can read the logs and write to the dashboard directory and the blocklist (on the old host, root runs them via cron).

5. Deployment steps (in order)

Follow these steps top to bottom on a fresh host.

1. Install Python 3 and nginx on the new host; set up the vhost and log format per Section 4.
2. Copy the templates from this directory to the new host, fill in the placeholders from Section 3, and drop the `.template` suffix:
   - `dashboard-init.py.template` → `__LOCALDIR__` as `dashboard-init.py` (e.g. `/root/dashboard-init.py`)
   - `refresh-security-data.py.template` → `__REFRESHPATH__`
   - The two lines in `dashboard.cron.template` → root's crontab (`crontab -e`)
   - The two blocks in `nginx-dashboard.conf.template` → the http block of `nginx.conf` and the site configuration
3. Copy the dashboard page template `index.html.template` from this directory, change the sites and host names as described in the index.html.template section below, drop the `.template` suffix and place it in `__BOARDDIR__` as `index.html`; then copy the 6 images from this directory's `assets/` (`fish-sprite.webp`, `fish-zero.webp`, `ie-redx.png`, `medal-gold.png`, `medal-silver.png`, `medal-bronze.png`) to the same directory. Do not copy `s-<key>.json`; the new host generates it itself.
4. Set up the rules file. Copy `.dashboard-rules.json.template` from this directory, fill in its placeholders (`__LANNET__`, `__EGRESS1__`, `__EGRESS2__`, `__MESH1__`, `__MESH2__`), drop the `.template` suffix and place it at `__RULESFILE__` as `.dashboard-rules.json`. If you do not have a network, delete its entry from the list instead of leaving the placeholder (see the network whitelist in Section 3). Note: if this file is missing or corrupt, the generator writes an unknown dashboard (the no-fallback rule settled on 2026-11-26), but banning keeps running. So confirm the rules file is in place before verifying.
5. State files: there is nothing to copy — the generator rebuilds them (see Section 8).
6. Include the blocklist in nginx: copy the `include __BLOCKLIST__;` line from the first block of the template into the `http { }` block of `nginx.conf`, removing the leading `#` (the line is commented out in the template), then `nginx -t` and reload once it passes.
7. Manually run one full run to verify: `cd __LOCALDIR__ && python3 dashboard-init.py`. Confirm a new `s-<key>.json` is generated in `__BOARDDIR__`, the dashboard opens with data using the new key's link, and the daily report email arrives.
8. Manually run the 30-minute refresh once to verify: `__REFRESHPATH__`. Confirm `generated_at` changes.
9. Connect the cross-host wiring (Section 9), if you have a second host.
10. Watch one full statistics window (07:00 → 22:00), confirm the grades, bans, and host panels are all normal, then switch DNS.

6. Post-deployment checklist

- [ ] The dashboard opens with the new key's link, with grades, attack counts, attackers, and incidents all showing data.
- [ ] `generated_at` in `s-<key>.json` is changing (the 30-minute refresh is working).
- [ ] The 07:00 daily report email arrives and its link opens.
- [ ] The IP ban list matches nginx `blocklist.conf`.
- [ ] The host panel has data; stranger-login prompts from the first day or two stop after each is confirmed.
- [ ] The rules file is in place (the dashboard is not the unknown page).

### Migration from an old host

7. Migration steps (from an old host)

Moving the dashboard from an old host to a new one. Follow Section 5, with these differences:

1. Prerequisites and templates: same as Section 5, steps 1–3.
2. Rules file: copy the old host's `.dashboard-rules.json` to `__RULESFILE__` (do not use the `.dashboard-rules.json.template` in this directory).
3. State files: copy the three files marked "Copy" in Section 8 from the old host (instead of letting the generator rebuild them).
4. Mail password: copy `SENDER_PASSWORD` unchanged from the old host's `dashboard-init.py` into `__MAILPASS__`; do not reset it, do not leak it.
5. nginx, verification runs, cross-host wiring: same as Section 5, steps 6–9.
6. Watch one full statistics window (07:00 → 22:00), confirm the grades, bans, and host panels are all normal, then switch DNS and stop the old host. Do not stop the old host too early.

8. State files: which to copy, which to rebuild

| File | Action | Why |
|---|---|---|
| `.autoban-state.json` | Copy | Ban records; without it, ban history is lost |
| `.autoban-7d.json` | Copy | 7-day cumulative counts; without it, counts reset to zero and repeat attackers must accumulate to 100 again before being banned |
| `.dashboard-resolutions.json` | Copy | Resolved-incident registry; without it, resolved incidents reappear as "needs attention" |
| `.hostsec-state.json` | Do not copy; rebuild | Baseline of the machine's own SSH state; the new machine has different SSH host keys/fingerprints, so copying would cause false alarms |
| `.hostsec-ip-baseline.json` | Do not copy; rebuild | Same as above |
| `usually-key.json` | Do not copy; rebuild | Baseline of usual key locations; rebuilds naturally after a few runs on the new host (the old host does not have this file yet) |
| `.dashboard-init.lock` | Do not copy | Lock file; the new host creates it itself |
| `s-<key>.json` | Do not copy | Only one is kept at a time and deleted on rotation; the new host generates it itself |

While the host baselines rebuild, stranger-login prompts may appear for the first day or two; confirm each one and they will stop.

9. Two hosts: how host 2 pushes its data to host 1

The dashboard runs on host 1, but it can also show a second host (host 2). The design supports exactly two hosts; a third host needs code changes. The two hosts run **different scripts**: host 1 runs `dashboard-init.py` (the generator), host 2 runs `push-host-data.py` (a smaller script that only collects host 2's own host-security data and pushes it to host 1).

**How the push works.** On host 2, root's crontab runs the push script once a day at 06:30:

```
30 6 * * * /usr/bin/python3 /root/push-host-data.py --push-host >> /root/host-push.log 2>&1
```

`--push-host` only collects host 2's own host-security data (SSH logins, panel logins, key changes) and scp's it to host 1 through the receiving account's SSH channel, into `__HOST2FILE__` (e.g. `/home/<receiver>/host-host2.json`) in the receiving account's home directory. It sends no email. Host 1 reads that file when it generates the board at 07:00 and merges host 2's row into the host panel. The push log is `/root/host-push.log` on host 2. The same `--push-host` also runs every 30 minutes (06:30–22:00) as part of the refresh script (Section 5, step 2), so host 2's data stays fresh through the day.

**Setting it up on a new deployment.** On host 2, copy the `push-host-data.py.template`, fill in the placeholders (the network placeholders and the push placeholders `__PUSHKEY__`, `__SSHPORT__`, `__PUSHDEST__`), and add the 06:30 cron line above. On host 1, fill in `__HOST2FILE__` with the path of the pushed file. If you only monitor one host, skip the push entirely and comment out the host-2 lines listed under Hosts in 'Optional and repeatable items' (Section 3); the host panel will then show only the local host.

- **host 2 → dashboard host (30-minute refresh trigger)**: host 2 remotely triggers host 1's refresh every 30 minutes. On the new host, just run the 30-minute refresh from a local cron (Section 5, step 2); no need for the host 2 remote trigger.

10. Post-migration checklist

- [ ] The dashboard opens with the new key's link, with grades, attack counts, attackers, and incidents all showing data.
- [ ] `generated_at` in `s-<key>.json` is changing (the 30-minute refresh is working).
- [ ] The 07:00 daily report email arrives and its link opens.
- [ ] The IP ban list matches nginx `blocklist.conf`.
- [ ] The host panel has data; stranger-login prompts from the first day or two stop after each is confirmed.
- [ ] The rules file is in place (the dashboard is not the unknown page).

11. Notes

- The key rotates daily at 07:00; links with the old key stop working after rotation (they show demo data) — that is normal; the link in each day's report email is new.
- Only one `s-<key>.json` is kept at a time; the old one is deleted on rotation. Do not delete or copy it manually.
- Keep nginx 444 as-is; do not change it to 403 (settled 2026-11-26). 444 probes still count as incidents, with the verdict "not breached".
- If the rules file is lost or corrupt, the dashboard shows unknown, but banning keeps running (only the 7-day count update stops), and host grades are unaffected.
- Templates are snapshots: after `dashboard-init.py` changes, regenerate the template (or copy the new version and change its path constants); do not apply an old template to a new generator.
