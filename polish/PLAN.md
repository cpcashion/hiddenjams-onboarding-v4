# Hidden Jams polish restyle: plan (PROPOSAL ONLY)

**Status:** this is a proposal only. There are no app code changes, branches, PRs, merges or TestFlight builds, and nothing was pushed to `cpcashion/HiddenJams`. Anything Chris approves has to be built later to match the prototype exactly.
**Based on:** build 94 (1.6.1), `main` at `8532870` (fetched Nov 28, 2026). Files read: `Utils/Theme.swift`, `Utils/LiquidGlass.swift`, `ContentView.swift`, `Views/MainTabView.swift` (LiquidTabBar), `MiniPlayerView`, `PlaylistPlayerView` (swipe deck), `ExpandedPlayerView`, `DashboardView` (Home), `ProfileView` (incl. `ProfileTrackRow` = saved gems / top tracks "crate"), `ProfileStatsView`, `RarityViews`, `PaywallView`, `DiscoveryLoadingView`, `Components/ConcertCrowdView`.
**Prototype:** https://cpcashion.github.io/hiddenjams-onboarding-v4/polish/ · local `proto/index.html` · stills in `proto/stills/` (board `_board.png`).
**Reference analysis:** `POLISH.md`.

## 0. Decisions (Chris, Nov 28, 2026, America/Chicago)

Logged from Chris's own words. Nothing in the app has been built.

- **2:42 AM CT:** "Player C but info centered / Track counter and source one line / Glows gone."
  - **C is chosen** (not B). The player is artwork-led, with a per-track cover-color wash.
  - Title, artist and rarity pill stay **centered** (not left-aligned as the earlier C mock).
  - "TRACK N OF 50 · SPOTIFY" (or Apple Music) is one eyebrow line, replacing the separate caption and source chip.
  - Discover lime glow and Now Playing magenta glow are removed everywhere. No other color changes, except the wash Chris accepted by choosing C (colors outside the palette, clamped for contrast — see §5.6).
- **2:46 AM CT:** "Just do it all."
  - First build is every restyle screen in this C direction: Player, mini player, Home, Now Playing (including the mini → Now Playing zoom), saved gems, rarity sheet, Profile, Stats › Genres, and the empty / loading / exhausted states.
  - **Paywall stays its own item**, still waiting on the three Option A answers at https://cpcashion.github.io/hiddenjams-onboarding-v4/paywall-cta/.
  - **Onboarding v5 is left alone** (already approved; builds must match it exactly).

A, B and the left-aligned C remain on the prototype only so the choice is still visible. The After column of every screen is the chosen C.


---

