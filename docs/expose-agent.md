## Expose the agent's API over HTTPS

The Actuated control plane accesses the agent over HTTPS. With auto-enrolment, the installer obtains an Actuated-signed certificate and the agent serves HTTPS on port 443.

We expect most of our customers to be using hosts with public IP addresses, and the combination of an API token plus TLS is a battle tested combination.

For anyone running with private hosts within a firewall, a private peering option is available for enterprise companies, or our inlets network tunnel can be used with an IP allow list.

## For a host on a public cloud

For [auto-enrolment](install-agent.md#auto-enrollment), allow inbound TCP ports 80 and 443 and run the installer. It verifies a certificate request on port 80, obtains an Actuated-signed certificate, and starts the agent on port 443.

For manual enrolment, you can use the built-in TLS mechanism to receive a certificate from Let's Encrypt, valid for 90 days. The certificate will be renewed by the Actuated agent. The following settings describe this manual option.

![Accessing the agent's endpoint built-in TLS and Let's Encrypt](images/builtin-tls.png)
> Pictured: Accessing the agent's endpoint built-in TLS and Let's Encrypt

Determine the public IP of your instance:

```bash
# curl -s http://checkip.amazonaws.com

141.73.80.100
```

Now imagine that your sub-domain is `agent.example.com`, you need to create a DNS A or DNS CNAME record of `agent.example.com=141.73.80.100`, changing both the sub-domain and IP to your own.

Once the agent is installed, edit /etc/default/actuated on the agent and set the following two variables:

```
AGENT_LETSENCRYPT_DOMAIN="agent.example.com"
AGENT_LETSENCRYPT_EMAIL="webmaster@agent.example.com"
```

Restart the agent:

```bash
sudo systemctl daemon-reload
sudo systemctl restart actuated
```

Your agent's endpoint URL is going to be: `https://agent.example.com` on port 443

## Private hosts - private peering for enterprises

For enterprise customers, we can offer private peering of the actuated agent for when your servers are behind a corporate firewall, or have no inbound Internet access.

![Peering example](/images/peering.png)
> Peering example for an enterprise with two agents within their own private firewalls.

This option is built-into the actuated agent, and requires no additional setup, firewall or routing rules. It's similar to how the GitHub Actions agent works by creating an outbound connection, without relying on any inbound data path.

* The client makes an outbound connect to the Actuated control-plane.
* If for any reason, the connection gets closed or severed, it will reconnect automatically.
* All traffic is encrypted with HTTPS.
* Only the Actuated control-plane will be able to communicate with the agent, privately.

## Private hosts - behind NAT or at the office

Use a TCP tunnel that passes through ports 80 and 443 such as an [inlets-pro self-hosted TCP tunnel](https://docs.inlets.dev/tutorial/automated-tcp-server/) or an [inlets-cloud Ingress tunnel](https://cloud.inlets.dev/). The tunnel client makes an outbound connection from your private network, so no inbound port forwarding is required on your router.

### Auto enrolment with a TCP tunnel

The following example uses an inlets-cloud Ingress tunnel.

You will need an Actuated licence and Account API Token, plus an inlets Cloud ingress tunnel with a public hostname such as `agent1.example.com`. If the Actuated team supplies the tunnel, use the hostname, uplink URL, and tunnel token provided to you. Otherwise, [create an Ingress tunnel in inlets Cloud](https://docs.inlets.dev/cloud/cli/#create-an-ingress-tunnel), using a registered and verified custom domain.

1. Configure the hostname's DNS records as directed by inlets Cloud. Use the **Ingress** tunnel type, which forwards TCP ports 80 and 443, and leave Proxy Protocol disabled.

2. Install the uplink client on the server that will run the Actuated agent:

    ```bash
    curl -sLS https://get.arkade.dev | sudo sh
    arkade get inlets-pro
    sudo install -m 0755 "$HOME/.arkade/bin/inlets-pro" /usr/local/bin/inlets-pro
    ```

3. Save the tunnel token in a file. Paste the supplied token into the editor, then save and close it:

    ```bash
    sudo install -d -m 0700 /etc/inlets
    sudoedit /etc/inlets/actuated-token
    sudo chmod 0600 /etc/inlets/actuated-token
    ```

    This is the inlets tunnel token. The Actuated Account API Token is used separately by the installer.

4. Create `/etc/systemd/system/actuated-tunnel.service` with the following contents, replacing the `--url` value with your tunnel's supplied uplink URL:

    ```ini
    [Unit]
    Description=Actuated inlets Cloud tunnel
    Wants=network-online.target
    After=network-online.target

    [Service]
    ExecStart=/usr/local/bin/inlets-pro uplink client \
      --url=wss://REGION.uplink.inlets.dev/ACCOUNT/TUNNEL \
      --token-file=/etc/inlets/actuated-token \
      --upstream=80=127.0.0.1:80 \
      --upstream=443=127.0.0.1:443
    Restart=always
    RestartSec=5

    [Install]
    WantedBy=multi-user.target
    ```

    Enable and start the tunnel, then check that it is connected before installing Actuated:

    ```bash
    sudo systemctl daemon-reload
    sudo systemctl enable --now actuated-tunnel
    sudo journalctl -u actuated-tunnel -n 30 --no-pager
    ```

5. Review the [installer's storage configuration](install-agent.md#storage-configuration) and [prepare its root-readable settings file](install-agent.md#installer-settings) with your Actuated licence and Account API Token. Add the tunnel's public hostname to that file:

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

    Set `SAN` to the hostname attached to the ingress tunnel, without `https://` or a port. This hostname is used for the certificate and the agent's registered endpoint, `https://agent1.example.com`. The shared inlets Cloud IP address or the private host's outbound Internet IP will not identify your tunnel.

    The installer obtains the certificate, auto-enrols the agent, and installs and starts its systemd service. The agent will appear in the Actuated Dashboard and in `actuated-cli runners`.

Port 80 must reach the private host during certificate issuance: the installer starts a temporary HTTP challenge server there for the control plane to verify. Port 443 passes TLS through to the agent using its Actuated-signed certificate. Keep both ports forwarded so certificate requests can be verified again when needed.

### HTTP tunnels for manual enrolment

For manual enrolment, you can also use an inlets HTTP tunnel that terminates TLS on a tunnel server and forwards HTTP to the agent on port 8081. The following instructions describe this option.

An [IP allow-list](https://inlets.dev/blog/2021/10/15/allow-lists.html) can also be configured with the egress IP address of the Actuated control-plane. We will provide the egress IP address upon request to customers.

![Accessing the agent's private endpoint using an inlets-pro tunnel](images/tunnel-server.png)
> Pictured: Accessing the agent's private endpoint using an inlets-pro tunnel

Reach out to us if you'd like us to host a tunnel server for you, alternatively, you can follow the instructions below to set up your own.

The [inletsctl](https://github.com/inlets/inletsctl) tool will create a HTTPS tunnel server with you on your favourite cloud with a HTTPS certificate obtained from Let's Encrypt.

If you have just the one Actuated Agent:

```bash
export AGENT_DOMAIN=agent1.example.com
export LE_EMAIL=webmaster@agent1.example.com

arkade get inletsctl
sudo mv $HOME/.arkade/bin/inletsctl /usr/local/bin/

inletsctl create \
    --provider digitalocean \
    --region lon1 \
    --token-file $HOME/do-token \
    --letsencrypt-email $LE_EMAIL \
    --letsencrypt-domain $AGENT_DOMAIN
```

Then note down the tunnel's wss:// URL and token.

If you wish to configure an IP allow list, log into the VM with SSH and then edit the systemd unit file for `inlets-pro`. Add the actuated controller egress IP [as per these instructions](https://inlets.dev/blog/2021/10/15/allow-lists.html).

Then run a HTTPS client to expose your agent:

```bash
inlets-pro http client \
    --url $WSS_URL \
    --token $TOKEN \
    --upstream http://127.0.0.1:8081
```

For two or more Actuated Servers:

```bash
export AGENT_DOMAIN1=agent1.example.com
export AGENT_DOMAIN2=agent2.example.com
export LE_EMAIL=webmaster@agent1.example.com

arkade get inletsctl
sudo mv $HOME/.arkade/bin/inletsctl /usr/local/bin/

inletsctl create \
    --provider digitalocean \
    --region lon1 \
    --token-file $HOME/do-token \
    --letsencrypt-email $LE_EMAIL \
    --letsencrypt-domain $AGENT_DOMAIN1 \
    --letsencrypt-domain $AGENT_DOMAIN2
```

Then note down the tunnel's wss:// URL and token.

Then run a HTTPS client to expose your agent, using the unique agent domain, run the inlets-pro client on the Actuated Servers:

```bash
export AGENT_DOMAIN1=agent1.example.com
inlets-pro http client \
    --url $WSS_URL \
    --token $TOKEN \
    --upstream $AGENT1_DOMAIN=http://127.0.0.1:8081
```

```bash
export AGENT_DOMAIN2=agent2.example.com
inlets-pro http client \
    --url $WSS_URL \
    --token $TOKEN \
    --upstream $AGENT1_DOMAIN=http://127.0.0.1:8081
```

You can generate a systemd service (so that inlets restarts upon disconnection, and reboot) by adding `--generate=systemd > inlets.service` and running:

```bash
sudo cp inlets.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable inlets.service
sudo systemctl start inlets

# Check status with:
sudo systemctl status inlets
```

Your agent's endpoint URL is going to be: `https://$AGENT_DOMAIN`.

### Preventing the runner from accessing your local network

!!! warning "Network segmentation"
    Proper network segmentation of hosts running the actuated agent is required. This is to prevent runners from making outbound connections to other hosts on your local network. We will not accept any responsibility for your configuration.

If hardware isolation is not available, iptables rules may provide an alternative for isolating the runners from your network.

Imagine you were using a LAN range of `192.168.0.0/24`, with a router of `192.168.0.1`, then the following probes and tests show that the runner cannot access the host 192.168.0.101, and that nmap's scan will come up dry.

We add a rule to allow access to the router, but reject packets going via TCP or UDP to any other hosts on the network.

```bash
sudo iptables --insert CNI-ADMIN \
    --destination  192.168.0.1 --jump ACCEPT
sudo iptables --insert CNI-ADMIN \
    --destination  192.168.0.0/24 --jump REJECT -p tcp  --reject-with tcp-reset
sudo iptables --insert CNI-ADMIN \
    --destination  192.168.0.0/24 --jump REJECT -p udp --reject-with icmp-port-unreachable
```

You can test the efficacy of these rules by running nmap, mtr, ping and any other probing utilities within a GitHub workflow.

```yaml
name: CI

on:
  pull_request:
    branches:
      - '*'
  push:
    branches:
      - master
      - main

jobs:
  specs:
    name: specs
    runs-on: actuated-4cpu-12gb
    steps:
      - uses: actions/checkout@v4
      - name: addr
        run: ip addr
      - name: route
        run: ip route
      - name: pkgs
        run: |
             sudo apt-get update && \
              sudo apt-get install traceroute mtr nmap netcat -qy
      - name: traceroute
        run: traceroute  192.168.0.101
      - name: Connect to ssh
        run: echo | nc  192.168.0.101 22
      - name: mtr
        run: mtr -rw  -c 1  192.168.0.101
      - name: nmap for SSH
        run: nmap -p 22  192.168.0.0/24
      - name: Ping router
        run: |
          ping -c 1  192.168.0.1
      - name: Ping 101
        run: |
          ping -c 1  192.168.0.101
```
