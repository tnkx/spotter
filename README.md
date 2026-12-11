# Spotter

[![▶ Try the live demo](https://img.shields.io/badge/%E2%96%B6%20Try%20the%20live%20demo-spotter--kappa--two.vercel.app-2f6f4f?style=for-the-badge)](https://spotter-kappa-two.vercel.app/)

**What your customers say, turned into what you post.**

Spotter is a tool for small local businesses (gyms, studios, cafés). It reads a business's reviews, comments and messages. Then it drafts the replies and the social posts in the owner's own voice. The owner approves every one with a click.

**▶ Live demo: [spotter-kappa-two.vercel.app](https://spotter-kappa-two.vercel.app/)**
No sign-up, no install. Everything in it is sample data, and nothing is sent anywhere.

![Spotter: the Today screen](docs/screenshots/2-today.png)

---

## The problem

Small business owners know reviews matter, but they don't have time for them:

- Reviews go unanswered, including the unhappy ones that every future customer reads.
- What customers praise ("the coaches know your name") never makes it into the marketing.
- Posting on several social channels, each with its own rules, takes hours a week.

## What Spotter does

The demo follows **Maya**, who owns *Kiln Street Gym*, an independent strength gym with 48 Google reviews.

| Screen | What it does |
|---|---|
| **Onboarding** | Account, connection, and a 5-step voice set-up. Spotter reads the Google listing and the website, so the owner only confirms what it found: services, audience, area, tone, and words to use or avoid. |
| **Today** | What needs attention: reviews waiting for a reply, the unhappy ones first, the rating, and an alert when a complaint suddenly grows (e.g. a broken machine mentioned 3× in a week). |
| **Reviews** | A drafted reply for every review, in two versions (warm or short). A draft that promises something is marked "Check first". Five-star replies can be published in bulk. |
| **Insights** | Praise and complaint topics, three customer personas with evidence, the customers' own words, worries to answer, questions that become an FAQ, and landing-page previews per persona. |
| **Studio** | A weekly content plan, plus a brief and shot-by-shot script for videos, carousels, images and stories, built from real reviews. A person films it; Spotter writes the direction. |
| **Posts** | One review becomes a post previewed on **15 channels**, each following that platform's real rules (character limits, link placement, formats, Reddit communities, TikTok drafts…). |
| **Channels** | Per channel: what Spotter can read back (reach, audience, best time to post) and how posts look there. |
| **Free report** | A one-page "here's what your customers say" report, used to win new businesses. |

![Reviews with drafted replies](docs/screenshots/3-reviews.png)
![One post, previewed on every channel](docs/screenshots/5-posts.png)

## Design principles

- **Nothing goes out on its own.** Every reply and every post waits for the owner's click.
- **Real words over marketing speak.** Posts lead with a customer's own quote or a real number. Spotter keeps a list of phrases nobody actually wrote ("Unlock your potential") and avoids them.
- **Complaints become fixes.** Each complaint topic comes with a concrete suggestion. For example, "Crowded at 6pm" becomes a weekly "quiet hours" post.
- **No spam.** Spotter never sends a private message to someone who hasn't written first, and never names a competitor.

## How it's built

- A **single self-contained HTML file** (`index.html`): vanilla JavaScript and CSS, with no framework, no build step and no backend.
- Works **offline**. Online, it loads the Geist typeface from Google Fonts.
- Responsive from phone to desktop, keyboard-accessible, and it respects reduced-motion settings.
- One design system: a 4px spacing grid, three corner radii, and one type scale.
- Channel rules (limits, formats, what can be read back) come from the documentation of **Zernio**, the social media API we planned to build on. The "Why this product" screen in the demo shows which Zernio features our plan includes.

### Run it locally

```bash
git clone https://github.com/tnkx/spotter.git
cd spotter
open index.html        # or double-click it
```

Keep `spotter-intro.mp4` and `spotter-poster.jpg` next to `index.html` for the intro video.

## What is real and what is simulated

This is a **working product demo**, not a production service:

- ✅ Real: every screen, the flows and the interactions, plus the channel rules and limits.
- 🟡 Simulated: connecting accounts, publishing, and analytics numbers. They're marked "simulated" in the app.
- 🔜 Next: connect a real Google Business listing through Zernio with a pilot business, and generate drafts live from each business's data.

We also adapted Spotter to a mobile app's App Store and Google Play reviews, adding sentiment analysis and go-to-market cards. That shows the same engine works beyond local businesses.

## Team

Spotter was built by a team of five. We worked together on every part: research, product, design, writing and the front end.

- **Omar**
- **Livia**
- **Tatiana** ([@tnkx](https://github.com/tnkx))
- **Liza**
- **Rodrigo**

"Spotter" is a gym word: the spotter is the person who has your back while you lift.
