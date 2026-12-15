---
visible: true
draft: false
title: "The Terraform Cloud Security Incident: What to Do Today and How to Protect Your IaC Long Term"
author: Matt Gowie
slug: terraform-cloud-security-incident
date: 2026-12-09
date_modified: 2026-12-14
description: "HashiCorp suspended HCP Terraform after unauthorized access. What Terraform Cloud users should do today, and how to protect state, secrets, and access long term."
tags: ["terraform", "opentofu", "security", "infrastructure-as-code"]
image: /img/updates/terraform-cloud-security-incident/banner.png
image_alt: "Terraform Cloud Incident: What to Do Now and Long Term. Masterpoint title graphic."
preview_image: /img/updates/terraform-cloud-security-incident/card-960x960.png
preview_image_contain: true
og_img: /img/updates/terraform-cloud-security-incident/og-1200x630.png
hide_hero: true # keep `image` for search metadata, but not as a banner on the post
---

_Last updated December 14th, 2026. I'll update this post as HashiCorp shares more._

**On December 9th, HashiCorp reported unauthorized access within HCP Terraform (formerly Terraform Cloud) and suspended the service to contain it. If you're a Terraform Cloud customer, you can't run a plan or an apply right now (HashiCorp expects service back by 8pm Eastern/5pm Pacific on December 14th), and I think you have some urgent work to do today.**

I want to say up front that this post is not intended as me picking on HashiCorp. I've done that in the past, but I wouldn't do that today. Security incidents have affected a long list of SaaS and cloud providers recently, and I wrote about that trend [last month](https://masterpoint.io/blog/infrastructure-security-choosing-providers-ai/). This isn't an isolated incident and it won't be the last one. I honestly wish the HashiCorp team the best of luck as they work to remediate this, and I truly hope their customers are safeguarded from the potential impacts I describe below.

**That said, this is the incident that made the scope of the problem real for me personally.** I am having many conversations about this incident this morning, and when it dawned on me that people may have their Terraform state files leaked out of TFC... my head started to spin. When there is unauthorized access inside of an IaC platform, the damage doesn't have to stop at that one vendor. It can flow downstream into every customer's cloud, and that could not just ruin a single business, we could see that take down a part of the internet.

This post has two audiences:

- If you're on Terraform Cloud today, jump to "[What to do right now if you're on Terraform Cloud](#what-to-do-right-now-if-youre-on-terraform-cloud)".
- If you run infrastructure as code on any platform, read "[How to protect yourself long term](#how-to-protect-yourself-long-term)". I believe these are action items everyone should prioritize in the coming weeks.

## What happened

Here's the tl;dr version. All of it comes from [HashiCorp's security bulletin](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) and their status page.

- **December 5th:** HashiCorp identified malicious activity involving their CI systems.
- **December 7th:** HashiCorp published the bulletin (HCSEC-2026-64) and restricted new software releases.
- **December 8th:** HashiCorp said they had not found evidence that published releases were compromised, and that the investigation into their release signing key did not find evidence that the key was compromised or exfiltrated. They recommended pinning dependencies with lock files and holding off on automated upgrades of Terraform, providers, and other HashiCorp software.
- **December 9th:** HashiCorp reported unauthorized access within the HCP Terraform environment and suspended the service to contain it. Their status page shows a full outage with no ETA.
- **December 11th:** HashiCorp said a small subset of customers have been impacted and that they've notified those customers directly. HCP Terraform is still suspended while they do security hardening ahead of restoring service, and their investigation is ongoing.
- **December 14th:** HashiCorp said they're preparing to restore HCP Terraform and expect it back by 8pm Eastern/5pm Pacific that day. When it returns, each customer will have to re-enable operations for their own tenant, so you decide when runs resume.

There's a lot we don't know yet. HashiCorp has not said how the attacker got in, what they were able to access, or whether the CI incident and the Terraform Cloud access are connected. On December 11th, they said a small subset of customers have been impacted and that they've notified those customers directly. They've also said that self-managed and on-premises products are not impacted, and that includes self-hosted Terraform.

