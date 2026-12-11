# Playout-Watermark Causality Stamping to Annihilate Blind Speech Collisions in Delayed Calls

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Cooperative Interfaces](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=cooperative-interfaces)

---

### Why We Invented This Technology
On video and voice calls, the small delay in the audio hides the cues people use to take turns, so two people start speaking at once, both stop, both say 'no, you go ahead', and then both start again. By my rough estimate this affects several hundred million remote workers, students, telehealth patients and families every day, costing each about 5-10 seconds a few times per call; the harm is mild but constant, and it falls hardest on quieter people, non-native speakers and people with hearing loss, who give up trying to speak. If nothing changes, calls keep wasting millions of hours a day worldwide and keep favouring whoever is most willing to talk over others.

### The Innovation
## Abstract
Call latency lets two people start talking before either can hear the other. Published remedies add warning cues or mute by rank whenever speech overlaps, which also penalises deliberate back-channels and interjections. This concept attaches a *heard-watermark causality stamp* to every talk-spurt onset: the media timestamp of each remote stream that had actually reached the speaker's ear, minus a reaction margin. Comparing two stamps, each in its source's own RTP clock, shows without clock synchronisation whether two onsets were mutually unheard. Only such provably blind collisions are resolved. The later spurt is deleted at the forwarding unit before anyone hears it, and its speaker is cued within a syllable or two and given the next turn. The winner never perceives a collision, so the stop-apologise-restart cycle cannot begin.

## Background & Prior Work
Conversational gaps cluster around 200 ms (Stivers et al., 2009), while one-way call delay often exceeds the 150 ms ITU-T G.114 target, so parties start "simultaneously" without knowing it. The obvious remedies are already published:
- **US 5,818,514** attributes collisions to transmission delay, breaks ties by fairness or rank, signals losers to stop and keeps a waiting list.
- **US 2009/0220064** cuts the lower-ranked speaker's audio and queues them.
- **US 10,057,426** ranks by cumulative talk time.
- **US 11,363,083** plays a pre-emptive cue sent over a signalling channel faster than the audio path.
- **US 2024/0339116** predicts speaking intent.
- **BFCP (RFC 4582)** floor control requires explicit requests.

As summarised in the search results (full claims not reviewed), these act on overlap or predicted intent. None was found to determine what each speaker had actually heard at onset. They therefore cannot separate delay-induced blind collisions from deliberate interjections, back-channels and laughter. That measurement is the contribution here; arbitration, suppression, queuing and fast-path cues are acknowledged prior art.

## Competitive Landscape & Strategic Edge
Zoom, Microsoft Teams, Google Meet, Webex and open-source selective forwarding units (SFUs) such as Jitsi, mediasoup, LiveKit and Janus offer raise-hand buttons, active-speaker highlighting and loudest-N audio forwarding. To my knowledge, none ships collision arbitration. The blind spot is twofold. Industry either attacks latency itself, which is physically bounded, or gives humans more cues to process. The patent literature applies floor control to overlap indiscriminately, which is unacceptable in full-duplex conversation. The edge here is an objective per-ear test that restricts intervention to events nobody intended. It fails open with legacy clients and needs no clock synchronisation, machine learning or audio decoding, so it works under end-to-end encryption. It fits in one RTP header extension plus a small SFU rule.

## Core Concept
**Inversions and biological motif.** Three assumptions are reversed:
1. Delay is a resource. Every packet spends tens to hundreds of milliseconds in the pipeline before becoming sound, and a collision can be removed in that time.
2. The collision is deleted rather than signalled, so only one person ever has to react.
3. Simultaneity is judged in each listener's perceptual time, not wall-clock time.

The resolution borrows from DNA strand-displacement winner-take-all circuits (Cherry & Qian, 2018), where competing signal species annihilate pairwise before the reporter and the survivor is restored to full strength. Here the "reporter" is the ear. The genetic toggle switch (Gardner et al., 2000) supplies the bistable tie-break memory used in the peer-to-peer embodiment.

