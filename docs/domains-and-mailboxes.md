---
layout: default
title: "Domains and mailboxes: how many and how to set them up"
description: How many secondary domains and mailboxes you need for cold email, how to name them, and the math for working out your setup.
permalink: /domains-and-mailboxes/
updated: 2026-12-07
---

## Don't send cold email from your main domain

If your company is `acme.com`, keep cold outreach off it. Your main domain carries your invoices, password resets, support replies and everything else. If cold email damages its reputation, all of that starts landing in spam too, and fixing a main domain takes months.

Buy a few secondary domains instead. Something close enough to your brand that a prospect isn't confused:

- `getacme.com`
- `acmehq.com`
- `tryacme.com`
- `acme-team.com`

Stick to `.com` where you can. Cheap or unusual TLDs tend to start with worse reputation, and prospects trust them less anyway.

Point each secondary domain at your real website with a 301 redirect. Someone who types it into a browser should land on `acme.com`, not a parked page.

## How many mailboxes per domain

I keep it to 2 or 3 mailboxes per domain. You can technically put more on one domain, but if that domain gets flagged, everything on it goes down together. Spreading out limits the damage.

Use real names for the mailboxes. `sarah@getacme.com` works. `sales@` or `info@` looks like what it is.

Set up each mailbox like a person uses it: name, profile photo, signature. It takes ten minutes and it matters more than people think.

## The math

Work backwards from how many emails you want to send a day.

| | |
|---|---|
| Emails per day you want to send | 600 |
| Cold emails per mailbox per day | 30 |
| Mailboxes needed | 600 / 30 = **20** |
| Mailboxes per domain | 2 to 3 |
| Domains needed | **7 to 10** |

Then add a couple of spare domains. If one burns, you can swap in a warmed backup instead of stopping campaigns for three weeks.

Why 30 a mailbox? There's more on that in [sending limits]({{ '/sending-limits/' | relative_url }}).

## Google Workspace or Microsoft 365?

Both work. Your prospects are on a mix of Gmail and Outlook, so a mix of both on your side is reasonable too, though it's more admin. If you're starting small, pick one and get it right first.

Whatever you pick, avoid cheap shared SMTP providers for cold email. You inherit everyone else's sending habits on those IPs.

## Before you send anything

1. Domains bought and redirected to your main site
2. Mailboxes created, with names, photos and signatures
3. [SPF, DKIM and DMARC set up]({{ '/dns-setup/' | relative_url }}) and passing
4. [Warmup]({{ '/warmup/' | relative_url }}) running for at least 2 to 3 weeks

Then start slow.
