# Distributed cache

Share build caches across your Actuated Linux servers, with local copies for repeated restores. One server stores the shared cache; the others fetch from it on a local miss and retain a copy for subsequent jobs.

Actuated sets up SeaweedFS, credentials, TLS, services, and disk limits. Workflows use an S3-compatible cache action in place of `actions/cache`.

## How it works

| Host | Role |
| --- | --- |
| Primary | Stores the shared cache and receives all saves. Runs SeaweedFS on loopback. |
| Peers | Forward saves to the primary. Restore from a local copy when available, or fetch from the primary and populate a local copy. |

Every job connects to its own host at `192.168.128.1:8444` over HTTPS. Peers connect to the primary's existing Actuated HTTPS endpoint, using a separate host-only token. You do not need another public port, reverse proxy, or SeaweedFS instance on each peer.

The first complete restore on a peer fills its local cache. Later restores validate the object and credentials with the primary before serving verified local bytes. All writes still go to the primary, which **must remain reachable even for local hits**. This is a shared cache with local read-through copies, rather than replicated storage or automatic failover.

## Before you start

* Use Linux Actuated hosts on x86_64 or Arm64. A group can contain both architectures; this setup does not apply to macOS hosts.
* Use **agent 0.6.49 or later** on every participating host. See [Upgrade the Linux agent](../install-agent.md#upgrade-the-linux-agent). After upgrading the binary, restart the agent during a quiet period to load it. Upgrade one host at a time.
* Choose a primary with space for the cache and good connectivity to your other servers. Keeping it in the same region reduces the cost of cold restores. A tunnel can add a network hop compared with direct connectivity.
* Peers must reach the primary's existing agent endpoint on TCP 443. Its certificate must cover the hostname or IP address used in `peer.url`.
* Install [arkade](https://github.com/alexellis/arkade) on the primary if it is not already available; setup uses it to download SeaweedFS.

On Arm64 hosts, replace `agent` with `agent-arm64` in every command below, including `sudo agent-arm64 setup-cache` and `sudo agent-arm64 cache status`. The systemd service names are unchanged.

The examples below use the default Firecracker bridge. For cloud-hypervisor or a custom bridge, see [Custom bridge settings](#custom-bridge-settings).

## 1. Initialise the primary

On the server chosen to store the shared cache:

```bash
sudo agent setup-cache
sudo agent cache status
```

For a fresh installation, no configuration file is needed. Setup creates `/etc/actuated/cache.yaml`, downloads SeaweedFS if needed, creates the `actuated-runners` bucket, and starts the services. It prints credential file locations rather than their values. Rerunning setup preserves valid credentials and cache data.

The default storage directory is `/var/lib/actuated-cache`. [Storage limits and retention](#storage-limits-and-retention) can be adjusted before setup if needed.

## 2. Join each peer

### Copy the host-only peer token

From a Bash shell on your administrator workstation, set the primary, the joining host, and your SSH login. Replace the example addresses with your own.

```bash
set -euo pipefail
PRIMARY=cache-primary.example.com
PEER=runner-2.example.com
ADMIN=ubuntu

ssh "$ADMIN@$PRIMARY" 'sudo -n cat /etc/actuated/cache/peer-token' |
  ssh "$ADMIN@$PEER" \
    'sudo -n install -d -m 0700 /etc/actuated/cache &&
     sudo -n install -o root -g root -m 0600 /dev/stdin /etc/actuated/cache/peer-token'
```

This transfers the token over SSH without displaying it or passing its value in command arguments. The pipeline requires passwordless sudo; `sudo -n` fails instead of waiting for a password. Keep normal SSH host-key verification enabled.

The peer token is for communication between hosts. It is separate from agent enrolment and management tokens, and must not be given to jobs.

### Apply the peer configuration

On the joining host, create a candidate configuration:

```bash
cat > ./cache-peer.yaml <<'YAML'
peer:
  url: https://cache-primary.example.com
read_through: {}
YAML

sudo agent setup-cache --config ./cache-peer.yaml
sudo agent cache status
```

Use the primary's existing agent URL, including `https://`. An auto-enrolled primary can use its public IP instead of a hostname, provided that IP is included in its certificate.

Setup checks the primary's certificate, cache route, and token. It imports the candidate into `/etc/actuated/cache.yaml` and starts the local bridge. Auto-enrolment certificate trust is built into the agent; there is no CA file to download or private key to copy. Publicly trusted certificates use the system trust store.

Repeat these steps for every additional peer, using the **same primary URL and peer token**. Peers do not need to know about one another. Omitting `read_through` gives a forwarding-only peer, without local copies.

For later changes, keep using a separate candidate with `--config`. If applying it fails, setup restores the previous managed configuration, units, fingerprint, and service state. Editing the canonical file first replaces the configuration that setup could otherwise restore.

## 3. Configure the workflow

Create these GitHub repository or organisation Actions secrets using the values from the **primary**:

| Actions secret | File on the primary |
| --- | --- |
| `ACTIONS_CACHE_ACCESS_KEY` | `/etc/actuated/cache/s3-access-key` |
| `ACTIONS_CACHE_SECRET_KEY` | `/etc/actuated/cache/s3-secret-key` |

Grant the relevant repositories access to the secrets. All participating hosts use these same S3 credentials. The host-only peer token does not belong in GitHub Actions.

Replace the relevant `actions/cache` step with the following pinned action. Run it after checkout and before installing dependencies; this example caches npm downloads.

```yaml
- name: Cache npm downloads
  uses: tespkg/actions-cache@e07e2d4953dc8c020d447363e5064e36d04f3cf9 # v1
  with:
    endpoint: 192.168.128.1
    port: 8444
    insecure: false
    accessKey: ${{ secrets.ACTIONS_CACHE_ACCESS_KEY }}
    secretKey: ${{ secrets.ACTIONS_CACHE_SECRET_KEY }}
    bucket: actuated-runners
    region: local
    use-fallback: false
    path: ~/.npm
    key: npm-${{ github.repository }}-${{ runner.os }}-${{ runner.arch }}-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      npm-${{ github.repository }}-${{ runner.os }}-${{ runner.arch }}-
```

The endpoint stays the same on every host: it is the job VM's local bridge, **not the primary's public IP**. The bridge handles TLS and the connection to the primary. Keep `insecure: false`.

Reuse your existing paths and key scheme for other tools. Include repository, OS, architecture, and relevant toolchain versions where they affect compatibility. Repositories sharing these credentials share a bucket; cache-key prefixes are not an access-control boundary.

Disable overlapping built-in caches in language setup actions for the paths you move. For example, `actions/setup-go` should use `cache: false`; `actions/setup-node` with `cache: npm` would still use GitHub's hosted cache separately. Existing GitHub-hosted entries are not migrated into S3, so expect an initial miss.

## Verify saves and local restores

Run a representative workflow to save a cache, then restore the same key twice on a peer. For a controlled check, target that host using its additional runner label. The first complete restore should come from the primary; the second can use the peer's local copy. A restore using a partial cache key can still fetch the object whose full key was matched.

On each participating host:

```bash
sudo agent cache status
```

Check for `Bridge TLS: ready` and `Cache backend: reachable`. On a peer with read-through enabled, status also reports local/primary object reads and local-copy allocation. Transfer statistics show successful and failed requests, bytes, and average throughput since the bridge started. These are S3 request statistics, not workflow cache-hit ratios.

For recent service diagnostics:

```bash
sudo journalctl -u actuated-cache.service \
  -u seaweedfs-actuated-cache.service --since '10 minutes ago' --no-pager
```

Only the primary runs `seaweedfs-actuated-cache.service`. Peers use their existing cache bridge to store local copies.

If you collect agent Prometheus metrics, the most useful read-through series are:

| Metric | Use |
| --- | --- |
| `actuated_cache_read_through_reads_total{result="local"}` | Object reads served locally after primary validation |
| `actuated_cache_read_through_upstream_bytes_total` | Bytes fetched from the primary, including validation bytes |
| `actuated_cache_read_through_used_bytes` | Accounted local storage, excluding active fills |
| `actuated_cache_read_through_ready` | Whether local storage is initialised and enabled |

## Storage limits and retention

Defaults apply separately to the primary and each peer's local-copy directory:

| Setting | Default |
| --- | --- |
| Storage budget | 25% of filesystem capacity, capped at 100 GiB |
| Reserved free space | The larger of 10 GiB or 10% of filesystem capacity |
| Retention | 14 days |
| Primary directory | `/var/lib/actuated-cache` |
| Peer copy directory | `/var/lib/actuated-cache-read-through` |

To override the primary defaults, import a candidate containing:

```yaml
storage:
  directory: /var/lib/actuated-cache
  max_size: 100GiB
  reserve_free: 10GiB
  retention_days: 14
```

On a peer, overrides belong under `read_through`, alongside its `peer` block:

```yaml
peer:
  url: https://cache-primary.example.com
read_through:
  directory: /var/lib/actuated-cache-read-through
  max_size: 50GiB
  reserve_free: 10GiB
  retention_days: 14
```

Apply either candidate with `sudo agent setup-cache --config ./your-cache.yaml`. Sizes accept bytes, `KiB`, `MiB`, `GiB`, or `TiB`; retention accepts 1–255 days. Use dedicated directories and sufficient space for the reserve. Do not point read-through at an existing data directory: initial setup requires it to be empty and private.

The primary pauses new saves when its budget or free-space reserve is reached, while restores and deletes remain available. Expiry and SeaweedFS reclamation take time; existing entries retain the expiry assigned when written. Peer copies are disposable: expired or older unused entries are removed on access, new fills, or restart. An idle peer does not run a timed expiry sweep. Other processes can still fill a shared filesystem, so use a dedicated filesystem when stronger isolation is needed.

## Availability and troubleshooting

| Symptom | Check |
| --- | --- |
| Primary returns `401` | The host peer token must match the primary's `/etc/actuated/cache/peer-token`. |
| S3 returns `403` | Check the workflow's S3 access/secret keys, repository secret access, and bucket. |
| TLS verification fails | Use a primary URL covered by its certificate. Auto-enrolled and public issuers are trusted automatically. For your own additional private issuer, set `peer.ca_file` to an absolute PEM file path. |
| Saves are refused with `507` | Inspect the primary's usage and free-space reserve with `agent cache status`. |
| Restores work but local reads stay at zero | Confirm `read_through` is enabled, repeat the same object on the same peer, and check local readiness and space. Ranges, conditional requests, private responses, and incomplete downloads may bypass copying. |
| Local storage is not ready | Check the service journal for directory ownership, lock, or cleanup errors. Repair the cause and rerun setup or restart the cache bridge. Never add an ownership marker to adopt unrelated data. |

An unavailable primary prevents restores, including local hits. Connection refusal normally fails quickly; per attempt, TCP dial is limited to 5 seconds, TLS handshake to 10 seconds, response headers to 30 seconds, and stalled transfers to 2 minutes without progress. Active transfers have no total deadline. There is no cache circuit breaker, and client retries can make the overall wait longer.

The example disables GitHub fallback. Set `use-fallback: true` to let the action try GitHub's hosted cache after an S3 miss or error. This only helps if a matching entry exists there: successful S3 saves are not also written to GitHub. It is not a redundant copy of the shared cache.

### Custom bridge settings

For cloud-hypervisor, use `listen: 192.168.129.1:8444` in the host's cache candidate and `endpoint: 192.168.129.1` in the workflow. For another bridge address or certificate layout, set `listen`, `cert_file`, and `key_file` to match the agent. Rerun setup after applying the configuration.

## Related guides

* [Using GitHub's hosted cache](../examples/github-actions-cache.md)
* [Manual S3 cache setup](local-github-cache.md)
* [Registry mirror for Docker image pulls](registry-mirror.md)
