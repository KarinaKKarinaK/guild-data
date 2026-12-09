# Guild

The open market for task data: people record how they do real tasks, companies license the recordings to train AI.

[Live demo](https://guild-data.vercel.app) | [Pipeline](docs/PIPELINE.md) | [Pricing](docs/PRICING.md) | [Architecture](docs/ARCHITECTURE.md)

![A 3D robot arm reaches, grips and carries a glass mug](docs/arm.gif)

Companies post the tasks their AI needs to learn. People record themselves doing them: hands on a phone or laptop camera, or a screen recording of a software task. Every recording is checked, labelled and listed with a training licence. The person who did the work keeps ownership and earns 80% each time it is licensed.

Built at the HK AI Summit hackathon. It is a working demo: no money moves, and sample listings and sample sellers are seeded.

## What it does

- **Two ways to earn.** Record for a request and be paid its rate when the clip passes, or record anything and earn a share each time it sells.
- **Three ways to add data.** Film your hands in the app (verified live), record your screen (desktop browsers), or upload an existing video (listed as not verified, cannot fill a paid request).
- **Your hand drives a robot arm.** In the recorder, hand tracking moves a 3D arm that can pick up a cup. The recording is stored as state, action and next state, not only as video.
- **Proof on every clip.** Each step of processing is written to an append-only, hash-chained trail that a buyer can read.
- **Open prices.** One hourly rate per task, moved by open requests against listed supply, published as JSON.

## How it works

![One clip travels from request to payout](docs/flow.gif)

- **In the browser:** MediaPipe tracks hands, face and body pose live, and a random "show N fingers" challenge means a clip cannot be filmed in advance.
- **Frame analysis:** six frames are sampled for quality metrics, object labels (EfficientDet-Lite0) and perceptual hashes. Nothing leaves the device until the seller submits.
- **On the server:** an authenticity and duplicate check, then the Kimi vision model (`kimi-k2.6`) labels the task, lists the steps and checks the clip matches the request.
- **Score and price:** a 1 to 5 score from technical checks, label completeness and Kimi's content score sets the price from the task's market rate.
- **Evidence trail:** every step is stored as a SHA-256 hash-chained event, readable at `/api/provenance/[id]`.

Full stage-by-stage table: [docs/PIPELINE.md](docs/PIPELINE.md).

## Recognition

- 2nd place, Startup track (AWS and Microsoft), Hong Kong AI Summit BUILD ACROSS Hackathon 2026 (over 60 teams)

## Tech stack

Next.js 16, React 19, Tailwind 4, Vercel, Neon Postgres, Vercel Blob, MediaPipe tasks-vision, three.js, GSAP and Lenis, Kimi (Moonshot) vision API.

## Run it locally

```sh
pnpm install
vercel link
vercel env pull .env.local                        # DATABASE_URL, BLOB_READ_WRITE_TOKEN, KIMI_API_KEY
node --env-file=.env.local scripts/init-db.mjs    # tables and sample data, safe to rerun
pnpm dev
```

Tests: `pnpm test`. Environment variables, seed scripts and deploy: [docs/SETUP.md](docs/SETUP.md).

## More

- [Data processing pipeline](docs/PIPELINE.md): all eight stages, the two labelling systems, authenticity layers, what is stored per clip
- [Pricing](docs/PRICING.md): how rates and clip prices are set, and reported market prices
- [Pages and API](docs/PAGES.md): every page with screenshots, the phone app, API endpoints
- [Architecture](docs/ARCHITECTURE.md): system diagram and project structure
- [Setup](docs/SETUP.md): environment variables and helper scripts
- [Known limits](docs/LIMITS.md): what the demo does not do yet

## Licence

The code is released under the [MIT License](LICENSE).

Third-party material is not covered by that licence:

- Sample listing photos are from Wikimedia Commons (public domain and CC BY / CC BY-SA). Authors, licences and links are in [public/tasks/CREDITS.md](public/tasks/CREDITS.md). `wiring.jpg` was supplied by the team and its source is not recorded.
- The hero video and its poster image are third-party and should be replaced before any commercial use.
- MediaPipe models are Apache 2.0, from Google.