**Stamp generation (client).** For each remote audio source k, the client keeps a 1 s ring buffer mapping local monotonic time to the RTP timestamp of the source-k sample being emitted by the loudspeaker. This is the jitter-buffer playout timestamp corrected by the OS-reported output latency.
- After echo cancellation, a voice activity detector (VAD) declares onset when speech probability is ≥0.8 in 2 of 3 consecutive 10 ms frames, back-dated to the first voiced frame.
- Let t_on be the local capture time of the onset and T_b its own RTP timestamp.
- The stamp for spurt b of participant j is S_b = {spurt_id, T_b, [(k, W_b[k])]}, where W_b[k] is the source-k timestamp that was sounding at local time t_on − ρ.
- ρ is the reaction margin: sound heard less than ρ before onset could not have influenced the decision to speak. Default 200 ms, configurable 120–300 ms (an estimate from human auditory reaction times).
- Sources played within the last 2 s are listed (at most four); unlisted sources count as unheard.
- The stamp is about 8 bytes per source and rides in an RFC 8285 header extension on the first five packets of the spurt, for loss redundancy.

**Blindness test.** For spurt a (participant i, onset T_a) and spurt b (participant j, onset T_b):
- deaf(b→a) ⇔ W_b[i] < T_a
- deaf(a→b) ⇔ W_a[j] < T_b
- blind(a,b) ⇔ deaf(b→a) ∧ deaf(a→b)

Each comparison is made inside one source's own RTP clock (modular 32-bit arithmetic), so no cross-device synchronisation is required. SFUs that rewrite timestamps apply their existing offset map. Network delay, jitter buffering, Bluetooth output latency and asymmetric routes are captured automatically because the watermark is measured at the ear. If W_b[i] ≥ T_a, j had heard i, and b is an informed overlap (interjection, back-channel, laughter) that is forwarded untouched.

**Annihilation at the SFU.** The first spurt to arrive on an idle floor is forwarded immediately, with zero added latency. When the first packet of a later spurt b arrives, the SFU evaluates blind(a,b) against every spurt currently being forwarded. If the test is true:
- None of b's packets is forwarded to anyone.
- YIELD(b, winner) is sent to j and QUEUED(j) to all participants.
- The gate closes when j is silent for 300 ms.
- The gate opens unconditionally after T_ovr = 1.5 s (range 1–2.5 s) of persistent speech, so nobody can be silenced for longer than T_ovr.

Because the decision precedes forwarding, no fragment of b is ever rendered and the winner continues undisturbed. A missing stamp (packet loss, legacy client) is treated as "informed", so the system fails open to present-day behaviour.

**Cue and reserved turn.** On YIELD, j's client renders within one audio frame:
- an amber tile border;
- a 120 ms falling two-tone earcon, roughly 1.8→1.2 kHz, chosen above the band where own-voice energy is assumed strongest (level to be tuned);
- optional phone or watch haptics.

Cue latency after onset equals VAD delay (30–50 ms) plus uplink plus downlink. That is roughly 50–210 ms for one-way network delays of 10–80 ms (an estimate).

If the gated spurt contained ≥250 ms of voiced speech (which filters coughs), j receives a turn credit shown to everyone as "j next". The credit expires on use or after 30 s. When the floor has been idle for 300 ms, the SFU sends GO(j). For T_res = 2.5 s, onsets from non-holders are escrowed for up to 250 ms:
- If a spurt from j arrives and the two are mutually blind, the non-holder spurt is annihilated.
- Otherwise it is released, and receivers' jitter buffers absorb the burst by standard time-scale acceleration.

Credits queue first-in, first-out. This protects hesitant speakers without rank-based muting.

**Other embodiments.**
- *Peer-to-peer:* both clients run the same test on the two stamps. The receiver discards the loser's spurt in its jitter buffer before playout, since the stamp is readable on packet arrival. The winner is the holder of a replicated tie bit that flips after each collision, initialised by comparing DTLS fingerprints.
- *Mixing bridge:* the watermark refers to the mix timeline, and the bridge maps it to the contributing spurts.
- *Optional, untested:* on headsets, sidetone normally at about −15 dB is low-passed at 500 Hz while gated, signalling "not going through" via self-hearing. The risk is that efficacy is unknown and it is unusable on loudspeakers.
- *Optional:* gated fragments ≤2.5 s are buffered and replayed at the winner's next pause instead of being discarded. The risk is staleness. Queued playback is known from push-to-talk messaging.

## Physics & Logical Feasibility
No physical limit is approached. The method adds about 40 bytes to five packets per spurt and a few integer comparisons. The correctness argument runs as follows:
- The SFU receives b's stamp with b's first audio packet, so the gating decision always precedes forwarding. A blind loser's audio cannot reach any ear.
- The mutual stop-and-restart cycle requires both parties to hear the overlap. The winner hears none, so the cycle cannot start.

