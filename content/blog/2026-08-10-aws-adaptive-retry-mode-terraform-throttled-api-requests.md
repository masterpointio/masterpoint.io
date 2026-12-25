---
visible: true
draft: false
title: "Using AWS Adaptive Retry Mode with Terraform for Throttled API Requests"
metaTitle: "Terraform AWS API Throttling: Fix Rate Exceeded Errors"
author: Yangci Ou
slug: aws-adaptive-retry-mode-terraform-throttled-api-requests
date: 2026-08-10
date_modified: 2026-12-24
description: "Terraform failing with Rate exceeded or ThrottlingException? Learn how to confirm AWS API throttling and fix it with adaptive retry mode."
image: /img/updates/aws-adaptive-retry-mode-terraform/aws-adaptive-retry-mode.png
callout: "<p>👋 <b>Running into IaC performance issues at your organization?</b> <a href='/contact'>Get in touch</a>, we're the experts at helping organizations ship infrastructure fast and we'd love to chat!"
---

<h2>Table of Contents</h2>

- [Why Terraform Hits AWS API Rate Limits](#why-terraform-hits-aws-api-rate-limits)
- [How to Confirm AWS Is Throttling Terraform](#how-to-confirm-aws-is-throttling-terraform)
- [Ways to Fix Terraform Rate Exceeded Errors](#ways-to-fix-terraform-rate-exceeded-errors)
- [Standard Mode, Where Every Request Backs Off Naively](#standard-mode-where-every-request-backs-off-naively)
- [Adaptive Mode, so the Client Paces Itself When Throttling is Detected](#adaptive-mode-so-the-client-paces-itself-when-throttling-is-detected)
  - [Why Not Just Raise Max Retries?](#why-not-just-raise-max-retries)
  - [Why Not Just Lower Parallelism?](#why-not-just-lower-parallelism)
  - [Why Not Just Skip the Refresh?](#why-not-just-skip-the-refresh)
  - [Why Not Split the Monolithic Root Module?](#why-not-split-the-monolithic-root-module)
- [Enable It in the TF Provider Block, Not the Environment](#enable-it-in-the-tf-provider-block-not-the-environment)
- [Don't Apply It Everywhere](#dont-apply-it-everywhere)

## Why Terraform Hits AWS API Rate Limits

If your Terraform or OpenTofu run fails with `api error Throttling: Rate exceeded` or `ThrottlingException: Rate exceeded`, you're hitting AWS API rate limits. A plan that crawls for no obvious reason can be the same problem, with the provider retrying behind the scenes.

AWS caps how quickly you can call its APIs, and Terraform calls them a lot. A normal plan reads every resource in your state back from AWS, so a large root module can hit those caps even when nothing in your code changed.

By default, Terraform's AWS provider retries each throttled request with jittered exponential backoff, which spreads the retries out but never slows down how fast new requests go out. With Terraform's parallelism, the client as a whole keeps slamming AWS' API, so the operation drags on and can burn through `max_retries`, erroring out or timing out entirely. Adaptive retry mode adds a client-wide rate limiter that paces requests once it detects throttling. We'll dig into this functionality below.

## How to Confirm AWS Is Throttling Terraform

Throttling is easy to miss because the provider retries quietly, so all you may see is a slow plan. Turn on [debug logging](https://developer.hashicorp.com/terraform/internals/debugging) with `TF_LOG=DEBUG` and grep the output for keywords like `throttl`, `rate exceed`, or `RequestLimitExceeded`.

If you get matches, the surrounding log lines show which AWS service and operation is being throttled. Debug logs can contain sensitive values, so don't commit or share them.

To see how much time throttling is costing you, [trace the run with OpenTelemetry](/blog/debugging-slow-terraform-opentofu-runs-opentelemetry-traces/).

## Ways to Fix Terraform Rate Exceeded Errors

| Fix                                                                            | Use it when                                                      | Trade-off                                         |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------- | ------------------------------------------------- |
| [Adaptive retry mode](#enable-it-in-the-tf-provider-block-not-the-environment) | One or two AWS services keep throttling you                      | Can slow other requests made by the same provider |
| [Lower `-parallelism`](#why-not-just-lower-parallelism)                        | You need a run to get through right now                          | Slows every resource, not just the throttled ones |
| [`-refresh=false`](#why-not-just-skip-the-refresh)                             | It's urgent and you're sure nothing changed outside of Terraform | The plan can miss drift and be wrong              |
| Request a higher limit from AWS                                                | The limit can be raised                                          | AWS can say no, or not raise it enough            |
| [Split the monolithic root module](#why-not-split-the-monolithic-root-module)  | One state file holds hundreds or thousands of resources          | It's a refactor, not a quick fix                  |

Adaptive retry mode is usually the best place to start, since it's a one-line change that targets the throttling itself. The rest of this article covers how it works, how to scope it, and when not to use it.

## Standard Mode, Where Every Request Backs Off Naively

By default, the [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) (via the AWS SDK underneath it) retries every [throttled and rate-limited API request with exponential backoff](https://github.com/hashicorp/terraform-provider-aws/blob/main/docs/retries-and-waiters.md#default-aws-go-sdk-retries). If your Terraform or OpenTofu operation is drowning in `ThrottlingException` or `Rate exceeded` errors, it is not because TF forgot to back off.

The default _standard_ retry mode backs off **per request**: each throttled call waits with a jitter, with no awareness of what any other in-flight request is doing. Terraform runs a default `-parallelism` of 10 resource operations at once, and each operation is rarely a single API call (the create or update, the read-back to refresh state, a polling waiter checking for completion). While one request sleeps through its backoff, nine others are firing fresh calls, and expired backoffs re-collide with new traffic. In an enterprise setting, with multiple operations running at once from multiple systems, this compounds!

Here's what that looks like in practice. In this OpenTelemetry trace of a plan in standard mode, most resources refresh in under a second or a few seconds. But a single `aws_route53_record` read, stuck retrying against Route 53's account-wide API rate limit (five requests per second at the time; [AWS has since raised it](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/throttling-api-requests.html#request-rate-token-bucket-sizes-and-refill-rates)), took nearly 3 minutes, which was more than 60% of the whole plan's execution time.

![OpenTelemetry trace of a TF plan in standard retry mode: one throttled aws_route53_record read takes 2m 55s, 62.7% of the total execution time, while neighboring resources finish in seconds](/img/updates/opentofu-exclude-flag-performance-bottlenecks/opentelemetry-traces-route53.png "With standard retries, a single Route 53 record read spent almost 3 minutes backing off and retrying against the rate limit.")

## Adaptive Mode, so the Client Paces Itself When Throttling is Detected

[Adaptive mode](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html) keeps everything standard mode does and adds the missing piece, which is a client-side rate limiter that watches for throttling responses and dials the client's send rate up or down accordingly, hence the name "adaptive". **When throttles appear, it cuts the rate and paces all requests from the Terraform Provider to avoid errors from rate limits, instead of blindly firing AWS API requests.**

- Without this, requests keep getting retried and throttled since the naive backoff never accounts for the other in-flight calls, so the operation drags on far longer than it should. Eventually it burns through `max_retries` and **errors out the whole run, or times out before it ever finishes**.

![Send rate versus the service throttle limit: standard mode stays above it all run and most requests come back throttled, while adaptive mode cuts the rate after the first burst and settles just under it](/img/updates/aws-adaptive-retry-mode-terraform/standard-vs-adaptive-retry-masterpoint.svg "Standard mode never adapts its send rate; adaptive mode paces the client under the limit once throttling is detected. Shapes are illustrative, not from a real run.")

As the [AWS SDKs and Tools documentation on retry behavior](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html) puts it, adaptive mode "can delay or block the _initial_ request, not just retries, when throttling is detected." The client's own sending is governed at the source.

[AWS recommends adaptive mode](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html) if "your client targets a single resource (for example, one DynamoDB table) and you expect frequent throttling responses. This is common in automated workflows, batch processors, or AI workloads that call a single API operation at high volume."

A big Terraform operation against API rate-capped services fits that description well. Think a monolithic root module ([terralith](https://masterpoint.io/blog/terralith-monolithic-terraform-architecture/)) with hundreds of [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html) roles and policies, thousands of [ALB listener rules](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-limits.html) where every rule is a resource whose refresh hammers the ELB Describe APIs, or [Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/throttling-api-requests.html#request-rate-token-bucket-sizes-and-refill-rates), which caps you at 10 sustained API requests per second _per account_, with bursts of up to 50. **You should always request a Service Quotas increase first, but for limits like these, sometimes it gets denied or doesn't buy you enough headroom.**

### Why Not Just Raise Max Retries?

It's tempting to just bump max retries ([`max_retries`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs#max_retries-1)), which controls how many times the provider re-attempts a failed AWS API call before giving up, but that doesn't fix anything. If you're not addressing the throttling itself, a request that gets rate limited on attempt #3 gets rate limited on attempt #30 too, since nothing about how you're sending has changed. All you've done is make the operation take longer before it fails. Adaptive mode is different because it slows down how fast the requests go out in the first place.

### Why Not Just Lower Parallelism?

The other knob is [`-parallelism`](https://developer.hashicorp.com/terraform/cli/commands/apply#parallelism-n), dropped from the default of 10 to 2 or 3 so fewer requests are in flight. That does reduce throttling, but it's a blunt instrument since parallelism is **global** while throttling almost never is. It's usually one or two API surfaces hitting their limits while everything else in the root module is perfectly fine, so **turning parallelism down slows every resource in the run to accommodate a small slice of it**, on every run, whether throttling shows up that day or not. Adaptive mode only kicks in once throttling is actually observed, and with provider aliases (more on that below) you can scope it to just the resources prone to rate limits while everything else runs at full speed. If you need to establish that throttling is the bottleneck before changing retry behavior, [OpenTofu's `-exclude` flag can prove it](https://masterpoint.io/blog/using-opentofu-exclude-flag-isolate-performance-bottlenecks/).

### Why Not Just Skip the Refresh?

Running with [`-refresh=false`](https://developer.hashicorp.com/terraform/cli/commands/plan#refresh-false) stops Terraform from reading every resource back from AWS before it plans, which removes most of the API requests. It also means Terraform ignores anything that changed outside of it, so the plan can be incomplete or wrong. That can be acceptable to get an urgent change out, but **don't make it your pipeline's default**, or you'll stop detecting drift.

### Why Not Split the Monolithic Root Module?

You should! If you're running a [terralith](https://masterpoint.io/blog/terralith-monolithic-terraform-architecture/), we recommend breaking it up. Smaller root modules read fewer resources per plan, which makes this the best long-term fix for throttling. They also keep changes isolated. Each service's resources live and change together, so a change to service A won't unexpectedly affect service B, and teams don't block each other on a single state file.

It's a refactor that takes time, though, and it doesn't raise the limit. Several small root modules running at once still share the same account-level cap. Adaptive mode helps while you do that work, and for the services that stay throttled afterwards.

## Enable It in the TF Provider Block, Not the Environment

You _can_ switch modes with the `AWS_RETRY_MODE` environment variable or the shared AWS config file, since the provider honors both.

<u>**We would recommend using the provider block, not the environment variable.**</u>

An env var is invisible in code & reviews, lives outside version control, and applies to **everything** in that process and shell: every provider configuration in the run, and even the AWS CLI in the same CI job. That's the opposite of what we want, since adaptive should only be on where it's necessary, and reviewers & future readers should be able to _easily see_ where it's on.

The provider block gives you both visibility and scoping. Keep it in a dedicated `providers.tf` file alongside the rest of your [standard Terraform project structure](https://masterpoint.io/blog/standard-tf-files/). Since v5 of the Terraform AWS provider, [`retry_mode` is a natively supported provider argument](https://registry.terraform.io/providers/hashicorp/aws/latest/docs#retry_mode-1):

```hcl
provider "aws" {
  region     = "us-east-1"
  retry_mode = "adaptive"
}
```

To tailor the root module further, use [provider aliases](https://developer.hashicorp.com/terraform/language/block/provider#alias) so only the resources prone to throttling get adaptive mode:

```hcl
provider "aws" {
  region = "us-east-1" # default: standard retries
}

provider "aws" {
  alias      = "adaptive_requests"
  region     = "us-east-1"
  retry_mode = "adaptive" # paced client, scoped by alias
}

resource "aws_iam_role" "app" {
  provider = aws.adaptive_requests
  for_each = local.roles
  # ...
}
```

Using [provider aliases with child modules](https://developer.hashicorp.com/terraform/language/modules/develop/providers#passing-providers-explicitly) is similar via `providers = { aws = aws.adaptive_requests }`. The blast radius is exactly the resources you chose, and it's all greppable in code rather than an environment variable that's under the hood.

## Don't Apply It Everywhere

As per the AWS documentation, [adaptive mode is not recommended as a general default](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html).

This is because there are costs. **Typical operations get slower**, since delaying first attempts is the mechanism itself, so a Terraform or OpenTofu workspace that never gets throttled gains nothing and may still pay a latency cost after a transient blip. And that per-client rate limiter is **shared across operations**, so one throttle-prone API surface slows every call the client makes, including ones that were never in trouble (hence the provider aliases above).

The important nuance is that adaptive mode only **pays a latency cost on requests that would have succeeded immediately anyway**. For resources that are already being throttled, there’s no real speed to preserve because standard retries are just bouncing off `Rate exceeded errors`.

We have a practical rule at Masterpoint: keep the standard mode by default, and use adaptive retry mode where throttling occurs or is expected (Route53, we're looking at you). A paced request that succeeds is better than a burst of fast requests that AWS rejects. For a real-world performance turnaround involving a Terralith and AWS rate limits, see our [Cursor case study](https://masterpoint.io/case-studies/cursor/).
