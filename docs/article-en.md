# SoundDoctor: The Machine Stethoscope for Small Factories That Cannot Afford a Vibration Analyzer

*AWS Amplify Your Ideas — #workplace-efficiency. A browser-only prototype: record ten seconds of machine sound, see its spectral fingerprint, and get a plain-language triage — likely fault, estimated downtime cost, and what to do next.*

## The mechanic who listens

Every small factory has one person everyone calls when a motor starts to sound wrong. He does not reach for an instrument first. He stands still, tilts his head, and listens. A healthy bearing hums. A worn bearing ticks and grinds at a rhythm tied to its rotation. A misaligned shaft throbs once per revolution. A loose mount rattles irregularly. Cavitation in a pump sounds like gravel being shaken in a tin.

That listening skill is real, hard-won, and almost impossible to scale. The veteran is not on every shift. He retires. He is busy on another line when the sound starts. And the alternative — a professional vibration analyzer with calibrated accelerometers, route-based data collection, and a trained reliability engineer — is priced and staffed for large plants, not for a twenty-person workshop running second-hand motors, fans, pumps, and compressors.

SoundDoctor starts from a simple observation: the machines are already talking, and almost every worker already carries a microphone. A phone in a pocket cannot replace a calibrated analyzer, and this project never claims it can. But a phone can do something the workshop currently cannot do at all: turn "it sounds funny" into a picture, a comparison, and a written next step that anyone on shift can act on and hand over.

## What SoundDoctor does

Open the page. No account is required to try it. Six built-in seed sounds are ready on the first screen — normal operation, bearing wear, misalignment, looseness, cavitation, and an ambiguous case — so the mechanism is visible before you record anything. Tap one and you immediately see its spectrum: frequency along the horizontal axis, energy along the vertical axis, with the dominant peaks marked.

Then record ten seconds of your own machine, or upload a short clip. SoundDoctor analyses the audio entirely in the browser, extracts a spectral fingerprint, compares it against the seed fault library, and returns three things:

1. **A triage, not a verdict.** Ranked candidate conditions with relative match scores, worded as "consistent with" rather than "diagnosed as."
2. **An estimated cost of waiting.** You enter rough figures you already know — what an hour of unplanned downtime costs your line, in your currency — and the tool multiplies that estimate by the urgency of the finding, so "check it this week" and "stop it now" stop sounding the same.
3. **A disposal checklist.** Concrete, ordered steps: what to inspect first, what to photograph, what to measure if you have the tool, when to stop the machine, and when to call a specialist instead of opening anything yourself.

That third item is the point. A red peak on a chart changes nothing. A checklist that ends with a recorded decision — inspected, scheduled, stopped, escalated — closes the loop.

## How a spectral fingerprint works

Sound is vibration travelling through air. A rotating machine produces vibration at frequencies tied to its physics. A shaft spinning at 1,500 revolutions per minute rotates 25 times per second, so imbalance and misalignment tend to concentrate energy near 25 Hz and its multiples (50 Hz, 75 Hz, and so on). A damaged bearing produces repetitive impacts as rolling elements pass the defect, which spreads energy into higher-frequency bands with a characteristic repetitive pattern. Looseness generates irregular, broadband rattling. Cavitation produces broad high-frequency noise as vapour bubbles collapse.

SoundDoctor uses the Web Audio API's analyser node, which computes a Fast Fourier Transform (FFT) — an algorithm that decomposes a sound into its component frequencies — directly in the browser. From each recording it derives a compact fingerprint: the relative energy in a set of frequency bands, the positions and heights of the strongest peaks, and simple shape descriptors such as how concentrated or how spread out the energy is. Normalising the fingerprint matters: a loud recording and a quiet recording of the same fault should resemble each other, so the comparison emphasises the *shape* of the spectrum rather than raw volume.

The fingerprint is then compared with each seed profile using a distance measure, and the distances are converted into relative match scores. This is deliberately transparent, classical signal processing — no black-box model, no paid AI inference, nothing leaving the device unless the user chooses to save a record. A maintenance worker can look at the same peaks the algorithm looked at, which is exactly how trust is built with people who already trust their ears.

## Why this fits a small factory, specifically

