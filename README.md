# Smriti

**Memory care that runs on the phone a family already owns, in the family's own voice.**

Smriti is a supportive memory companion for people living with memory-related conditions:
early dementia, mild cognitive impairment, post-stroke or post-injury memory loss, and
age-related decline. It needs no typing, no sign-in and no internet. It never diagnoses.

- Live web prototype: https://web-eight-plum-92.vercel.app
- Track: HealthTech

## The problem

- About 8.8 million Indians aged 60+ live with dementia, and that is projected to reach
  about 16.9 million by 2036 ([LASI-DAD, Alzheimer's & Dementia, 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10338640/)).
  Many more live with mild cognitive impairment or memory loss after a stroke or injury.
- Specialists are scarce outside big cities, families are often in another city, and most
  memory apps assume a literate, always-online user who can type.
- India has roughly 9.7 lakh ASHA community health workers
  ([NHSRC, Jan 2019](https://www.nhsrcindia.org/sites/default/files/2021-06/ASHA%20Update%20Jan%202019.pdf)).
  They already visit homes, but have no memory-care tool.

## What Smriti does

1. **Capture, don't type.** A family member photographs an old photo and records about
   10 seconds of the story behind it. Smriti turns it into a reminiscence card with
   gentle recall questions. A photo of a medicine strip becomes a reminder schedule.
2. **Familiar voice, not a robot.** The elder taps big picture tiles and hears their own
   family's recorded voice. There is no speech recognition, so any language or dialect works.
3. **Zero-failure games.** Recall games have no wrong-answer state and show the elder no
   score. A missed answer is rephrased more gently, not marked wrong.
4. **ASHA group mode.** One ASHA worker runs a cognitive-stimulation session for several
   elders on one shared phone. The app flags only change from each person's *own* baseline,
   for review with a clinician. It is never a diagnosis.
5. **A caregiver view for family who are far away:** reminders with voice playback,
   adherence, a weekly digest, and new memories added from anywhere.

## What the phone does

| Phone capability | Use in Smriti |
| --- | --- |
| Camera | Scan medicine strips; photograph old family photos |
| Microphone | Record the family's voice notes and reminders |
| On-device AI | OCR reads the strip; a small local model drafts recall questions from a photo and its story, with a template fallback |
| Offline storage | Everything works with no connection; health data stays on the phone unless the family shares it |

## Status: what exists and what we build in the contest window

This repository began as our own earlier prototype of the app shell. We are disclosing
that plainly: it is groundwork, not the contest build.

| | Status |
| --- | --- |
| Patient, caregiver and ASHA views in one Flutter app | Exists (earlier groundwork) |
| No-failure recall games with a rephrase ladder | Exists (earlier groundwork) |
| Recorded-voice reminders and adherence tracking | Exists (earlier groundwork) |
| Own-baseline trend flags (never a diagnosis) | Exists (earlier groundwork) |
| Android build for iQOO 16 | Contest window |
| Camera to on-device OCR to reminder schedule | Contest window |
| Photo + voice-note memory cards, caregiver to ASHA session | Contest window |
| On-device question generation (small local model, template fallback) | Contest window |

Not in scope: diagnosis or clinical assessment, live translation, a cloud sync engine.

## Design principles

- **Supportive, never diagnostic.** Language is descriptive. A trend is "worth reviewing
  with a clinician", never a finding.
- **No wrong answers** on anything the elder sees.
- **Zero speech recognition** on the elder's side, by design.
- **No red anywhere**, and colour is never the only signal (colour-blind and low-vision
  friendly, with large type and tap targets).
- **Offline-first and private by default.**

## Tech

Flutter/Dart app (one codebase, three role views). Local persistence on-device. A FastAPI
backend skeleton exists in `backend/` but the app does not depend on it in this build.

## Run it

```bash
cd frontend
flutter pub get
flutter run -d chrome        # built and verified on Flutter 3.27.1
```

## Repo layout

```
frontend/   Flutter app (see frontend/README.md)
backend/    FastAPI skeleton (see backend/README.md)
docs/       Problem context, positioning, architecture, module specs,
            and FEATURES.md (what is real vs. stubbed)
```
