# ModelWarden — Docker Install Files

Ready-to-use deployment templates for running **[ModelWarden](https://modelwarden.ai)** (`0.4.1`, multi-arch `linux/amd64` + `linux/arm64`) in Docker across **Linux, Docker Compose, Unraid, TrueNAS SCALE / HexOS, Synology, Portainer, Podman, Proxmox VE, and Kubernetes**.

One container runs the ModelWarden safety proxy and its web dashboard for **Claude Code, Codex, OpenCode, Antigravity, Pi, Mistral Vibe, ZCode**, and any OpenAI-, Anthropic-, or Gemini-compatible client. This repository contains **deployment manifests only** (not the proxy source code).

| Resource | Link |
|---|---|
| **Official Multi-Arch Images (`0.4.1` / `latest`, `linux/amd64` + `linux/arm64`)** | [Docker Hub (`modelwarden/modelwarden`)](https://hub.docker.com/r/modelwarden/modelwarden) · `ghcr.io/modelwarden/modelwarden:latest` |
| **Step-by-Step Docker Guide** | [modelwarden.ai/docs/docker](https://modelwarden.ai/docs/docker) ([Deutsch](https://modelwarden.ai/de/dokumentation/docker)) |
| **Account, Free / Pro / Enterprise Licences & Native Binaries** | [modelwarden.ai](https://modelwarden.ai) (Linux `x86_64`/`ARM64`, Windows `x86_64`/`ARM64`, macOS `Universal 2`) |
| **Community Edition (Source & 7 Host Plugins)** | [github.com/modelwarden/modelwarden-ce](https://github.com/modelwarden/modelwarden-ce) |

---

## Included Files

- [`compose.yaml`](compose.yaml) — Hardened Docker Compose stack supporting both **remote HTTPS mode** (`modelwarden`, default) and **local loopback mode** (`modelwarden-local`, `--profile local`), using a private `./license.key` file mounted at `/run/secrets/mw_license`.
- [`.env.example`](.env.example) — Configuration template (`MW_TLS_SAN`, `MW_DASHBOARD_HOSTS`, `MW_PORT`, `PUID`/`PGID`, `MW_IMAGE`).
- [`unraid/modelwarden.xml`](unraid/modelwarden.xml) — Unraid DockerMan template (`/boot/config/plugins/dockerMan/templates-user/my-modelwarden.xml`) preconfigured for `nobody:users` (`PUID=99`, `PGID=100`) and hardened container flags.
- [`kubernetes/modelwarden.yaml`](kubernetes/modelwarden.yaml) — Minimal Kubernetes `Secret`, `PersistentVolumeClaim`, non-root `Deployment` (with `10001:10001` ownership init container and TLS health probes), and `Service`.

---

## What's New in `0.4.1`

- **Multi-arch `linux/amd64` + `linux/arm64` images:** One `modelwarden/modelwarden:0.4.1` / `:latest` manifest supports x86-64 servers/NAS alongside 64-bit ARM servers, Raspberry Pi 64-bit, and Apple Silicon Docker Desktop (`debian:bookworm-slim`, zero OpenSSL/RSA in `mw-proxy`, `X25519MLKEM768` post-quantum TLS).
- **Multi-proxy peer failover, load balancing & one-click pairing:** Pair local and remote ModelWarden proxies with one-time `mwpair_...` pairing codes, pinned TLS fingerprints, priority failover or active-active load balancing, and optional bidirectional config/session sync (`Routing → Routing settings`).
- **7-harness `Stop` hook turn coordination & opt-in Proof-of-Work receipts:** Fail-open `Stop` hooks across Claude Code, Codex, OpenCode, Antigravity, Pi, Mistral Vibe, and ZCode coordinate turn-end file-lease release, Completion Guard verification, and opt-in `ProofOfWorkReceipt` summaries (`completion_guard.emit_proxy_turn_receipts`).
- **MCP tool-schema pinning & rug-pull drift guard:** Pin SHA-256 digests of stdio and remote HTTP/SSE MCP tool definitions (`mw-proxy mcp pins`), detect mid-session `tools[]` schema drift with redacted audit events, and pass through remote MCP `401`/`403` `WWW-Authenticate` OAuth challenges.
- **Prompt-cache prefix-break attribution & deterministic `tools[]` stabilizer:** Diagnose cache misses by digest-only root cause (`PrefixBreakCause`) on `/admin/usage` without storing raw prompts, and stabilize `tools[]` declaration order with `prompt_caching.stabilize_tool_order`.
- **Shell AST per-part breakdown & agent-instruction persistence guard:** Inspect bounded per-command AST parts and hazard annotations in approvals, audit events, and CLI/debug views, plus fail-closed protection against unauthorized writes to `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, and `.github/copilot-instructions.md` (`agent_instruction_write`).

---

## Licence & Modes

Every container requires a ModelWarden licence token. Create a **Free** account at [modelwarden.ai](https://modelwarden.ai) (no credit card required):

| | Local (`MW_MODE=local`) | Remote (default) |
|---|---|---|
| **Who can connect** | Programs on the same computer (`http://127.0.0.1:3758`) | Other machines over HTTPS (`https://<server>:3758`) |
| **Licence required** | **Free** is enough (1 concurrent slot, local interactive approvals) | **Professional** or **Enterprise** |
| **Remote Wrapper (`wss://`)** | Loopback `mw-wrapper` only | **Professional:** 1 personal remote `wss://` peer · **Enterprise:** unlimited multi-peer fleet (`wrapper_runtime.peers`) |
| **Networking** | `--network host` | Bridge port (`-p 3758:3758`), macvlan/ipvlan, or reverse proxy |

---

## Quick Start (Docker Compose)

1. Save your licence key to a private file (`0600`) so it stays out of shell history and `docker inspect`:

```bash
umask 077
read -rsp 'ModelWarden licence key: ' key && printf '%s' "$key" > ./license.key && unset key && printf '\n'
chmod 600 ./license.key
```

2. Copy `.env.example` to `.env` and fill in `MW_TLS_SAN` (for remote mode) plus your `PUID`/`PGID` (run `id -u` and `id -g` as a normal non-root user so the container can read your `0600` `./license.key`):

```bash
cp .env.example .env
chmod 600 .env
```

3. Pull or start the container (`linux/amd64` + `linux/arm64` resolved automatically):

```bash
# Remote mode (Professional / Enterprise — HTTPS on port 3758):
docker compose up -d

# Or local mode (Free licence — http://127.0.0.1:3758 on this machine only):
docker compose --profile local up -d modelwarden-local

# Optional pinned pull from Docker Hub or GHCR:
docker pull modelwarden/modelwarden:0.4.1
docker pull ghcr.io/modelwarden/modelwarden:0.4.1
```

4. View your generated dashboard password and client API key:

```bash
docker compose exec modelwarden mw-credentials
# (or: docker compose exec modelwarden-local mw-credentials)
```

---

## Unraid

1. Copy [`unraid/modelwarden.xml`](unraid/modelwarden.xml) to `/boot/config/plugins/dockerMan/templates-user/my-modelwarden.xml`.
2. Open **Docker → Add Container → Template: ModelWarden**.
3. Enter your licence token and server name or IP (`MW_TLS_SAN`), then click **Apply**.
4. Open the container **Console** and run `mw-credentials`, then open the WebUI (`https://<server>:3758/admin/`).

---

## Kubernetes

Edit the licence token and `MW_TLS_SAN` in [`kubernetes/modelwarden.yaml`](kubernetes/modelwarden.yaml), then apply:

```bash
kubectl apply -f kubernetes/modelwarden.yaml
kubectl exec deploy/modelwarden -- mw-credentials
```

---

## Documentation & Support

- Full platform guides (TrueNAS SCALE / HexOS, Synology, Portainer, Podman, Proxmox VE, reverse proxies, backups, and upgrades): **[https://modelwarden.ai/docs/docker](https://modelwarden.ai/docs/docker)**
- Security advisories and private vulnerability reporting: `security@modelwarden.ai`
