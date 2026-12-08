---
layout: default
title: "Warmup: how long, and what to watch"
description: How long to warm up a new mailbox before cold email, how to ramp up volume after, and the numbers to watch while you do it.
permalink: /warmup/
updated: 2026-12-07
---

A brand new mailbox on a brand new domain has no history. If it suddenly sends 50 emails to strangers on day one, that's exactly what spam looks like, and filters treat it that way.

Warmup fixes the history part. A warmup tool sends emails between your mailbox and a network of real inboxes, opens them, replies, and pulls them out of spam when they land there. Over a few weeks your mailbox builds up a record of normal, wanted email.

## How long

- **New domain, new mailbox:** at least 3 weeks before any cold email. 4 is safer.
- **Older domain, new mailbox:** 2 weeks is usually enough.
- **Mailbox that was in trouble:** stop cold sending, keep warmup on, and give it 2 weeks before testing again.

Don't rush this. Saving a week here is how people burn domains.

## Ramping up after warmup

When you start campaigns, don't go straight to full volume.

| Week | Cold emails per mailbox per day |
|---|---|
| 1 | 10 to 15 |
| 2 | 20 |
| 3 | 25 to 30 |
| 4 onwards | 30, maybe up to 40 if everything looks healthy |

Keep warmup running alongside campaigns at a lower volume. It keeps a steady flow of positive signals (opens, replies, "not spam") going while your cold emails, which get far fewer replies, go out.

## What to watch

- **Warmup inbox rate.** Most tools show what share of warmup emails landed in the inbox. If it drops, slow down before you do anything else.
- **Bounce rate on campaigns.** If it climbs, the problem is your list, not your mailbox. Verify before sending.
- **Replies.** Real replies are the best signal you can get. A campaign with zero replies after a few hundred sends needs new targeting or copy, not more volume.

## What warmup won't fix

Warmup helps a mailbox look established. It doesn't fix:

- a bad list (high bounces, spam traps)
- missing or broken [DNS records]({{ '/dns-setup/' | relative_url }})
- sending too much per mailbox
- copy that people mark as spam

If those are wrong, warmup only delays the problem.

## Tools

The main options are [TrulyInbox]({{ '/go/trulyinbox/' | relative_url }}){:rel="sponsored nofollow"} (affiliate link), lemwarm, MailReach, Warmup Inbox and Warmy. If you're running a lot of mailboxes, look at how each one prices. Most charge per mailbox. TrulyInbox charges by daily warmup volume and lets you connect unlimited mailboxes, which works out cheaper per mailbox as you scale. Links to all of them are in the [tool list]({{ site.repo }}#email-warmup-and-deliverability-tools). They work the same way at a basic level. Pick one that supports your provider and is easy to keep running, because you'll leave it on for as long as the mailbox sends.
