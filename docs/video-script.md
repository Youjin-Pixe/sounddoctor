# SoundDoctor — Demo Video Script (under 3 minutes)

**Format:** Screen recording with English voice-over. Target runtime **2:40–2:55** at a natural narration pace (~130 words/minute; narration below is ~350 words).
**Honesty rules for the recording:** All seed sounds shown are synthetic and labelled on screen as "Synthetic seed sound." No real factory recordings or user data are shown. Every money figure is labelled "estimate" on screen. Do not claim diagnostic accuracy.

---

## Shot 1 — Hook: the machine is talking (0:00–0:20)

- **Visual:** Title card: "SoundDoctor — the machine stethoscope." Cut to the app's first screen: five seed-sound cards, no login prompt. Cursor hovers, does not click yet.
- **On-screen text:** `No account needed · Synthetic seed sounds`
- **Narration:** "This is SoundDoctor, built for the AWS Amplify Your Ideas competition. Every small factory has one person who can hear a fault before anyone sees it. SoundDoctor turns that ear into a tool anyone on shift can use. No account, no analyzer — just ten seconds of sound."

## Shot 2 — Normal: the green light (0:20–0:55)

- **Visual:** Click the **Normal operation** seed. The spectrum animates in: a clean, low harmonic stack, peaks marked. Result panel slides in with a green indicator: "Consistent with normal operation."
- **On-screen text:** `Synthetic seed: normal operation`
- **Narration:** "Start with a healthy machine. This is a synthetic seed sound, generated to show the shape of normal. The spectrum is clean — energy concentrated at the rotation frequency and its multiples. Green light: nothing here needs your attention today. That baseline matters, because a fault is only visible against normal."

## Shot 3 — Bearing fault: the red peak (0:55–1:35)

- **Visual:** Click the **Bearing wear** seed. New spectrum: repetitive high-frequency energy, a tall red peak highlighted and pulsing. Side-by-side mini comparison with the normal spectrum. Ranked matches appear: "Bearing wear — strongest match" above the other candidates, each with a relative match bar.
- **On-screen text:** `Synthetic seed: bearing wear · Match = similarity, not a diagnosis`
- **Narration:** "Now the same machine with a worn bearing — again, a synthetic seed. Hear the repetitive ticking. On the spectrum, that becomes a red peak in the high frequencies, exactly where rolling elements striking a defect put their energy. SoundDoctor compares this spectral fingerprint against its fault library and ranks the candidates. It says 'consistent with bearing wear' — triage, not a verdict."

## Shot 4 — What waiting costs (1:35–2:05)

- **Visual:** Scroll to the downtime estimator. Type in an illustrative line cost (e.g. ¥800/hour) and an estimated unplanned-stop duration; the panel computes an estimated exposure figure. The word "estimate" is visible next to every number; inputs are shown, not hidden.
- **On-screen text:** `Your numbers in, estimate out — not measured loss data`
- **Narration:** "A red peak alone changes nothing, so SoundDoctor asks what an hour of downtime costs your line — your estimate, in your currency. Here, an illustrative eight hundred yuan an hour. Now 'check it sometime' has a price, and a supervisor can decide: run to Friday, or stop it now."

## Shot 5 — Disposal checklist: closing the loop (2:05–2:35)

- **Visual:** Open the disposal checklist for bearing wear: ordered steps with checkboxes (inspect, photograph, check temperature, schedule replacement, stop-and-escalate criteria). Tick two boxes; save the record; it appears in the history list with a timestamp.
- **On-screen text:** `Inspect → schedule → record`
- **Narration:** "Finally, the checklist: what to inspect first, what to photograph, when to stop the machine, and when to call a specialist instead. Tick the steps, save the record, and the next shift inherits evidence instead of 'it sounded funny.' That is the closed loop."

## Shot 6 — Honest close (2:35–2:55)

- **Visual:** Back to the first screen. Small print panel visible: synthetic seeds, phone microphone limits, analysis runs on-device. End card: "SoundDoctor — built on AWS Amplify. Analysis in your browser; hosting, records, and optional storage on Amplify's free tier (estimated $0/month at workshop scale)."
- **On-screen text:** `Synthetic seeds · On-device FFT · Amplify free tier (estimate)`
- **Narration:** "To be clear: the seed sounds are synthetic, and a phone is not a calibrated analyzer. But the analysis runs entirely in your browser, and Amplify hosts the app and records at an estimated zero dollars a month at this scale. SoundDoctor does not replace the veteran's ear. It gives everyone else a stethoscope."

---

## Production notes

- Record at 1080p; keep the spectrum animation full-screen in Shots 2–3 — the red peak must be readable without zooming.
- Burn in captions; many judges watch muted. Keep the "Synthetic seed" and "estimate" labels in the captions too, not only in voice-over.
- If a real fan or motor recording is added later, label it with device and date, and keep the synthetic-seed shots as the mechanism proof; do not present any recording as field validation data.
- Runtime check: read the narration aloud once before recording; trim Shot 3 first if over 3:00.
