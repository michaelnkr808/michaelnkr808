# Timeline: GitHub profile README

## 2026-11-09 — Banner, self-hosted stats cards, News section

- Replaced the dead public stats server with our own cards: a GitHub Action redraws a commits card (weekly bars) and a most-active-repos card every 4 hours and force-pushes them to the `stats` branch.
- Added an animated "attention map" banner, contact badges with a working email link, stack icons, and a dated News section in place of Roles.
- Decisions: dropped the streak card, no hackathon items in News, removed LangChain/LangGraph from Stack (hardly used).
- Open: pin Visage and AGNI-Network, rewrite weak repo descriptions (research26-27, cruzhacks-26, visage), fill in the profile bio.
- See: .github/scripts/stats_cards.py, .github/scripts/banner.py, .github/workflows/stats-cards.yml
