# Frequently Asked Questions (FAQ)

## How does it work?

Actuated has three main parts:

1. An agent installed on your Linux server or Apple Silicon Mac, which launches a fresh VM for each job.
2. A base image for the job VMs. Actuated supplies the Linux images; you prepare the macOS image using the agent's base-image tools.
3. A multi-tenant control plane operated by OpenFaaS Ltd, which schedules jobs and registers single-use runners with the repository running each job.

Each VM runs one job and is removed afterwards. Linux jobs use microVMs; macOS jobs use Apple's Virtualization framework.

![Conceptual flow of starting up a new ephemeral runner](images/conceptual.png)

> The Linux microVM lifecycle: the control plane requests a single-use runner on your server.

The official GitHub Actions runner registers using a short-lived registration token. The control plane encrypts that token with the intended agent's public key before sending it to the agent.

Actuated registers runners at repository scope for both organisation-owned and
personal repositories. In GitHub, check the repository’s **Settings → Actions →
Runners** while a job is running. A personal account does not need an organisation
runner pool.

Learn more: [Repository self-hosted runners API](https://docs.github.com/en/rest/actions/self-hosted-runners#create-a-registration-token-for-a-repository)

## Is Windows or macOS supported?

For GitHub Actions, Actuated supports both Linux and macOS runners:

| Job OS | Host | Base image |
| --- | --- | --- |
| Linux, x86_64 or Arm64 | A Linux host with KVM, including compatible VMs with nested virtualisation | Supplied and maintained by Actuated |
| macOS, Arm64 | An Apple Silicon Mac running macOS | Prepared by you using Actuated's base-image tools |

Windows runners and Intel Mac hosts are not supported. GitLab CI uses Linux runners.

Start with [Install the Linux Agent](install-agent.md) or [Install the macOS Agent](install-macos-agent.md).

## What do I need to prepare for macOS?

macOS is supported, with a different setup process from Linux:

* Use an Apple Silicon Mac with at least 16 GB RAM and enough free storage for the base image and disposable job VMs.
* [Prepare a base image](prepare-macos-base.md) from Apple's restore image. Actuated's tools can automate Setup Assistant and install the guest agent, Command Line Tools, and GitHub Actions runner.
* If your jobs need the full Xcode application or additional platform SDKs, [prepare an Xcode image](prepare-macos-base.md#add-xcode-into-the-base-image) and select it when installing the service. The default base includes Command Line Tools, not full Xcode. Each host uses one selected base image; jobs cannot choose another image through their runner label.
* Run the agent as a regular macOS user. The user's login keychain must be unlocked to start macOS VMs. For unattended recovery after reboot, the host needs automatic login, which FileVault prevents. With FileVault enabled, an operator must unlock the Mac and log in after a reboot. Review the [service setup and recovery requirements](install-macos-agent.md#5-install-the-service) before choosing a host.

Keep the host agent and base image current. The [installation guide](install-macos-agent.md#keep-the-agent-and-base-image-current) covers scheduled runner updates and updating the guest agent in an existing base image after a host-agent upgrade.

## How many macOS jobs can run on one Mac?

The macOS agent supports at most **two concurrent macOS job VMs per Mac**, subject to available CPU and RAM. Additional jobs wait for capacity. A larger Mac gives each job more resources; it does not increase this two-VM limit. Add Macs if you need more parallel macOS jobs.

## Glossary

* `VM` - a virtual machine used for one job, then removed. Linux jobs use microVMs; macOS jobs use macOS VMs on Apple Silicon.
* `MicroVM` - a lightweight Linux VM that is created by the Actuated Agent, and is destroyed after the build is complete. Common examples include [firecracker by AWS](https://firecracker-microvm.github.io/) and [Cloud Hypervisor](https://github.com/cloud-hypervisor/cloud-hypervisor)
* `Guest Kernel` - a Linux kernel that is used together with a Root filesystem to boot a MicroVM and run your CI workloads
* `Root filesystem` - the Linux guest image maintained by Actuated. macOS jobs use the base image prepared on the Mac instead.
* `Actuated` ('Control Plane') - a multi-tenant SaaS run by the actuated team responsible for scheduling job VMs to the Actuated Agent
* `Actuated Agent` - the software component installed on your Server which runs a job VM when instructed by Actuated
* `Actuated Server` ('Server') - a server on which the Actuated Agent has been installed, where your builds will execute.

## How does actuated compare to a self-hosted runner?

A self-hosted runner is a machine on which you've installed and registered the a GitHub runner.

Quite often these machines suffer from some, if not all of the following issues:

* They require several hours to get all the required packages correctly installed to mirror a hosted runner
* You never update them out of fear of wasting time or breaking something which is working, meaning your supply chain is at risk
* Builds clash, if you're building a container image, or running a KinD cluster, names will clash, dirty state will be left over

We've heard in user interviews that the final point of dirty state can cause engineers to waste several days of effort chasing down problems.

Actuated uses a one-shot VM that is destroyed immediately after a build is completed.

## Who is actuated for?

actuated is primarily for software engineering teams who are currently using GitHub Actions or GitLab CI.

* You can outsource your CI infrastructure to the actuated team
* You'll get VM-level isolation, with no risks of side-effects between builds
* You can run on much faster hardware
* You'll get insights on how to fine-tune the performance of your builds
* And save a significant amount of money vs. larger hosted runners if you use 10s or 100s of thousands of minutes per month

For GitHub Actions, you can use a GitHub organisation or personal account.
[Install the Actuated GitHub App and request account approval](register.md);
Actuated creates disposable runners for jobs in the repositories you select.

## Is there a sponsored subscription for Open Source projects?

We have a sponsored program with the CNCF and Ampere for various Open Source projects, you can find out more here: [Announcing managed Arm CI for CNCF projects](https://actuated.com/blog/arm-ci-cncf-ampere).

Sponsored projects are required to [add our GitHub badge](/images/actuated-badge.png) to the top of their README file for each repository where the actuated is being used, along with any other GitHub badges such as build status, code coverage, etc.

```md
[![Arm CI sponsored by Actuated](https://img.shields.io/badge/SA_actuated.com-004BDD)](https://actuated.com/)
```

or

```html
<a href="https://actuated.com/"><img alt="Arm CI sponsored by Actuated" src="https://docs.actuated.com/images/actuated-badge.png" width="120px"></img></a>
```

For an example of what this would look like, see the [inletsctl project README](https://github.com/inlets/inletsctl).

## What kind of machines do I need for the agent?

For Linux jobs, use a bare-metal Linux host or a VM with KVM and nested virtualisation. See [Provision a Server](provision-server.md).

For macOS jobs, use an Apple Silicon Mac running macOS. Check the [macOS host requirements](install-macos-agent.md#1-prepare-the-host), including RAM, storage, and the service user's login requirements.

## When will Jenkins, GitLab CI, BitBucket Pipeline Runners, Drone or Azure DevOps be supported?

Support for GitHub Actions and GitLab CI is available.

Unfortunately, other CI systems tend to expect runners to be available indefinitely, which is an anti-pattern. Why? They gather side-effects and often rely on the insecure use of Docker in Docker, privileged containers, or mounting the Docker socket.

If you'd like to migrate to GitHub Actions, or GitLab CI, feel free to reach out to us for help.

## Is GitHub Enterprise supported?

GitHub.com's Pro, Team and Enterprise Cloud plans are supported.

[GitHub Enterprise Server (GHES)](https://docs.github.com/en/enterprise-server@3.5/admin/overview/about-github-enterprise-server) is a self-hosted version of GitHub and requires additional onboarding steps. Please reach out to us if you're interested in using actuated with your installation of GHES.

## What kind of access is required to my GitHub account? { #what-kind-of-access-is-required-to-my-github-organisation }

GitHub Apps provide fine-grained privileges, access control, and event data.

Actuated integrates with GitHub using a [GitHub App](https://docs.github.com/en/developers/apps/getting-started-with-apps/about-apps).

The actuated GitHub App will request:

* Administrative access to add/remove GitHub Actions Runners to individual repositories
* Events via webhook for Workflow Runs and Workflow Jobs

Did you know? The actuated service **does not have any access to your code** or private or public repositories.

## Can GitHub's self-hosted runner be used on public repos?

Actuated VMs can be used with public repositories, however the standard self-hosted runner when used stand-alone, with Docker, or with Kubernetes cannot.

The GitHub team recommends only running their self-hosted runners on private repositories.

Why?

I took some time to ask one of the engineers on the GitHub Actions team.

> With the standard self-hosted runner, a bad actor could compromise the system or install malware leaving side-effects for future builds.

He replied that it's difficult for maintainers to secure their repos and workflows, and that bad actors could compromise a runner host due to the way they run multiple jobs, and are not a fresh environment for each build. It may even be because a bad actor could scan the local network of the runner and attempt to gain access to other systems.

If you're wondering whether containers and Pods are a suitable isolation level, we would recommend against this since it usually involves one of either: mounting a docker socket (which can lead to escalation to root on the host) or running Docker In Docker (DIND) which requires a privileged container (which can lead to escalation to root on the host).

So, can you use actuated on a public repo?

Our contact at GitHub stated that through VM-level isolation and an immutable VM image, the primary concerns is resolved, because there is no way to have state left over or side effects from previous builds.

Actuated fixes the isolation problem, and prevents side-effects between builds. We also have specific iptables rules in the [troubleshooting guide](/troubleshooting) which will isolate your runners from the rest of the network.

## Can I use the containers feature of GitHub Actions?

For Linux jobs, yes. It is not required, and may make it harder to debug your builds. We prefer and recommend running on the host directly, which gives better performance and a simpler experience. Common software and packages are already within the root filesystem, and can be added with `setup-X` actions, or `arkade get` or `arkade system install`.

GitHub Action's [Running jobs in a container](https://docs.github.com/en/actions/using-jobs/running-jobs-in-a-container) feature is supported, as is Docker, Buildx, Kubernetes, KinD, K3s, eBPF, etc.

On macOS, use native steps and actions that support macOS. GitHub's Docker container actions, job containers (`container:`), and service containers (`services:`) [require a Linux runner](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/run-jobs-in-a-container).

Example of running commands with the `docker.io/node:latest` image.

```yaml
jobs:
  specs:
    name: test
    runs-on: actuated-4cpu-12gb
    container:
      image: docker.io/node:latest
      env:
        NODE_ENV: development
      ports:
        - 3000
      options: --cpus 1
    steps:
      - name: Check for dockerenv file
        run: node --version
```

## How many builds does a single actuated VM run?

When a VM starts up, it runs the GitHub Actions Runner ephemeral (aka one-shot) mode, so in can run at most one build. After that, the VM will be destroyed.

See also: [GitHub: ephemeral runners](https://docs.github.com/en/actions/hosting-your-own-runners/autoscaling-with-self-hosted-runners#using-ephemeral-runners-for-autoscaling)

## How are VMs scheduled?

VMs are placed efficiently across your Actuated Servers using a scheduling algorithm based upon the amount of RAM reserved for the VM.

Autoscaling of VMs is automatic. Let's say that you had 10 jobs pending, but given the RAM configuration, only enough capacity to run 8 of them? The second two would be queued until capacity one or more of those 8 jobs completed.

If you find yourself regularly getting into a queued state, there are three potential changes to consider:

1. Using Actuated Servers with more RAM
2. Allocated less RAM to each job
3. Adding more Actuated Servers

The plan you select will determine how many Actuated Servers you can run, so consider 1. and 2. before 3.

## Do I need to auto-scale the Actuated Servers?

Please read the section "How are VMs scheduled".

Auto-scaling Pods or VMs is a quick, painless operation that makes sense for customer traffic, which is generally unpredictable and can be very bursty.

GitHub Actions tends to be driven by your internal development team, with a predictable pattern of activity. It's unlikely to vary massively day by day, which means autoscaling is less important than with a user-facing website.

In addition to that, bare-metal servers can take 5-10 minutes to provision and may even include a setup fee or monthly commitment, meaning that what you're used to seeing with Kubernetes or AWS Autoscaling Groups may not translate well, or even be required for CI.

If you are cost sensitive, you should review the options under [Provision a Server section](/provision-server).

Depending on your provider, you may also be able to hibernate or suspend servers on a cron schedule to save a few dollars. Actuated will hold jobs in a queue until a server is ready to take them again.

## What do I need to change in my workflows to use actuated?

Set `runs-on` to the label for the job's operating system, architecture, CPU, and RAM:

```yaml
# Linux on Intel or AMD
runs-on: actuated-4cpu-16gb

# Linux on Arm64
runs-on: actuated-arm64-4cpu-16gb

# macOS on Apple Silicon
runs-on: actuated-macos-arm64-4cpu-8gb
```

These are alternative labels for separate jobs. Your actions and build tools must support the selected OS. For macOS, prepare the host's base image with the tools and Xcode version your jobs require; changing `runs-on` does not install them.

## Is 64-bit Arm supported?

Yes, actuated is built to run on both Intel/AMD and 64-bit Arm hosts, check your subscription plan to see if 64-bit Arm is included. This includes a Raspberry Pi 4B, AWS Graviton, Oracle Cloud Arm instances and potentially any other 64-bit Arm instances which support virtualisation.

## What's in the VM image and how is it built?

Actuated builds and publishes Linux images with the GitHub Actions runner, common build tools, and support for Docker and Kubernetes. The current agent defaults to Ubuntu 26.04 on x86_64 and Arm64. Existing agents can use an older or explicitly selected image; check your agent's configuration when upgrading.

For macOS, you [prepare the base image](prepare-macos-base.md) from Apple's restore image, then add the tools and optional Xcode installation your builds need. Actuated does not distribute a macOS image. The agent creates a disposable clone of your selected base for each job.

## What Kernel version is being used?

For Linux microVMs, the Firecracker team [provides guest configurations](https://github.com/firecracker-microvm/firecracker/tree/master/resources/guest_configs) which Actuated uses as a starting point.

Current Linux images use kernel 6.1.90 on x86_64 and Arm64. Older or custom images can use a different kernel; run `uname -r` in a job to check the image actually in use.

These Linux kernel details do not apply to macOS job VMs, which run the macOS version in the selected base image.

### Where are the Kernel headers / includes?

!!! Warning
    The following command is only designed for off the shelf cloud image builds of Ubuntu server, and will not work on actuated.

    ```bash
    apt-get install linux-headers-$(uname -r)
    ```

For actuated, you'll need to take a different approach to build a DKMS or kmod module for your Kernel.

Add [self-actuated/get-kernel-sources](https://github.com/self-actuated/get-kernel-sources) to your workflow and run it before your build step.

```yaml
      - name: Install Kernel headers
        uses: self-actuated/get-kernel-sources@v1
```

An `if` statement can be added to the block, if you also run the same job on various other types of runners outside of actuated.

### Where is the Kernel configuration?

You can run a job to print out or dump the configuration from proc, or from /boot/.

Just create a new job, or an SSH debug session and run:

```bash
sudo modprobe configs
cat /proc/config.gz | gunzip > /tmp/config

# Look for a specific config option
cat /tmp/config | grep "CONFIG_DEBUG_INFO_BTF"
```

## How easy is it to debug a runner?

For Linux jobs, [connect over SSH](tasks/debug-ssh.md) to inspect the running job and its environment.

For macOS, use the GitHub workflow logs for build failures and the [macOS agent service commands](install-macos-agent.md#6-verify-the-installation) for host and service diagnostics. The Linux SSH debugging guide does not apply to macOS VMs.

## How can an actuated runner get IAM permissions for AWS?

If you need to publish images to Amazon Elastic Container Registry (ECR), you can either assign a role to any EC2 bare-metal instances that you're using with actuated, or use GitHub's built-in OpenID Connect support.

Web Identity Federation means that a job can assume a role within AWS using Secure Token Service (STS) without needing any long-lived credentials.

Read more: [Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

## Comparison to other solutions

Feel free [to book a call with us](register.md#book-a-call-with-us) if you'd like to understand this comparison in more detail.

| Solution                     | Isolated VM          | Speed       | Efficient spread of jobs | Safely build public repos? | 64-bit Arm support | Maintenance required      | Cost                      |
|------------------------------|----------------------|-------------|--------------------------|----------------------------|---------------|---------------------------|---------------------------|
| actuated.com                 | :material-check-all: | Bare-metal  | :material-check-all:     | :material-check-all:       | Yes           | Very little               | Fixed monthly cost        |
| Hosted runners               | :material-check-all: | Poor        | :material-check-all:     | :material-check-all:       | None          | Free minutes in plan `*` | Per build minute          |
| Standard self-hosted runners | :material-close:     | Good        | :material-close:         | :material-close:           | DIY           | Manual setup and updates  | OSS plus management costs |
| actions-runtime-controller   | :material-close:     | Varies `*` | :material-close:         | :material-close:            | DIY           | Very involved             | OSS plus management costs |

> `1` actions-runtime-controller requires use of separate build tools such as Kaniko, which break the developer experience of using `docker` or `docker-compose`. If Docker in Docker (DinD) is used, then there is a severe performance penalty and security risk.

> `2` Builds on public GitHub repositories are free with the standard hosted runners, however private repositories require billing information, after the initial included minutes are consumed.

You can only get VM-level isolation from either GitHub hosted runners or Actuated. Standard self-hosted runners have no isolation between builds and actions-runtime-controller requires either a Docker socket to be mounted or Docker In Docker (a privileged container) to build and run containers.

### How does actuated compare to a actions-runtime-controller (ARC)?

[actions-runtime-controller (ARC)](https://github.com/actions-runner-controller/actions-runner-controller) describes itself as "still in its early stage of development". It was created by an individual developer called [Yusuke Kuoka](https://github.com/mumoshu), and now receives updates from GitHub's team, after having been adopted into the [actions GitHub Organisation](https://github.com/actions/actions-runner-controller).

Its primary use-case is scale GitHub's self-hosted actions runner using Pods in a Kubernetes cluster. ARC is self-hosted software which means its setup and operation are complex, requiring you to create an properly configure a GitHub App along with its keys. For Actuated, install the GitHub App and [request account approval](register.md#request-approval), then install the agent on each host using automatic enrolment.

If you're running `npm install` or `maven`, then this may be a suitable isolation boundary for you.

The default mode for ARC is a reuseable runner, which can run many jobs, and each job could leave side-effects or poison the runner for future job runs.

If you need to build a container, in a container, on a Kubernetes node offers little isolation or security boundary.

What if ARC is configured to use "rootless" containers? With a rootless container, you lose access to "root" and `sudo`, both of which are essential in any kind of CI job. Actuated users get full access to root, and can run `docker build` without any tricks or losing access to `sudo`. That's the same experience you get from a hosted runner by GitHub, but it's faster because it's on your own hardware.

You can even run minikube, KinD, K3s and OpenShift with actuated without any changes.

ARC runs a container, so that should work on any machine with a modern Kernel, however actuated runs a VM, in order to provide proper isolation.

That means ARC runners can run pretty much anywhere, but actuated runners need to be on a bare-metal machine, or a VM that supports nested virtualisation.

See also: [Where can I run my agents?](/provision-server)

### Doesn't Kaniko fix all this for ARC?

[Kaniko](https://github.com/GoogleContainerTools/kaniko), by Google is an open source project for building containers. It's usually run as a container itself, and usually will require root privileges in order to mount the various filesystems layers required.

See also: [Root user inside a container is root on the host](https://suraj.io/post/root-in-container-root-on-host/)

If you're an ARC user and for various reasons, cannot migrate away to a more secure solution like actuated, Kaniko may be a step in the right direction. Google Cloud users could also create a dedicated node pool with gVisor enabled, for some additional isolation.

However, it can only build containers, and still requires root, and itself is often run in Docker, so we're getting back to the same problems that actuated set out to solve.

In addition, Kaniko cannot and will not help you to run that container that you've just built to validate it to run end to end tests, neither can it run a KinD cluster, or a Minikube cluster.

## Do we need to run my Actuated Servers 24/7?

Let's say that you wanted to access a single 64-bit Arm runner to speed up your Arm builds from [33 minutes to < 2 minutes like in this example](https://blog.alexellis.io/blazing-fast-ci-with-microvms/).

The two cheapest options for 64-bit Arm hardware would be:

* Buy a Mac Mini M1, host it in your office or a co-lo with Asahi Linux installed. That's a one-time cost and will last for several years.
* Or you could rent an AWS a1.metal by the hour from AWS with very little up front cost, and pay for the time you use it.

In both cases, we're not talking about a significant amount of money, *however we are sometimes asked about whether Actuated Servers need to be running 24/7*.

The answer if that it's a trade-off between cost and convenience. We recommend running them continually, however you can turn them off when you're not using them if you think it is worth your time to do so.

If you only needed to run Arm builds from 9-5pm, you could absolutely delete the VM and re-create it with a cron job, just make sure you restore the required files from the original registration of the agent. You may also be able to "suspend" or "hibernate" the host at a reduced cost, this depends on the hosting provider. Feel free to reach out to us if you need help with this.

## Is there GPU support?

GPU passthrough is available for Linux jobs on supported hosts, for both GitHub Actions and GitLab CI. The guide below covers this Linux setup.

See also: [Accelerate GitHub Actions with dedicated GPUs](https://actuated.com/blog/gpus-for-github-actions)

## Can Virtual Machines be launched within a GitHub Action?

For Linux jobs, it is possible to launch a Virtual Machine (VM) with KVM from within a Firecracker MicroVM. These KVM examples do not apply to macOS job VMs.

Use-cases may include: building and snapshotting VM images, running Packer, launching VirtualBox and Vagrant, accelerating the Android emulator, building packages for NixOS and other testing which requires KVM.

Follow an example build that uses Firecracker within a GitHub Action: [How to run a KVM guest in your GitHub Actions](https://actuated.com/blog/kvm-in-github-actions)

At time of writing, only Intel and AMD CPUs support nested virtualisation.

What about Arm? According to our contacts at Ampere, the latest versions of Arm hardware have some support for nested virtualisation, but the patches for the Linux Kernel are not ready.

## Can I use a VM for an actuated server instead of bare-metal?

For Linux hosts, if `/dev/kvm` is available within the VM, or the VM can be configured so that nested virtualisation is available, then you can use a VM as an actuated server. Any VMs that are launched for CI jobs will be launched with nested virtualisation, and will have some additional overheads compared to a bare-metal server.

For macOS jobs, use an Apple Silicon Mac running macOS as described in the [macOS installation guide](install-macos-agent.md).

See also: [Provision a server](/provision-server)

## Is Actuated free and open-source?

On Linux, Actuated uses the [Firecracker project](https://github.com/firecracker-microvm/firecracker) to launch MicroVMs to isolate jobs during CI. Firecracker is an open source Virtual Machine Manager used by Amazon Web Services (AWS) to run serverless-style workloads for AWS Lambda.

Actuated is a commercial B2B product and service created and operated by OpenFaaS Ltd.

[Read the End User License Agreement (EULA)](https://github.com/self-actuated/actuated/blob/master/EULA.md)

The website and documentation are available on GitHub and we plan to release some open source tools in the future to improve customer experience.

## Is there a risk that we could get "locked-in" to actuated?

No, you can move back to either hosted runners (pay per minute from GitHub) or self-managed self-hosted runners at any time. Bear in mind that actuated solves painful issues with both hosted runners and self-managed self-hosted runners.

## Why is the brand called "actuated" and "selfactuated"?

The name of the software, product and brand is: "actuated". In some places "actuated" is not available, and we liked "selfactuated" more than "actuatedhq" or "actuatedio" because it refers to the hybrid experience of self-hosted runners.

## Privacy policy & data security

Actuated is a managed service operated by OpenFaaS Ltd, registered company number: 11076587.

It has both a Software as a Service (SaaS) component ("control plane") aka ("Actuated") and an agent ("Actuated Agent"), which runs on a Server supplied by the customer ("Customer Server").

### Data storage

The control-plane of actuated collects and stores the following data in a database hosted and managed by [DigitalOcean LLC](https://www.digitalocean.com/).

* Job events for GitHub repositories where a label of "actuated*" is found, including:
    * GitHub account owner (organisation name or personal username)
    * Repository name
    * Actor name for each job
    * Build name
    * Build start / stop time
    * Build status

Job events are used to schedule queued jobs to servers, to provide technical support, and for insights and reports available within the actuated dashboard.

The following is collected from agents:

* Agent version
* Hostname & uptime
* Platform information - Operating System and architecture
* System capacity - total and available RAM & CPU

In addition, for support requests, we may need to collect the logs of the actuated agent process remotely from:

* VMs launched for jobs, stored at `/var/log/actuated/`

This information is required to operate the control plane including scheduling of VMs and for technical support.

**Metrics from servers**

The agent exposes a number of metrics in Prometheus format, which are used by the actuated team to monitor the health and reliability of your servers, which has a 14 day retention policy. This data is stored by [Grafana Labs](https://grafana.com) on their hosted [Grafana Cloud](https://grafana.com/products/cloud/) product:

* Number of jobs runner per server
* System load average
* Free RAM
* Egress counters - i.e. RX/TX bytes
* Disk usage counters

Upon cancelling a subscription, a customer may request that their data is deleted. In addition, they can uninstall the GitHub App from the organisation or personal account where it was installed, and deactivate the GitHub OAuth application used to authenticate to the Actuated Dashboard.

### Data security & encryption

TLS is enabled on the actuated control plane, the dashboard and on each agent. The TLS certificates have not expired and and have no known issues.

Each customer is responsible for hosting their own Servers and installing appropriate firewalls or access control.

Each Customer Server requires a unique token which is encrypted using public key cryptography, before being shared with OpenFaaS Ltd. The agent submits these details during automatic enrolment; customers do not need to send the token or an enrolment file manually.

Traffic between the control plane and Customer Server is only made over HTTPS, using TLS encryption and API tokens. In addition, the token required for GitHub Actions is double encrypted with an RSA key pair, so that only the intended agent can decrypt and use it. These tokens are short-lived and expire after 59 minutes.

Event data recorded from GitHub Actions is stored and used to deliver quality of service and scheduling. This data is stored on a server managed by DigitalOcean LLC in the United Kingdom. The control plane is hosted with Linode LLC in the United Kingdom.

No data is shared with third parties.

### Software Development Life Cycle

* A Version Control System (VCS) is being Used - GitHub is used by all employees to store code
* Only Authorized Employees Access Version Control - multiple factor authentication (MFA) is required by all employees
* Only Authorized Employees Change Code - no changes can be pushed to production without having a pull request approval from senior management
* Production Code Changes Restricted - Only authorized employees can push orm make changes to production code
* All changes are documented through pull requests tickets and commit messages
* Vulnerability management - vulnerability management is provided by GitHub.com. Critical vulnerabilities are remediated in a timely manner

Terminated Employee Access Revoked Within One Business Day - all access to source control management and production systems is revoked within one business day of an employee leaving the company.

Access to corporate network, production machines, network devices, and support tools requires a unique ID. This ID is only issued to employees and is revoked upon termination.

Policies Cover Employee Confidentiality - OpenFaaS Ltd policies require employees to keep confidential any information they learn while handling customer data.

### Contact Information Available to Customers

OpenFaaS Ltd has provided an email address in a customer-accessible support documentation where support contact information is readily available. Users are encouraged to contact appropriate OpenFaaS Ltd if they become aware of items such as operational or security failures, incidents, system problems, concerns, or other issues/complaints.

### Reliability and uptime

Authorized users have access to centralised logging endpoints, to query the logs of the Actuated agent installed on Customer Servers, ad-hoc, for the purpose of support and troubleshooting.

Authorized users have access to alerts, dashboards and may use this data to improve the service, or to proactively contact customers when there is a suspected issue.

Centralised monitoring and metrics gathered from the control plane have a 14-day retention period, after which data is automatically deleted.
