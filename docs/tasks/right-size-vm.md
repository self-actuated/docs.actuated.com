# Task: Right size a VM by profiling a job

Use-cases:

* Reduce costs by using smaller VMs that fit the workload better
* Increase density by running more jobs on the same hardware
* Improve performance bottlenecks by adding more resources when needed

In the blog post [Right sizing VMs for GitHub Actions](https://actuated.com/blog/right-sizing-vms-github-actions), we introduce the need for profiling (or metering) a running job in order to make sure the VM is the right size for the workload.

Alongside CPU load and RAM usage, vmmeter collects disk I/O, free disk space, network traffic, entropy, and open-file counts to help investigate performance bottlenecks.

See also: [Custom VM sizes](/examples/custom-vm-size/)

## Try it out

Add these steps at the start of the Linux job you want to profile:

```diff
name: ci
jobs:
  my-job-1:
    name: my-job-1
    runs-on: actuated-4cpu-12gb
    steps:
+       # vmmeter start
+       - uses: alexellis/setup-arkade@master
+       - uses: self-actuated/vmmeter-action@master
+       # vmmeter end
```

The `vmmeter-action` will run in the background and collect metrics about the job. Its *Post run action* will collect the metrics and upload them to the job's summary.

## Review profiles in the dashboard

Open **Profiling** in the [Actuated dashboard](https://dashboard.actuated.com/), select your organisation or personal account, and choose how many recent jobs to display. Compare runtime, allocated vCPUs, load averages, peak RAM usage, and disk usage across jobs.

[![Profiling page showing recent jobs with runtime, vCPUs, load averages, peak RAM, and disk usage](/images/dashboard/profiling.png)](/images/dashboard/profiling.png)
> The Profiling page compares resource usage across recent jobs. Select the screenshot to view it at full size.

Click **Details** beside a job for its full profile, including disk I/O, network traffic, and system metrics.

[![Job Details showing 4 vCPUs, 8.14 GB RAM, 1.09 GB peak RAM usage, and disk, network, and system metrics](/images/dashboard/profiling-details.png){ width="480" }](/images/dashboard/profiling-details.png)
> This build used a maximum of 1.09 GB of its 8.14 GB RAM allocation.

Low resource usage is a reason to try a smaller VM. Compare several representative runs, change the job's `runs-on` label, and check runtime and peak usage again before adopting the smaller size. See [Custom VM sizes](/examples/custom-vm-size/).

## Review profiles from the CLI

After [installing and authenticating actuated-cli](/tasks/cli/), use `profile` to inspect completed jobs from your terminal. Replace `inlets` with your GitHub organisation or personal account name. `--limit 5` shows the five most recent profiling snapshots:

```bash
actuated-cli profile inlets --limit 5
```

Example output:

```text
|------------|------------|--------------|------------------------------------------|---------|------|-----------|-------------------|---------------------|
|    AGE     |    REPO    | JOB/WORKFLOW |                 AGENT/VM                 | RUNTIME | VCPU | LOAD 1/5  |        RAM        |        DISK         |
|------------|------------|--------------|------------------------------------------|---------|------|-----------|-------------------|---------------------|
| 138h43m42s | inlets.dev | deploy       | openfaas-a102                            | 24s     |    4 | n/a/n/a   | 0.55/8.14GB (7%)  | 7.15/78.68GB (9%)   |
|            |            | publish      | cf4230a013cf8713a76ac471b62297a4fcc36cc8 |         |      |           |                   |                     |
| 138h44m6s  | inlets.dev | build        | openfaas-a102                            | 49s     |    4 | 0.3/0.08  | 0.90/8.14GB (11%) | 7.81/78.68GB (10%)  |
|            |            | publish      | 6d363791a2967d27834a24d263da91ca5d759509 |         |      |           |                   |                     |
| 144h54m6s  | inlets.dev | deploy       | openfaas-a102                            | 22s     |    4 | n/a/n/a   | 0.46/8.14GB (6%)  | 7.15/78.68GB (9%)   |
|            |            | publish      | e6f4197fd66354db106a747a138600e51019bb6d |         |      |           |                   |                     |
| 144h54m28s | inlets.dev | build        | openfaas-a102                            | 49s     |    4 | 0.27/0.06 | 0.90/8.14GB (11%) | 7.81/78.68GB (10%)  |
|            |            | publish      | 8e01e40597bdbacd70df049dee5eb82421fa69f6 |         |      |           |                   |                     |
| 1434h35m1s | inletsctl  | publish      | openfaas-a102                            | 4m13s   |    8 | 0.61/0.17 | 0.92/12.26GB (8%) | 12.33/78.68GB (16%) |
|            |            | publish      | cb3e51af370d94df71485954496ffe1c2baa1924 |         |      |           |                   |                     |
|------------|------------|--------------|------------------------------------------|---------|------|-----------|-------------------|---------------------|
```

`LOAD 1/5` shows the recorded one- and five-minute load averages. RAM and disk usage are shown against the VM's total allocation. `n/a` means a metric was unavailable, rather than zero.

For the full snapshot of a single job, add `--id JOB_ID`, replacing `JOB_ID` with its numeric GitHub Actions job ID. For structured output that a script or coding agent can read, add `--json`:

```bash
actuated-cli profile inlets --limit 5 --json
```

## Read the job summary

Here is an example from building a Linux Kernel:

```bash
Total RAM: 61.2GB
Total vCPU: 32
Load averages:
Max 1 min: 5.76 (18.00%)
Max 5 min: 1.34 (4.19%)
Max 15 min: 0.44 (1.38%)


RAM usage (10 samples):
Max RAM usage: 2.348GB


Max 10s avg RAM usage: 1.788GB
Max 1 min avg RAM usage: 1.233GB
Max 5 min avg RAM usage: 1.233GB


Disk read: 405.4MB
Disk write: 469.6MB
Max disk I/O inflight: 0
Free: 45.16GB	Used: 4.66GB	(Total: 52.52GB)


Egress adapter RX: 275.6MB
Egress adapter TX: 1.341MB


Entropy min: 256
Entropy max: 256


Max open connections: 23
Max open files: 1856
Processes since boot: 19819


Run time: 47s
```
