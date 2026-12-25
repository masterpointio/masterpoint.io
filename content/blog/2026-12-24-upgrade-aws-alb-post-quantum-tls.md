---
visible: true
draft: false
title: "Upgrade Your AWS ALB to Post-Quantum TLS"
author: Yangci Ou
slug: upgrade-aws-alb-post-quantum-tls
date: 2026-12-24
# date_modified: 2026-xx-xx Be sure to use this if you've updated the post as this helps with SEO and index freshness
description: "AWS load balancers created with Terraform don't get post-quantum TLS by default. Here's why that matters today, the one-line fix, and which other AWS services need a change."
tags: ["aws", "terraform", "opentofu", "security", "infrastructure-as-code"]
image: /img/updates/upgrade-aws-alb-post-quantum-tls/banner.png
image_alt: "Masterpoint. Upgrade your AWS ALB to post-quantum TLS."
og_img: /img/updates/upgrade-aws-alb-post-quantum-tls/og-1200x630.png
preview_image: /img/updates/upgrade-aws-alb-post-quantum-tls/card-960x960.png
preview_image_contain: true
callout: <p>👋 <b>If you're ready to take your infrastructure to the next level, we're here to help. We love to work together with engineering teams to help them build well-documented, scalable, automated IaC that make their jobs easier. <a href='/contact'>Get in touch!</a></p>
---

If you create an HTTPS listener in the AWS console today, it gets post-quantum TLS by default. If you create the same listener with Terraform or OpenTofu (TF) and don't set `ssl_policy`, it gets `ELBSecurityPolicy-2016-08`, a policy that doesn't even support TLS 1.3.