## 1. What the audit measured (build 94 source)
| Area | Measured | Why it reads as "less polished" |
|---|---|---|
| Type | **26 distinct hard-coded sizes** (10, 11, 12, 13, 13.5, 14, 14.5, 15, 16, 17, 18, 20, 22, 24, 26, 28, 30, 32, 34, 36, 40, 44, 50, 56, 60, 64) in **182 `.system(size:)` calls**, against 38 uses of `Theme.Typography` and 19 semantic text styles. 7 weights are in use: light, regular, medium (32), semibold (48), bold (22), heavy and black. No `@ScaledMetric` or `relativeTo:` anywhere. | Too many steps that sit close together (12, 13, 14, 15, 16) blur the hierarchy. Nothing scales with Dynamic Type. Home mixes 26 light with 34 bold. |
| Spacing | Paddings of 2, 3, 4, 5, 6, 7, 8, 10, 11, 12, 14, 16, 18, 20, 22, 24, 26, 28, 30, 32, 40… against 45 uses of `Theme.Spacing`. Screen margins: Home 20, player header 24, mini player 12, tab bar 24. The player header has a hard-coded `padding(.top, 60)`. | Edges don't line up from screen to screen. |
| Radii | 15 literal radii (2, 3, 6, 8, 10, 12, 14, 16, 16.5, 18, 20, 24, 24.5, 28) against 19 uses of `Theme.CornerRadius`. Player art r28, expanded art r28, list thumbnails r6, mini art r12, paywall CTA r16. | Corner shapes don't nest. |
| Depth | Drop shadows on content: player art black 0.4/r12, expanded art **magenta glow** 0.35/r32, mini player 0.35/r18 plus stroke plus material, Discover CTA lime glow (visible in captures). | The reference uses no content shadows. Glow reads as dated next to iOS 26 glass. |
| Materials | Glass on controls is right (`brandGlass`, `subtleGlass`, `GlassEffectContainer` tab bar). The mini player still uses `.ultraThinMaterial` plus a white 10% stroke, a different material from the tab bar directly under it. | Two neighbouring bottom surfaces don't match. |
| Motion | About 30 different curves: 7 distinct `.spring(response:dampingFraction:)` pairs plus a bare `.spring()`, 11 distinct onboarding `.spring(stiffness, damping)` values, `.easeInOut` at 0.25 / 0.3 / 0.35 / 0.4 / 1.6 / 2.5 / 3.0. `repeatForever` runs in Login, DiscoveryView, Paywall sparkles and DiscoveryLoading. Reduce Motion is checked **only in onboarding**. No `matchedGeometryEffect` or zoom transition between the mini player and Now Playing (it opens as a plain `.sheet`). | Nothing feels like one system, and opening the expanded player is a hard cut. |
| Art | Swipe art is a fixed `320×320`, whatever the device width. The AsyncImage placeholder is a flat grey rect (player), a gold gradient (mini or expanded) or a chip-grey r6 (lists). | The art doesn't use the width on a 393 pt phone, crowds the SE, and loading looks broken rather than intentional. |
| Numbers | Monospaced digits / numeric text appear in only 5 places. Stat values and "299 tracks · 24%" are proportional. | Columns of numbers don't line up. |
| Empty/loading | No `.redacted` or skeletons. Empty player is a custom VStack (60 pt icon, 24 title) rather than `ContentUnavailableView`. | Generic. |
| Copy craft | Genre names go through `.capitalized` ("Drum **And** Bass"). The Home "Discovering" card shows the first genre twice (in a truncated line and again in a pill). | Small things a careful eye catches. |

Real captures used: `/workspace/asc/b80/raw/{01-home,02-swipe,05-stat-genres}.jpg` (build 80; the layout code for these screens is unchanged through build 94 except as noted on each still) and `/workspace/hj-94/screens/after/screens-after/iPhone_18_Pro_Max/07-profile.png` (build 94). One measured detail: on device, `brandGlass` renders lime `#C8E86B` as about `#A4B768` and the pastels about 25–30% darker (sampled from the captures). The prototype matches that rendered look rather than the raw hex, so the "After" isn't brighter than the app.

## 2. Token proposal (keeps every color)
**Palette: unchanged.** Ink `#0B0B0F`, plum `#1C1024` (+ plumDeep), lime `#C8E86B` as accent only, pastels lavender `#C9A0F0` / pink `#F6B8D1` / peach `#F9C9A8` / mint `#B8E6C9` / butter `#F3E59A`, graphite and surface, and the AmbientBackground bloom. New usage rule: **one accent per screen**. Lime is for the primary action, the selected tab, sliders and progress only. Pastels are for data categories only (stat tiles, genre bars and chips, icon tiles).

### 2.1 Type ramp: SF Pro through iOS text styles (Dynamic Type for free)
| Token | SwiftUI | Default size/leading | Use |
|---|---|---|---|
| `largeTitle` | `.largeTitle.bold()` | 34/41 | Screen titles ("Chris", "Genres") |
| `title1` | `.title.bold()` | 28/34 | Track title on the player, stat values |
| `title2` | `.title2.bold()` | 22/28 | Profile name, sheet titles |
| `title3` | `.title3` | 20/25 regular | Artist under the track title |
| `headline` | `.headline` | 17/22 semibold | Card titles, mini player title (at `.subheadline.weight(.semibold)`) |
| `body` | `.body` | 17/22 | List rows |
| `subheadline` | `.subheadline` | 15/20 | Secondary row text, dense lists |
| `footnote` | `.footnote` | 13/18 | Labels, section headers (uppercase), footers |
| `eyebrow` | `.caption2.monospaced().weight(.medium)` + `.textCase(.uppercase)` + `.tracking(0.6)` | 11/13 SF Mono | Meta: "TRACK 1 OF 50 · SPOTIFY", "GOOD MORNING", "POPULARITY ≤ 15", rarity figure |

