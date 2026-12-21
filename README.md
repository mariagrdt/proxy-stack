# Proxy Stack: censorship-resistant messaging proxies on a Linux VPS

Self-hosted proxies that give my family (5 users) reliable access to **Signal** and **Telegram**, and soon the open web, from a country that blocks them. The first version ran in production for more than 6 months. I am rebuilding it as a reproducible, infrastructure-as-code stack, designed so that a blank server becomes the full stack with one command.

**Tech:** Ansible · Ansible Vault · Docker Compose · Nginx (`stream`, SNI routing) · Let's Encrypt · GitHub Actions · gitleaks · Trivy · Renovate · UFW · fail2ban · Ubuntu (OVH VPS)

## Status

| Part | State |
|---|---|
| Server built by **Ansible**, split into roles (`docker`, `firewall`, `fail2ban`, `stack`) | ✅ Running on the VPS; full rebuild on a blank server still to be tested |
| **Nginx** single entry point, SNI routing on port 443 | ✅ Running |
| **Own Nginx image**: official image minus unused modules, with the latest Alpine patches | ✅ Built and scanned in the pipeline, rebuilt on every deploy |
| **Signal** TLS Proxy | ✅ Running, tested from a phone |
| **Telegram** MTProxy (fake-TLS) | ✅ Running, tested from a phone |
| **Own MTProxy image**: mtg built from source with updated Go modules | 🚧 Dockerfile written, being validated in the pipeline |
| Secrets in **Ansible Vault** | ✅ No secret or private domain in the repository |
| **CI/CD** (GitHub Actions): validate, then deploy | ✅ Validates every pull request; deploys on every push to `main` |
| **Vulnerability scanning** (Trivy): blocks fixable HIGH/CRITICAL, documented exceptions | ✅ Running on every pull request, every push and every night |
| **Renovate**: weekly, grouped update PRs for images and GitHub Actions; low-risk updates automerged when the CI is green (replaced Dependabot) | ✅ Configured |
| **Xray** (VLESS-REALITY) | 🚧 Next |
| v1 (hand-built server) | Archived as an OVH snapshot after 6+ months in production |

---

## Where I started (v1)

I set up each service on its own, following its documentation, as I needed it:

| Service | How it was installed |
|---|---|
| Signal TLS Proxy | Docker Compose (official repository), with its own Nginx and Let's Encrypt |
| Xray (VLESS-REALITY) | systemd service, installed with the official script |
| Telegram MTProxy | Docker container, on a separate port |

```
                    VPS (configured by hand)
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
    Port 443             Port 443             Port 8888
  (one OR the other)  (one OR the other)       (always)
        │                    │                    │
        ▼                    ▼                    ▼
   Signal Proxy         Xray REALITY       Telegram MTProxy
     (Docker)            (systemd)            (Docker)
```