[AWS added post-quantum policies](https://aws.amazon.com/about-aws/whats-new/2025/11/network-load-balancers-post-quantum-key-exchange-tls) to Application and Network Load Balancers in November 2025 at no additional cost. They're opt-in, so **existing listeners stay on their old policy until you change them**. For most teams that's a one-line change.

## Why your load balancer is affected today

No quantum computer can break TLS today. The problem is that an attacker doesn't need one yet. They can record your encrypted traffic now, store it, and decrypt it once the hardware exists. This is called "harvest now, decrypt later".

[![An attacker records traffic between a client and an ALB today. With classical key exchange, a future quantum computer breaks X25519 and the recorded traffic can be read. With hybrid post-quantum key exchange, ML-KEM still holds and the traffic stays encrypted.](/img/updates/upgrade-aws-alb-post-quantum-tls/harvest-now-decrypt-later.svg)](/img/updates/upgrade-aws-alb-post-quantum-tls/harvest-now-decrypt-later.svg)

So the question to ask is how long your data needs to stay private. A session token that expires in an hour isn't worth storing for ten years. Health records, financial data, and customer PII might be.

Nobody knows when that hardware will arrive, but the estimates keep dropping. In March 2026, [researchers including Google's quantum team](https://arxiv.org/abs/2603.28846) estimated that a machine with fewer than half a million physical qubits could break 256-bit elliptic curve cryptography in minutes. [NIST's transition plan](https://csrc.nist.gov/pubs/ir/8547/final), finalized in October 2026, deprecates today's key exchange algorithms after 2030 and disallows them after 2035.

## What the post-quantum policy changes

At the start of a TLS connection, the client and the load balancer agree on a shared secret. That step is the key exchange, and it's usually done with an elliptic curve algorithm such as X25519. A large quantum computer could work out that secret from the recorded handshake, then use it to decrypt everything that followed.

The post-quantum policies add a second secret from [ML-KEM](https://csrc.nist.gov/pubs/fips/203/final), an algorithm NIST standardized in 2024 to resist quantum attacks. Both secrets go into the session keys, so [the connection stays secure as long as one of them holds](https://datatracker.ietf.org/doc/draft-ietf-tls-ecdhe-mlkem/).

[![Without a PQ policy, the TLS session keys come from one quantum-vulnerable X25519 secret. With a PQ policy, they come from an X25519 secret plus a quantum-resistant ML-KEM-768 secret, so an attacker has to break both.](/img/updates/upgrade-aws-alb-post-quantum-tls/session-key.svg)](/img/updates/upgrade-aws-alb-post-quantum-tls/session-key.svg)

Your certificate doesn't change. It's still a classical signature, which is less urgent because a forged signature only helps an attacker during a live connection. It can't unlock old recordings.

## Find the listeners to upgrade

This lists the policy on every HTTPS and TLS listener in a region. Anything without `PQ` in the name needs an upgrade.

<!-- prettier-ignore -->
````bash {copy=true}
aws elbv2 describe-load-balancers \
  --query 'LoadBalancers[].[LoadBalancerArn]' --output text |
  while read -r arn; do
    aws elbv2 describe-listeners --load-balancer-arn "$arn" \
      --query 'Listeners[?SslPolicy].[SslPolicy, ListenerArn]' --output text
  done
````

If you use a TF module, check what it sets for you. These are the defaults in three popular ones as of December 2026:

| Module                                                                                          | Default                                                    |
| ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [terraform-aws-modules/alb](https://github.com/terraform-aws-modules/terraform-aws-alb) v10.5.1 | `ssl_policy` = `ELBSecurityPolicy-TLS13-1-3-2021-06`       |
| [cloudposse/alb](https://github.com/cloudposse/terraform-aws-alb) v2.5.0                        | `https_ssl_policy` = `ELBSecurityPolicy-TLS13-1-2-2021-06` |
| [cloudposse/nlb](https://github.com/cloudposse/terraform-aws-nlb) v0.18.3                       | `tls_ssl_policy` = `ELBSecurityPolicy-2016-08`             |

None of them are post-quantum yet. There are open PRs to change that for [cloudposse/alb](https://github.com/cloudposse/terraform-aws-alb/pull/208) and [cloudposse/nlb](https://github.com/cloudposse/terraform-aws-nlb/pull/93) (I opened the second one). For terraform-aws-modules, [a maintainer considers it a breaking change](https://github.com/terraform-aws-modules/terraform-aws-alb/issues/443), so you'll need to set it yourself for now.

## Upgrade the listener in Terraform

[AWS recommends](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html) `ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09`. If you need FIPS, use `ELBSecurityPolicy-TLS13-1-2-Res-FIPS-PQ-2025-09`.

<!-- prettier-ignore -->
````hcl {copy=true}
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.this.arn
  port              = 443
  protocol          = "HTTPS"
  certificate_arn   = aws_acm_certificate.this.arn
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.this.arn
  }
}
````

The plan should show an in-place update. If something goes wrong, set the old policy back.

Clients that don't support ML-KEM still connect using classical key exchange. **What can break a client is losing an old TLS version or cipher**, and that depends on the policy you're moving from:

| Current policy                            | What clients lose with the recommended policy                                                      |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ELBSecurityPolicy-TLS13-1-2-Res-2021-06` | Nothing                                                                                            |
| `ELBSecurityPolicy-TLS13-1-2-2021-06`     | Four older TLS 1.2 CBC ciphers                                                                     |
| `ELBSecurityPolicy-TLS13-1-3-2021-06`     | Nothing, but it turns TLS 1.2 on. Use `ELBSecurityPolicy-TLS13-1-3-PQ-2025-09` to stay on 1.3 only |
| `ELBSecurityPolicy-2016-08`               | TLS 1.0 and 1.1, plus the CBC and RSA key exchange ciphers                                         |

If you're coming from `2016-08`, turn on [ALB connection logs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-connection-logs.html) first and look at `tls_protocol` and `tls_cipher` to see who still depends on the old ones.

### Check that it worked

With OpenSSL 3.5 or later, connect and look at the negotiated group. Here's the trimmed output from the AWS KMS endpoint, which already supports it:

<!-- prettier-ignore -->
````console {hl_lines=[1,4]}
$ openssl s_client -connect kms.us-east-1.amazonaws.com:443 -brief </dev/null
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Negotiated TLS1.3 group: X25519MLKEM768
````

`X25519MLKEM768` means the connection is post-quantum. For real traffic, the `tls_keyexchange` field in the ALB connection logs shows what each client negotiated. [Current versions of Chrome, Edge, Firefox, and Safari](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/) all support it by default, so you should see it soon after you switch.

## What about CloudFront and other AWS services?

It depends on who owns the endpoint. AWS turns it on for its own endpoints, and you turn it on for the ones you configure.

[![Three request paths. Through CloudFront, user to CloudFront is automatic, CloudFront to ALB is not supported yet, and ALB to HTTPS targets follows the listener. Straight to an ALB, you opt in on the listener. Calling AWS APIs, AWS has it on and you update your client.](/img/updates/upgrade-aws-alb-post-quantum-tls/post-quantum-hops.svg)](/img/updates/upgrade-aws-alb-post-quantum-tls/post-quantum-hops.svg)

**The one to watch is CloudFront in front of an ALB.** The connection from your users to CloudFront is already post-quantum. The connection from CloudFront to your ALB isn't, even with the new policy on the listener. AWS says origin support is "coming soon". Upgrade the ALB anyway so it's ready.

Here's where the common services stand, from [AWS's readiness page](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/) as of December 2026:

| Service                                 | Status  | What you need to do                                                                                                                                         |
| --------------------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CloudFront, from users                  | On      | Nothing                                                                                                                                                     |
| CloudFront, to your origin              | Not yet | Wait for AWS                                                                                                                                                |
| ALB and NLB                             | Opt-in  | Set a `PQ` policy on each listener                                                                                                                          |
| Classic Load Balancer                   | No plan | Migrate to an ALB or NLB                                                                                                                                    |
| API Gateway REST APIs                   | Opt-in  | Choose a [`PQ` security policy](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-security-policies-list.html) (Regional and private) |
| S3, KMS, Secrets Manager, ACM endpoints | On      | [Update your AWS SDK or runtime](https://docs.aws.amazon.com/sdkref/latest/guide/pqtls-details.html)                                                        |
| OpenSearch custom domains               | Opt-in  | Set a policy on the domain endpoint                                                                                                                         |
| RDS and Aurora                          | Opt-in  | Upgrade the engine, for example PostgreSQL 18 or later, and your clients                                                                                    |
| Transfer Family (SFTP)                  | Opt-in  | Choose a post-quantum security policy                                                                                                                       |
| Site-to-Site VPN                        | Opt-in  | Use IKEv2 and add ML-KEM to the tunnel options                                                                                                              |

For the AWS API endpoints, your client has to support it too. The Go SDK gets it from Go 1.24, and Node.js from 22.20. Python uses whichever OpenSSL it was built with, so it needs 3.5 or later.

## What we recommend

1. **Set `ssl_policy` explicitly on every listener.** Don't rely on the AWS or module default.
2. **Start with internet-facing load balancers that carry data you need to keep private for years.** That's the traffic worth recording.
3. **Move off `ELBSecurityPolicy-2016-08` even if quantum isn't on your roadmap.** It still allows TLS 1.0 and 1.1.
4. **Put a check in CI.** A policy rule that rejects any listener without `PQ` in its `ssl_policy` keeps new ones from slipping through.

You can't protect traffic that someone has already recorded. You can protect everything from here on, and for most load balancers it takes one line.