- Weights: **bold for titles, semibold for headline, regular for the rest.** Retire light, heavy and black outside onboarding.
- Numbers: every numeric `Text` gets `.monospacedDigit()`, and changing counts get `.contentTransition(.numericText())`.
- Exceptions kept: onboarding (approved v5, matched exactly, untouched) and the paywall price (pending Option A).

### 2.2 Spacing: 4/8 grid
`Theme.Spacing`: `xxs 4 · xs 8 · sm 12 · md 16 · lg 20 · xl 24 · xxl 32 · xxxl 48`. Adds 12 and 20 and keeps the names stable where possible.
- **One screen margin: 20 pt** on every screen (header, art, cards, mini player). Inside cards: 16. Between cards: 12. Between sections: 24. Section header to its card: 8.
- Row minimum height 52 (44 pt hit targets kept everywhere). Use the safe area, not `padding(.top, 60)`.

### 2.3 Radii
`thumb 8` (≤ 56 pt art: mini player, list rows, icon tiles), `art 16` (hero art: player and expanded), `tile 20` (stat tiles), `card 24` (cards and grouped lists). Controls are always `Capsule()` or `Circle()`. All radii use `.continuous`. Retire the 15 literals.

### 2.4 Depth and materials
- **Content:** no drop shadows and no glow. Art gets a 1 px inner hairline (`.overlay(RoundedRectangle(...).strokeBorder(.white.opacity(0.08)))`) so dark covers don't merge into the canvas.
- **Controls:** keep `brandGlass` / `subtleGlass` as they are. The mini player moves from `.ultraThinMaterial` + stroke + shadow to the same `.glassEffect(.regular.tint(.black.opacity(0.45)), in: .capsule)` as the tab bar, inside the same `GlassEffectContainer`, so the two surfaces merge.
- **Canvas:** AmbientBackground unchanged. Option C only: an artwork-sampled wash on the player.

### 2.5 Motion: four tokens (replacing about 30 curves)
| Token | Value | Use |
|---|---|---|
| `press` | `.spring(response: 0.25, dampingFraction: 0.7)` | Button press scale (already in `LimeCTAButtonStyle`) |
| `ui` | `.snappy` | Chips, toggles, tab switch, small state changes |
| `card` | `.spring(response: 0.35, dampingFraction: 0.8)` | Swipe-deck settle (already in `PlaylistPlayerView`) |
| `expand` | `.matchedTransitionSource(id:in:)` + `.navigationTransition(.zoom(sourceID:in:))` | Mini player → Now Playing, stat tile → stats screen |
- Every `repeatForever` is gated by `@Environment(\.accessibilityReduceMotion)`.
- These are native defaults chosen for Hidden Jams. **Rewind's timings couldn't be measured** (see POLISH.md §8).

### 2.6 Loading and empty states
- Art placeholder: plum `#1C1024` block at the final radius, with a `music.note` glyph at 30% white. This replaces the grey, gold or chip variants.
- Text while loading: `.redacted(reason: .placeholder)`.
- Empty player: `ContentUnavailableView("No music yet", systemImage: "music.note.list", description: …)` plus the same lime "Go to Home" capsule.
- DiscoveryLoadingView: keep the copy rotation, and pause the pulse under Reduce Motion.

## 3. Screen-by-screen plan, ranked by impact
Effort: S ≈ ½–1 day, M ≈ 2–3 days, L ≈ 1 week+ (most of that is prototype and approval, not raw coding).