It worked, and it was secured (key-only SSH on a custom port, TLS with Let's Encrypt). But it had real limits:

- **Signal and Xray both needed port 443**, so only one of them could run at a time.
- **Three installation methods** (Docker Compose, systemd, a lone container) to maintain and remember.
- **Nothing was reproducible.** The configuration only existed on the server. To rebuild, I had to take a snapshot and list by hand what was running.

## Architecture (v2)

The new VPS started empty. Everything on it is described in this repository.

```
                                         Phones
                                            │
                                        Port 443
                                            │
                                            ▼
                                          Nginx
                           (routes by domain, never decrypts)
                                            │
           ┌─────────────────────┬──────────┴──────────┬─────────────────────┐
           │                     │                     │                     │
     Signal domain       Camouflage domain      Unknown domain            Port 80
                                                                      (Let's Encrypt)
           │                     │                     │                     │
           ▼                     ▼                     ▼                     ▼
    nginx-terminate           MTProxy            Xray REALITY             certbot
  (removes outer TLS)       (fake-TLS)             (planned)         (renews the cert)
           │                     │                     │
           ▼                     │                     │
      nginx-relay                │                     │
  (Signal hosts only)            │                     │
           │                     │                     │
           ▼                     ▼                     ▼
    Signal servers       Telegram servers          Open web
```

- **Only Nginx is reachable from the Internet.** Everything else stays on the internal Docker network.
- **Until Xray is deployed**, unknown domains go to the Signal proxy.
- **Port 443** carries the proxy traffic. Nginx sorts it by SNI and passes it on still encrypted.
- **Port 80** is used **only** by Let's Encrypt to renew the Signal certificate. Any other request gets a 404: there is no website to redirect to HTTPS.

| Layer | Tool |
|---|---|
| Server configuration | **Ansible** |
| Secrets | **Ansible Vault** (encrypted) → `.env` on the server |
| Services | **Docker Compose**, one file for the whole stack |
| Entry point | **Nginx** (`stream`), SNI routing with TLS passthrough |
| Deployment | **GitHub Actions**: secret scan, vulnerability scan, config checks, deploy over SSH, post-deploy check |

### How the traffic is routed

The first message of every TLS connection contains, in clear text, the name of the server the client wants to reach: the **SNI**. Nginx reads only that name (`ssl_preread`) and forwards the still-encrypted connection to the right container.

| Service | SNI sent by the client | Destination |
|---|---|---|
| Signal | my own subdomain | `nginx-terminate` |
| Telegram MTProxy | the camouflage domain encoded in the fake-TLS secret | MTProxy container |
| Xray REALITY | its own camouflage domain, **not** mine | default route |

Xray is the **default** route on purpose: when REALITY receives a connection that is not a real client, it forwards it to the real camouflage website. A scanner probing the server sees an ordinary site.

### Why Signal goes through two Nginx containers

A Signal connection is wrapped in **two TLS layers**. The outer layer goes to my domain and hides the fact that the user is talking to Signal: that is what defeats SNI-based blocking. The inner layer goes from the phone straight to Signal's servers.

```
Phone ══TLS #1══▶ nginx-terminate ──▶ nginx-relay ══TLS #2 (untouched)══▶ Signal
                  (my certificate)    (reads the inner SNI,
                                       allows only Signal hosts)
```

The server removes the outer layer only. It can never read messages.

---

## Design decisions

- **`stream`, not `http`, on port 443.** These are encrypted tunnels, not web requests. Nginx must not decrypt them: REALITY and Signal need the original TLS handshake.
- **No WAF, on purpose.** A WAF inspects HTTP requests, and there is no HTTP to inspect here. I used ModSecurity in a previous web project, where it made sense.
- **One entry point.** Only Nginx publishes ports. Docker bypasses UFW for published ports, so a single published service keeps the firewall meaningful.
- **No secret and no private domain in the repository.** The camouflage domain must stay private: knowing it would reveal which connections are Telegram. Secrets and domains live in an Ansible Vault file (AES-256). The compose file and the Nginx config only contain `${VARIABLES}`; the Nginx config is a template that the official image fills at startup (`envsubst`).
- **Images pinned as `tag@digest`** (e.g. `nginx:stable-alpine@sha256:…`). Docker only uses the digest, so a moved tag can never silently change what runs, and what runs is exactly what Trivy scanned. The tag is for humans, and it tells Renovate which line of releases to follow. The trade-off: pinned images stop receiving patches on their own, so Renovate proposes each update as a pull request (see below).
- **Remove what is not used, instead of ignoring its vulnerabilities.** The official Nginx image ships 5 optional modules (XSLT, njs, image-filter, GeoIP, ACME) and the libraries they need. My config loads none of them. [`images/nginx/Dockerfile`](images/nginx/Dockerfile) starts from the official image (pinned by digest) and removes them with `apk del`, which also drops their libraries (libxml2, libxslt, gd, libpng…). It then runs `apk upgrade` to apply Alpine patches without waiting for the official image to be rebuilt. The trade-off: two builds on different days can contain different package versions, so the build is less reproducible. Every build is scanned by Trivy before it can be deployed.
- **Rebuild what upstream does not patch.** The latest mtg release (MTProxy) embeds outdated Go modules (`golang.org/x/net`, `golang.org/x/crypto`) that have known vulnerabilities; fixed versions exist, but no release uses them yet. Instead of only adding exceptions, [`images/mtproxy/Dockerfile`](images/mtproxy/Dockerfile) clones mtg at a pinned tag, bumps the module to a fixed version and compiles a static binary into a minimal `distroless` image that runs as non-root. The trade-offs: I now own this build, and module versions are pinned by hand (Renovate does not read versions inside a `RUN` line). Pinning is deliberate: an earlier version used `@latest` for one module, and the build broke a few days later when a new release required a newer version of the other one.
- **No Nginx logs** (`access_log off`, and `error_log /dev/null` on port 443). The users rely on this service for their privacy; without logs, debugging port 443 means turning them back on temporarily.
- **Right-sized.** One VPS doesn't need Kubernetes or Terraform. I use Terraform and Ansible on AWS in another project; here the value is in Ansible and Compose.

## Operations

### Two paths to the server

| I change… | Tool | Triggered by | What happens |
|---|---|---|---|
| The **server** or a **secret** | **Ansible** | Me, after a dry run (`--check --diff`) | The server is brought to the state described in the playbook |
| The **stack's code** (compose file, Nginx template, a new service) | **GitHub Actions** | `git push` to `main` | Checks run first, then the server updates and restarts Nginx (details below) |
| Nothing: the server is **brand new** | **Ansible** | Me | One command builds the whole stack |

The pipeline never touches secrets: it uses the `.env` that Ansible wrote. Code changes are deployed automatically; infrastructure changes stay human-triggered, because a mistake there (firewall, SSH) could lock me out of the server. In a team, I would run them through a pipeline too, with review and approval.

### The pipeline

On every push to `main`, the `deploy` job only starts if `validate` is green. Pull requests and the nightly scheduled run go through `validate` only: `deploy` requires a `push` event, so nothing reaches the server until a human merges into `main`.

| Job | Step | What it catches |
|---|---|---|
| `validate` | **gitleaks** on the full history | A secret committed by mistake |
| `validate` | `docker compose config` with fake values | An invalid compose file |
| `validate` | **Trivy config** on the repository | Misconfigurations in the Dockerfiles |
| `validate` | **Trivy image** on every image of the stack (deduplicated), including the Nginx and MTProxy images built from my Dockerfiles | Known HIGH/CRITICAL vulnerabilities that have a fix, minus documented exceptions |
| `validate` | Render the Nginx template with the real compose settings, then `nginx -t` | A broken config, or a template that is not rendered |
| `validate` | **ansible-lint** (not blocking yet) | Mistakes and bad practices in the playbook |
| `deploy` | Over SSH: `git pull --ff-only`, `docker compose up -d --build` (rebuilds the Nginx and MTProxy images), restart Nginx | Stops if the server copy has diverged from GitHub |
| `deploy` | TLS check of Signal and MTProxy through the SNI routing | A service that no longer answers after the deployment |

Nginx is restarted on every deployment because `docker compose up -d` does not detect changes inside mounted files, and the template is only rendered at startup. It costs a few seconds of downtime, which is acceptable for 5 users. There is no automatic rollback: a failed check alerts me, and I revert with a `git revert`, which goes through the same pipeline.

### Vulnerability management

- **Two complementary scanners.** gitleaks covers the code and the full Git history: a secret deleted in a later commit is still found. Trivy covers the images: OS packages and the dependencies of the applications inside.
- **Blocking policy.** The pipeline fails only on HIGH and CRITICAL vulnerabilities that have a fix (`--ignore-unfixed`). Blocking on everything would keep it red and push people to bypass it.
- **First scan.** It blocked the pipeline: 1 critical and 9 high vulnerabilities in Nginx, because the pinned digest had become outdated. Bumping the digest fixed 7 of them, including the critical one.
- **Mine or upstream?** When an image fails, I pull its tag and compare digests. A newer digest means the fix is on my side: I bump it. The same digest means the fix depends on the maintainer.
- **I verify before trusting the scanner.** For Certbot, `pip list` showed that the Python environment Certbot actually uses was already patched: the flagged versions came from elsewhere in the image.
- **Documented exceptions.** What I cannot fix goes to [`.trivyignore`](.trivyignore), each entry with a justification and an expiry date, so the pipeline forces a review. Example: the MTProxy binary embeds outdated Go modules and no newer release exists yet; I now rebuild it from source to remove these exceptions (see Design decisions).
- **Check exceptions without the ignore file.** Trivy reads `.trivyignore` from the current directory automatically, so to see whether an exception is still needed, I scan from another directory (or with `--ignorefile ""`). After a Certbot update, this showed that 6 of its 8 exceptions could be deleted.
- **Nightly scan.** New CVEs are published every day, so a scheduled run rescans images that were clean when deployed. It proved its value: with no commit on my side, a nightly run failed on 6 new HIGH/CRITICAL CVEs in the Nginx binary itself (1.30.6, fixed in 1.30.7). One of them affects the `resolver` directive, which my config uses, so an exception was not acceptable. The fix was a newer digest.

### Automated updates (Renovate)

**Why automate.** Pinning by digest means every patch is a manual change: notice the alert, find the new digest, edit the compose file. With images that are rebuilt often, that does not scale, and a forgotten update leaves a known vulnerability running. The nightly scan tells me *that* something is wrong; Renovate does the repetitive part of fixing it.

**Why Renovate, not Dependabot.** I started with Dependabot. A few days later, the official Nginx image was rebuilt under the same `stable-alpine` tag with a new digest, and Dependabot's logs said `No update needed`: it compares version numbers, so it missed a rebuild under an unchanged tag. That is exactly how OS security patches usually arrive (same Nginx version, image rebuilt with patched Alpine packages). Renovate detected the same change immediately, so I replaced Dependabot with it.

**How.** [`renovate.json`](renovate.json) is deliberately short:

| Setting | Why |
|---|---|
| `config:recommended` | Detects Docker Compose images, the `FROM` line of the Dockerfile and GitHub Actions, and updates digests |
| `helpers:pinGitHubActionDigests` | GitHub Actions are pinned by commit digest, like the images |
| Custom regex manager | Also tracks the images started with `docker run` in the workflow (gitleaks, Trivy), which no built-in manager reads |
| `schedule: before 6am on monday` (Paris time) | One batch of updates a week instead of a trickle of PRs every day |
| `packageRules`: digest, pin and patch updates grouped, `automerge: true` | Low-risk updates are merged by Renovate itself, **only if the CI is green** |
| `packageRules`: minor updates grouped | One PR to review for all minor updates; major updates keep their own PR |
| `dependencyDashboardApproval: false` | PRs are opened directly; the dependency dashboard still lists everything Renovate tracks |

The three Nginx services share one image built from one Dockerfile, so a single PR updates all of them.

```
New image or new digest → Renovate opens a PR (grouped, Monday morning)
  → validate runs on the PR (gitleaks, Trivy, nginx -t); deploy is skipped
  → low risk (digest, pin, patch): Renovate merges it if validate is green
    minor / major: I review and merge
  → push to main → validate + deploy to the VPS
```

**Why automerge some updates.** At first, I merged every PR by hand. With one PR per image and per action, that became a daily chore, and merging several PRs in a row started several deployments at once, which collided on the server. Now:

- **Only low-risk updates are automatic.** A new digest or a patch release rarely changes behaviour, and it often carries security fixes: waiting for me only leaves the vulnerability running longer. Minor and major updates still wait for my review.
- **The CI is the gate.** Renovate merges only when gitleaks, the Trivy scans and `nginx -t` pass; a red check leaves the PR open for me.
- **One deployment at a time.** The deploy job uses a `concurrency` group: a second deployment waits for the first one to finish instead of running in parallel.

The trade-off: an automerged update reaches production without a human looking at it. I accept it because the update has passed the same checks as my own changes, and because what is automerged is limited to the smallest kind of change.

**A new digest is not always a fix.** The rebuilt Nginx image still shipped a vulnerable `libxml2`: the fix existed in Alpine, but the official image had not been rebuilt with it. I first added short-lived, documented exceptions (libxml2 is only used by modules my config does not load). When libxml2 blocked the pipeline for the third time in a week, I treated the cause instead of the symptom: my own Nginx image no longer contains libxml2 at all, and these exceptions are gone.

### What the playbook does

[`ansible/playbook.yml`](ansible/playbook.yml) only lists the roles, in order: the firewall comes before anything that opens a port, and the stack comes last because it needs Docker.

| Role | Step | Detail |
|---|---|---|
| `docker` | Packages | Docker and the Compose plugin; the admin user joins the `docker` group |
| `firewall` | Firewall | UFW opens the SSH port, 80 and 443, **then** is enabled (deny by default) |
| `fail2ban` | fail2ban | Protects SSH, configured for the custom port (otherwise bans would hit port 22); restarted by a handler only when its config changes |
| `stack` | Code | Clones the repository over HTTPS (no key needed on a new server) |
| `stack` | Secrets | Writes `.env` from the vault: mode `0600`, `no_log` so values never appear in the output |
| `stack` | TLS | Downloads Certbot's recommended TLS settings; requests the first Signal certificate **only if none exists** (`creates:`) |
| `stack` | Containers | Starts the stack and removes containers of services deleted from the compose file (`--remove-orphans`) |

[`ansible/ansible.cfg`](ansible/ansible.cfg) sets the inventory and the vault password file, so commands run from `ansible/` need no extra flags:

```bash
cd ansible
ansible-playbook playbook.yml --check --diff   # dry run
ansible-playbook playbook.yml                  # apply
```

The vault password file lives **outside the repository** (`~/.ansible/vault_pass`, mode `0600`) and is never committed. On a new machine, I recreate it once from my password manager. In a pipeline, the same password would come from a CI secret.

### How secrets flow

**Vault** (encrypted, on my machine) → decrypted **in memory** by Ansible, with the password read from a local file outside the repository → **`.env`** on the server (git-ignored) → **Docker Compose** substitutes `${…}` → the **Nginx image** fills its config template at startup.

`.env_example` lists the expected variables with fake values; the pipeline uses it to validate the compose file without any real secret.

## Repository layout

```
.
├── docker-compose.yml          # the whole stack
├── images/                     # my own images, built by Compose and scanned by Trivy
│   ├── nginx/Dockerfile        # official image minus unused modules, plus Alpine patches
│   ├── mtproxy/Dockerfile      # mtg built from source with updated Go modules, distroless, non-root
│   └── certbot/Dockerfile      # official image plus Alpine patches
├── nginx/
│   └── nginx.conf.template     # main entry point (SNI routing), filled at startup
├── signal/                     # Signal TLS Proxy configs (+ upstream MIT license)
├── ansible/
│   ├── ansible.cfg             # inventory + vault password file, run from this folder
│   ├── playbook.yml            # lists the roles, in order
│   ├── roles/                  # docker, firewall, fail2ban, stack
│   └── inventory.ini.example   # vault and real inventory are git-ignored
├── .env_example                # variables expected by the stack, with fake values
├── .trivyignore                # accepted vulnerabilities, each justified with an expiry date
├── renovate.json               # update PRs for images and actions
└── .github/workflows/          # validate + deploy pipeline, nightly scan
```

## Credits

The Signal configuration comes from [signalapp/Signal-TLS-Proxy](https://github.com/signalapp/Signal-TLS-Proxy) (MIT license, kept in [`signal/LICENSE`](signal/LICENSE)).