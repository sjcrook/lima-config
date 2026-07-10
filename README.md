# Lima Sandbox

Lima runs a full Ubuntu 24.04 VM on macOS via Apple's Virtualization framework (`vmType: vz`). It is the recommended environment for running the full `docker compose` stack locally without Docker Desktop.

## Security Overview

This configuration is designed so that an autonomous agent running inside the VM cannot break out onto the host Mac, reach the host's local network, or introduce malicious dependencies. The controls layer from the hardware boundary inward.

### VM boundary (outermost layer)

The agent runs inside a full hardware-virtualized VM, not a process namespace or container. A kernel exploit would be required to escape — the entire guest kernel is isolated from the host by Apple's Virtualization framework. This is a fundamentally stronger boundary than `docker run` alone.

### No path to the host's Docker daemon or shell

- The host's `/var/run/docker.sock` is never mounted into the VM. The agent can run `docker compose` commands against the VM's own Docker daemon, but has no way to issue commands to Docker on the host Mac.
- `~/.ssh` is intentionally not mounted (the entry is commented out in `lima.yml`). The agent cannot push commits to GitHub or SSH to any external host using the operator's credentials.

### Network isolation (iptables)

Outbound traffic from the VM is filtered by `iptables` rules installed at provision time:

| Traffic | Rule |
|---|---|
| `192.168.0.0/16` (host LAN) | DROP |
| `10.0.0.0/8` (host LAN) | DROP |
| `172.16.0.0/12` (Docker bridge) | ACCEPT |
| `127.0.0.0/8` (loopback) | ACCEPT |
| `192.168.5.0/24` (Lima VZ control channel) | ACCEPT (highest priority) |

The agent can reach the internet and the Docker bridge, but **cannot reach other machines on the same LAN as the host** — including any internal corporate services. Port forwards are the only way services flow between the VM and the host, and each forwarded port is explicitly enumerated in `lima.yml`.

### No privilege escalation

- Root account is locked (`passwd -l root`) at provision time.
- The Lima user is removed from `sudo` and `wheel`. There is no path to root from a compromised agent session.

### Supply-chain controls

Public npm registries are null-routed in `/etc/hosts` (both IPv4 `0.0.0.0` and IPv6 `::1`). A shell-level guard in `/etc/profile.d/npm-guard.sh` blocks `npm install` and `npm ci` and redirects to `pnpm`, which is configured to use an internal registry. pnpm itself is installed from a pinned GitHub Releases URL at provision time — not pulled from the npm registry — and `npm config set ignore-scripts true --global` prevents postinstall scripts from running even if a package does somehow get fetched.

### Read-only filesystem overlays

`data/`is mounted read-only (virtiofs overlays via `vmType: vz`). An agent reading that directory cannot alter its contents, preventing the tampering of files that are used by the running services.

---

## VM Specs

| Resource | Value |
|---|---|
| Image | Ubuntu 24.04 Server (arm64 / amd64) |
| Memory | 20 GiB |
| CPUs | 6 |
| Disk | 40 GiB |
| VM type | Apple VZ (Virtualization.framework) |
| Rosetta | Enabled — runs x86_64 container images on Apple Silicon |

## Lifecycle Commands

```bash
# Create and start the instance (synchronous — waits for full provision)
# Set the timeout to however long it takes to provision software + buffer
limactl start --name=<name> --tty=false --timeout=30m lima.yml

# Create and start asynchronously (returns immediately)
limactl start --name=<name> --tty=false --timeout=30m lima.yml &

# Shell into the running instance, landing in /workspace
limactl shell --workdir /workspace <name>

# Start the compose stack once inside the VM
cd /workspace && docker compose up -d

# Stop the instance (preserves state and disk image)
limactl stop <name>

# Delete the instance and all its state (destructive)
limactl delete --force <name>
```

## Disk Usage

Lima stores each instance under `~/.lima/<name>/` on the host.

```bash
# Space used by all instances
du -sh ~/.lima/*/

# Breakdown inside a specific instance
du -sh ~/.lima/<name>/*

# Total Lima footprint
du -sh ~/.lima/
```

The bulk of space is the VM disk image (`diffdisk`). Deleting the instance with `limactl delete --force` removes the entire `~/.lima/<name>/` directory.

## Mount Layout

The workspace directory is bind-mounted read-write into the VM. Several sub-directories are overlaid read-only — an agent can read them but write attempts fail with `EROFS`.

| Host path | VM mount point | Writable |
|---|---|---|
| `./` | `/workspace` | Yes |
| `./data/` | `/workspace/data` | No |

Note: The read-only overlay only works here due to Apple Virtualization (vmType: "vz" using virtiofs).  Otherwise, the configuration would have to be something like...

| Host path | VM mount point | Writable |
|---|---|---|
| `./` | `/workspace` | Yes |
| `./data/` | `/workspace_data_ro` | No |

## Port Forwards

All port forwards are host ↔ VM (1:1). Services are reachable at `localhost` on the host Mac once the compose stack is running.

| Port(s) | Service |
|---|---|
| 8000–8020 | MarkLogic App Servers |
| 3000 | MCP bridge |

## Provision Scripts

The VM is provisioned once at creation time via `lima.yml` provision scripts. They run as `root` in `system` mode and are idempotent.

**What gets installed:**
- Docker CE + docker-compose-plugin (official Docker apt repo)
- OpenJDK 17 (`JAVA_HOME` set system-wide in `/etc/environment`)
- Node.js 22 (via NodeSource)
- pnpm (latest, from GitHub Releases — bypasses npm registry)

**Security hardening applied at provision time:**
- Root account locked (`passwd -l root`)
- Default Lima user removed from `sudo` and `wheel` groups
- `iptables` rules drop outbound traffic to RFC-1918 ranges except the Docker bridge and Lima's own control channel (`192.168.5.0/24`)
- Public npm registry hostnames blocked in `/etc/hosts` (both IPv4 and IPv6) so that a controlled package registry must be used
- `npm install` / `npm ci` intercepted shell-wide via `/etc/profile.d/npm-guard.sh` — use `pnpm` instead (see line above)

**Graceful shutdown:**
A `docker-compose-predown.service` systemd unit runs `docker compose down` before the VM halts, preventing unclean container state on the next start.

## Troubleshooting

| Symptom | First thing to check |
|---|---|
| `limactl shell` hangs or exits immediately | `limactl list` — is the instance in `Running` state? |
| Port not reachable on host | Confirm the service is up inside the VM: `docker compose ps` |
| Container won't start | Check `docker compose logs <service>` inside the VM |
| npm install blocked | The guard is intentional — use `pnpm` |
| Disk full inside VM | `df -h` inside VM; images and Maven/Gradle caches accumulate |
