# Rallyhouse prototype

A clickable, single-file HTML prototype of a membership web app for pickleball
coaches. It covers the public site, joining and checkout, onboarding, and the
full member area.

**Live demo:** https://jawad-ahmed23.github.io/rallyhouse-prototype/

All names, people, prices and content in the prototype are fictional.

## Run it locally

No build step and no dependencies. Open `index.html` in a browser, or serve the
folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Use the **All screens** button (bottom right) to jump to any page.

## What's inside

**Public site**
- Landing page: hero, how it works, what's inside, membership offer, FAQ
- Pricing with founding-seat progress
- Join flow: account → email code → coach details
- Checkout, payment processing and welcome
- Sign in, forgot password, reset password, policy pages

**Set-up**
- Coaching check-in (4 questions)
- Confidence ratings (keys 1–5 work), coaching situations, written reflection

**Member area**
- **Home**: set-up checklist, next session, explore, community highlights
- **Sessions**: Upcoming / My sessions / Previous sessions, Labs / Workshops /
  Webinars filters with counts, sort, Cards / Calendar layouts, session detail
  with register and add-to-calendar
- **Videos**: filters, player page with materials
- **Toolkit**: topic filters; each item shows the session it was **used in**,
  and the resource page lists its sessions
- **Community**: topics (latest / popular / unanswered), topic threads with
  pinned answers and replies, categories, members directory and profiles,
  request a topic, my activity, community guide
- **Development**: plan progress, areas map, focus areas
- **Membership**, **Profile** (edit, coach card), **Settings**, **Support**

Registrations, check-in answers, saved topics and notification settings are
kept in `localStorage`. Use **All screens → Reset prototype state** to start
over.

## Design

- Primary colour `#D54D20` on a warm cream light theme
- Headings in Bricolage Grotesque, body in Instrument Sans (Google Fonts)
- Court and tactics-board illustrations are inline SVG; there are no image assets
- Responsive from phone to 4K; the sidebar becomes a drawer on small screens

## Deploy

The site is served by GitHub Pages from the `main` branch root. Push to `main`
to update it.
