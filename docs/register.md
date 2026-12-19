# Register your GitHub account

Use Actuated with a GitHub organisation or personal account. After checkout,
install the GitHub App and email us for account approval. Agent enrolment is
automatic once your account is approved.

<picture>
  <source media="(max-width: 600px)" srcset="/images/onboarding-steps-mobile.svg">
  <img src="/images/onboarding-steps.svg" alt="Checkout, install the GitHub App, email your GitHub account name for one-time approval, then install and automatically enrol your agent.">
</picture>

## What you'll need

* A GitHub organisation or personal account with repositories to build.
* Permission to install the Actuated GitHub App on that account.
* A Linux server or an Apple Silicon Mac for your runners.

## Choose your subscription

[Choose a plan and check out](https://actuated.com/pricing/). Keep the licence
key from your purchase email for the agent installation.

## Install the GitHub App

Read the [Actuated EULA](https://github.com/self-actuated/actuated/blob/master/EULA.md)
before installing the app or running the agent.

1. Open the [Actuated GitHub App](https://github.com/apps/self-actuated) and click **Install**.
2. Select your **organisation or personal account**.
3. Choose all repositories or the specific repositories you want to use with Actuated.
4. Confirm the installation. Repeat for each GitHub account you want to use.

You can change repository access later in the installed app's settings on GitHub.

## Request approval

After checkout and app installation, email [contact@openfaas.com](mailto:contact@openfaas.com)
with your **GitHub organisation name or personal account name**. Include each
account you want to use, and identify the subscription if it was purchased
using a different email address.

We'll confirm approval and send your **Account API Token** and **controller URL**.
For Linux, use the Account API Token as `TOKEN`. For macOS, use the same token
as `ACTUATED_ENROLL_TOKEN` and the supplied controller URL as `ACTUATED_CONTROLLER`.

This is the one manual approval step; you do not need to send us an enrolment
YAML file for each server.

## Install your agents

Once approved, follow the installation guide for your hosts:

* [Linux: install and automatically enrol an agent](install-agent.md#auto-enrollment).
* [macOS: prepare your base image and automatically enrol the agent](install-macos-agent.md).

Then [run a Linux test build](test-build.md), or use the
[test workflow in the macOS guide](install-macos-agent.md#7-run-a-test-job).

## Book a call with us

A call is optional. If you would like help choosing hardware or sizing your
runners, [talk to us](https://forms.gle/8XmpTTWXbZwWkfqT6).
