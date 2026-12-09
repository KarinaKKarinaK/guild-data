# Architecture

```mermaid
flowchart TB
    subgraph Browser
        R[Recorder<br/>MediaPipe hands, face, pose]
        Q[Frame analysis<br/>metrics, hashes, object labels]
        T[three.js arm<br/>driven by hand landmarks]
    end
    subgraph Vercel
        N[Next.js 16<br/>pages, server actions, API routes]
    end
    Blob[(Vercel Blob<br/>video, episode files)]
    PG[(Neon Postgres<br/>users, uploads, requests,<br/>purchases, events)]
    Kimi[Kimi vision API<br/>Moonshot]

    R --> Q
    R --> T
    Q --> N
    R --> Blob
    N --> PG
    N --> Kimi
    N --> Blob
```

**Stack:** Next.js 16, React 19, Tailwind 4, Vercel, Neon Postgres, Vercel Blob, MediaPipe tasks-vision, three.js, GSAP and Lenis, Kimi (Moonshot) vision API. Sign-in is the app's own: scrypt password hashes and a session cookie.

## Project structure

```
app/
  page.tsx            landing page
  record/ sell/ calls/ buy/ market/ profile/ login/
  api/                upload (the pipeline), blob, check, index, provenance, dataset
  actions.ts          server actions: sign-in, requests, asks, purchases, golden clips
components/
  Recorder.tsx        camera, live tracking, challenge, robot arm
  UploadForm.tsx      progress view for the pipeline
  ClipStats.tsx       result, checks and both labelling systems for one clip
  ArmScene.tsx        scroll-driven 3D scene on the landing page
  Dither.tsx          the halftone poster background
  CostChart.tsx  Benefits.tsx  SellStart.tsx  Calculator.tsx  Tabs.tsx  Glyph.tsx
lib/
  score.ts            scoring, pricing, hashing, matching, authenticity. Pure, shared by browser and server
  score.test.mjs      tests for the above
  quality.ts          in-browser frame analysis and the MediaPipe models
  arm.ts              the 3D arm, mug and workbench, built from primitives
  server.ts           database, sessions, market query, evidence log
scripts/              init-db.mjs, seed-wong.mjs, verify-seller.mjs
docs/                 detailed docs, screenshots, animations and the social preview image
```

[Back to README](../README.md)
