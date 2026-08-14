---
title: "Why Your AMD Spectrogram Shows Noise Spikes But No Voice: Comfort Noise, Codec Artifacts, FAS, and Silent Human Pickups Explained"
slug: why-your-amd-spectrogram-shows-noise-spikes-but-no-voice
date: 2026-08-14
heroImage: ./why-your-amd-spectrogram-shows-noise-spikes-but-no-voice.png
---

Your AMD classifies a call as HUMAN. Your agent picks up. Dead air. The spectrogram shows clear energy spikes in the 200–800 Hz band, but nothing a human said produced them. You burn the contact, the agent sits confused, and it happens again on the next call.

This isn't a mystery. It's a well-defined set of acoustic and signaling problems that legacy AMD systems are structurally incapable of distinguishing. Here's exactly what's happening, why silence-based AMD can't solve it, and what a diagnostic checklist looks like for ops managers trying to isolate the root cause.

## The Core Confusion: Energy Is Not Voice

Legacy AMD works by measuring energy. It sets a silence threshold, waits for audio above that threshold, and classifies the call based on timing and duration. Brief early energy suggests HUMAN. A longer, patterned burst suggests MACHINE.

That logic falls apart the moment the audio channel carries anything other than a clean human voice or a clean voicemail greeting. In real-world VoIP environments, the channel almost always carries something else first.

## The 5 Root Causes of Noise Spikes Without Voice

### 1. Comfort Noise Generation (CNG / RFC 3389)

When a VoIP call has no active speech, many endpoints and gateways inject synthetic background noise to prevent the listener from perceiving a dead line. Defined in RFC 3389, this is standard behavior across SIP infrastructure. The noise is low-level, typically modeled on the ambient noise profile of the sending endpoint, and sits in the 100–500 Hz range.

On a spectrogram, CNG shows up as a low, relatively flat energy floor with slight variation. No harmonic structure. No formants, no pitch contour, no voiced consonant bursts. But it is energy above zero, and a threshold-based AMD reads that as "someone is there."

If the voicemail system hasn't engaged yet and CNG is filling the silence between answer and greeting, your AMD fires HUMAN before the greeting even starts.

### 2. Codec and VAD Switching Transients

Voice Activity Detection inside codecs like G.729, G.722, and Opus continuously toggles between active and inactive states. When VAD switches states, or when the codec changes bitrate or comfort noise parameters, it produces a brief transient — a short burst of energy that is not speech.

These transients can look dramatic on a spectrogram: a sharp broadband spike, then silence. The duration is often 20–80 ms, which is long enough for a silence-based AMD to register as the start of a human utterance.

The acoustic signature is distinct from speech if you know what to look for: no formant transitions, no fundamental frequency, energy spread across the spectrum rather than concentrated in speech bands, and an abrupt onset with no natural attack curve.

### 3. Ringback Tail Bleed

Ringback tone doesn't always stop cleanly at the moment of answer. On some carriers and SIP trunks, the ringback audio bleeds into the first 100–300 ms of the connected call. Your dialer receives a SIP 200 OK, the call is technically answered, AMD starts its analysis window — and the audio it's analyzing is still the tail end of a ringback tone.

Ringback has a well-defined spectral signature (440 Hz + 480 Hz in North America), but if AMD is measuring energy presence rather than spectral content, it reads that tail as early speech energy and misclassifies.

### 4. RF and Cellular Handoff Static

When a called party is on a mobile network and the call connects during a cell tower handoff, the first 200–500 ms of audio can carry RF interference, static bursts, or noise artifacts before the audio path stabilizes. This is especially common on congested networks or in areas with marginal coverage.

The spectrogram shows broadband energy spikes — sometimes quite loud — with no speech structure. A threshold-based system sees energy and starts its classification clock. By the time the audio clears and the voicemail greeting begins, AMD has already committed to HUMAN.

### 5. Real Silent Human Pickup

This one isn't a detection failure at all. A real person answers and says nothing. They pick up and wait — suspicious of unknown numbers, in a noisy environment, or just cautious.

Your AMD classifies the call as HUMAN. That's correct. There's no voicemail greeting, no machine. The problem is caller behavior, not AMD accuracy. But because the agent gets dead air, it gets logged as a false positive and inflates your error rate metrics.

Distinguishing this from the other four causes matters because the fix is different. Causes 1 through 4 require better audio analysis. Cause 5 requires agent training, call scripting that handles silence, or a brief automated prompt before the transfer.

## FAS vs. AMD: Two Separate Problems That Get Conflated

False Answer Supervision (FAS) is a signaling-layer problem. It happens when a carrier or gateway sends a SIP 200 OK before anyone has actually picked up. The network says the call is connected, the audio channel is open, but what AMD is analyzing is pre-answer audio — ringback bleed or network noise.

AMD classification is an audio analysis problem. It happens after the call is answered and involves interpreting what's on the channel.

These are two distinct failure modes requiring different diagnostics. If you're seeing noise spikes at the very start of your analysis window — before any greeting or speech could logically occur — check your SIP ANSWER timestamp against your first audio energy timestamp. A gap under 50 ms between the SIP 200 OK and the first energy spike is a strong indicator of FAS or ringback bleed, not an AMD classification error.

If the noise spike appears 300–600 ms into the call, you're more likely looking at CNG, codec transients, or cellular handoff static.

## Why ML-Based AMD Handles This Better

Silence-based AMD has one instrument: energy presence. It cannot distinguish a CNG noise floor from a voiced fricative. It cannot tell a codec transient from the start of "Hello." It measures that *something* is there — not *what* that something is.