| # | Screen | Impact | Changes (chosen C) | Effort |
|---|---|---|---|---|
| 1 | **Player / swipe deck** (`PlaylistPlayerView`). The core loop and App Store cards 2 and 3. | Highest | Art goes to column width (353 pt on 17), clamped on short screens (276 pt on SE, shown), r16, no shadow, hairline. Cover-color wash from the clamped sampler (§5.6). Header: 44 pt glass `chevron.down`, and one eyebrow line "TRACK N OF 50 · SPOTIFY" replaces the caption plus chip. Title block **centered** under the art: `title1` / `title3` (72% white on a wash) / rarity pill with a mono figure. **Gestures, taps and quota logic are unchanged.** | M |
| 2 | **Mini player + tab bar** (`MiniPlayerView`, `LiquidTabBar`). On every main screen. | High | Mini player becomes the same glass as the tab bar (capsule, 56 pt, 20 pt margin, 40 pt art r8, title `subheadline.semibold`, artist `footnote`, 2 pt progress inside). Shared `GlassEffectContainer`. Tab bar unchanged (lime disc kept). | S |
| 3 | **Home** (`DashboardView`). First screen, App Store card 1. | High | Greeting becomes eyebrow plus `largeTitle`. "Discovering" card: genres listed once plus a "+N" chip. Deep Cuts label goes from lime to white with a mono value (one accent). Discover CTA keeps its lime capsule at 56 pt with **no glow**. Stat tiles: `title1` tabular plus `footnote`, r20, 80 pt, gap 12. | S–M |
| 4 | **Expanded player / Now Playing** (`ExpandedPlayerView`) | High | Zoom transition from the mini player (rule 4), mocked as three key-frame stills. Same cover wash as the deck. Art r16 at column width, **magenta and lime glows removed**. Title `title2` centered, artist `title3` at 72% white. Time labels `footnote.monospacedDigit()`. No tab bar or mini player on this screen. | M |
| 5 | **Stats › Genres / Tracks / Gems** (`ProfileStatsView`). App Store card 5. | Medium–high | Glass back circle, tile tokens, dense list (`subheadline` medium plus tabular `footnote` values, 6 pt capsule bars, 12 pt rhythm). Numbers and bars reveal on appear (rule 5). Fix "Drum And Bass" casing. | S–M |
| 6 | **Profile** (`ProfileView`) | Medium | Native inset-grouped metrics: 52 pt rows, 30 pt r8 icon tiles, `body` titles, tabular values, separators inset to the text, `footnote` uppercase headers on the text inset. Unlimited row unchanged in place and copy (App Review 2.1(b)). Connect buttons share one 32 pt capsule. | S |
| 7 | **Saved gems / Top tracks "crate"** (`ProfileTrackRow`) | Medium | From Rewind's tracklists: 56 pt art r8, `body` title plus `subheadline` artist, rank in `footnote.monospaced()`. The **now-playing row** gets a lime dot plus a lime title (one accent). The per-row `play.fill` glyph is dropped (the row is the button). `.swipeActions` unchanged. | S |
| 8 | **Rarity sheet** (`RarityViews`) | Medium | Native `.presentationDetents([.medium])` plus grabber. Score `largeTitle`-scale tabular with a `numericText` reveal. Stat rows use the list tokens. | S |
| 9 | **Empty and loading states** (player empty, art placeholders, discovery loading) | Medium | As in §2.6. | S |
| 10 | **Paywall** (`PaywallView`) | High, but **blocked** | Only token alignment (type ramp, radii). **Don't touch until Chris answers the three Option A questions.** The CTA look (gradient rectangle vs lime glass capsule) is his question 3. | after approval |
| 11 | **Onboarding** (v5, approved and matched exactly) | — | **No change** (rule a). Token drift is noted only. | — |
| 12 | **App Store screenshots** | Medium | Re-shoot only after approved screens ship. Captions are Marketing's approved table, and Launch submits. No capture CI runs from Design without a green-safe plan (crash 0x262543f40). | later |

Prototype coverage: every row except #10 (paywall, still at `/paywall-cta/`) and #11 (onboarding v5, untouched). #1 includes A, B and chosen C, plus C on SE and three clamped wash examples. #4 includes a reconstructed Before (no device capture) and zoom frames 0 / mid / end. #7 and #9 Befores are also reconstructed from build 94 source. #8 Before is a real build 80 capture.