The watermark is observable: WebRTC's jitter buffer (NetEq) tracks playout timestamps and audio APIs report output latency. Residual error (tens of milliseconds, more for Bluetooth) is absorbed by ρ.

Assumptions:
- Per-source forwarding or cooperating peers.
- VAD placed after echo cancellation.
- RTP timestamps that advance through silence (RFC 3550).

Human stopping time after the cue, estimated at a few hundred milliseconds, affects only how many syllables the loser wastes, not the guarantee.

## Implementation Readiness & Key Constraints
Roadmap (estimates):
- **Months 0–3:** patch libwebrtc (watermark ring buffer, header extension negotiated through SDP extmap) and write a module for one open-source SFU.
- **Months 3–6:** bench tests under emulated one-way delay of 50–600 ms (Linux netem) with scripted talkers. Metrics are leaked blind overlaps (target zero) and falsely gated informed overlaps.
- **Months 6–12:** human studies on cue design, ρ and T_ovr, plus an IETF Internet-Draft for the extension.

About five engineers plus a study gives an estimated USD 0.6–0.9 million.

Constraints:
- Browser vendors control WebRTC audio internals. A JavaScript-only variant with coarser watermarks may be possible via AudioWorklet (unverified).
- Output-latency reporting quality varies by device.
- Proprietary platforms must adopt the server rule.

No experimental results exist yet.

## Utility & Purpose
The problem statement estimates about 30 seconds lost per participant per day across roughly 300 million daily participants. The cost falls hardest on hesitant speakers, who withdraw after losing repeated collisions. This mechanism removes the mutual-collision event itself and guarantees the yielding party the next turn. Immediate beneficiaries:
- remote and hybrid teams;
- telehealth consultations;
- remote interpreting;
- users on satellite or congested mobile links, where delay is largest;
- non-native speakers;
- audio-only participants (drivers, blind users) who cannot see visual pre-speech cues.

Deliberate overlap is untouched, so conversational warmth, back-channels and legitimate interruption are preserved.

## Potential Applications & Impact
- **Meetings:** the stamp gives the first objective, per-event measurement of delay-induced collisions, enabling quality-of-experience metrics more specific than latency alone.
- **Voice AI agents:** the stamp tells an agent whether a human barge-in was a response to what it had actually played or a blind coincidence. This is an open issue in full-duplex dialogue systems.
- **High-delay links:** geostationary satellite, deep-field research stations and crewed spaceflight relays benefit, because the test scales to any delay without retuning.

A standardised "what had the listener heard" primitive could also support captioning alignment, remote teaching, moderated debates and conversation-analytic research. It replaces wall-clock overlap with perceptual concurrency as the unit of analysis.

## Market/Adoption Feasibility (If Applicable)
Marginal cost is near zero: no hardware, no new codec, negligible bandwidth and CPU. Open-source SFUs and WebRTC-based products can adopt it through a negotiated header extension, and mixed deployments degrade gracefully because unstamped clients fail open. Barriers:
- vendor inertia on proprietary platforms;
- the need for user-experience evidence;
- per-device output-latency calibration;
- setting defaults (on for meetings, off for music or debate formats).

Enabling factors already in place are SFU architectures, RFC 8285 extensions, client-side VAD and time-scaling jitter buffers. Open publication prevents a single vendor from fencing off the stamp.

## Risk & Counterarguments
- **Misreported output latency** (notably Bluetooth) may misclassify overlaps. ρ and fail-open limit the harm.
- **VAD false onsets** may mint spurious credits. The 250 ms voiced-speech minimum and expiry mitigate this.
- **Perceived censorship:** a gated speaker may feel silenced. The cap T_ovr, visible "not delivered" and "next" indicators, and a per-meeting toggle address this.
- **Residual waste:** the loser still loses a syllable or two, so friction is minimised rather than literally zero for that person.
- **Unfair connectivity:** first-arrival arbitration could favour participants with better links. Credits compensate.
- **Forged stamps** can at worst restore today's behaviour.
- **Accessibility** requires multimodal cues. No audio is stored, which limits privacy exposure.

