---
title: "How CALLGUARD Recovered $18,000 in a Single Month for a 15-Agent Home Services Call Center in 2026"
date: "2026-07-14"
slug: "callguard-recovered-18000-home-services-call-center-2026"
heroImage: "/images/callguard-recovered-18000-home-services-call-center-2026.png"
---

A 15-agent home services call center was losing booked jobs every day. Not to bad leads. Not to poor agent performance. To their own AMD system hanging up on prospects who were actively screening the call and would have answered.

The fix was one line of code. Less than a day to deploy. Month one recovery: $18,000.

Here's exactly what happened.

## The Problem Nobody Was Measuring

The operations manager caught it during a routine monthly revenue review. Connect rates were down, but lead quality hadn't changed. Agents were complaining about dead air and ghost calls. Booked job rates had dropped roughly 17% from the prior quarter.

The culprit wasn't obvious. Legacy silence-based AMD had been running in their ViciDial environment for years without a problem. But something had shifted in late 2025 and kept getting worse into 2026: carrier call screening had gone mainstream.

iOS 26 Call Screening, Google Call Screen, Samsung Bixby, T-Mobile Scam Shield, AT&T ActiveArmor, and Verizon Call Filter all introduce a brief audio pattern before the live human speaks. Silence-based AMD reads that pattern as a voicemail greeting. It classifies the call as MACHINE and drops it.

The prospect never hears silence. They hear their screening assistant announce the call, decide to accept it — and find the line is already dead.

From the call center's side, that call was logged as a voicemail. From the prospect's side, the call center just hung up on them.

At 15 agents on a predictive dialer, this was happening dozens of times per shift.

## Quantifying the Leak

AMDY.IO's ROI calculator benchmarks recoverable revenue at $24,000 per month per 10-agent operation. Scaled to 15 agents, the theoretical ceiling is $36,000 per month.

This call center's actual loss was lower — not every dropped call was a carrier screening event. A portion of the false positives were standard silence-based AMD errors on live humans without any screening active. But carrier screening misclassification had become the dominant source of loss, and it was growing as more prospects adopted iOS 26 and carrier filtering tools.

The operations manager pulled three months of call logs and ran the numbers. Estimated lost booked jobs per month: 38 to 45. Average job value: approximately $420. That put the monthly revenue leak between $16,000 and $19,000.

The AMD system wasn't protecting the operation. It was quietly billing the operation for every call it misclassified.

## Why Legacy AMD Cannot Detect Carrier Screening

Silence-based AMD works by measuring silence duration and audio patterns at the start of a call. It was built to tell the difference between a live human pickup and a voicemail beep. That binary logic held up reasonably well when those were the only two options.

Carrier screening created a third class. When a prospect has T-Mobile Scam Shield or AT&T ActiveArmor active, the carrier's automated voice announces the call before connecting the human. That announcement has a consistent audio fingerprint. It's not a voicemail. It's not a human. It's a screening event that precedes a human answer.

Silence-based AMD has no category for this. It hears audio that doesn't match a human voice pattern, classifies it as MACHINE, and drops the call. Legacy AMD accuracy already sits around 80% under normal conditions. With carrier screening in the mix, that number gets worse.

This call center was running ViciDial with the default AMD configuration. No modifications. No monitoring for screening-related drops. The system was doing exactly what it was designed to do. The design was just wrong for 2026.

## The CALLGUARD Implementation

CALLGUARD is a detection class inside AMDY.IO's ML audio fingerprint engine. It doesn't replace the HUMAN and MACHINE classifications — it adds a third output: CALLGUARD, returned when the audio fingerprint matches a known carrier or device screening pattern.

Covered services in production as of 2026: iOS 26 Call Screening, Google Call Screen, Samsung Bixby, T-Mobile Scam Shield, AT&T ActiveArmor, and Verizon Call Filter.

When ViciDial receives a CALLGUARD result instead of MACHINE, it doesn't drop the call. The operations team configured three responses: retry the call after a short delay (giving the prospect time to dismiss the screening prompt and answer directly); route to a live agent queue with a brief hold message (treating the call as a probable human connection); or leave a targeted voicemail scripted for prospects who screen calls — acknowledging the screening and giving a clear callback number.

The install was one line added to the ViciDial AMD configuration. No platform migration. No new dialer. No developer work beyond the initial setup. The team was live the same day.

## Month One Results

The call center tracked results for 30 days after CALLGUARD went live.

CALLGUARD events identified per day: 22 to 31. Calls successfully converted to live connections after retry or queue routing: 61%. Incremental booked jobs recovered: 43. Average job value: $420. Month one revenue recovery: $18,060.

