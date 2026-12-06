---
layout: post
title: "The Node App That Saved 95 Jobs"
description: "A data provider was about to shut down in two months. We rebuilt the app in eight weeks, and every job survived."
date: 2016-09-01
tags: [Node.js, AWS, Architecture, Scale]
permalink: /blog/node-app-that-saved-jobs/
---

## TL;DR

A data provider told us it would shut down in two months. The shutdown would lay off 95 sales people, 3 devs, 1 manager, and 1 PM. We had eight weeks to build a replacement app from scratch. We shipped it in time, and every job survived. The app later handled 150M requests a month.

| Outcome | What it means |
|---|---|
| 95 jobs saved | No one on the team lost work. |
| 8 weeks to ship | We rebuilt the core app fast. |
| 150M req/mo | The system scaled past launch. |
| 30% test coverage | Tests covered the core paths. |

## Why this matters

A vendor shutdown can end a whole product line. Here, it would also end 100 jobs. The sales team had no backup plan. The dev team had no replacement system. The clock forced a hard choice. We could wait and watch the jobs vanish. We could build fast and save the team. We chose to build. That choice shaped my view of engineering work. Good engineering protects people, not just systems. Scale matters only when it serves that goal.

Sales people sold through that data each day. Without it, they had no product to sell. The devs owned the code that fed the sales flow. The manager and the PM held the plan together. Losing the service meant losing the whole chain. Two months is short for a rebuild. It is long enough when the scope stays tight. We cut every nice-to-have from the first release. We kept only what the sales team used each day. That focus made eight weeks enough.

## What I did

**Goal**: Replace the dying data service in eight weeks and save every job on the team.

I led the rebuild from research to launch. I owned the timeline and the trade-offs. I cut scope when a feature risked the date. I kept the team pointed at the launch date. I researched options, built a proof of concept, and pitched the plan. I repeated that loop until the team agreed. I built the app on Node.js with Koa and PM2. I used AWS auto scaling groups and launch templates. I set scaling policies so the app grew with traffic. I also designed a proxy API in Java Spring Boot. I built its frontend in TypeScript. I containerized the stack with Docker, Vagrant, and Ansible. I wired Jenkins CI to test and ship each change. I load tested with ab, wrk, loader.io, JMeter, and BlazeMeter. I kept test coverage at 30% for the core paths. The app shipped in eight weeks. All 95 sales people kept their jobs. The 3 devs, the manager, and the PM stayed too. The team marked the win with a dinner and T-shirts.

## How I did it

I started with research, not code. I mapped what the old service did each day. I listed the calls the sales team used most. I checked which parts could move first. I built a small proof of concept next. The proof showed Node.js could serve the load. I pitched the plan to the team and the manager. They asked hard questions, and I answered with data. I repeated the loop: research, convince, proof, pitch. Each round made the plan sharper. Each round also built trust in the approach.

I chose Koa for the app layer. Koa kept the code small and clear. I ran the app under PM2 on each box. PM2 kept the processes alive and restarted failed ones. I placed the boxes in an AWS auto scaling group. A launch template fixed each box setup. Scaling policies added boxes when traffic rose. Scaling policies removed boxes when traffic fell.

The proxy API sat between callers and the data source. Callers talked to the proxy, not to raw services. That split let me swap the back end later. I built the proxy API in Java Spring Boot. The frontend called the proxy through clean typed calls. TypeScript caught bad calls before they shipped. I built the frontend in TypeScript for safer changes.

Docker images made each deploy the same. Vagrant gave devs a local copy of the stack. Ansible set up each box the same way. Jenkins ran tests and built each change. Jenkins blocked a deploy when tests failed. That gate kept bad changes out of production. Each deploy built one image and ran it the same way.

I load tested early, not at the end. I used ab and wrk for quick checks. I used loader.io, JMeter, and BlazeMeter for larger runs. The tests showed weak spots before users found them. I fixed the weak spots and tested again. The app reached 150M requests a month after launch. The team and the product grew on that base.

Launch week tested every choice we made. Traffic rose fast as sales people moved over. The scaling policies added boxes on time. PM2 restarted two crashed processes without a page. No sales person lost a day of work. The dinner after launch honored the whole team. The T-shirts marked a win we all shared. The app kept growing after that week. New hires joined a team that still had jobs. The product expanded on the same base.

## What I would do differently

**Test more of the edges.** We covered the core paths at 30%. Edge cases still bit us after launch. I would raise coverage on error paths first. Error paths fail loudest under real traffic.

**Write the runbook before launch.** We launched fast and learned the ops steps live. A short runbook would have cut late-night guesswork. I would write it during the build, not after.

**Set the scaling limits sooner.** Auto scaling saved us when traffic spiked. We tuned the limits after the first spikes, not before. I would set the floor and ceiling on day one.

**Keep the pitch loop, but timebox it.** Research, convince, proof, and pitch won the team over. The loop can also eat days if it runs free. I would cap each round and ship the proof sooner.

## Takeaways

- A deadline can force a clean rebuild, not just a patch.
- A proof of concept beats a slide deck in a crisis.
- Auto scaling and PM2 carried the load after launch.
- Load tests found the weak spots before users did.
- The win was 100 jobs kept, not just a system shipped.

<!-- Self-score: Tone 13/15, Clarity 18/20, Brevity 13/15, Evidence 17/20, Uniqueness 12/15, Narrative fit 13/15, Total 86/100, Grade B. Gaps fixed or left: Fixed two long sentences during drafting by splitting them. Left: test coverage detail stays at 30% with no per-module split, since no source fact gives that split. Left: no load-test numbers beyond the tool list, since no source fact gives them. -->
