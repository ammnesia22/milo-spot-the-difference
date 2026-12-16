# Spot the Difference — Milo's Cozy Corner

A complete, original spot-the-difference game starring Milo the orange kitten
(one folded ear) and his teddy bear. All artwork is drawn in code with
Canvas 2D — no image files, no downloads, no network requests.

## How to play
Open `game/index.html` in any desktop (or mobile) browser. It works 100% offline.

- **3 levels**: Cozy Window (5 differences), Garden Picnic (6), Starry Night Camp (7)
- Click a difference on either picture to mark it (green ring on both sides)
- **Timer** per level (90s / 90s / 75s) with a low-time warning
- **Score**: +100 per find, +10 per second left, −20 and −5s per wrong click
- **Hint button**: dashed circle around a remaining difference (−50 pts)
- Progress dots, level select menu, restart, win/lose screens with a
  "still hiding" list so players learn what they missed

## Structure
- `game/index.html` — the entire game (HTML + CSS + JS inline, ~32 KB)

## Tech notes
- Scenes are painted by functions; each level defines its differences as
  `{x, y, r, label}` hit-zones, so adding levels is trivial.
- Responsive canvas scaling; touch clicks supported.

![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)
![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/ammnesia22/milo-spot-the-difference/rank.svg)
![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/ammnesia22/milo-spot-the-difference/reward.svg)

[Enter this bounty on make.fun](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
