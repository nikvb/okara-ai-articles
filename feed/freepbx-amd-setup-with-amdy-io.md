---
title: "FreePBX AMD Setup with AMDY.IO: Replacing the Native Module in Under Five Minutes"
date: 2026-08-17
slug: freepbx-amd-setup-with-amdy-io
hero: /images/freepbx-amd-setup-with-amdy-io.png
---

If you manage an outbound call center on FreePBX, you already know the native AMD module has limits. It runs on silence detection — measuring gaps in audio to guess whether a human or a voicemail picked up. That approach made sense a decade ago. In 2026, it produces enough false positives to noticeably hurt your live-connect rate, and it has no answer whatsoever for call screening systems like iOS 26 Call Screening or Google Call Screen.

This guide walks you through replacing the native FreePBX AMD module with AMDY.IO's machine learning engine. The install takes one line. The performance difference shows up in your first campaign.

## Why Native FreePBX AMD Falls Short

FreePBX inherits its AMD logic from Asterisk's built-in `app_amd` application. The detection model is silence-based: it listens for pauses, greeting length, and initial audio patterns to classify a call as HUMAN or MACHINE.

That approach has a ceiling of roughly 75–80% accuracy, even with careful manual tuning of parameters like `initial_silence`, `greeting`, and `after_greeting_silence`. This is well-documented across vicidial.org community threads where admins share configs and compare results. No amount of parameter tweaking pushes it reliably above that range.

If you've run campaigns on this stack, the consequences are familiar:

- Agents connect to voicemail greetings and sit through dead air
- Live answers get dropped because the greeting ran too long
- Ghost calls burn agent availability without producing a conversation
- Your abandon rate climbs even when your dialer ratio looks reasonable

There's also a structural blind spot baked into the silence-based model: it cannot distinguish a voicemail greeting from a call screening prompt. When iOS 26 Call Screening or Google Call Screen intercepts a call, the screening system plays a prompt asking the caller to identify themselves. Legacy AMD hears that prompt, classifies it as MACHINE, and hangs up. You just lost a live prospect.

## What AMDY.IO Does Differently

AMDY.IO replaces silence detection with a machine learning engine that analyzes audio fingerprints in real time. Instead of measuring gaps, it reads the acoustic signature of the audio and classifies the call into one of three outputs: HUMAN, MACHINE, or CALLGUARD.

AMDY.IO claims 99% accuracy on that classification. That figure is their stated claim and not independently verified, but it represents a meaningful gap over the 75–80% ceiling of stock Asterisk AMD.

The third classification — CALLGUARD — is the part that matters most in 2026. When a call is intercepted by iOS 26 Call Screening, Google Call Screen, Samsung Bixby screening, T-Mobile Scam Shield, AT&T ActiveArmor, or Verizon Call Filter, AMDY.IO flags it as CALLGUARD rather than MACHINE. Your dialer can then retry the call, reroute it, or leave a targeted message instead of silently dropping a live lead. No other AMD product currently offers an equivalent classification.

iOS 26 Call Screening alone affects an estimated 150 million U.S. iPhone users. If your campaigns reach consumer numbers, a meaningful share of your calls are already hitting this path.

## Before You Start

You need:

