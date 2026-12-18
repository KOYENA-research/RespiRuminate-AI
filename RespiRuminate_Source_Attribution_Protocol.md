# RespiRuminate-AI — source-attribution reference method (protocol insert)

## Decision

With one microphone in a shared pen, **do not claim acoustic individual-calf attribution**. A single pen microphone supports group-level cough-event monitoring, not reliable assignment of each event to one of 20 calves. Unless the study adds an independent source-identification reference, remove “attribution error ≤10%” as a progression gate.

The recommended feasible option is to add synchronised, fixed, multi-view video of the shared pen and assess **source-identifiability**, not acoustic localisation accuracy. If video is not feasible, retain pen audio as group-level only and analyse individual calf audio–clinical links only in the five individually monitored hutches.

## Recommended reference method for the shared pen

1. **Animal identity:** Use existing individual ear-tag IDs where visible. If not sufficiently visible on video, use a veterinarian-approved, non-toxic, temporary visual marking system (e.g., high-contrast numbered markers) after IAEC review. Avoid any marker that causes distress, entanglement or changes normal behaviour.
2. **Camera coverage:** Use two or more fixed, time-synchronised views positioned to cover the full pen and the head/neck region of animals as far as practicable. Before data collection, perform a coverage test with all calves present and document blind spots. No moving camera operator should be required during recording.
3. **Time synchronisation:** Prefer a shared hardware clock/timecode for audio and video. If separate devices are used, record a simultaneous visible LED flash and audible sync pulse at the start and end of each session. Confirm drift and document the residual alignment error. Prespecify event matching within ±1.0 s only if the measured sync error is substantially smaller than that window.
4. **Independent annotation streams:**
   - Audio annotators label cough / non-cough / uncertain and event onset/offset from audio alone, blinded to clinical findings and video-derived animal IDs.
   - Two trained video reviewers independently inspect the synchronised video (with audio muted) around candidate event windows. They record visible animal ID, whether a cough-compatible expulsive movement is visible, visibility/occlusion, and confidence. Reviewers remain blinded to clinical/ultrasound findings and to each other's labels.
   - Disagreements are adjudicated by a third reviewer who is also blinded to clinical data. Preserve the original independent labels.
5. **Reference categories:** For each candidate audio event, classify the visual reference as (a) one identifiable calf, (b) cough-like event visible but calf ID obscured, (c) no matching visible cough-like event, or (d) indeterminate/occluded. Do not force an ID for categories (b) or (d).
6. **Primary pen-level outcome:** Report the *source-identifiability proportion* = number of audio-confirmed cough events with a single calf ID agreed by the adjudication process / all audio-confirmed cough events reviewed in the pen. Report the unresolved/occluded proportion separately. Provide numerator and denominator, not only a percentage.
7. **Optional attribution error:** Only calculate an attribution error if there is a separate operational source-attribution method whose assigned IDs can be compared against the independently adjudicated video reference. Define error as discordant IDs among events with an identifiable reference ID. Do not call “unknown” events errors; report them separately. With only one pen microphone and no automated/localisation system, there is no acoustic attribution output to score, so this error metric is not applicable.
8. **Reliability:** Report raw agreement for the two video reviewers and an appropriate chance-corrected agreement statistic for animal-ID assignment where the number and distribution of IDs support it. Because sparse categories and prevalence imbalance can distort kappa, present the confusion matrix and the unresolved category as well.
9. **Welfare and governance:** Camera placement and markers must be non-invasive and reviewed under the animal protocol/IAEC process. Restrict the field of view to the animals; avoid recording staff or visitors where possible. Store video securely, use coded animal IDs in analysis files, restrict access, define retention/deletion periods, and document any incidental human recording procedures under institutional policy.

## If video is not feasible (simpler alternative)

- Remove `attribution error ≤10%` from the progression rule.
- For each individually miked hutch, the calf identity is known from the housing/microphone mapping, subject to checks that the correct calf occupies the hutch and no neighbouring audio dominates.
- Treat the shared-pen recording as group-level only. Do not assign pen cough events to individual calves, and do not link pen audio to individual clinical scores.
- Report the fraction of pen events that are clearly audible and annotatable, plus the fraction that can be source-identified only if an independent reference is available.

## Recommended replacement for the abstract

If multi-view synchronised video is added:

> “For the shared pen, source identifiability will be assessed against blinded, adjudicated review of synchronised multi-view video and individually coded calves; unresolved events will remain unassigned.”

Use this only after the camera/video reference has been incorporated into the approved protocol.

If video is not added:

> “Individual audio–clinical linkage will be restricted to the five individually miked hutches; the shared-pen microphone will support group-level event analysis only.”

In this simpler design, delete the attribution-error threshold and replace it with a clearly defined group-level usable-event/annotation endpoint.

## Suggested quality-gate table for the protocol

| Domain | Operational definition | Suggested reporting |
|---|---|---|
| Usable audio | Prespecified fixed-duration windows passing audibility, clipping, signal-to-noise and contamination checks | Usable windows / all scheduled windows, per microphone and housing type |
| Annotation reliability | Two independent audio annotators label the same fixed windows/events | Raw agreement, Cohen’s κ with CI, cough/non-cough/uncertain counts |
| Pen source identifiability | Audio-confirmed cough events with one calf ID established by blinded video adjudication | Identifiable / all pen audio-confirmed cough events; unresolved fraction separately |
| Scan completion | Completed standardised thoracic ultrasound with interpretable required views | Completed interpretable scans / all planned scans |

The numerical cut-offs (e.g., usable audio ≥70%, κ ≥0.60, scan completion ≥90%) should be described as **prespecified operational pilot progression criteria**, not universal standards. Justify them in the protocol and report confidence intervals/denominators where possible.