## 4. How the standing rules are applied
**Existing rules:**
- **(a)** Builds must match approved prototypes exactly. The CANT-MATCH list below is given *before* approval, and onboarding v5 is untouched.
- **(b)** Ink, plum, lime and pastels are unchanged. Lime capsule CTAs stay, `brandGlass` stays on controls, and everything is native SwiftUI. Option C is flagged because it adds per-track color.
- **(c)** Three options were shown with B marked RECOMMENDED. Chris chose **C with a centered title**. A and B stay on the page for comparison. Nothing is built until he approves this revised set, and a later build must match it exactly.

**WasimShips rules** (`/workspace/hidden-jams/design-research/wasimships-post/RULES.md`, which appeared at about 2:11 AM CT, so no wait was needed):
1. **Native motion only.** Every token in §2.5 is a SwiftUI API. No JS, Lottie, 3D or new dependency.
2. **Motion budget, 2–3 moments per surface.** Player: the swipe (gesture) and the mini → Now Playing zoom. Home: the Discover press. Stats: the number and bar reveal. Everything else is still.
3. **Moments stay visible.** The SE player render shows the art, title and rarity pill clear of the mini player. On Home (17) the Discover CTA and stats are above the fold, as today. The paywall is deferred to Option A.
4. **Compact ↔ expanded stay related.** The mini player → Now Playing and stat tile → stats screen use `.navigationTransition(.zoom)`, replacing today's `.sheet` hard cut. This needs its own motion prototype before building.
5. **Numbers reveal.** `.contentTransition(.numericText())` plus bar width springs on stats, Home tiles and the rarity score. They appear instantly with Reduce Motion on. **CONFLICT (a)(c):** the stats screen is App Store card 5, so this waits for Chris's yes.
6. **Reduce Motion everywhere.** Gate `repeatForever` in `LoginView:192`, `DiscoveryView:81`, `PaywallView:323` and `DiscoveryLoadingView:87`. Behaviour only, so no conflict.
7. **No ported web packs.** The prototype is hand-written HTML/CSS; nothing is ported.
8. **Preview before shipping.** This Pages prototype, then native side-by-sides before any merge or TestFlight.
9. **Video plan.** Not in scope. App Store media waits for shipped screens.
10. **Lightest tool.** CSS in the prototype and SwiftUI in the app. No canvas, 3D or Lottie.

