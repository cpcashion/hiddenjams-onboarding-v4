# /polish/: Hidden Jams polish restyle prototype (PROPOSAL ONLY)

Prototype only. No app code, PR or TestFlight. Nothing was pushed to `cpcashion/HiddenJams`.

Chris, Nov 28, 2026, 2:42 AM CT: Player C, info centered, track counter and source on one line, glows gone. 2:46 AM CT: "Just do it all."

- `index.html`: the before/after board. After = chosen C (centered title, one meta line, cover wash, no glows). A and B stay for comparison. Also: C on SE, three clamped wash examples, Now Playing + zoom frames, saved gems, rarity sheet, Home, Profile, Stats › Genres, empty / loading / exhausted. Paywall stays at `/paywall-cta/`. Onboarding v5 is untouched.
- `stills/`: 3× PNGs per screen, `_board.png` (full contact sheet) and `_page-full.png` (the whole page).
- `shoot.py`: re-renders the stills (Playwright, port 4211). `board.py` builds `_board.png`.
- Plan, tokens, rules, decisions and CANT-MATCH: `../PLAN.md`. Reference analysis: `../POLISH.md`.
- Live: https://cpcashion.github.io/hiddenjams-onboarding-v4/polish/
