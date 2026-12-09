# Data processing pipeline

![The eight stages of the pipeline, lighting up in turn](pipeline.gif)

A recording is submitted automatically when it stops, and runs to completion with a progress view. Most of the work happens in the browser, so labelling costs nothing to offer and nothing leaves the device until the seller submits.

What talks to what, in order:

```mermaid
sequenceDiagram
    participant D as Device (browser)
    participant B as Vercel Blob
    participant A as /api/upload
    participant K as Kimi
    participant DB as Postgres

    D->>D: 1. Live tracking and challenge while recording
    D->>D: 2. Sample 6 frames: quality metrics, hashes, object labels
    D->>B: 3. Video file and episode file
    D->>A: 4. URLs, metrics, hashes, labels, 6 frames
    A->>DB: 5. Authenticity and duplicate check
    A->>K: 6. Frames and request text
    K-->>A: Task, steps, skill, flags, match and completed
    A->>DB: 7. Score, price, evidence trail
    A->>DB: 8. Request payout if every check passes
    A-->>D: Report: score, price, labels, payout
```

| # | Stage | Where | What it does | Code |
|---|---|---|---|---|
| 1 | Live capture | Browser | MediaPipe tracks both hands (21 landmarks each), face mesh and body pose at camera rate. Warnings show while filming: hands out of frame, too dark, moving too fast. A random "show N fingers" challenge is checked against the hand landmarks. Phone motion sensors are logged alongside | `components/Recorder.tsx` |
| 2 | Frame analysis | Browser | Six frames are sampled across the clip. Measured: resolution, length, brightness, sharpness, camera shake, share of frames with hands. An object detector (EfficientDet-Lite0, 80 everyday objects) labels each frame. A SHA-256 fingerprint of the file and a 64-bit difference hash per frame are computed | `lib/quality.ts` |
| 3 | Upload | Browser to Blob | The video and the episode file go straight to storage with a short-lived client token | `app/api/blob` |
| 4 | Submit | Browser to server | The server receives URLs, metrics, hashes, open source labels and the six frames as JPEG | `app/api/upload` |
| 5a | Authenticity | Server | For in-app recordings: the tracking stream must cover the video (at least 30% of 10 tracked frames per second) and every challenge must be passed. A clip that fails is stored but never listed | `authenticity()` in `lib/score.ts` |
| 5b | Originality | Server | Exact copies match on the fingerprint. Re-encoded copies match when two thirds of the frame hashes are within 10 of 64 bits. A copy is stored but never listed or paid | `nearDuplicate()` in `lib/score.ts` |
| 6 | Language model | Server to Kimi | `kimi-k2.6` sees the six frames and returns: the task it sees, labels (task, industry, camera angle, tools), a step list, a skill read, a content score from 1 to 5, privacy flags, and for a request whether the clip matches it and was completed | `review()` in `app/api/upload` |
| 7 | Score and price | Server | Score 1 to 5 from the technical checks (40%), label completeness (20%) and Kimi's content score (40%). Without Kimi: 60% technical, 40% completeness. Price follows from the task's market rate | `finalScore()`, `listPrice()` |
| 8 | Request payout | Server | Paid only if: recorded in the app, Kimi does not say "different task" or "not completed", the score is 3 or more, and the labels match the request. If Kimi did not run, the object detector must have seen the objects the request names | `app/api/upload` |

## Two labelling systems

The report shows only what each system actually returned.

| System | Runs | Returns |
|---|---|---|
| **Open source: MediaPipe** | On the seller's device | Objects with confidence and frame counts, hand coverage and confidence |
| **Kimi (`kimi-k2.6`)** | On the server, from six frames | Task, labels, steps, skill, content score, privacy flags, and the task check for requests |

## Authenticity

| Layer | How it works | Status |
|---|---|---|
| Challenge and response | A few seconds in, a random prompt ("show 3 fingers"), checked against live landmarks. Cannot be filmed in advance | Built, required for in-app recordings |
| Hand tracking stream | Landmarks from the session must cover the video | Built, required for in-app recordings |
| Motion sensors | Accelerometer and gyroscope logged with the video | Built, recorded. Not required, since laptops have none |
| Duplicate detection | Fingerprint and perceptual hashes against everything on the platform | Built. Not checked against footage elsewhere online |
| Device attestation, C2PA | App Attest, Play Integrity, content credentials | Not built |

## What is stored for a clip

- **Video** and, for in-app recordings, an **episode file** (`guild-episode-v2`): per-frame hand landmarks for both hands, body pose, gripper pose with the action to the next frame, motion sensor traces, and the challenge result. No joint angles of any one robot, so it is not tied to one machine.
- **Labels**: the seller's own, the open source detections, and Kimi's.
- **Evidence trail**: one event per step (`observed`, `labelled`, `proposed`, `task_check`, `priced`, `accepted`, and `duplicate` or `unverified` when a clip is refused). Each event stores a SHA-256 hash that covers the event before it, so an edited or deleted event breaks the chain. `/api/provenance/[id]` returns the trail as one certificate and reports whether the chain is intact.

[Back to README](../README.md)