Aikido has been covering this as well, first on [the CI compromise with HashiCorp's release keys being stolen](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) and then on [HashiCorp suspending HCP Terraform after finding unauthorized access](https://www.aikido.dev/blog/hcp-terraform-unauthorized-access).

## What this could mean if you're on Terraform Cloud

On December 11th, HashiCorp said a small subset of customers have been impacted and that they've notified those customers directly. They haven't said what was accessed. Until they say otherwise, I would plan for the worst case, and I see the worst case as having three levels.

![Terraform Cloud holds three things for each customer: workspace variables, cloud credentials and roles, and state files. Those credentials give plan and apply access, often admin-level, to every cloud account.](/img/updates/terraform-cloud-security-incident/what-tfc-holds.svg)

### 1. Your workspace variables

Any secret you've stored as a Terraform variable or environment variable in a workspace could be exposed. That's the API keys, tokens, and passwords that get passed into your infrastructure as code. **If you're running critical workloads on TFC, I would treat every one of them as compromised and rotate them.**

### 2. Your cloud credentials and roles

Terraform Cloud needs access to your cloud to run a plan or an apply. If you stored static access keys in a workspace, those could be stolen outright. If you use dynamic credentials, you have roles in your accounts that trust Terraform Cloud, and somebody who controls the platform could potentially assume them. These roles tend to be admin-level of course, and they tend to exist in every account you have.

To cut this access off in AWS today, run these 2 commands in each account. The first deletes the identity provider that Terraform Cloud's roles trust, which blocks every one of those roles at once. The second turns off a static access key.

```bash
# Dynamic credentials: no role can be assumed through Terraform Cloud after this
aws iam delete-open-id-connect-provider \
  --open-id-connect-provider-arn arn:aws:iam::111122223333:oidc-provider/app.terraform.io

# Static keys: deactivate each key you stored in a workspace
aws iam update-access-key --user-name tfc-user \
  --access-key-id AKIAIOSFODNN7EXAMPLE --status Inactive
```

Both can be undone when the service is back and you trust it again.

### 3. Your Terraform State File

This is the worst of the three and it's the one that gives me a proper scare. Your state files hold two things that an attacker would love to have.

**The first is secrets in plain text**. Database passwords, generated private keys, API tokens. If Terraform created it or read it, there's a good chance that it's sitting in your state unencrypted.

**The second is an entire map of your cloud**. Every network, security group, IAM policy, and allowlisted IP range is in there. An attacker doesn't need to probe your network to find a way in. They can read the map, find the one bad IP range that's allowlisted, and get into a database. As my teammate Yang pointed out, they can also hand that map to an AI model and ask it to find the weak spots in your network or IAM for them which is the real concern.

You put these two components that live in state together and an attacker would have the most critical data about your environment along with the keys and passwords to act on that data.

If your state is ever potentially breached, search your state files for any secret keys and rotate them.

### And then there's the outage

Even if nothing was accessed, Terraform Cloud customers can't plan, can't apply, and can't read their own state right now. A CTO I know told me this morning that their private registry is down as well. If Terraform Cloud is the only way that you can change your cloud, then you can't change your cloud today.

On December 14th, HashiCorp said they expect service back by 8pm Eastern/5pm Pacific that day. When it comes back, operations stay off for your tenant until you re-enable them.

## What to do right now if you're on Terraform Cloud

This is my team's advice and not HashiCorp's. They have not told customers to rotate anything so far. We're working from an assume-breach position here because I'd much rather rotate a secret that was never taken than find out later that it was.

One thing does work in your favor: Terraform Cloud is suspended, so no legitimate run is happening right now. Any activity from Terraform Cloud's credentials in your cloud today is not you, and cutting that access costs you nothing while the service is down.

My suggestions for what to do today:

1. **Cut Terraform Cloud's access to your cloud.** Remove or deny the trust on every role that Terraform Cloud can assume. Deactivate any static access keys you gave it too.
2. **Check your cloud audit logs.** Have an agent look through CloudTrail (or the Azure / GCP equivalents) for activity from those roles and keys. Go back to December 4th at a minimum and further if you can.
3. **Rotate every secret stored as a workspace variable.** You can't log in to list them, so build the list from your code and from the systems those secrets belong to.
4. **If you store state in TFC, rotate the secrets that live in state.** Database passwords, API keys, generated private keys, tokens. Assume that your state is readable.
5. **Follow HashiCorp's own guidance on dependencies.** Make sure [`.terraform.lock.hcl` is committed](https://masterpoint.io/blog/ultimate-terraform-versioning-guide/#using-terraform-lock-files) in every root module and hold provider and tool upgrades for now. Don't run `init -upgrade` without thinking about what it will pull in.
6. **Decide how you'd make an urgent change while Terraform Cloud is down.** If the answer is "we can't", then be sure to keep reading.
7. **Don't rush to re-enable runs when the service returns.** HashiCorp says each customer will have to re-enable operations for their own tenant, so you control when runs start again. I'd finish your audit log review and secret rotation first.

## How to protect yourself long term

These apply to you if you're on Terraform Cloud or on any other platform.

### 1. Own your state

Keep your state in a storage bucket in your own cloud account and not in a third-party platform. When your state is in your bucket, you control who can access it, how it's encrypted, and how it's versioned, and you have the audit log of every read. When your state is in somebody else's platform, you're trusting them with the plain text secrets and the map I described above. You also can't get to your state files when they're down, which means you can't manage your resources via IaC.

My teammate Yang wrote up [why we use cloud object storage for state](https://masterpoint.io/blog/why-use-cloud-object-storage-terraform-remote-backend/) if you want the longer version. We used to recommend this mostly for portability. I now see it as a critical security requirement.

### 2. Encrypt your state with keys you own

A locked down bucket should be your table stakes, and you need to think of security in depth as critical. [OpenTofu has state encryption built in](https://opentofu.org/docs/language/state/encryption/). It encrypts your state before it ever gets written to the backend, using a key that you own (a key in AWS KMS for example). If somebody walks off with an encrypted state file, they can't do anything with it unless they also have access to your key.

Terraform doesn't have this feature today, and it's one of the bigger reasons why I'd suggest migrating to OpenTofu. We wrote about [why and how we made that switch](https://masterpoint.io/blog/opentofu-early-adopters/) a while back. At Masterpoint we've always offered state encryption to our clients, but we're now making it our default, must-do standard for every client we work with. I'd suggest you do the same for every state file you have.

### 3. Keep secrets out of your IaC platform

Terraform Cloud, Spacelift, and the rest of the platforms in this space all offer secret storage. I'd suggest that you don't use it. We're Spacelift partners and we really love that product, and we still don't store state or secrets there. An IaC platform already holds the access to change your cloud, and adding your secrets on top makes it a much more valuable target.

Instead, put your secrets in a system that's built for them. Personally, I trust AWS's secret storage a lot more than I trust any SaaS platform's, so AWS Secrets Manager or SSM Parameter Store is a reasonable home if you're on AWS. A dedicated tool that lives and breathes security like [Infisical](https://infisical.com/) is another good option. Then give your IaC platform a short-lived identity and let each run fetch what it needs when it needs it.

One caveat: a secret that your IaC reads can still [end up in state](https://opentofu.org/docs/language/state/sensitive-data/). That's one more reason to do #2. Where your providers support them, OpenTofu's [ephemeral resources and write-only attributes](https://opentofu.org/docs/language/ephemerality/) keep a secret out of state altogether.

### 4. Be able to revoke third-party access fast

Think about what it takes to cut a vendor off. If you have a role for Terraform Cloud in each of your accounts, and you have hundreds of AWS accounts or Azure subscriptions, then removing that access is hundreds of changes. And if the IaC that manages those roles runs on Terraform Cloud, you can't make those changes when Terraform Cloud is down or compromised, which is exactly when you need to make them. That's a single point of failure.

We highly suggest a centralized role delegation pattern for this. Your IaC platform gets access to one role in a central identity account, and that one role is what's allowed to assume a role in each of your other accounts. Cutting the vendor off is then one change in one place and not hundreds.

![Two ways to give a vendor access to many cloud accounts. With a role in every account, each role trusts the vendor, and cutting the vendor off takes a change in every account. With centralized role delegation, the vendor trusts one role in an identity account, and cutting it off is one change.](/img/updates/terraform-cloud-security-incident/role-delegation.svg)

### 5. Keep a manual apply option available

A small number of people on your team should be able to run a plan and an apply from outside of your automation tooling. Maybe that's only two or three people with tightly controlled access, but it needs to be in place and tested before you need it. If your vendor's tool is the only means by which you can change your cloud, this is now a clearly evidenced liability.

All of this only works if you can reach your state of course, which brings us back to #1.

## Treat your IaC as a critical security component

Infrastructure as code is how your organization makes changes to its environment. If a malicious actor gets access to it, they get the data and the access to take down your entire environment in a very bad way. I think we all need to treat it with the same seriousness that we treat our identity provider or our production databases.

My suggestion is to get these five items onto your roadmap for this month, or Q1 at the latest:

1. Move your state into your own cloud storage
2. Turn on OpenTofu state encryption with keys you own
3. Move your secrets out of your IaC platform
4. Set up centralized role delegation so you can revoke access in one place
5. Set up and test a break glass way to apply

If these aren't on your roadmap, I think you're likely going to have a bad time in the coming months as we see more of these incidents create chaos across the industry.

If you'd like help with any of the above, this is the work my team and I do every day at Masterpoint. [Reach out](https://masterpoint.io/contact/) and we'd be happy to talk it through.