Large plants buy prediction. Small factories need triage. The questions on a small shop floor are not "what is the remaining useful life of bearing number four?" They are: Is this sound new? Is it getting worse? Can it run until Friday? What do I check first, and what will it cost us if I am wrong?

SoundDoctor is shaped around those questions. Ten seconds is short enough to capture between tasks. The seed library means a new hire can hear what bearing wear *sounds like* before ever meeting it for real — practice, not a leaflet. Saving a record with a timestamp turns one person's memory ("it sounded worse last Tuesday") into a trend the whole shift can see. And because the analysis runs on the phone itself, it works in the noisy, poorly connected corners of a workshop where cloud round-trips fail.

The downtime estimate deserves a note on honesty: it is arithmetic on numbers the user supplies, not a measurement. If a line loses an estimated ¥800 per hour when it stops — an illustrative figure, not a statistic — then a fault that plausibly forces an unplanned stop is framed as "every hour of delay risks roughly this much," which helps a supervisor prioritise. The tool labels every such figure as an estimate, shows its inputs, and never presents it as observed loss data.

## Running it on AWS Amplify: an estimated cost of nearly zero

SoundDoctor is designed so the expensive parts do not exist. FFT analysis is client-side. There is no inference endpoint, no GPU, no streaming pipeline. AWS Amplify provides the three things the prototype actually needs: Hosting for the static web app, Data (AppSync and DynamoDB under the hood) for saved inspection records and the fault library, and optional Storage (S3) if a user chooses to keep a recording with a record.

The table below is an **estimate for planning purposes**, based on the structure of Amplify's free-tier allowances at the time of writing. Free-tier terms change; anyone deploying this should verify current pricing in the AWS console before relying on these figures. The point of the table is the shape of the cost, not false precision.

| Component | What it does here | Illustrative monthly usage (estimate) | Estimated cost |
|---|---|---|---|
| Amplify Hosting | Serves the static app | A few GB of transfer; a handful of builds | $0 within free-tier allowance (estimate) |
| Amplify Data (AppSync + DynamoDB) | Inspection records, fault library | Thousands of small record reads/writes | $0 within free-tier allowance (estimate) |
| Amplify Storage (S3) | Optional saved recordings | A few hundred 10-second clips, if enabled | $0 within free-tier allowance (estimate); cents beyond it |
| Client-side FFT | All signal analysis | Unlimited recordings, on-device | $0 — no server compute |
| Paid AI / inference APIs | None used | — | $0 |

In other words, a single workshop, or a classroom of trainees practising on seed sounds, can plausibly run this for **an estimated $0 per month** inside free-tier allowances, and a busier deployment would be expected to cost small single-digit dollars per month (estimate) before any serious scale. That matters for the audience: a tool for factories that cannot afford an analyzer cannot itself require a subscription to try.

## Honest limitations: synthetic seeds, and what this is not

This section is not fine print. It is part of the design.

**The seed fault library is synthetic.** The six built-in sounds are generated programmatically to illustrate characteristic spectral shapes — a clean harmonic stack for normal operation, repetitive high-frequency impacts for bearing wear, and so on. They are **not recordings of real machines**, they were not collected from any factory, and no real user data, customer recordings, or field measurements are presented anywhere in this project. Synthetic seeds make the mechanism demonstrable on the first screen with no account and no microphone permission, which is why they exist. They also mean the match scores demonstrate *how* comparison works, not validated diagnostic accuracy.

**A phone microphone is not a calibrated sensor.** Frequency response varies by device, cases and wind distort recordings, and workshop background noise contaminates everything. SoundDoctor mitigates this with normalisation and by emphasising spectral shape, but it cannot remove it. Results are triage guidance for a human decision, never a safety certification.

**Real diagnosis needs real data.** A production version would need labelled recordings from actual machines, collected with consent, across device types and environments, validated against teardown findings — work this prototype explicitly has not done. Until then, the honest claim is narrow: SoundDoctor makes machine sound visible, comparable, and actionable for people who currently have only memory and ears.

That narrow claim is still worth making. The veteran mechanic's ear is one of the most valuable instruments in a small factory, and it is the only one that cannot be in two places, cannot be handed to the night shift, and cannot show its work. SoundDoctor does not replace that ear. It gives everyone else a stethoscope, a picture, and a checklist — and gives the veteran something better than "it sounds funny" to work with when they arrive.
