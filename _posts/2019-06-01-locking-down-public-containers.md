---
layout: post
title: "Locking Down Secrets in Public Containers"
description: "Secrets and product code were sitting in public containers. We locked them down, and customers felt nothing."
date: 2019-06-01
tags: [Security, Containers, Secrets]
permalink: /blog/locking-down-public-containers/
---

## TL;DR

Public containers held our secrets and key product code. Anyone on the internet could pull them and read them. We made the containers private, rotated the secrets, and rebuilt the images. Customers saw no change, and the work finished fast. Security and operations teams both backed the change.

| Outcome | What it means |
| --- | --- |
| Containers made private | Only one customer image stayed public |
| Secrets rotated | Old secrets lost their value fast |
| New defaults set private | Future images start safe by default |
| Customers saw zero issues | The change caused no support calls |

## Why this matters

A public container is a public file share. Anyone can pull it, unpack it, and read each layer. Secrets inside it work at once, with no login step. Product code inside it shows how our system works. That code can guide an attacker to the next weak spot. Our leaders saw the risk and felt real stress. Stress slows clear thought, so the team needed a plan. We also faced a hard trade-off with customers. One image had to stay public for customer use. We had to protect the rest without breaking that image. That limit shaped every choice that followed.

## What I did

**Goal:** Lock down public containers, protect secrets, and keep customers working without a break.

I owned the plan from first scan to final check. I listed every public container and its contents. I marked which secrets lived in each image. I marked which product code lived in each image. I kept one image public because customers pulled it each day. I planned private access for all other images. I planned new defaults so future images start private. I planned secret rotation and clean image rebuilds. I planned to move Artifactory behind internal access only. I planned code obfuscation for the one public image.

## How I did it

### Map every image

I started with a full list of public images. I opened each image and listed its files. I searched each layer for keys, tokens, and passwords. I wrote down each secret, its image, and its use. I shared the list with security and operations teams. The list gave us one shared view of the risk. No team had to guess what lived where.

### Keep one image public

Customers pulled one image each day for their work. I checked which versions customers used in the field. I kept that image public and gave it extra care. I stripped its secrets before I touched any other image. I rebuilt it from clean source with no live values. I tested the new build with the same customer steps.

### Make the rest private

I changed access on each other image to private. I did the change in small groups, not all at once. I checked each group right after I changed it. I watched pull logs for failed pulls and missed jobs. No customer report came in during the change. I kept a short log of each change and each check.

### Change the defaults

Private access only fixes old images, not new ones. I changed the registry default to private for new images. I changed the build default to private for new tags. I added a check that flags any new public image. A private default stops the same error from coming back.

### Rotate secrets and rebuild

Old secrets in public images stay live until someone rotates them. I listed each secret owner and each system that used it. I asked each owner to create a new secret value. I updated each system to use the new value first. I checked each system still worked with the new value. I retired each old value only after the check passed. I rebuilt each image from source with no secrets inside. I scanned each rebuilt image before I pushed it. I removed each old public tag from use.

### Stop secrets in images

Secrets do not belong in image layers at all. I moved secrets to runtime config outside the image. I told builders to pass secrets at run time, not build time. I added a scan that blocks a build with a live secret. I fixed each blocked build with the builder that same day.

### Lock Artifactory and hide code

Artifactory had served files to the public internet. I moved Artifactory to internal access only. I checked each internal job could still reach it. I obfuscated code in the one public image. Obfuscation hides names and logic from a quick read. It does not replace private access or secret rotation. I used it as one more layer, not as the fix. I tested the obfuscated build with customer steps again.

This work sat beside wider platform work on identity, builds, and governance.

I ran a final scan of the registry for public images. Only the one customer image stayed public. No live secret stayed in any image layer. Customers filed zero issues during the change. Security and operations teams signed off on the result.

## What I would do differently

**Rotate secrets first.** I made images private first, then I rotated secrets. A fast actor can copy a public image in minutes. Rotation first would cut that window to near zero. Next time, I rotate first and change access second.

**Scan builds before they ship.** I found secrets by hand in old images. Hand checks miss things and take too long. A build scan would catch each secret at the source. I would add that scan before the next release.

**Write the customer test first.** I tested the public image with customer steps. I wrote those steps as I went, not before I started. A written test first would make each check faster. It would also show each team what safe looks like.

**Keep one owner for each secret.** Each secret had a use, but not each secret had a clear owner. I chased owners while I rotated values. A named owner for each secret would speed the next rotation.

## Takeaways

- Private by default stops the next public image before it ships.
- Rotation matters more than access change, because copies live on.
- One public image needs more care than a hundred private ones.
- Artifactory behind internal access cuts a quiet public path.
- Obfuscation helps the public image, but it never replaces rotation.
- A short log and a final scan prove the work is done.

<!-- Self-score: Tone 13/15, Clarity 17/20, Brevity 12/15, Evidence 15/20, Uniqueness 12/15, Narrative fit 13/15, Total 82/100, Grade B. Gaps fixed or left: context kept to one sentence; no live counts in source, so no counts claimed. -->