## Open Questions & Future Research Directions
- What values of ρ and T_ovr are optimal across languages and overlap-tolerant conversational cultures?
- Which cue stops speech fastest with least annoyance, and does sidetone dulling work?
- Should arbitration weight recent talk share instead of arrival order, given the escrow latency this would add?
- Can pre-speech prediction (breath, lip aperture) generate provisional stamps that shrink the loser's wasted fragment?
- How do very large meetings, mixing bridges and multi-SFU cascades propagate watermarks?
- Does buffered replay of short yielded fragments help or confuse?
- Can voice agents consume stamps directly?

## Novelty Threshold Justification
**Medium novelty.** The closest art is [US 5,818,514](https://patents.google.com/patent/US5818514) and [US 2009/0220064](https://patents.google.com/patent/US20090220064) (delay-caused collision arbitration, suppression, queues), and [US 11,363,083](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11363083) (fast-path pre-cue). These already publish arbitration, yield signalling and waiting lists, so those elements are not claimed as new. What is new is the heard-watermark stamp, the clock-free mutual-deafness test in each source's RTP clock, and intervention restricted to provably blind onsets with pre-forwarding deletion. One search aimed at this mechanism returned no match.

Caveats:
- The claimed mechanism of [US 9,866,681](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9866681) was not visible in the search snippet.
- Adjacent practice recalled but not searched: voice-AI clients reporting played-audio offsets at barge-in.

## References & Prior Art Checks
From recall:
- Stivers et al., PNAS 2009
- Cherry & Qian, Nature 2018
- Gardner, Cantor & Collins, Nature 2000
- ITU-T G.114
- RFC 3550, RFC 4582, RFC 6464, RFC 8285

Found by search:
- [US 5,818,514](https://patents.google.com/patent/US5818514)
- [US 2009/0220064](https://patents.google.com/patent/US20090220064)
- [US 10,057,426](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10057426)
- [US 9,866,681](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9866681)
- [US 11,363,083](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11363083)
- [US 2024/0339116](https://patents.google.com/patent/US20240339116A1/en)
- [US 10,511,718](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10511718)

**Prior art searched:**
1. "patent teleconference participants begin speaking simultaneously due to latency, detect collision, suppress one participant's audio and notify to yield, priority queue next speaker". Used: US 5,818,514; US 2009/0220064; US 10,057,426; US 9,866,681; US 2024/0339116.
2. "video conferencing "about to speak" OR "intent to speak" pre-speech cue detection indicator sent ahead of audio to reduce turn-taking collisions latency". Used: US 11,363,083.
3. "conference server arbitrates overlapping talk spurts using playout timestamp causality, drops losing talk spurt before playout in jitter buffer, floor reservation for yielded speaker". No matching mechanism found; nearest was US 10,511,718 (recorded-conference playback ordering).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/playout-watermark-causality-stamping-to-annihilate-blind-speech-collisions-in-delayed-calls)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-playout-watermark-causality-stamping-to-annihilate-blind-speech-collisions-in-delayed-calls)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-playout-watermark-causality-stamping-to-annihilate-blind-speech-collisions-in-delayed-calls)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Playout-Watermark-Causality-Stamping-to-Annihilate-Blind-Speech-Collisions-in-Delayed-Calls.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Playout-Watermark-Causality-Stamping-to-Annihilate-Blind-Speech-Collis.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Playout-Watermark-Causality-Stamping-to-Annihilate-Blind-Speech-Coll.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/hVa9wad9fx2KmyD759H9MkpeYqiKFKl1Wgdr4g9C9Wo)
- [View Implementation Guide on Arweave](https://arweave.net/hzN0WOdx53JU8qSS2kRZN6pAXKxXTbH0lfhrJGpUHs0)

**Suggested Citation:**
> Unpatentable.org (2026). *Playout-Watermark Causality Stamping to Annihilate Blind Speech Collisions in Delayed Calls.* Defensive Publication Series.
> https://unpatentable.org/innovation/playout-watermark-causality-stamping-to-annihilate-blind-speech-collisions-in-delayed-calls

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Cooperative Interfaces",
  "published": "2026-12-11",
  "arweave_main_tx": "hVa9wad9fx2KmyD759H9MkpeYqiKFKl1Wgdr4g9C9Wo",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "hzN0WOdx53JU8qSS2kRZN6pAXKxXTbH0lfhrJGpUHs0",
  "value_unlocked": "$28B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
