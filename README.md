<!-- GLOW-LABS-README-HERO:START -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=205&section=header&color=0%3A111827%2C100%3A4338CA&text=VECTOR&fontSize=52&fontColor=FFFFFF&fontAlignY=36&desc=Fast%20reactions.%20Better%20runs.&descAlignY=58&animation=fadeIn" alt="VECTOR banner" />
</p>
<p align="center">
  <a href="https://github.com/Vvixek-Personal/Vector-Game"><img src="https://img.shields.io/github/stars/Vvixek-Personal/Vector-Game?style=for-the-badge&logo=github&label=stars" alt="GitHub stars" /></a>
  <img src="https://img.shields.io/github/commit-activity/t/Vvixek-Personal/Vector-Game?style=for-the-badge&logo=git&label=total%20commits" alt="Total commits" />
  <img src="https://img.shields.io/github/forks/Vvixek-Personal/Vector-Game?style=for-the-badge&logo=github&label=forks" alt="Forks" />
  <img src="https://img.shields.io/github/issues/Vvixek-Personal/Vector-Game?style=for-the-badge&logo=github&label=issues" alt="Open issues" />
  <img src="https://img.shields.io/github/last-commit/Vvixek-Personal/Vector-Game/main?style=for-the-badge&logo=github&label=last%20commit" alt="Last commit" />
  <img src="https://img.shields.io/github/contributors/Vvixek-Personal/Vector-Game?style=for-the-badge&logo=github&label=contributors" alt="Contributors" />

  <img src="https://img.shields.io/github/repo-size/Vvixek-Personal/Vector-Game?style=for-the-badge&label=repo%20size" alt="Repository size" />
  <img src="https://img.shields.io/github/languages/top/Vvixek-Personal/Vector-Game?style=for-the-badge&label=primary%20language" alt="Primary language" />
</p>
<p align="center"><img src="https://img.shields.io/badge/README-REFRESHED%20DEC%202026-64748B?style=for-the-badge&logo=readthedocs&logoColor=white" alt="README refreshed December 2026" /></p>
<!-- GLOW-LABS-README-HERO:END -->

<div align="center">

# VECTOR

### A fast arrow-reflex game for keyboard and touch.

Read the direction, react quickly and build a better run across a collection of game modes.

<br/>

<img src="https://img.shields.io/badge/REACT-19-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React" />
<img src="https://img.shields.io/badge/TYPESCRIPT-WEB-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/VITE-6-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/PWA-INSTALLABLE-5A0FC8?style=for-the-badge" alt="PWA" />

<br/><br/>

<a href="https://github.com/Vvixek-Personal/Vector-Game"><img src="https://img.shields.io/badge/VIEW-REPOSITORY-161B22?style=for-the-badge&logo=github&logoColor=white" alt="View repository" /></a>
<a href="https://github.com/Vvixek-Personal/Vector-Game/issues"><img src="https://img.shields.io/badge/REPORT-AN_ISSUE-E5322D?style=for-the-badge" alt="Report an issue" /></a>

<br/><br/>

**Created by Vivek Singh · Glow Labs**

</div>

---

## The idea

VECTOR is a browser game about directional reaction. The game presents arrows and asks the player to respond using keyboard controls or touch gestures. Timing, streaks, combos and special rules shape each run.

The game engine is separated from most of the React presentation code. Personal settings, profile details and gameplay progress use browser-side persistence.

## Game modes

The current mode definitions include:

- **Practice** — learn the controls without a countdown or lost lives.
- **Arcade** — chase a high score with limited lives.
- **Survival** — progress through a sequence of challenge rules.
- **Co-op and Versus** — two-player modes with shared or competitive play.
- **Waves and Memory** — react to grouped sequences or remember a briefly shown direction.
- **Rush, Blitz and Sudden** — timed modes that put pressure on each response.
- **Zen** — a more relaxed play style.
- **Daily and Weekly** — seeded challenges that rotate by date or week.

Other game systems include score bonuses, reaction ratings, streaks, combos, modifiers, haptics and sound settings.

## Current scope

The current main-branch interface focuses on local play, local profile and progression data, modes, statistics, settings and the in-app collection/store screens.

**Account sign-in and leaderboard UI are not part of the current main-branch experience.** Some Firebase-related catalog and backend files remain from earlier iterations; their presence does not mean the former account or leaderboard flows are currently available or deployed.

## Built with

- React 19 and TypeScript
- Vite and a Canvas-based game engine
- Motion for interface transitions
- Firebase client libraries for retained catalog-related integration code
- Workbox / Vite PWA tooling
- Playwright and TypeScript tests

## Run locally

Requirements: Node.js 22 or newer and npm.

~~~bash
git clone https://github.com/Vvixek-Personal/Vector-Game.git
cd Vector-Game
npm ci
npm run dev
~~~

The Vite development server is configured to use port 3000 on localhost.

### Verification commands

~~~bash
npm test
npm run lint
npm run build
~~~

Additional checks:

| Command | Purpose |
| --- | --- |
| <code>npm run test:browser</code> | Playwright browser tests |
| <code>npm run test:production</code> | Production-mode browser tests |
| <code>npm run test:backend</code> | Backend domain tests |
| <code>npm run test:integration</code> | Firebase emulator integration tests |
| <code>npm run security:scan</code> | Secret scan |

Firebase integration checks require a suitable emulator/test setup. Do not point them at production data.

## Environment and saved data

The .env.example file documents Firebase web configuration used by retained integration code. Copy it to .env.local only when working on those paths. VITE-prefixed values are included in the browser bundle; never put private API keys, service-account files or server secrets in them.

Core local gameplay uses browser-side storage. That data belongs to the browser profile and origin where it was created; it is not automatically synchronized or backed up across devices.

## Project map

~~~text
src/
├── components/   # HUD, screens, overlays and interface components
├── firebase/     # Retained Firebase/catalog integration
├── game/         # Engine, modes, scoring, modifiers and persistence
└── utils/        # Shared motion and UI helpers
functions/        # Backend function source and tests
docs/             # Architecture, security and testing notes
tests/            # Unit and browser test suites
~~~

## Contributing

Keep game rules in the game modules rather than duplicating them in screen components. Add tests for direction math, scoring and mode behavior when changing the engine. Treat browser-stored values as untrusted input and respect reduced-motion preferences.

## License

No LICENSE file is currently present. All rights remain with the respective copyright holder unless a license is added.

## Maintainer & project links

> **Documentation refreshed:** 17 December 2026. This README was checked against the current `main` branch; use the linked Releases page to confirm which packaged builds are published.

Maintained by **Vivek Singh** · **Glow Labs**.

- **Repository:** [Vector-Game](https://github.com/Vvixek-Personal/Vector-Game)
- **Issues and feedback:** [Open an issue](https://github.com/Vvixek-Personal/Vector-Game/issues)
- **Releases:** [View all releases](https://github.com/Vvixek-Personal/Vector-Game/releases)
- **GitHub profile:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)

© 2026 Vivek Singh · Glow Labs.

## Connect with me

- **GitHub:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)
- **Studio:** Glow Labs

