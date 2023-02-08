# Add your first agent to actuated

This page covers installation on a Linux host. To run isolated macOS jobs on
Apple Silicon, see [Install the macOS Agent](/install-macos-agent/).

actuated is split into three parts:

1. An Actuated Agent (agent) that you run on your own machines or VMs (server), which can launch a VM with a single-use GitHub Actions runner.
2. A VM image launched by the agent, with all the preinstalled software found on a hosted GitHub Actions runner.
3. Our own control plane that talks to GitHub on your behalf, and schedules builds across your fleet of agents.

All we need you to do is to install our agent on one or more servers, then we take care of the rest. We'll even be able to tell you if your server goes offline for any reason.

!!! info "Has your GitHub account been approved?"
    Before adding an agent, complete checkout, install the [Actuated GitHub App](register.md#install-the-github-app), and [email us your organisation or personal account name for approval](register.md#request-approval).

### Pick your Actuated Servers

Pick your Actuated Servers carefully using our guide: [Pick a host for actuated](/provision-server)

## Review the End User License Agreement (EULA)

Make sure you've read the [Actuated EULA](https://github.com/self-actuated/actuated/blob/master/EULA.md) before registering your organisation with the actuated GitHub App, or starting the agent binary on one of your hosts.

If you missed it in the "Provision a Server" page, we recommend you use Ubuntu 22.04 as the host operating system on your Server. Ubuntu 24.04 and 26.04 are also supported.

## Auto Enrollment

Use the *Account API Token* supplied after [account approval](register.md#request-approval) to install and automatically enrol your agents. You do not need to send us an enrolment YAML file.

The token must permit the GitHub owners whose repositories will use the agent. Its owner list is copied into the agent's enrolment record. If that list changes, re-enrol the agent to update its permitted owners.

Choose how the Actuated control plane will reach your agent:

* For a host with a public IP address, allow inbound TCP ports 80 and 443.
* For a host behind NAT or a firewall, use a tunnel and set `SAN` to its public hostname or IP address.
    * For a [TCP pass-through tunnel](expose-agent.md#auto-enrolment-with-a-tcp-tunnel), forward ports 80 and 443.
    * If the tunnel terminates TLS, set `EXTERNAL_TLS=true` and use the tunnel's public hostname for `SAN`.

Run the installer below to enrol the agent and install its systemd service. By default, the agent uses port 80 for certificate verification and port 443 for HTTPS.

### Installer settings

Keep the licence and Account API Token in a root-readable settings file. This avoids putting their values in shell history or `sudo` command arguments.

```bash
sudo touch /root/actuated-install.env
sudo chmod 0600 /root/actuated-install.env
sudoedit /root/actuated-install.env
```

Save the following contents, replacing the placeholders inside the editor:

```bash
LICENSE='<Actuated licence>'
TOKEN='<Account API token>'
HOME='/root'
```

For automated provisioning, create this root-owned file with mode `0600` through your provisioning system before running the installer. Additional settings below can be added to the same file.

Review the [storage configuration](#storage-configuration) before running the installer. For a host with a public IP address, leave `SAN` unset to detect its public IP:

```bash
curl -LSsf https://get.actuated.com | sudo bash -c '
  set -ea
  . /root/actuated-install.env
  set +a
  exec bash -
'
```

The root shell reads and exports the settings before starting the installer, so `sudo -E` is not needed. After a successful installation, remove the temporary settings file:

```bash
sudo rm /root/actuated-install.env
```

Minimum configuration:

* `TOKEN` - the Account API Token supplied after account approval
* `LICENSE` - the key you received when you [purchased an actuated subscription](https://actuated.com/pricing)
* `HOME` - use `/root` for the root-run installer above, including when provisioning with cloud-init/userdata.

Additional configuration:

* `DOCKER_USERNAME` and `DOCKER_PASSWORD` - your Docker Hub credentials for the pull-through cache. [Create a token here](https://docs.docker.com/security/access-tokens/) or leave empty to cache layers pulled anonymously.
* `LABELS` - apply a comma-separated list of labels to the agent, e.g. `gce` or `gce,ssd` or `gce,ssd,r1` then if you have a second machine later, you could label it `gce,ssh,r2` and target to either `r1` or `r2` in the `runs-on:` label later on like `runs-on: [actuated-2cpu-8gb, r2]`
* `SAN` - the IP address or hostname used for the agent's certificate and registered HTTPS endpoint. For a tunnel, set this to its public hostname or IP address, e.g. `SAN="agent1.example.com"`. An inlets-cloud Ingress tunnel requires its attached hostname. For a directly reachable host, leave it unset to detect the public IP, or supply the address explicitly.
* `EXTERNAL_TLS=true` - use this when a local proxy such as [Tailscale Funnel](#using-tailscale-funnel) terminates TLS for the agent. The installer skips the certificate request, binds the agent to `127.0.0.1:8081` and registers the public hostname you specify in `SAN`.

### Storage configuration

* `VM_DEV` - a disk or partition to use for VM storage - leave blank for to autodetect a spare disk. If no disk is found, a loopback file will be used. If the wrong disk is being detected, you may need to wipe any existing filesystem signatures first with `wipefs -a /dev/sdX`. Or, just specify the `VM_DEV` variable manually after having logged in and run `lsblk`.

The installation will guess the best place to store VM snapshots, and if a space disk or partition is found, it will be wiped and formatted.

Notes on Autoenrolled Agent lifecycle:

* They appear immediately in the Actuated Dashboard, and via the `actuated-cli runners` command.
* Any Autoenrolled agent that has been offline for 15 minutes will be removed automatically.

The Actuated Dashboard has instructions for installing the CLI.

### Private hosts with a TCP tunnel

Use a TCP tunnel that passes through ports 80 and 443 such as an [inlets-pro self-hosted TCP tunnel](https://docs.inlets.dev/tutorial/automated-tcp-server/) or an [inlets-cloud Ingress tunnel](https://cloud.inlets.dev/). Connect the tunnel before installing the agent. The [tunnel setup example](expose-agent.md#auto-enrolment-with-a-tcp-tunnel) uses inlets-cloud Ingress, including DNS and a persistent uplink client service.

Once the tunnel is connected, [prepare the installer settings file](#installer-settings) with your licence and Account API Token. Add the tunnel's public hostname or IP address as `SAN` inside that file:

```bash
SAN='agent1.example.com'
```

Run the installer using the protected settings:

```bash
curl -LSsf https://get.actuated.com | sudo bash -c '
  set -ea
  . /root/actuated-install.env
  set +a
  exec bash -
'
```

Remove `/root/actuated-install.env` after installation succeeds.

Use the public hostname or IP address of your tunnel, without `https://` or a port. For inlets-cloud Ingress, use the hostname attached to the tunnel. The control plane will register the agent at `https://agent1.example.com` in this example. TLS terminates on the agent using its Actuated-signed certificate; certificate issuance and enrolment are automatic.

### Using Tailscale Funnel

[Tailscale Funnel](https://tailscale.com/docs/features/tailscale-funnel) can be used to connect agents on private networks to Actuated. Tailscale sets up a secure, public address for each agent, so you don’t need to change your router settings.

Before you start, make sure the machine that will run the Actuated agent is connected to your Tailscale network (tailnet). If it hasn't joined yet, [install Tailscale](https://tailscale.com/docs/install/linux), run `sudo tailscale up` and open the link it prints to sign in.

Your tailnet must have MagicDNS and HTTPS certificates enabled. You may need a tailnet administrator to approve Funnel.

Check that port 443 is free in both Tailscale Serve and Funnel on this machine. Enabling Funnel on a port used by Serve can make a private service public.

Run this command on the agent host to print its Tailscale DNS name without the trailing dot:

```bash
tailscale status --json | python3 -c \
  'import json, sys; print(json.load(sys.stdin)["Self"]["DNSName"].rstrip("."))'
```

[Prepare the installer settings file](#installer-settings) with your licence and Account API Token. Add these lines to the same file, replacing `agent1.example.ts.net` with the DNS name printed above:

```bash
EXTERNAL_TLS=true
SAN='agent1.example.ts.net'
```

Run the installer using the protected settings:

```bash
curl -LSsf https://get.actuated.com | sudo bash -c '
  set -ea
  . /root/actuated-install.env
  set +a
  exec bash -
'
```

Remove `/root/actuated-install.env` after installation succeeds.

Forward public HTTPS requests to the agent listening on `127.0.0.1:8081`:

```bash
sudo tailscale funnel --bg 8081
```

If prompted, follow the link to enable Funnel. The agent API is now publicly accessible over HTTPS. Actuated uses the agent's token to authenticate requests.

Run `actuated-cli runners YOUR_ORG` to check that the agent is online. It can take up to 10 minutes for the new DNS records to become available.

## Manual Enrollment

!!! info "Do you want a free, expert installation?"

    Our team can install the agent and configure the server for you. Just request our public SSH key, and add it to `.ssh/authorized_keys` and create a DNS A or CNAME record for your server, and send all the details over to us on the Actuated Slack.

    Alternatively, you can run through the semi-automatic installation with the details below.


1. Install your license for actuated

    The license is available in the email you received when you purchased your subscription. If someone else bought the subscription, they should be able to forward it to you.

    Run the following, then paste in your license, hit enter once, then Control + D to save the file.

    ```bash
    mkdir -p ~/.actuated
    cat > ~/.actuated/LICENSE
    ```

2. Download the Actuated Agent and installation script to the server

    > Setting up an ARM64 agent? Wherever you see `agent` in a command, change it to: `agent-arm64`. So instead of `agent keygen` you'd run `agent-arm64 keygen`.

    Install [arkade](https://github.com/alexellis/arkade) using the command below, or download it from the [releases page](https://github.com/alexellis/arkade/releases).

    Download the latest agent and install the binary to `/usr/local/bin/`:

    ```bash
    (
    # Install arkade
    curl -sLS https://get.arkade.dev | sudo sh

    # Use arkade to extract the agent from its OCI container image
    arkade oci install ghcr.io/openfaasltd/actuated-agent:latest --path ./agent
    chmod +x ./agent/agent*
    sudo mv ./agent/agent* /usr/local/bin/
    )
    ```

    The install.sh script installs required dependencies such as: containerd, CNI plugins, and the Firecracker binary.

    **For best performance**, a dedicated drive, volume or partition is required to store the filesystems for running VMs. If you do not have a volume or extra drive attached, then you can shrink the root partition, and use the resulting free space.

    Two storage backends are supported. By default the agent uses [Device mapper](https://en.wikipedia.org/wiki/Device_mapper). Alternatively the agent can use ZFS volumes within a ZFS pool.

    The disk space allocated to job runners can be configured by setting the `BASE_SIZE` environment variable. The default is `30GB` which is generally sufficient for most teams.

    === "Devmapper (recommended)"

        The `VM_DEV` variable should be set with a disk or partition that can be formatted for VM storage.

        ```bash
        (
        cd agent
        VM_DEV=/dev/nvme0n2 sudo -E ./install.sh
        )
        ```

    === "Devmapper loopback"

        If you do not have additional storage available at this time you can omit the `VM_DEV` variable and the installer will generate a loopback filesystem for you.

        ```bash
        (
        cd agent
        sudo -E ./install.sh
        )
        ```

        The default size of the loopback file is `200GB` which is stored at `/var/lib/containerd/devmapper`.

    === "ZFS"

        The script will create a ZFS pool and dataset for you. If you want to manually setup ZFS or use an existing ZFS pool or dataset see [ZFS Configuration](#installation-options).

        The `VM_DEV` variable should be set with a disk or partition that can be formatted for ZFS storage.

        ```bash
        (
        cd agent
        VM_DEV=/dev/nvme0n2 STORAGE=zfs sudo -E ./install.sh
        )
        ```

    === "ZFS loopback"

        If you do not have additional storage available at this time you can omit the `VM_DEV` variable and the installer will generate a loopback filesystem for you.

        ```bash
        (
        cd agent
        STORAGE=zfs sudo -E ./install.sh
        )
        ```

3. Generate your enrollment file

    You'll need to create a DNS A or CNAME record for each server you add to actuated, this could be something like `server1.example.com` for instance.

    Run the following to create an enrollment file at `$HOME/.actuated/agent.yaml`:

    > For an Arm server run `agent-arm64` instead of `agent`

    ```bash
    agent enroll --url https://server1.example.com
    ```

    The enrollment file contains:

    * The hostname of the server
    * The public key of the agent which we use to encrypt tokens sent to the agent to bootstrap runners to GitHub Actions
    * A unique API token encrypted with our public key, which is used by the control plane to authenticate each message sent to the agent

4. Configure and start the agent

    Use the `install-service` command to configure and install a systemd service to start the actuated agent.

    The actuated control plane will only communicate with agents exposed over HTTPS to ensure proper encryption is in place. An API token is used in addition with the TLS connection for all requests.

    Any bootstrap tokens sent to the agent are further encrypted with the agent's public key.

    For hosts with public IPs, you will need to use the built-in TLS provisioning with Let's Encrypt. For hosts behind a firewall, NAT or in a private datacenter, you can [use inlets](/expose-agent/) to create a secure tunnel to the agent.

    We're considering other models for after the pilot, for instance GitHub's own API has the runner make an outbound connection and uses long-polling.

    === "Expose the agent on the Internet with HTTPS"

        The easiest way to configure everything is to run as root. The --user flag can be used to run under a custom user account, however sudo access is still required for actuated.

        For an *x86_64* server, run:

        ```bash
        DOMAIN=agent1.example.com
        # Replace with "zfs" if you opted for ZFS storage in the installation script.
        STORAGE=devmapper

        sudo -E agent install-service \
          --letsencrypt-domain $DOMAIN \
          --letsencrypt-email webmaster@$DOMAIN \
          --storage $STORAGE
        ```

        For an *Arm* server, run:

        ```bash
        DOMAIN=agent1.example.com
        # Replace with "zfs" if you opted for ZFS storage in the installation script.
        STORAGE=devmapper

        sudo -E agent-arm64 install-service \
          --letsencrypt-domain $DOMAIN \
          --letsencrypt-email webmaster@$DOMAIN \
          --storage $STORAGE
        ```

        > Note the different binary name: `agent-arm64`

    === "Run the agent from a private network"

        For manual enrolment using an [inlets HTTP tunnel](expose-agent.md#http-tunnels-for-manual-enrolment), do not include the `--letsencrypt-*` flags, and instead add `--listen-addr "127.0.0.1:"`. For auto-enrolment, use the [TCP pass-through option](#private-hosts-with-a-tcp-tunnel) above.

        The easiest way to configure everything is to run as root. The --user flag can be used to run under a custom user account, however sudo access is still required for actuated

        ```bash
        # Replace with "zfs" if you opted for ZFS storage in the installation script.
        STORAGE=devmapper

        sudo -E agent install-service \
            --listen-addr "127.0.0.1:" \
            --storage $STORAGE
        ```

    If you need to make changes you can run the command again, or edit `/etc/default/actuated`.

    Check the service's status with:

    ```bash
    sudo systemctl status actuated
    sudo journalctl -u actuated --since today -f
    ```

5. Check that the control-plane is accessible

    ```bash
    curl -i https://server1.example.com
    ```

    A correct response is a *403*.

6. Send us your agent's connection info

    Share the `$HOME/.actuated/agent.yaml` file with us so we can add your agent to the actuated control plane.

    We'll let you know once we've added your agent to actuated and then it's over to you to start running your builds.

    Once you've run our test build, you need to run the steps for systemd mentioned above.

## Upgrade the Linux agent

To manually upgrade the agent to the latest version, run this on the server where it is installed:

```bash
sudo agent upgrade
```

The upgrade command replaces the installed binary. After it succeeds, restart the service to run the new version. Choose a quiet period when jobs have finished:

```bash
sudo systemctl restart actuated
```

Check the service and its recent logs:

```bash
sudo systemctl status actuated
sudo journalctl -u actuated --since '5 minutes ago' --no-pager
```

## Next steps

You can now start your first build and see it run on your actuated agent.

[Start a build on your agent](/test-build)

```diff
name: ci

on: push

jobs:
  build-golang:
-    runs-on: ubuntu-latest
+    runs-on: actuated-4cpu-16gb
```

The amount of RAM and CPU can be picked independently.

For Arm servers change the prefix from `actuated-` to `actuated-arm64`:

```diff
name: ci

on: push

jobs:
  build-golang:
-    runs-on: ubuntu-latest
+    runs-on: actuated-arm64-8cpu-32gb
```

> You can also specify `actuated-any-4cpu-8gb` if you don't mind whether the job runs on one of your amd64 or arm64 servers.

### Other considerations

If you'd like to install a firewall, [ufw](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-20-04) should be relatively quick to configure.

You will need the following ports open:

* `443` - the encrypted control plane for actuated
* `80` - used with Let's Encrypt to obtain a TLS certificate during the HTTP01 challenge
* `22` - we recommend leaving port 22 open so that you can log into the machine with SSH, if needed. You could also change this to a high or random port

We do not recommend restricting outgoing traffic on the server as this will probably cause you issues with your builds.

See also: [Troubleshooting your agent](/troubleshooting)

### Installation options for the `install.sh` script

When no options are given, all the defaults are assumed, which uses devmapper with a loopback file for VM storage, which is suitable for basic exploration or light use.

Dedicated disks or partitions with devmapper or ZFS is recommended for production use.

General options:

| ENV | Description | Default |
| --- | ----------- | ------- |
| `VM_DEV` | Disk or partition to use for VM storage. If omitted a loopback file will be created. | `""` |
| `STORAGE` | Storage backend to use for VM storage. Options are `devmapper` or `zfs`. | `devmapper` |
| `BASE_SIZE` | Base size of each VM filesystem. | `30GB` |

ZFS-specific options:

| ENV | Description | Default |
| --- | ----------- | ------- |
| `ZPOOL` | Name of the ZFS pool to use or create for ZFS storage. | `actuated_zpool` |
| `ZFS_DATASET` | Name of the ZFS dataset to use or create for ZFS . | `${ZPOOL}/snapshots}` |

The install script will automatically try to create a ZFS pool and dataset if you have opted for ZFS storage in the installation script and they do not already exist.

If you have an existing pool or dataset that you want to use or if you want to create them manually you can configure the script to use them

```sh
STORAGE=zfs ZPOOL=mypool ZFS_DATASET=mypool/actuated sudo ./install.sh
```
