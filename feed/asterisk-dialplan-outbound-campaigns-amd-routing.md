---
title: "Asterisk Dialplan for Outbound Campaigns: AMD Routing Logic That Maximizes Agent Talk Time"
slug: asterisk-dialplan-outbound-campaigns-amd-routing
date: 2026-08-19
hero: /images/asterisk-dialplan-outbound-campaigns-amd-routing.png
---

Outbound call centers live and die by agent talk time. Every second an agent spends listening to a voicemail greeting, waiting through silence, or sitting idle while the dialer figures out what it connected to is a second not spent talking to a prospect.

The Asterisk dialplan is where that problem either gets solved or gets worse. A well-structured dialplan with solid answering machine detection (AMD) routing logic keeps agents on live calls. A poorly structured one wastes 30–40% of their day on dead air and voicemail.

This article walks through how to build AMD routing logic into your Asterisk dialplan for outbound campaigns, what each routing branch should look like, and why the detection engine you choose matters just as much as the dialplan itself.

## What the Asterisk Dialplan Actually Controls in an Outbound Campaign

The Asterisk dialplan is a set of instructions that tells Asterisk what to do with a call at each step. For outbound campaigns, the critical moment is right after the far end picks up. At that point, the dialplan needs to branch based on what answered: a live human, a voicemail or answering machine, or a carrier screening system or AI call filter.

Without AMD, the dialplan has no way to distinguish between these. It either dumps every answered call to an agent—flooding them with voicemail—or applies a fixed silence timer that misclassifies too many calls in both directions.

With AMD integrated, the dialplan receives a detection result and routes accordingly. That result becomes the branching condition for everything that follows.

## The Three Routing Branches Every Outbound Dialplan Needs

A production outbound dialplan should handle at least three distinct outcomes after a call is answered.

### Branch 1: HUMAN

When AMD returns a HUMAN result, the dialplan bridges the call to an available agent immediately. Speed matters here. Any delay between the human answering and the agent speaking causes the contact to hang up or say "hello?" multiple times, which damages answer rates over time.

The dialplan logic should pull the next available agent from the queue, bridge the call with minimal post-detection latency, and log the result for reporting. In Asterisk dialplan syntax, this looks like:

```
exten => _X.,n,AGI(amd_result.agi)
exten => _X.,n,GotoIf($["${AMD_RESULT}" = "HUMAN"]?human,s,1)
exten => _X.,n,GotoIf($["${AMD_RESULT}" = "MACHINE"]?machine,s,1)
exten => _X.,n,GotoIf($["${AMD_RESULT}" = "CALLGUARD"]?callguard,s,1)
exten => _X.,n,Hangup()

[human]
exten => s,1,Queue(agents,t,,,,60)
exten => s,n,Hangup()
```

### Branch 2: MACHINE

When AMD returns a MACHINE result, the call should never reach an agent. Route it to a pre-recorded voicemail drop, log the outcome, and hang up. Agents stay free for live connections.

```
[machine]
exten => s,1,Playback(voicemail_message)
exten => s,n,Hangup()
```

Some campaigns skip the voicemail drop entirely and just hang up. Either approach works depending on your campaign strategy—the point is that no agent time gets consumed.

### Branch 3: CALLGUARD (Carrier and OS Screening)

This is the branch most dialplans ignore, and in 2026 that's becoming a real problem. iOS 26 Call Screening, Google Call Screen, Samsung Bixby, T-Mobile Scam Shield, AT&T ActiveArmor, and Verizon Call Filter all intercept calls before a human ever hears them. They answer the call, play a screening prompt, and wait.

Legacy AMD engines hear that prompt and misclassify it as either a human or a machine. Either way, the routing goes wrong. Agents get connected to a bot asking "who's calling and why," or the call gets dropped as a voicemail hit.

A proper CALLGUARD branch handles this separately:

```
[callguard]
exten => s,1,Playback(callguard_response)
exten => s,n,Set(RETRY_FLAG=1)
exten => s,n,Hangup()
```

You can play a short response designed to pass the screening prompt, flag the record for a retry at a different time, or shift to a different channel strategy. What you should not do is send it to an agent or count it as a voicemail hit.

## Why Detection Accuracy Shapes Dialplan Performance More Than Routing Logic

You can write a perfect dialplan and still get poor results if the AMD engine feeding it is inaccurate.

Legacy Asterisk AMD uses silence duration and energy thresholds to guess what answered. It works reasonably well for old-school answering machines with predictable greeting patterns. It struggles with modern voicemail systems with short, clipped greetings; carrier screening systems that answer immediately and speak; humans who pause before saying anything; and noisy environments where energy thresholds misfire.

The misclassification rate for legacy AMD in real-world outbound campaigns is high enough to meaningfully cut into agent productivity. A HUMAN call routed to a voicemail drop is a lost opportunity. A MACHINE call routed to an agent is wasted time and a frustrated rep.