## 5. CANT-MATCH: what the mockups show that native can't reproduce exactly
Read this before approving. A later build will match these approximately, not pixel-for-pixel.
1. **Liquid Glass.** All glass in the mockups (back circles, mini player, tab bar, rarity pill, lime glass) is CSS: `backdrop-filter` blur plus a tint plus inset highlight lines. Real `glassEffect` adds lensing, specular edges and an interactive shimmer, and adapts to what's behind it. Expect it to look **richer and slightly different**, especially where glass sits over the plum bloom. The lime and pastel glass colors were sampled from real captures to stay close.
2. **Fonts.** The stills were rendered with Apple's SF Pro Text/Display and SF Mono, installed on the box only for mockups (Apple's license allows that; they're not published). The live page uses the system font, which is SF on an iPhone. Native SF uses optical sizes and dynamic tracking per point size, while the CSS uses fixed letter-spacing per style, so tracking can differ by about 0.1–0.3 pt. If you open the page on a non-Apple browser, it falls back to Inter.
3. **SF Symbols.** Every icon is a hand-drawn SVG look-alike (`chevron.down`, `house.fill`, `play.circle.fill`, `person.fill`, `sparkles`, `arrow.up.right`, `infinity`, `music.note`, `sparkle`, `square.grid.2x2`, `heart.fill`, `square.stack.3d.up`, `flame`, `diamond.fill`, `pause.fill`, `forward.fill`). The native symbols' weights and optical alignment will differ slightly. The Spotify and Apple glyphs are simplified stand-ins. The real build must use the official brand assets.
4. **Dynamic Type.** The mockups show the default ("Large") size only. With text styles the app *will* scale, so larger settings will reflow (titles wrap and rows grow). That's intended and can't be shown in one still.
5. **Art clamp on SE.** The 276 pt art is a hand-computed size. Native layout (`GeometryReader` / `ViewThatFits`) will land within a few points of it depending on the real safe-area insets and the mini player's height.
6. **Option C wash (chosen).** The mock uses a documented sampler, not a hand-picked orange. Natively: downsample the artwork to 60×60, take the mean RGB, convert to HSV, cap S at 0.55 and V at 0.42, then darken (`V *= 0.92`, `S *= 0.97`) until **solid white ≥ 4.5:1 and 72% white (artist / meta) ≥ 4.5:1**. Dark covers that already pass are left alone. Cache per artwork URL. With Reduce Motion on, the wash jumps with no fade. The gradient is solid clamp at the top → 0.88 mid → 0.45×rgb at 62% → fade to ink at 85%, sitting over `AmbientBackground`. Secondary text on a tinted player uses `rgba(255,255,255,0.72)`, not `#A19DA8` (that grey fails 4.5:1 on mid washes). Clamped examples in the prototype: Frequency `rgb(107,74,54)` (white 7.9 / 72% 5.0), Men I Trust `rgb(82,90,90)` (7.1 / 4.6), Arooj `rgb(49,45,58)` already passed (13.4). Other covers will differ and **can't be previewed exactly**. If a sampled wash still can't hit 4.5:1 without becoming nearly ink, fall back to the untinted plum/ink canvas and flag it.
7. **Status bar and Dynamic Island** are drawn. The "Before" captures come from `UIWindow.drawHierarchy` with no status bar, so one is overlaid on them too. Captures were scaled from 402 pt (build 80) or 440 pt (build 94 Pro Max) to 393 pt wide.
8. **Motion** isn't in the stills. The springs and zoom transitions in §2.5 are specified, not previewed. A motion prototype is needed before they're built (rules 4 and 8).
9. **Ambient bloom.** CSS `filter: blur()` circles approximate `Circle().blur(radius:)`, and the falloff differs slightly.
10. **Zoom mid-frames are illustrations.** Frames 0 and 2 are real layouts. Frame 1 is a still of a spring at t≈0.52 (art lerped from the mini-player thumb at 40 pt r8 toward the 353 pt r16 Now Playing art, with the mini player and tab bar faded). Real iOS `.navigationTransition(.zoom)` / `matchedTransitionSource` interpolation, timing and blurred intermediates **cannot be matched in CSS**. A motion prototype is needed before this is built (rules 4 and 8).
11. **Reconstructed Befores.** There is no device capture of Now Playing, the saved gems list, or the empty / loading / exhausted states. Those Before columns are rebuilt from build 94 source (`ExpandedPlayerView`, `ProfileTrackRow`, `EmptyPlayerStateView`, `DiscoveryLoadingView`, `PlaylistPlayerView.emptyState`) and labelled as such. The rarity Before is a real build 80 capture (a different track than the After, which shows Frequency on the chosen C player).
12. **Genres list viewport.** The After still shows the top 6 of 11 genres so the "Discovered by genre" chips sit fully above the tab bar. The native screen stays a scrollable list of all 11; this is a still-composition choice, not a product cut.

Option C is now chosen, so the wash in §5.6 is in scope. Nothing else depends on a CSS-only effect: no custom fonts, no rotated or outlined text, no Vision cut-outs. The rest maps to stock SwiftUI on iOS 26, with the wash sampled and clamped as above.

## 6. Questions for Chris

**Answered Nov 28, 2:42–2:46 AM CT** (see §0): C, info centered, one meta line, glows gone, do it all except paywall and onboarding.

**Still open — paywall Option A** (https://cpcashion.github.io/hiddenjams-onboarding-v4/paywall-cta/):
1. Is pinned-bar Option A OK, including the moved Restore / Terms / Privacy links and the new line "$1.99/month, renews automatically. Cancel anytime."?
2. Should the bar be pinned on every phone, or only on phones where the paywall doesn't fit? Recommendation: pin it on every phone.
3. Should the button keep today's lime gradient rectangle, or switch to the app's lime glass capsule?

No other questions are blocking this restyle prototype. Nothing gets built until Chris approves the revised `/polish/` set (and, separately, the paywall answers).
