# SoundDoctor — Machine Stethoscope

Record ten seconds of machine sound in your browser, see its spectral fingerprint, and get plain-language triage: ranked candidate faults, an estimated cost of waiting, and an ordered disposal checklist.

Built for the **AWS Amplify Your Ideas** competition (#workplace-efficiency). Designed for small factories and workshops that have a veteran mechanic's ear but no vibration analyzer, no reliability team, and no budget for either.

> **Honesty note:** The built-in seed fault sounds are **synthetic** — generated programmatically to illustrate characteristic spectral shapes. They are not recordings of real machines. This project contains no real user data, no customer recordings, and no field measurements. Match scores show similarity to synthetic profiles; they are not validated diagnostic accuracy. All cost figures are labelled estimates.

## Features

- **No-account seed demo** — six built-in synthetic sounds (normal operation, bearing wear, misalignment, looseness, cavitation, ambiguous) playable on the first screen, so the mechanism is visible before any microphone permission.
- **Live spectrum view** — Web Audio API FFT rendered in real time, with dominant peaks marked; fault peaks highlighted against the normal baseline.
- **Spectral fingerprint matching** — each recording is reduced to normalised band energies, peak positions/heights, and shape descriptors, then compared with the seed fault library. Results are ranked relative match scores, worded as "consistent with," never as a definitive diagnosis.
- **Record or upload** — capture ~10 seconds from a phone/laptop microphone, or upload a short audio clip. Analysis runs entirely on-device; nothing is uploaded unless you explicitly save a record.
- **Downtime cost estimator** — enter your own estimated cost per hour of unplanned downtime and an estimated stop duration; the tool shows the estimated exposure with its inputs visible. Arithmetic on your numbers, not measured loss data.
- **Disposal checklist** — per-fault ordered steps: inspect, photograph, measure, schedule, stop-and-escalate criteria. Tick steps off and save the record.
- **Inspection history** — saved records with timestamps, so "it sounded worse last Tuesday" becomes a trend the whole shift can see.

## Architecture

```
┌──────────────────────────── Browser (phone / laptop) ───────────────────────────┐
│  Microphone / upload ──► Web Audio API AnalyserNode (FFT)                       │
│                              │                                                  │
│                              ▼                                                  │
│                     Spectral fingerprint                                        │
│                     (band energies, peaks, shape)                               │
│                              │                                                  │
│                              ▼                                                  │
│                     Match vs. seed fault library ──► Triage + checklist UI      │
└──────────────────────────────────┬──────────────────────────────────────────────┘
                                   │ only when user saves a record
┌──────────────────────────────────▼──────────────────────────────────────────────┐
│  AWS Amplify                                                                    │
│  ├─ Hosting   static web app                                                    │
│  ├─ Data      inspection records + fault library (AppSync / DynamoDB)           │
│  └─ Storage   optional saved recordings (S3)                                    │
└─────────────────────────────────────────────────────────────────────────────────┘
```

Key design choices:

- **All signal processing is client-side.** No inference endpoint, no GPU, no paid AI API. This keeps cost near zero, works on poor workshop connectivity, and means recordings stay on the device by default.
- **Classical, transparent matching.** Distance between normalised fingerprints, converted to relative scores. The user sees the same peaks the algorithm used.
- **Amplify Gen 3 backend as code** (`amplify/` directory): Data models for `InspectionRecord` and `FaultProfile`, optional Storage bucket for clips, Hosting wired to the repo for CI/CD.

## Local development

The app is a single static page (`app/index.html`, zero dependencies). Serve it with any static server; microphone access needs HTTPS or localhost.

```bash
# from the app directory
cd app
python3 -m http.server 8000 --directory app
# open http://localhost:8000
```

Open the local URL printed by the dev server. The seed demo, spectrum view, matching, estimator, and checklist all work locally without any backend. Saving records to Amplify Data requires a deployed sandbox backend:

```bash
# optional: provision a personal cloud sandbox backend (requires AWS credentials)
aws amplifygen3 deploy --prebuilt app  # Amplify Gen 3 (competition requirement); see docs/amplify-skill-proof-plan.md
```

Microphone capture requires a secure context: `localhost` works; on a phone, use the deployed HTTPS URL.

## Deployment (AWS Amplify)

1. Push this repository to GitHub (or your Git provider).
2. In the AWS Amplify console, choose **Create new app → Host web app**, connect the repository and branch.
3. Amplify detects the Gen 2 backend (`amplify/`) and provisions Hosting, Data, and Storage; accept the default build settings, or use the committed `amplify.yml` if present.
4. Deploy. The generated HTTPS URL is the shareable demo link — seed sounds work with no account.

To tear down a sandbox backend: `aws amplifygen3 deploy --prebuilt app  # Amplify Gen 3 (competition requirement); see docs/amplify-skill-proof-plan.md delete`.

## Cost (estimates)

Estimates for planning, based on the structure of Amplify free-tier allowances at the time of writing. **Verify current pricing in the AWS console before relying on these figures** — free-tier terms change.

| Component | Use here | Estimated monthly cost at workshop scale |
|---|---|---|
| Amplify Hosting | Static app, a few GB transfer | $0 within free-tier allowance (estimate) |
| Amplify Data (AppSync + DynamoDB) | Records + fault library, thousands of small operations | $0 within free-tier allowance (estimate) |
| Amplify Storage (S3) | Optional saved 10-second clips | $0 within free-tier allowance (estimate); cents beyond |
| Client-side FFT | All analysis | $0 |
| Paid AI / inference | None used | $0 |

Expected total: **an estimated $0/month** for a single workshop or classroom inside free-tier allowances; small single-digit dollars per month (estimate) beyond them, before any serious scale.

## Limitations

- **Synthetic seed library.** Seed sounds are generated, not recorded from real machines. They demonstrate the mechanism; they do not validate diagnostic accuracy.
- **Uncalibrated microphones.** Phone frequency response, cases, wind, and background noise all distort recordings. Normalisation and shape-based matching mitigate but cannot eliminate this.
- **Triage, not diagnosis or safety certification.** Output is guidance for a human decision. Stop-and-escalate criteria in the checklist exist precisely because the tool can be wrong.
- **No labelled field dataset (yet).** A production version would need consented recordings from real machines, across devices and environments, validated against teardown findings. That work has not been done and is not claimed here.
- **Downtime figures are user-input estimates**, shown with their inputs, never presented as observed loss data.

## Project layout

```
sounddoctor/
├── app/        # web application (front end + Amplify backend definition)
└── docs/
    ├── article-en.md     # competition article (English)
    ├── video-script.md   # <3-minute demo video script & storyboard
    └── README.md         # this file
```

## License

MIT — see `LICENSE` if present in the repository root.
