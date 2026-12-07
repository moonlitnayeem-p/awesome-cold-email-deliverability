---
layout: default
title: "DNS setup for cold email, step by step"
description: Setting up MX, SPF, DKIM and DMARC for cold email domains on Google Workspace and Microsoft 365, with the records to add and how to check them.
permalink: /dns-setup/
updated: 2026-12-07
---

Four records matter: MX, SPF, DKIM and DMARC. Google and Yahoo both require SPF and DKIM now, and DMARC for anyone sending in bulk. Get all four right before warmup starts.

## 1. MX

Your email provider gives you these when you add the domain. Add them exactly as given. Without MX, the domain can't receive replies, and a domain that can't receive mail looks odd to the receiving side.

## 2. SPF

SPF lists who is allowed to send email for your domain. It's one TXT record on the root of the domain.

Google Workspace:

```
v=spf1 include:_spf.google.com ~all
```

Microsoft 365:

```
v=spf1 include:spf.protection.outlook.com -all
```

Two mistakes I see all the time:

- **Two SPF records on one domain.** You can only have one. If you need to add another service, add another `include:` to the same record.
- **Too many lookups.** SPF allows 10 DNS lookups in total. Every `include:` counts, and so do the includes inside it. On a domain used only for cold email you shouldn't come close, but it happens when people copy the SPF record from their main domain.

## 3. DKIM

DKIM signs each email so the receiver can check it wasn't changed and really came from your domain.

**Google Workspace:** In the Admin console go to Apps, Google Workspace, Gmail, Authenticate email. Pick the domain, generate a 2048-bit key, and add the TXT record it gives you (the host is usually `google._domainkey`). Wait for DNS to update, then go back and click **Start authentication**. People forget this last step all the time, and DKIM doesn't sign anything until you do it.

**Microsoft 365:** You add two CNAME records, `selector1._domainkey` and `selector2._domainkey`, with the values shown in the Microsoft Defender portal. Then turn on DKIM signing for the domain in the same place.

The official docs are linked from the [tool list]({{ site.repo }}#spf-dkim-and-dmarc) if the menus have moved.

## 4. DMARC

DMARC tells receivers what to do when SPF or DKIM fail, and sends you reports about it. It's a TXT record on `_dmarc.yourdomain.com`.

Start here:

```
v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.com
```

`p=none` means "don't block anything, just report". That's the right place to start. Once the reports show your mail passing consistently, you can move to `p=quarantine`.

The reports arrive as XML files and nobody reads those by hand. Point `rua` at a free service like Postmark's DMARC digests and you get a readable weekly summary.

## 5. Tracking domain

If your sending tool tracks opens or clicks, set up a custom tracking domain (usually a CNAME like `track.getacme.com`). Without one, your links go through the tool's shared domain, alongside every other customer's.

Honestly, I'd think about turning open tracking off for cold email altogether. The tracking pixel doesn't help deliverability, and open rates are unreliable now anyway because of privacy features in Apple Mail and others.

## Check it

Wait a bit for DNS to update, then:

1. Run the domain through [MXToolbox](https://mxtoolbox.com/SuperTool.aspx). SPF, DKIM and DMARC should all show up.
2. Send an email from the new mailbox to a Gmail address you own. Open it, click the three dots, **Show original**. You want `PASS` next to SPF, DKIM and DMARC.

If all three pass, start [warmup]({{ '/warmup/' | relative_url }}).
