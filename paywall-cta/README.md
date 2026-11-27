# Paywall: keep "Start Premium" on screen on small iPhones (3 options)

**Status:** PROTOTYPE ONLY. Chris approved it via Juno on Nov 27, 2026 at 10:22 AM CT. No app code, branch, PR, build or TestFlight. Nothing was pushed to `cpcashion/HiddenJams`.
**Based on:** build 94 (1.6.1), commit `853287076c29f2177c81821c524aba0c20eaf550`, files `PaywallView.swift`, `Utils/Theme.swift`, `Utils/LiquidGlass.swift` and `SubscriptionManager.swift` (for `displayName`).
**Live:** https://cpcashion.github.io/hiddenjams-onboarding-v4/paywall-cta/ (if it was published; see the hand-off note)
**Local:** `index.html`. Serve this folder and open it. Use `?opt=all|today|A|B|C&dev=se,std|se|mini|std|se,mini,std&scale=0.72`.

## The cliff
`PaywallView` is a `.sheet`. In build 94 it uses `ViewThatFits(in: .vertical)` and falls back to a `ScrollView` when the content doesn't fit.
- **iPhone SE (375×667):** the sheet opens with "Start Premium" just below the fold. The prototype measures it at y ≈ 642–698 pt, and the sheet shows about 637 pt. The auto-renew text, Restore / Terms / Privacy and "Maybe later" are below the fold too.
- **iPhone 17 (393×852):** the CTA is visible, but the benefit sub-lines wrap to 2–3 lines. The content is then about 836 pt tall, against roughly 750 pt available, so this size scrolls too. The auto-renew text and links start below the fold.

## Options (both sizes are shown for each)
| | Option | What changes | Effort | 3.1.2 (price, term, Restore/Terms/Privacy near the CTA) | Accessibility / Dynamic Type |
|---|---|---|---|---|---|
| **A, RECOMMENDED** | **Pinned CTA bar** | Wrap the content in one `ScrollView`. Move the existing Start Premium button and the Restore / Terms / Privacy row into a bottom bar with `.safeAreaBar(edge: .bottom)` (iOS 26; `safeAreaInset` also works). Add one line under the button: "$1.99/month, renews automatically. Cancel anytime." The content scrolls behind an ink fade/blur. Nothing is deleted. The full disclosure stays in the card, and "Maybe later" ends the scroll. | **S** (~0.5 day) | **Best.** Price, term, auto-renew, Restore, Terms and Privacy stay next to the button on every phone and at every scroll position. Today the SE hides all of them on open. | **Low risk.** The bar grows with text size, and the scroll content gets its inset automatically, so nothing is covered. At accessibility sizes on SE, let the links row wrap (`ViewThatFits` HStack→VStack). VoiceOver reads the content, then the bar. |
| B | Compact fit, no scroll | A third `ViewThatFits` branch: regular → compact → scroll. The compact branch drops the second line under each benefit, shrinks the hero by about 46 pt (110→64 frame, hand 72→44) and tightens spacing and type (title 30→26, price 28→24, CTA 56→52). The CTA stays inline. The legal text size is unchanged. | **S–M** (~1 day) | Fine when it fits, since everything is on one screen. Once it falls back to scrolling, the problem returns. | **High risk.** It fits only at the default text size. In this render the SE has about 1 pt to spare. Larger text, a localisation or one more line of copy sends it back to scrolling. It also removes the benefit explanations. |
| C | Sticky capsule after scroll-off | Build 94's layout is unchanged. A floating lime glass capsule ("Start Premium · $1.99/month →", in the `LimeCTAButtonStyle`/`brandGlass` look) springs in whenever the inline button is off screen and hides when it scrolls back. On the SE it is visible on open. On the 17 it never appears, because the inline CTA is already on screen. | **M** (1–1.5 days) | **Riskiest.** The floating button is separated from the auto-renew text and Restore / Terms / Privacy, so the price has to go in its label. A reviewer may say the terms aren't near the purchase button. | Two "Start Premium" buttons for VoiceOver, so one must be hidden at a time. At large sizes it covers content. It adds motion, so it needs a Reduce Motion fallback. |

### Why A
It is the only option that keeps the button and the 3.1.2 items on screen at every size, scroll position and text size. It moves controls and changes no copy. It uses the system API made for this, so the Liquid Glass scroll-edge effect comes free. It is also the smallest change. B breaks again under Dynamic Type, and C adds a second button plus review risk.

## Stills (`stills/`, rendered at 3× with headless Chromium/Playwright)
- Board: `_board.png` (Today, A RECOMMENDED, B and C; SE and iPhone 17 for each, with notes)
- Per option and device: `{today,A,B,C}-{se,mini,std}.png`
- Scroll states: `A-{se,mini,std}-scrolled-{mid,bottom}.png`, `C-se-scrolled-{mid,bottom}.png` (the capsule hides once the inline CTA is visible), `today-se-scrolled-{mid,bottom}.png`
- `verdicts.json`: measured CTA position and visibility for every option, device and scroll state. Every option shows Start Premium on open on SE, mini and 17. Today fails on SE.
- `shoot.py` regenerates all of these against a local server on port 4199.

## Where the prototype can't match native exactly
- **Font:** the page uses SF Pro on Apple devices. The stills fell back to **Inter** on the Linux box. Inter runs a little wider, so line wraps (benefit sub-lines and the disclosure) and the measured heights may differ by a line from the device.
- **SF Symbols** (`infinity`, `sparkles`, `music.note`, `arrow.right`, `sparkle`) are hand-drawn SVG look-alikes.
- **Liquid Glass:** the bar's scroll-edge blur and the capsule's glass are CSS approximations. On device, `safeAreaBar` and `glassEffect` render the real effect.
- **Sheet geometry:** the sheet's top offset (SE 30 pt, mini 58 pt, 17 68 pt) and corner radii approximate an iOS 26 large-detent sheet.
- **Sparkle animation** is static at mid-opacity in the stills.
- **The CTA look matches build 94** (DDF29A→C8E86B gradient, 16 pt radius, 56 pt tall, 18 pt bold + arrow), not the `LimeCTAButtonStyle` capsule. Only the floating capsule in C uses the capsule/glass style.
- **`paywall-review.png` predates build 94.** It has no "Hidden Jams Unlimited · monthly subscription" line, says "Privacy" instead of "Privacy Policy", and truncates the benefit sub-lines to one line. The prototype follows the build 94 source: subtitle line, "Privacy Policy" and wrapping sub-lines (no `lineLimit`). Colours, sizes and order otherwise match the capture.

## Questions for Chris
1. Is A OK? It moves the Restore / Terms / Privacy row out of the card and into the pinned bar, and adds the short line "$1.99/month, renews automatically. Cancel anytime." under the button.
2. Should the pinned bar be used on **every** phone, or only where the content doesn't fit? Always is simpler and consistent. In this render the iPhone 17 doesn't fit either.
3. Should the pinned button keep today's gradient rounded rectangle, or switch to the app's `LimeCTAButtonStyle` glass capsule? The prototype keeps today's look so it matches.