ML models trained on real, dispositioned call audio learn the difference between noise signatures and speech. Speech has harmonic structure, formant transitions, fundamental frequency contours, and temporal patterns that noise doesn't replicate. A model trained on thousands of actual calls — including noisy ones, cellular ones, and calls with CNG-heavy silence — builds internal representations that separate these classes.

Comfort noise looks nothing like a voicemail greeting when you're measuring formants. A codec transient looks nothing like "You've reached the voicemail of..." when you're tracking pitch contour. That's why AMDY.IO's ML engine achieves 99% accuracy in live deployments: it's analyzing audio fingerprints — the spectral shape, harmonic content, and temporal dynamics of what's actually on the channel — not silence thresholds.

The CALLGUARD detection class adds a third classification for calls intercepted by iOS 26 Call Screening, Google Call Screen, Samsung Bixby, and carrier-level filters like T-Mobile Scam Shield, AT&T ActiveArmor, and Verizon Call Filter. These interceptions produce audio signatures that are neither a standard HUMAN pickup nor a standard MACHINE greeting. Forcing them into either bucket produces bad outcomes. CALLGUARD flags them separately so your system can retry, reroute, or leave a targeted message instead of losing the connection entirely.

## Diagnostic Checklist for Ops Managers

Work through these in order when debugging AMD noise false positives:

**Check the SIP ANSWER timestamp vs. first audio energy.** Energy appearing within 50 ms of the 200 OK points to FAS or ringback bleed — a carrier or SIP trunk issue, not an AMD classification problem.

**Check the spectral shape at the noise spike.** Pull the raw audio and examine the spectrogram. Is there harmonic structure? Formant transitions? Flat broadband energy means noise, not voice. If your AMD classified that as HUMAN, it's measuring energy presence, not speech.

**Check codec and VAD configuration on your SIP endpoints.** If you're running G.729 with aggressive VAD, disable VAD or switch to a codec with less aggressive comfort noise behavior and retest. Document whether false positive rates shift.

**Check your disposition data for silent human pickups.** If agents report dead air but call recordings show no audio at all — not noise, just silence — you're likely dealing with cause 5. That's a caller behavior pattern, not an AMD failure.

**Check for cellular-heavy contact lists.** If a significant portion of your list is mobile numbers, cellular handoff static is a plausible contributor. Compare false positive rates between mobile and landline segments before adjusting any thresholds.

## Conclusion

Noise spikes on a spectrogram without voice aren't a single problem. They're five distinct problems with different causes, different acoustic signatures, and different fixes. Conflating FAS with AMD classification — or treating a silent human pickup as a detection failure — leads you to tune thresholds that make everything worse.

If your current AMD can't tell comfort noise from a human voice, that's a structural limitation of silence-based detection. The fix isn't a better threshold. It's a system that analyzes what the audio actually is.

[AMDY.IO](https://amdy.io) uses ML-based audio fingerprint analysis with 99% accuracy and a dedicated CALLGUARD class for screened calls. Flat $79/month, unlimited channels, 14-day free trial.

## FAQs

**What is comfort noise generation and why does it trigger AMD false positives?**
Comfort noise generation (CNG), defined in RFC 3389, is synthetic background noise injected into VoIP calls during silence to prevent the listener from perceiving a dead line. Silence-based AMD detects this noise as energy above threshold and can classify the call as HUMAN before any actual speech occurs.

**What is the difference between FAS and an AMD classification error?**
False Answer Supervision (FAS) is a signaling-layer problem where a carrier sends a SIP 200 OK before the call is genuinely answered, exposing AMD to pre-answer audio. An AMD classification error is an audio analysis failure where the system misinterprets what's on the channel. They produce similar symptoms but require different fixes.

**Why does a codec transient appear on a spectrogram as a noise spike?**
When VAD inside codecs like G.729 or Opus switches between active and inactive states, it produces a brief broadband energy burst. That transient isn't speech, but it registers as a spike on a spectrogram. Threshold-based AMD reads it as the start of a human utterance.

**If a real person answers and says nothing, is that an AMD false positive?**
No. If a human picks up and stays silent, HUMAN is the correct classification. The dead air the agent experiences is a caller behavior issue, not a detection failure. The fix is agent scripting or an automated prompt — not AMD tuning.

**How does ML-based AMD distinguish noise from voice when silence-based systems cannot?**
ML models trained on real call audio learn the acoustic properties of speech: harmonic structure, formant transitions, pitch contour, and temporal dynamics. Comfort noise, codec transients, and RF static don't share those properties, so a trained model can separate them even when all produce similar energy levels.

**What is CALLGUARD and why does it matter for spectrogram analysis?**
CALLGUARD is a detection class in AMDY.IO that identifies calls intercepted by iOS 26 Call Screening, Google Call Screen, Samsung Bixby, and carrier filters like T-Mobile Scam Shield, AT&T ActiveArmor, and Verizon Call Filter. These produce audio signatures that are neither a standard human pickup nor a standard voicemail greeting. Classifying them as either produces incorrect outcomes; CALLGUARD flags them separately so you can act on them appropriately.

**What should I check first when debugging AMD noise false positives?**
Start with the SIP ANSWER timestamp versus the first audio energy timestamp. A gap under 50 ms suggests FAS or ringback bleed at the signaling layer. Then examine the spectral shape of the noise spike: flat broadband energy points to CNG or RF interference, not speech. Work through the full diagnostic checklist before touching any AMD thresholds.
