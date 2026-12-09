# Pages and API

## Landing page

![Landing page](desktop-landing.jpg)

The four steps as they appear on the landing page. Each poster leans toward the cursor and shows a short label beside it:

![The four step posters, with the cursor crossing them](posters.gif)

Further down the page, scrolling drives a 3D arm that reaches, grips and carries a glass mug, with the frame marked up the way a labelling tool would mark it (joint angles, gripper state, the action, a box round the mug). The same arm appears in the recorder, where your hand drives it. It is the animation at the top of the [README](../README.md).

## On a phone

<img src="phone.gif" alt="Guild running on a phone: landing, steps, Earn and profile" width="250" align="right">

Guild is a web app that installs from the browser: open the site, use the share menu, then Add to Home Screen. It then opens full screen like a native app.

- Four tabs sit in a bar at the bottom: Add data, Earn, Buy data, Profile.
- The recorder uses the phone's camera and motion sensors, so a phone is all the kit a seller needs.
- Every page is laid out for a narrow screen first. Nothing scrolls sideways.
- Screen recording is the one feature that needs a desktop browser.

The animation shows the landing page, the four steps, the Earn page and a seller's profile.

<br clear="both">

## Pages

| Page | Tab | What it does |
|---|---|---|
| `/` | | Full-screen video hero, four posters for how it works, an interactive cost chart, benefits for sellers and buyers, a scroll-driven 3D arm that picks up a glass mug |
| `/record` | Add data | Pick a task, then film. Hands, face and body tracked live, a robot arm that mirrors your hand, live warnings, the finger challenge |
| `/sell` | Earn | Three ways to add data, top-paying tasks, open requests, your uploads with price and ask |
| `/sell/[id]` | Earn | Processing report for one clip, and the form to confirm labels and make it golden |
| `/calls` | Earn | Open requests: search, filter, record for one, or submit a clip you already have. Buyers post requests here |
| `/buy` | Buy data | Marketplace with filters and tags |
| `/buy/[id]` | Buy data | Evidence trail, price breakdown, licence, labelling options |
| `/market` | Buy data | The Guild Index and the price board per task |
| `/profile` | Profile | Earnings this month and all time, a 30-day chart, earnings by task, recent sales |
| `/login` | Profile | Email and password, seller or buyer |

**Earn.** Three ways to add data as posters, the seller's totals, top-paying tasks and open requests.

![Earn page](desktop-earn.jpg)

**Open requests.** What companies are asking for, with the rate, hours collected and budget. Buyers post from the form on the right.

![Open requests](desktop-requests.jpg)

**Profile.** A seller's earnings this month and all time, a 30-day chart, earnings by task and recent sales. The account shown is a seeded sample seller.

![Seller profile](desktop-profile.jpg)

## API

| Endpoint | What it returns |
|---|---|
| `POST /api/upload` | Runs the pipeline for one recording |
| `POST /api/blob` | Client upload token for the video |
| `POST /api/check` | Originality check before submitting |
| `GET /api/index` | The open price index, as JSON |
| `GET /api/provenance/[id]` | Provenance certificate for a clip |
| `GET /api/dataset/[id]` | Dataset manifest for a request's owner, with a fixed 80/10/10 split |

[Back to README](../README.md)