The ghost call rate dropped 74%. Caller ID reputation metrics stabilized within two weeks. Agents stopped reporting dead air as a daily complaint within the first week.

Compliance exposure also decreased. Ghost calls register as abandoned calls in your logs — TCPA risk by definition. Fewer ghost calls means fewer abandoned call events. The accuracy problem and the compliance problem were the same problem.

## What the Numbers Mean for Your Operation

The $18,000 recovery at 15 agents lines up with the $24,000 per 10-agent benchmark once you account for the fact that not every dropped call was a screening event. As carrier screening adoption grows through 2026, the proportion of CALLGUARD events in any outbound operation will keep climbing.

If you're running 20 agents, the math scales. If you're in home services, insurance, solar, or debt collection, your prospects are exactly the demographic that adopted iOS 26 and carrier filtering tools earliest.

Your legacy AMD system doesn't know the difference between a voicemail and a Google Call Screen prompt. It drops both. You're paying for every lead it classifies wrong.

The 14-day free trial at [AMDY.IO](https://amdy.io) costs nothing to start and has no setup fees. The ROI calculator on the site gives you a specific monthly figure based on your agent count and average job value.

## Why One Line of Code Was Enough

AMDY.IO was built specifically for ViciDial environments. No platform migration. No replacing Asterisk. No rebuilding your dialer logic.

The one-line install drops into your existing ViciDial AMD configuration and replaces the silence-based detection engine with the ML audio fingerprint system. ViciDial receives the same AMD result format it already expects — now with three possible outputs: HUMAN, MACHINE, or CALLGUARD.

Your existing call routing logic handles each result. You configure what happens on CALLGUARD. Everything else stays the same.

That's why the call center was live the same day. There was nothing to rebuild.

## FAQs

**What is CALLGUARD and how is it different from standard AMD?** CALLGUARD is a dedicated detection class inside AMDY.IO's ML engine that identifies calls intercepted by carrier and device screening services. Standard AMD returns HUMAN or MACHINE. CALLGUARD adds a third result for calls intercepted by iOS 26 Call Screening, Google Call Screen, Samsung Bixby, T-Mobile Scam Shield, AT&T ActiveArmor, or Verizon Call Filter — so your ViciDial system can retry or reroute those calls instead of dropping them as voicemails.

**Why does legacy silence-based AMD misclassify carrier screening calls?** Silence-based AMD was designed to distinguish a live human pickup from a voicemail greeting by measuring silence duration and audio patterns. Carrier screening services play an automated announcement before connecting the human. That announcement doesn't match a human voice pattern, so silence-based AMD classifies it as MACHINE and drops the call. The prospect was ready to answer.

**How long does it take to deploy CALLGUARD on a ViciDial system?** It's a one-line change to your ViciDial AMD configuration. Most call centers are live the same day. No platform migration, no new dialer, no developer work required beyond the initial setup.

**What happens when ViciDial receives a CALLGUARD result?** You configure the response. Common options include retrying the call after a short delay, routing to a live agent queue, or leaving a targeted voicemail. The call is not dropped as a voicemail — you decide how to handle the screening event.

**Is CALLGUARD live now or is it a planned feature?** CALLGUARD is live in production as of 2026. It covers iOS 26 Call Screening, Google Call Screen, Samsung Bixby, T-Mobile Scam Shield, AT&T ActiveArmor, and Verizon Call Filter. Not a roadmap item.

**How much revenue can a 15-agent home services call center recover?** The benchmark is $24,000 per month per 10 agents. At 15 agents, the theoretical ceiling is $36,000 per month. Actual recovery depends on your call volume, average job value, and the proportion of dropped calls attributable to carrier screening versus other AMD errors. The ROI calculator at AMDY.IO gives you a specific figure based on your numbers.

**Does CALLGUARD work with dialers other than ViciDial?** Yes. Native one-line integration is available for ViciDial, Asterisk, GoAutoDial, FreePBX, and Issabel. Any SIP-based dialer can connect via WebSocket API.

---

Carrier screening isn't going away. iOS 26, Google Call Screen, and the major carrier filtering tools are standard features now, not edge cases. Every outbound call center running legacy silence-based AMD is dropping a growing share of prospects who were ready to answer.

The fix is specific, fast, and measurable. Start your 14-day free AMD trial at [amdy.io](https://amdy.io) and run the ROI calculator against your own numbers. The figure you get back will tell you whether this is worth 30 minutes of your time.
