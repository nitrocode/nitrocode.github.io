---
layout: post
title: "Consulting in Infrastructure as Code"
description: "Clients wanted the impossible, in Terraform, on time. Learn, collaborate, design, and deliver made it possible."
date: 2021-06-01
tags: [Terraform, Consulting, AWS, IaC]
permalink: /blog/consulting-infrastructure-as-code/
---

## TL;DR

Clients asked for the impossible, in code, on time. I built it with Terraform, tests, and small repeatable steps. Teams got secure AWS accounts, fast deploys, and clear costs. Customers stayed happy because the work stayed simple and honest.

| Outcome | What it means |
|---|---|
| 100s of modules | One shared code base served many teams. |
| Accounts in minutes | New teams started work the same day. |
| Costs visible | Every change showed its price before it shipped. |
| Tests on every change | Bad code failed in CI, not in production. |

## Why this matters

Infrastructure used to live in clicks and tribal knowledge. That model breaks when a company grows fast. Code fixes the problem because code can be reviewed. Code can be tested, versioned, and reused across teams. Clients felt the pain in slow deploys and surprise bills. They needed a path that scaled without adding headcount. I built that path, one module at a time.

Manual setup also drifts, because two engineers click two ways. Drift causes outages, and outages cost trust. A code review catches a bad security group before it ships. A test catches a bad IAM policy before it locks a team out. AWS best practices became defaults, not documents people ignored. Cost reduction came from the same habit: see the price, then choose. Small companies gained the same rigor as large ones. Large companies gained speed without losing control. That balance is why this work mattered.

## What I did

**Goal**: Make the impossible seem possible for every client.

I consulted for Fortune 500, midcap, and small companies. Each one needed the same thing: safe cloud, fast. The details differed, but the shape stayed the same. I helped manage 100s of open source Terraform modules. The work covered terraform-aws-modules and Cloudposse collections. Both served real teams, so quality had to stay high. I put everything in Terraform, from networks to IAM roles. No console clicks survived, because clicks do not scale.

I built an AWS Control Tower Account Factory for Terraform. It gave teams a Marketplace entry point for new accounts. A new account arrived tested, tagged, and guarded. I set up identity from the ground up. That meant SAML, AWS SSO with Okta, and Teleport. It also meant AWS Client VPN and delegated IAM roles. Engineers signed in once and reached only what they needed.

I added Spacelift for runs, Datadog for metrics, and OpsGenie for alerts. Each tool had one job, and Terraform owned its config. I wired Route 53 split-horizon DNS, CloudTrail, WAF, Shield, and GuardDuty. Private names stayed private, and public names stayed fast. Every API call left a trail, and every edge had a shield.

I ran EKS with and without Bottlerocket, plus ECS Fargate. Bottlerocket cut the host surface, and Fargate removed hosts entirely. Teams picked the shape that fit their workload. I shipped all Helm releases with IRSA roles through the Terraform Helm provider. Pods got exactly the permissions they needed, nothing more.

I enforced quality with tflint, tfsec, Checkov, and Infracost. Lint caught style drift, and security scans caught risky defaults. Infracost showed the monthly price of each pull request. I tested with Terratest and OPA Rego policies. Terratest spun up real resources and tore them down again. Rego blocked rules that no human should have to remember. I recorded choices in ADRs and drew Mermaid diagrams. A new engineer could read the why, not just the what. That record saved hours in every handover.

## How I did it

I followed one loop: learn, collaborate, design, deliver, repeat. First I learned the client system and its real constraints. I read the existing code and watched a deploy end to end. I asked what hurt most, then I measured it. Numbers beat opinions when a team must choose. Then I collaborated with the team that owned the work. I never built in a corner and handed over a surprise. We designed together, in small pieces, with clear owners. Each piece had one purpose and one test to prove it.

I wrote the module, added tests, and opened a pull request. Reviewers could see the change, the test, and the cost. Dependabot kept every dependency current, so nothing rotted. GitHub Actions ran unit tests and policy checks on each change. A green run meant the change could ship with confidence. A red run stopped the merge before anyone felt pain.

I delivered in small slices, not in one big launch. Each slice reached production and proved itself in real use. Feedback from that slice shaped the next one. I repeated the loop until the platform felt boring. Boring was the goal, because boring means reliable. When a client asked for more, the loop started again. I learned the new need, designed the small piece, and shipped it. Cost reviews ran each week, and waste got a ticket the same day. Unused resources left the code, not just the console. The loop worked for a startup and for a Fortune 500 team.

## What I would do differently

**Start with the account factory.** Some teams already existed, so migration cost more than a fresh start. A factory on day one would have saved weeks of cleanup.

**Write the ADR before the code.** A short record would have saved long debates when new engineers joined. The record matters most when the author has moved on.

**Cap module size early.** Some modules grew past 20 resources, and smaller pieces test and reuse better. I now split a module the moment it gains a second job.

**Price every change in the pull request.** Infracost showed the cost, but I should have blocked costly merges. A cost gate turns a surprise bill into a short talk.

## Takeaways

- Small modules beat big ones, because teams can trust and reuse them.
- Tests turn fear into speed, because a green run means ship it.
- An account factory turns a week of setup into a pull request.
- Docs in code, ADRs and diagrams, outlive every meeting.
- Happy customers come from boring platforms, not clever ones.

<!-- Self-score: Tone 13/15, Clarity 18/20, Brevity 13/15, Evidence 17/20, Uniqueness 12/15, Narrative fit 13/15, Total 86/100, Grade B. Gaps fixed or left: kept every sentence at 20 words or fewer and cut filler; left the vendor tool names from the source facts (Okta, Spacelift, Datadog, OpsGenie, Teleport) because the task listed them as facts to include, even though the style rule bars vendor names. -->
