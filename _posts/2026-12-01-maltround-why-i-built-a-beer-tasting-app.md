---
layout: post
title: "Maltround: Why I Built My Own Beer Tasting App"
date: 2026-12-01 10:00 +0100
tags:
- Maltround
- side-project
- FastAPI
- PostgreSQL
- Android
categories:
- Projects
author: strambb
---
# Maltround: why I built my own beer tasting app

For the last weeks most of my free evenings went into one project: **Maltround**, a beer tasting and rating app.
This is the first of three posts about it. Here I describe what the app does, why I built it, and what it runs on.
The second post is about *how* I built it (with a team of AI agents), and the third one is about how I hardened the
server it runs on.

## The problem: the tally of a tasting evening

At my tastings the room shares one screen. My laptop shows a board on the TV, and every taster rates the beers on
their own phone. The product research for Maltround showed that hosts do not compare such a setup with other apps
first. They compare it with paper and spreadsheets: somebody collects the scores, somebody does the maths, and
somebody reads the result out.

The app started small: a household app on my home network, with one beer library, no login, and no idea of users.
It kept the beers we tried and the ratings we gave. That worked for us, but it did not help the guests. They had no
account, no app, and no wish to install one for one evening.

So the goal changed: turn the household app into a hosted service. Anyone can register and keep a private beer
library, and a host can run a group tasting with guests who do **not** need an account.

## What Maltround does

The app has two halves.

**The library.** Each account has a private library of beers: name, brewery, style, ABV, country and a photo. You can
add a beer by hand or take it from a shared catalog. You rate a beer with 0 to 5 stars, flavour tags, five optional
taste sliders (bitterness, sweetness, sourness, body, carbonation) and a note. Every rating is its own record, so you
can see how your opinion of a beer changes. A beer is either "want to try" or "tried".

**The group tasting.** This is the part I care about most. A host sets up a lineup from their library, optionally as a
blind tasting, and shares an invite link or a QR code. Guests open the link on their phone, pick a name, and are in.
No account and no install. The phone keeps a private guest token for that seat.

The UI and the emails are in German and English, and the account's language wins over the device's language.

## The tasting evening flow

Each beer goes through three phases: **Pour, Taste and Reveal**. The host controls the pace:

1. **Pour.** The board shows which beer is next. In a blind tasting it is only "Beer #n", and the host gets a pour
   list so they know what goes into the glasses.
2. **Taste.** The host starts the beer. Now the guests can rate it on their phones, and each guest can mark
   themselves as ready. The host sees who is done, so the evening does not wait on a silent phone.
3. **Reveal.** The scores stay hidden until the host reveals the beer. Then the group score appears, together with
   the spread, and the beer takes its place in the live ranking. After the reveal, the scores of that beer are locked.

When the evening is over, the host taps **Finish tasting**. That reveals everything and freezes the result: the
average, the spread and the number of ratings per beer are stored with the tasting. Later edits do not change the
result of that night. Guests with an account get the tasted beers, with their own rating, in their library. Guests
without an account keep their scores in the tasting, and they can move their seat into a new account within a short
window after the evening.

The TV board has its own design, which I called "Cellar Scoreboard": a stadium scoreboard in a candlelit beer cellar.
The one accent colour that changes is the colour of the beer itself, calculated from its EBC value. It tints the glow
behind a drawn glass and the score dots with every pour. In a blind tasting the glow is neutral, so the colour does
not give the beer away.

## Why build it myself

There are other group tasting tools. During the product research I found several where guests also need no account,
so "no account" alone is not special. What I wanted was the combination:

- join in the browser, with no install and no account for guests;
- one shared screen for the room, with a proper reveal;
- a frozen result of the evening;
- and an evening that becomes the guest's own beer log if they want one.

The other reason is personal. I moved from product management into backend development, and this project let me do
both again: decide what to build, and build it. It also became my test bed for working with AI agents, but that is
the topic of the next post.

## The stack

The stack is boring on purpose:

- **Python and FastAPI** for the backend and the JSON API.
- **SQLModel** for the models.
- **PostgreSQL** in production, **SQLite** for local development.
- **Alembic** for every schema change. Every migration needs a working downgrade.
- A **single-page frontend in plain HTML, CSS and JavaScript**, with no build step. FastAPI serves it.
- **Docker Compose** for the stacks, with **Caddy** as the reverse proxy in production.

The phones do not use WebSockets. They poll every few seconds. For a table of friends that is fine, and it kept the
first version simple. Real-time push was explicitly out of scope for v1.

The tests run on SQLite and on PostgreSQL, and there is a browser suite with Playwright. CI selects the jobs from the
changed files. Only CI runs the full suites.

Photos go to a local directory or to S3-compatible storage, with a quota per user. Logs are structured JSON with only
a user id, never emails, passwords, tokens or note text. More about that in the security post.

## The Android app

The responsive web app was the plan for v1, and "no store apps" was an early decision. At the end of November I
changed that decision: Maltround now also gets a native Android app. It is written in **Kotlin with Jetpack Compose**
and uses the same JSON API as the web app. The first goal is parity with the user screens of the web app. Admin
screens and the TV board are not in scope for it.

The Android work ships in phases to the internal and closed test tracks of Google Play. Before the next phase starts,
I test the current one on my own phone. Phase 1 and phase 2 passed that test. Phase 3 is still in progress.

## Timeline

The project moved fast, so here are the dates:

- **early November 2026:** the requirements for the hosted version, written down section by section;
- **7 November:** production goes live, and the old household instance is retired. Its data moved into my account;
- **8 November:** the first tagged release, `v0.1.0`;
- **14 November:** registration opens;
- **29 November:** the decision for the native Android app;
- **3 December:** release `v0.57.2`.

That is more than fifty minor releases in less than four weeks. In the next post I explain how that was possible,
and what it cost.

## What is next

The next milestone is a hosted tasting with real guests. That is the test that matters: does a guest who joins
without an account enjoy the evening enough to host their own? Everything on the roadmap should make that more
likely, or keep the service safe.

If you run beer tastings with friends and want to try it, feel free to reach out via the mail button on the bottom
left.
