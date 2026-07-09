---
title: "FreePBX AMD Integration with AMDY.IO: One-Line Setup Guide for 2026"
date: "2026-07-09"
slug: "freepbx-amd-integration-amdy-io-2026"
heroImage: "/images/freepbx-amd-integration-amdy-io-2026.png"
description: "Replace FreePBX's silence-based AMD with AMDY.IO's ML detection engine in one line. No platform migration, 99% accuracy, and CALLGUARD for carrier screening."
---

If your FreePBX outbound operation is running silence-based AMD, you're losing 15 to 20 percent of your live connections to false positives. For a 10-agent call center, that's roughly $24,000 in recoverable revenue every month. This guide walks you through replacing legacy AMD in FreePBX with AMDY.IO's ML-based detection engine — one integration line, no platform migration.

## Why FreePBX AMD Accuracy Is a Revenue Problem in 2026

FreePBX ships with silence-based answering machine detection. It measures audio gaps and timing patterns after a call connects. The logic is simple — which is exactly the problem.

Under real-world conditions, silence-based AMD hits roughly 80% accuracy. That means 1 in 5 live humans gets flagged as a voicemail. Your agents never hear them. The prospect gets dead air or a dropped call. Ghost calls accumulate, your caller ID reputation degrades, and your TCPA and Ofcom compliance exposure grows with every false positive.

This isn't a FreePBX bug. It's a structural limitation of the silence-based approach. No amount of tuning `INITIAL_SILENCE`, `GREETING`, or `AFTER_GREETING_SILENCE` in Asterisk's AMD module closes that gap reliably. The detection logic simply can't tell the difference between a live human's brief pause and the start of a voicemail greeting.

AMDY.IO solves this with ML audio fingerprint analysis. It reads the actual audio characteristics of the call in real time and classifies the result as `HUMAN`, `MACHINE`, or `CALLGUARD`. Accuracy is 99%.

## What You Need Before You Start

This integration assumes:

- FreePBX is installed and running outbound campaigns
- You have shell access to the underlying Asterisk server
- Your outbound dial plan routes through an AGI or dialplan application where you can insert the AMD check
- You have an AMDY.IO account (the 14-day free trial at [amdy.io](https://amdy.io) requires no setup fees and no credit card commitment)

No additional modules, no new hardware, no changes to your SIP trunks.

## The One-Line FreePBX AMD Integration

AMDY.IO connects to FreePBX via its WebSocket API, which slots directly into your Asterisk dialplan. The integration point is a single AGI call that replaces or bypasses the native `AMD()` application.

In your outbound dialplan context — typically `/etc/asterisk/extensions_custom.conf` or the relevant custom context in FreePBX's dialplan editor — replace your existing AMD application call with:

```
AGI(amdy.io/amd.agi)
```

That's the one-line install. AMDY.IO handles the WebSocket handshake, streams the audio fingerprint, and returns a channel variable with the classification result.

The returned variable is `AMDSTATUS`, containing one of three values:

- `HUMAN` — connect the agent
- `MACHINE` — drop to voicemail handling or hang up
- `CALLGUARD` — the call is being screened (see below)

Your existing dialplan logic that branches on `AMDSTATUS` continues to work without modification.

## Configuring the Dialplan Branch

After the AGI call, your dialplan reads `AMDSTATUS` and routes accordingly. A standard implementation looks like this:

```
exten => s,n,AGI(amdy.io/amd.agi)
exten => s,n,GotoIf($["${AMDSTATUS}" = "HUMAN"]?human,s,1)
exten => s,n,GotoIf($["${AMDSTATUS}" = "CALLGUARD"]?screening,s,1)
exten => s,n,Hangup()

[human]
exten => s,1,Queue(outbound_agents)

[screening]
exten => s,1,Playback(your-screening-message)
exten => s,n,Hangup()
```

Adjust context names to match your FreePBX environment. The key point: `CALLGUARD` now gets its own branch instead of being silently dropped.

## Understanding CALLGUARD: The Detection Class That Matters in 2026

Since September 2025, a growing share of outbound calls are being intercepted by carrier and OS-level screening services before a live human ever hears the phone ring. Silence-based AMD can't detect this. It either misclassifies the screening audio as a voicemail or produces a false positive.

AMDY.IO's CALLGUARD detection class identifies calls intercepted by:

- iOS 26 Call Screening
- Google Call Screen
- Samsung Bixby call screening
- T-Mobile Scam Shield
- AT&T ActiveArmor
- Verizon Call Filter

When a call hits one of these services, AMDY.IO returns `CALLGUARD` instead of `HUMAN` or `MACHINE`. Your dialplan can retry at a different time, route to a different number, or play a message built for the screening context.

Without this classification, you lose the connection entirely and generate a ghost call that damages your caller ID reputation. CALLGUARD is live in production — not a roadmap item.

## Verifying Accuracy After Integration

Once the integration is live, confirm AMDY.IO is classifying correctly before you run full campaign volume.

### Step 1: Run a Test Batch

Dial 50 to 100 test calls across a mix of known mobile numbers, landlines, and numbers you expect to hit voicemail. Log the `AMDSTATUS` result for each call alongside the actual outcome.

### Step 2: Check the Classification Breakdown

Distribution will vary by list quality, but a healthy outbound campaign typically looks like:

- 60 to 75% `HUMAN` on a warm list
- 20 to 35% `MACHINE`
- A small but non-zero `CALLGUARD` percentage on mobile-heavy lists

If `MACHINE` rates are running above 50% on a list that previously showed reasonable contact rates, check whether your caller ID has accumulated spam flags. AMD accuracy can't fix a burned number.

### Step 3: Compare Against Your Previous False Positive Rate

Pull your pre-integration ghost call logs. If you were running silence-based AMD, you should see a measurable drop in calls that connected but produced no agent interaction. That delta is your false positive recovery.

## Troubleshooting Common FreePBX AMD Integration Issues

### AGI Script Not Found

If Asterisk logs show `agi,exec,failed` for the AMDY.IO AGI, confirm the script path is accessible from Asterisk's AGI directory. The default is `/var/lib/asterisk/agi-bin/`. Check that file permissions allow the `asterisk` user to execute the script.

### AMDSTATUS Returns Empty

An empty `AMDSTATUS` almost always means the WebSocket connection to AMDY.IO didn't complete. Verify your server can reach the AMDY.IO WebSocket endpoint on the required port. Firewall rules blocking outbound WebSocket traffic are the most common cause.

### All Calls Returning MACHINE

If every call returns `MACHINE`, the audio stream isn't reaching AMDY.IO correctly. Confirm the AGI is receiving audio from the correct channel leg — AMDY.IO analyzes far-end audio, not the local channel.

### CALLGUARD Not Appearing in Logs

Running a mobile-heavy list and never seeing `CALLGUARD`? Verify you're on the current AMDY.IO build. CALLGUARD detection for iOS 26 and carrier screening services requires the 2026 production release.

## FreePBX AMD Accuracy: Before and After

Silence-based AMD reaches approximately 80% accuracy under real-world outbound conditions, with a false positive rate of 15–20% and no CALLGUARD detection capability. AMDY.IO reaches 99% accuracy with under 1% false positives, full CALLGUARD detection for iOS 26, Google, Samsung, T-Mobile, AT&T, and Verizon, and a one-line AGI install. The accuracy gap isn't marginal. At 80%, a 10-agent operation loses roughly $24,000 per month in recoverable revenue. At 99%, that loss drops to near zero.

## No Platform Migration Required

Every enterprise AMD alternative requires you to move off FreePBX. Genesys Cloud CX starts at $75 per user per month and is built for enterprise orchestration, not drop-in AMD replacement. Amazon Connect requires developer-heavy setup. NobelBiz OMNI+ is custom-quoted and complex to implement.

AMDY.IO drops into your existing FreePBX environment in a single line. Your agents, queues, dial plan, SIP trunks — none of that changes. You get 99% accuracy on top of the stack you already run.

## Start Your FreePBX AMD Upgrade Today

The 14-day free trial at [amdy.io](https://amdy.io) includes no setup fees and no commitment. You can have AMDY.IO running in your FreePBX environment the same day you sign up.

Before you start, run the ROI calculator on-site to put a dollar figure on your current false positive rate. Most 10-agent operations find the number uncomfortable.

[Start Free AMD Trial at amdy.io](https://amdy.io)

## Frequently Asked Questions

**Does AMDY.IO replace the native AMD() application in Asterisk/FreePBX entirely?**

Yes. You replace the `AMD()` application call in your dialplan with the AMDY.IO AGI line. The native silence-based AMD module is bypassed. The `AMDSTATUS` variable structure stays the same, so existing dialplan logic needs minimal adjustment.

**How long does the FreePBX AMD integration take to deploy?**

Most IT Directors complete it in under an hour. The one-line AGI install is the only dialplan change. Configuring the outbound WebSocket connection through your firewall is typically the only additional step.

**What happens to calls intercepted by iOS 26 Call Screening or T-Mobile Scam Shield?**

AMDY.IO returns `CALLGUARD` for those calls instead of `HUMAN` or `MACHINE`. Your dialplan branches on that result to retry, reroute, or play a message tailored to a screening context. Without CALLGUARD detection, those calls become ghost calls and false positives.

**Will AMDY.IO work with my FreePBX version?**

AMDY.IO connects via WebSocket API to the underlying Asterisk engine, making it compatible with any FreePBX version running a current Asterisk release. If you're on a heavily customized or legacy build, the AMDY.IO team can confirm compatibility during your trial.

**How does 99% accuracy compare to the silence-based AMD built into FreePBX?**

Silence-based AMD in Asterisk reaches approximately 80% accuracy under real-world outbound conditions. AMDY.IO's ML audio fingerprint analysis reaches 99%. That 19-point gap means roughly 1 in 5 live humans is no longer misclassified as a voicemail.

**Does AMDY.IO require any changes to my SIP trunks or FreePBX modules?**

No. The integration is entirely at the dialplan level. Your SIP trunks, extensions, queues, and FreePBX modules stay exactly as they are.

**What does AMDY.IO cost for FreePBX?**

Pricing details are available at [amdy.io](https://amdy.io). A 14-day free trial is available with no setup fees. Use the ROI calculator on-site to quantify what your current false positive rate is costing before you commit to anything.