- A FreePBX installation with SSH access
- Your AMDY.IO account credentials (start a 14-day free trial at [amdy.io](https://amdy.io) — no setup fees, no credit card required to test)
- About five minutes

No platform migration required. Your FreePBX configuration, extensions, trunks, and dialplan stay exactly as they are. AMDY.IO drops in as a replacement detection layer.

## Installing AMDY.IO on FreePBX

### Step 1: Run the One-Line Install

SSH into your FreePBX server and run the AMDY.IO installer. The command is available in your account dashboard after signup. It handles the module download, dependency check, and configuration in a single step.

```bash
bash <(curl -s https://amdy.io/install.sh)
```

The installer will prompt you for your API key, which you'll find in your AMDY.IO dashboard. Paste it in and the process completes automatically.

### Step 2: Verify the Module Is Active

Once the install finishes, confirm the AMDY.IO module loaded correctly:

```bash
asterisk -rx "module show like amdy"
```

You should see the AMDY.IO module listed as loaded. If the output is empty, check that the install completed without errors and that your API key was entered correctly.

### Step 3: Update Your Dialplan

In your FreePBX dialplan or outbound route configuration, replace any existing `AMD()` application calls with the AMDY.IO equivalent. The application name and argument syntax are documented in your account dashboard.

Your dialplan logic for handling HUMAN, MACHINE, and CALLGUARD branches will look like this:

```
exten => s,n,AMDY()
exten => s,n,GotoIf($["${AMDSTATUS}" = "HUMAN"]?human,s,1)
exten => s,n,GotoIf($["${AMDSTATUS}" = "MACHINE"]?machine,s,1)
exten => s,n,GotoIf($["${AMDSTATUS}" = "CALLGUARD"]?callguard,s,1)
```

The CALLGUARD branch is where you define what happens when a call screening system intercepts the call. Common choices are scheduling a callback, routing to a specialized agent queue, or playing a message that addresses the screening prompt directly.

### Step 4: Handle the CALLGUARD Branch

This step is optional if you're not yet seeing screening-related misclassifications, but worth setting up now. The CALLGUARD branch gives you three practical options:

**Retry:** Schedule the call for a second attempt at a different time. Some screening systems only activate under certain conditions, and a retry at a different hour often connects.

**Reroute:** Send the call to a specialized queue where an agent is briefed to handle the screening prompt if it's still active.

**Targeted message:** Leave a voicemail or pre-recorded message that acknowledges the screening context — this performs better than a generic voicemail drop.

Without this branch, CALLGUARD calls fall through to your default MACHINE handling, which typically means a voicemail drop or disconnect. You're not losing the lead entirely, but you're not recovering the live connection either.

### Step 5: Test Before Going Live

Run a small batch of test calls across a mix of mobile and landline numbers before enabling AMDY.IO across your full campaign. Check the classification output in your AMDY.IO dashboard and confirm that HUMAN, MACHINE, and CALLGUARD calls are routing to the correct branches.

Pay particular attention to mobile numbers. That's where CALLGUARD classifications will appear, and it's worth confirming your reroute or retry logic is working before it touches live campaigns.

## What Changes After Installation

The most immediate change is accuracy. Calls that were previously misclassified as MACHINE when a live person answered will now reach your agents. Calls that were misclassified as HUMAN when voicemail picked up will be handled correctly without burning agent time.

CALLGUARD adds a recovery path for a category of calls that previously had no path at all. If you've noticed an uptick in dead-air calls or unexplained drops on mobile numbers since late 2025, that's the iOS 26 Call Screening rollout. AMDY.IO now classifies those separately so you can act on them rather than just absorbing the loss.

Pricing is $79 per month flat for unlimited concurrent channels — no per-seat cost, no per-call fee. For a 10-to-100 seat operation, that's a straightforward line-item decision.

## Frequently Asked Questions

**Does installing AMDY.IO require replacing FreePBX or migrating to a new dialer?**
No. AMDY.IO installs as a module on your existing FreePBX and Asterisk setup. Your extensions, trunks, dialplan, and configuration remain unchanged. Only the detection layer is replaced.

**What is the CALLGUARD classification and when does it trigger?**
CALLGUARD is a third AMD output that fires when a call is intercepted by iOS 26 Call Screening, Google Call Screen, Samsung Bixby screening, T-Mobile Scam Shield, AT&T ActiveArmor, or Verizon Call Filter. Legacy AMD classifies these interceptions as MACHINE and hangs up. CALLGUARD flags them separately so your dialplan can retry, reroute, or leave a targeted message instead.

**How accurate is AMDY.IO compared to native FreePBX AMD?**
AMDY.IO claims 99% accuracy using machine learning audio fingerprint analysis. Stock Asterisk AMD — which FreePBX uses natively — tops out at 75–80% accuracy with manual tuning, according to the vicidial.org community. The 99% figure is AMDY.IO's stated claim and is not independently verified.

**Will AMDY.IO work with my existing outbound campaigns and dialplan logic?**
Yes. The application outputs the same AMDSTATUS variable your dialplan already reads, with the addition of the CALLGUARD value. You add a CALLGUARD branch to your existing logic and everything else continues working as before.

**How long does the installation take?**
The install itself takes under five minutes via a single command over SSH. Testing and dialplan adjustments for the CALLGUARD branch may add another 15–30 minutes depending on your setup.

**Is there a free trial?**
Yes. AMDY.IO offers a 14-day free trial with no setup fees. You can start at [amdy.io](https://amdy.io) without going through a sales process.

**What happens if I'm running multiple concurrent outbound campaigns?**
AMDY.IO is priced at $79 per month flat with unlimited concurrent channels. There's no additional cost for running multiple campaigns simultaneously or scaling up call volume.

---

If FreePBX AMD accuracy has been a persistent problem — or if you've started seeing new misclassification behavior on mobile numbers in 2026 — the native module isn't going to fix itself. The install is low-risk, the trial is free, and the CALLGUARD classification alone addresses a problem that no amount of `app_amd` parameter tuning can solve. Start at [amdy.io](https://amdy.io).