[AMDY.IO](https://amdy.io) replaces the silence-based approach with a machine learning engine that analyzes audio fingerprints in real time. It classifies calls as HUMAN, MACHINE, or CALLGUARD with 99% accuracy and integrates into Asterisk via a one-line install. The CALLGUARD class is specifically built to catch the carrier and OS screening systems that are now intercepting a growing share of outbound calls.

## Structuring the Dialplan for Scale

A single-campaign setup is straightforward. Multi-campaign environments need more structure.

### Use Separate Contexts Per Campaign

Different campaigns have different voicemail drop messages, different retry logic, and sometimes different queue priorities. Keeping each campaign in its own dialplan context prevents one campaign's logic from bleeding into another.

```
[campaign_insurance]
exten => s,1,AGI(amd_result.agi)
...

[campaign_mortgage]
exten => s,1,AGI(amd_result.agi)
...
```

### Pass AMD Results as Channel Variables

If you're running a dialer layer like ViciDial on top of Asterisk, the AMD result should be passed as a channel variable so the dialer can log it, update the lead record, and make retry decisions. This is where the WebSocket API becomes useful for custom integrations.

### Set Realistic Timeouts

AMD detection takes time. If your dialplan moves too fast, it will route calls before the result is ready. Set a reasonable timeout on the AGI call and define a fallback branch for cases where detection doesn't complete in time. Routing uncertain calls to a short hold queue—rather than directly to an agent or voicemail drop—is a safe default.

## Retry Logic: What to Do With MACHINE and CALLGUARD Results

Routing is only half the equation. What happens to contacts that hit the MACHINE or CALLGUARD branch matters just as much for campaign performance.

For MACHINE hits, common strategies include scheduling a callback at a different time of day, leaving a voicemail drop and removing the contact from the immediate callback queue, or flagging for a manual callback if the lead score is high enough to warrant it.

For CALLGUARD hits, the contact never actually heard your call—so they shouldn't be treated the same as a voicemail hit. Options include retrying at a different time when screening is less likely to intercept, routing to an SMS or email follow-up, or flagging for a manual call where an agent can navigate the screening prompt directly.

Building this logic into your dialplan or CRM integration means CALLGUARD hits aren't simply lost. They become a separate segment with their own follow-up path.

## A Note on Compliance

Outbound dialers operate under TCPA and related regulations that govern how and when you can call contacts, what constitutes an abandoned call, and how voicemail drops must be handled. Accurate AMD classification directly affects compliance. A HUMAN call that gets routed to a voicemail drop because AMD misclassified it isn't just a lost opportunity—it's a compliance event.

Accurate detection is a risk management issue, not just a performance one.

## FAQs

**What is the Asterisk dialplan and how does it relate to outbound calling?**
The Asterisk dialplan is a configuration that defines how Asterisk handles calls at each step. For outbound campaigns, it controls what happens after a call is answered—including how AMD results are used to route calls to agents, voicemail drops, or retry queues.

**How does AMD integrate into an Asterisk dialplan?**
AMD typically integrates via an AGI script that runs after the call is answered. The script returns a result variable (such as HUMAN, MACHINE, or CALLGUARD), and the dialplan uses that variable as a branching condition to route the call appropriately.

**What is CALLGUARD and why does it need its own routing branch?**
CALLGUARD is a detection class that identifies calls intercepted by carrier and OS screening systems like iOS 26 Call Screening, Google Call Screen, T-Mobile Scam Shield, and others. These systems answer the call before a human hears it, so they need separate routing logic rather than being lumped in with a human answer or a voicemail hit.

**Why does legacy Asterisk AMD perform poorly on modern calls?**
Legacy AMD uses silence duration and audio energy thresholds to classify calls. Modern voicemail systems, carrier screening prompts, and variable human speech patterns fall outside the parameters those heuristics were designed for, which leads to frequent misclassification.

**How do I handle MACHINE results without wasting agent time?**
Route MACHINE results to a pre-recorded voicemail drop or a direct hangup, depending on your campaign strategy. The key is that no agent gets bridged to the call. Log the result and apply retry logic based on your campaign rules.

**Can I use the same AMD routing logic across multiple campaigns in Asterisk?**
You can, but separate dialplan contexts per campaign give you more control. Different campaigns often need different voicemail messages, retry rules, and queue priorities—mixing them in a single context creates maintenance headaches at scale.

**What is a realistic talk time improvement from accurate AMD routing?**
It depends on your current misclassification rate. Campaigns running legacy AMD in environments with modern voicemail and carrier screening often carry significant dead time. Accurate three-class detection—HUMAN, MACHINE, CALLGUARD—eliminates the two most common sources of wasted agent time: voicemail calls reaching agents and CALLGUARD calls being misrouted entirely.

## Build the Dialplan Around Accurate Detection

The routing logic described here is only as good as the signal feeding it. A dialplan that branches on HUMAN, MACHINE, and CALLGUARD works well when those classifications are accurate. It works poorly when the AMD engine underneath is guessing based on silence timers.

If your agents are spending meaningful time on voicemail or on calls that turn out to be carrier screening systems, the detection layer is the right place to start. [AMDY.IO](https://amdy.io) integrates into Asterisk with a one-line install, returns accurate three-class results in real time, and costs $79 per month with no per-channel limits. There's a 14-day free trial if you want to test it against your current call mix before committing.
