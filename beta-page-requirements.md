# FiveX Strong — `/beta` Page Requirements

**Audience:** Handoff spec for a build agent implementing the `/beta` page on the existing marketing site (Astro, `https://fivex.decoherance-interactive.com`).
**Purpose of the page:** Recruit Android users for the Google Play **open testing** track — the production-hardening cohort described in the pre-launch plan (50–200 active testers target).
**Conversion goal:** A visitor taps the "Join the Beta" CTA → lands on the Play Console open-testing opt-in page → becomes a tester.
**Pre-launch state note:** The app is not yet on the Play Store production listing; the beta CTA must link to the open-testing URL, NOT the production listing.

---

## 1. Context: The existing site (what to reuse, not rebuild)

The `/beta` page is part of the current site. Build it in the same Astro project, same stack, same design tokens. The build agent should inspect the existing homepage (the source of the design system) and reuse:

| Asset | Reuse |
|---|---|
| Fonts | Space Grotesk (headings, `font-heading`), Inter (body, `font-body`) — loaded via existing Astro Fonts API pattern |
| Theme | `dark` class; Tailwind color tokens: `bg-surface-base`, `surface-card`, `surface-raised`, `text-primary`, `text-secondary`, `text-muted`, `border`, `border-subtle`, `brand-green` |
| CTA buttons | The gradient pill: `bg-gradient-to-br from-[#00c866] to-[#00c2a0]` with glow shadow, rounded-full, hover scale — the existing CTA component/style |
| Badge | Uppercase tracking-widest green tagline style (like "FREE. PRIVATE. NO ACCOUNT.") |
| Analytics | Umami (`cloud.umami.is/script.js`, `data-website-id="88c8ed46-8755-4247-8442-29a91a81a076"`), custom events via `data-umami-event` attributes |
| Screenshots | App screenshots already hosted on GitHub releases: `https://github.com/decoherance/fivex-marketing/releases/download/assets/screenshot-*.png` (dashboard, workout, program, history, pr, etc.) |
| Header/footer | Reuse the existing footer verbatim (Google Play / Support / Privacy Policy links). No shared nav exists on the homepage; none is required. |
| Favicon/OG image | Existing `/favicon.png`, `/og-image.png` |

**Do NOT change anything on the existing homepage.** This is an additive page.

---

## 2. Route & head requirements

- **Route:** `/beta` — server-rendered static page like the homepage (no client-side framework needed beyond the existing pattern).
- **`<title>`:** `FiveX Strong Beta — Android Open Testing`
- **`<meta name="description">`:** `Be first in the gym with FiveX Strong. Join the Android beta, shape the app, and get free lifetime Pro as a thank-you.` (reward is granted via a Play promo code — see §4.3.1 and §9 D-1)
- **Canonical:** `https://fivex.decoherance-interactive.com/beta`
- **Open Graph + Twitter card:** mirror the homepage's structure; `og:title` = `FiveX Strong Beta — Android Open Testing`; `og:description` matches meta description; `og:image` = existing `/og-image.png`; `og:url` = the /beta URL.
- **Structured data (JSON-LD):** optional — a `WebPage` entity is acceptable; do NOT add a `SoftwareApplication` with an installUrl pointing at the production listing (it doesn't exist yet). If included, `softwareVersion` should be omitted and `offers` omitted.
- **Indexing:** leave indexable (recruitment via search is a bonus; BetaList/Product Hunt will link here).
- **No date/version stamps** that will go stale on the page; copy must not reference "this week"/"v1.x".

---

## 3. The links (the two things that matter)

Define both as constants at the top of the page file so the user can swap them in one place:

- **`BETA_URL`** (primary CTA): the Play Console **open testing** opt-in URL: `https://play.google.com/apps/testing/com.decoherence.fivex.app` (verify the exact URL — Play Console shows it on the open-testing track page; the package ID is `com.decoherence.fivex.app`).
- **`BETA_REWARD_CODE_URL`** (reward CTA): the Play promo-code redemption link for the lifetime SKU: `https://play.google.com/redeem?code=FIVEXBETA` — replaces `FIVEXBETA` with the actual custom promo code created in Play Console (see §4.3 step 4 and §9 D-1).

Rules:
- All "Join the Beta" CTAs open `BETA_URL` in a new tab (`target="_blank" rel="noopener noreferrer"`).
- The "Claim your reward" CTA (step 4 and §4.3.1 callout) opens `BETA_REWARD_CODE_URL` in a new tab.
- **Do NOT** reuse the homepage's `PLACEHOLDER_APP_ID` Play Store link anywhere on this page.
- No other app download CTAs ("Get FiveX Strong — Free" buttons are NOT appropriate here; the app is pre-launch).

---

## 4. Page layout & content spec (top to bottom)

Follow the homepage's visual rhythm (hero → content sections → FAQ → CTA → footer). Single scrollable page. Dark theme throughout.

### 4.1 Hero
- Background: reuse the gradient treatment (`bg-gradient-to-br from-surface-base via-[#0a1a0f] to-[#001a0d]`); the hero video may be omitted on this page (keep it lightweight — optional).
- Badge line: `ANDROID BETA · OPEN TESTING` (uppercase, tracking-widest, `text-brand-green`).
- **H1:** `Shape the app.` / `Get strong.` (two-line stacked, mirroring the homepage's two-line H1 style)
- Tagline paragraph (secondary text):
  > FiveX Strong is a free, private strength tracker — no account, no subscription, no data leaving your phone. Before it goes public, we're running an open beta. You train, we listen, you keep the app.
- Primary CTA (hero, desktop + mobile): `Join the Beta — Free Lifetime Pro` → open-testing link, `data-umami-event="cta-beta-hero-desktop"` / `"cta-beta-hero-mobile"`.
- Secondary line under CTA (muted, small): `Android only. Takes 30 seconds. Your data never leaves your device.`

### 4.2 "What you get" / "What we're testing" (two-card section)
Reuse the homepage's feature-card pattern (icon + title + body, `bg-surface-card rounded-xl border border-border-subtle`).

Card block 1 — **What you get**:
- Full app, every feature, during the beta (everything is currently unlocked)
- Free lifetime Pro once the beta ends (see §5.4 decision)
- Your workout history stays yours: export/import backups work during beta too
- Direct line to the developer for feedback

Card block 2 — **What we're testing** (keep honest — this is pre-release):
- One-tap set logging and rest timers
- Automatic progression and deloads (5x5, PPL, ICF, and custom programmes)
- Personal records, charts, and history
- Backup & restore
- Pro purchases and restore (real Play billing — this is exactly what needs real-world hammering)

### 4.3 "How it works" — four steps
Reuse the homepage's numbered step treatment (01/02/03/04 big numerals):
1. **Tap Join the Beta** — you'll land on the Play Store testing page. Hit "Become a tester", then install the app.
2. **Train like normal** — log a few real sessions. The more varied your gym (barbell, dumbbells, machines), the more we learn.
3. **Tell us what breaks** — email `support@decoherance-interactive.com` with anything weird: a crash, a confusing screen, a wrong calculation. Screenshots help.
4. **Claim your reward** — open the Play Store app, redeem the beta code (link: `BETA_REWARD_CODE_URL`), and free lifetime Pro is yours. Redeem with the same Google account you use in the app.

### 4.3.1 "How to claim your reward" callout (reward mechanics — important)
A highlighted card (gradient border, reuse `border-brand-green` / accent style) between step 4 and §4.4, with exact copy:

> **Your free lifetime Pro — claim it**
> 1. Open the **Google Play Store** app on your phone.
> 2. Tap your profile icon → **Payments & subscriptions** → **Redeem code**.
> 3. Enter the beta code and confirm.
> 4. Open FiveX Strong — Pro unlocks automatically.

- The card's headline/CTA ("Redeem your beta code") links to `BETA_REWARD_CODE_URL`, `data-umami-event="cta-beta-redeem"`.
- Add a note under the steps (muted, small): `Redeem with the same Google account you use with the app.`
- **Ordering matters:** the tester should install the app from the testing track BEFORE redeeming (the code grants the lifetime product to their account; the app picks it up via its normal purchase reconciliation on next launch — but installing first avoids any "product not found" confusion on the redeem screen).
- **Do NOT claim the app is "free" or "Pro for everyone"** — the reward is granted per-tester via the code. No other reward mechanics are stated on the page.

### 4.4 Why bother? (short differentiators strip — optional, reuses homepage style)
- No account, no sign-up, no spam
- Your data stays on your phone — the app sends only crash reports and anonymous usage counts
- A real product, not a teaser: the beta is the full app

### 4.5 FAQ (details/summary accordion, same style as homepage)
1. **Is the beta the full app?** — Yes. Everything works: logging, programmes, progression, PRs, history, backup & restore. It's pre-release, so you may find rough edges — that's the point.
2. **Do I need an account?** — No. Same as the final app: no sign-up, no email.
3. **Will I lose my data when the beta ends?** — No. Your data stays on your device and carries over into the released app. You can also export a backup at any time.
4. **Does the beta cost anything?** — No. And beta testers get free lifetime Pro: install the app, redeem the beta code in the Play Store app, and Pro unlocks automatically — yours to keep.
5. **Is my data private?** — Your workout data stays on your phone. The app sends crash reports so we can fix bugs, and anonymous usage counts to improve the app. Nothing identifiable leaves your device.
6. **What happens after the beta?** — The app rolls out publicly, your data carries over, and you keep lifetime Pro as a tester thank-you.

### 4.6 Final CTA band
Reuse the homepage's gradient CTA band ("Start Training Now" style) with:
- **H2:** `Ready to shape the app?`
- CTA: `Join the Beta` → open-testing link, `data-umami-event="cta-beta-bottom"`
- Muted line: `Android only. Free. 30 seconds to join.`

### 4.7 Footer
Copy the homepage footer verbatim.

### 4.8 Sticky mobile CTA (mirror homepage behavior)
Fixed bottom bar on mobile after ~300px scroll: `Join the Beta` → open-testing link, `data-umami-event="cta-beta-sticky"`. Hide when the final CTA band is in view (copy the homepage's IntersectionObserver pattern).

---

## 5. Copy accuracy constraints (critical — do not invent)

The marketing site contains copy that does NOT match the current app state. The /beta page must describe the app truthfully; the build agent must not copy claims from the homepage FAQ into this page. Source of truth: the app code (`src/constants/pro.ts`, feature set as built).

**True (safe to state):**
- No account, no sign-up
- Data stays on device; offline works
- Free tier exists with core logging/programmes/PRs/history; charts, advanced programme templates, backup/restore, unlimited custom items are Pro (upgrade available in-app)
- Pre-built programmes: 5x5, PPL, ICF, and more; custom programme builder
- Android only for now; iOS considered for the future

**Do NOT state on this page:**
- "One custom program slot included" / "optional upgrades add extra slots" — inaccurate (free tier has 2 custom programmes, 10 custom exercises; charts/backup are Pro-gated; see `FREE_CUSTOM_PROGRAMME_CAP`, `FREE_CUSTOM_EXERCISE_CAP`)
- "No features locked behind a paywall" — false (charts, backup, advanced presets are Pro-gated)
- "Your data is backed up automatically after each workout" — false (backup is manual, Pro-gated export/import)
- Any price or subscription claim for the beta itself — the beta is free; IAP exists in-app but is not a requirement for testing
- Any iOS availability claim

(Flagging for the user: the homepage FAQ currently contains several of these inaccurate claims — e.g. "one custom program slot", "backed up automatically". Fixing the homepage is OUT OF SCOPE for the /beta build; but consider a follow-up cleanup so the site and the app agree before launch.)

---

## 6. Analytics requirements

All CTAs fire Umami events via `data-umami-event` (existing mechanism, no new script):
- `cta-beta-hero-desktop`, `cta-beta-hero-mobile` (hero)
- `cta-beta-bottom` (final band)
- `cta-beta-sticky` (sticky mobile bar)
- `cta-beta-redeem` (reward callout §4.3.1)
- Optional: `beta-faq-open` — add `data-umami-event` on each `<summary>` click if the homepage has precedent for eventing interactions; otherwise keep CTAs only.

No other tracking additions. No forms on the page (feedback goes via email — the page shows the address; no data capture).

---

## 7. Accessibility & quality

- Maintain the homepage's contrast behavior (text-primary on surface-base/card)
- Interactive elements: keyboard focusable, visible focus state, `aria-label` on icon-only or badge elements
- `<details>/<summary>` FAQ accessible by default (keyboard native)
- Mobile-first responsive: hero stacks (headline → CTA → content), sticky CTA on mobile only, horizontal scrolling avoided
- Lighthouse pass: no console errors, images lazy-loaded where not above the fold, no layout shift from the CTA buttons
- Validate links at build time: the open-testing URL is the only external link; confirm it resolves

---

## 8. Acceptance criteria (build agent checklist)

- [ ] `/beta` renders at `https://fivex.decoherance-interactive.com/beta` (staging + prod), dark theme, same fonts/tokens as homepage
- [ ] Hero H1, tagline, and badge match §4.1 copy verbatim
- [ ] All "Join the Beta" CTAs link to `BETA_URL`, `target="_blank" rel="noopener noreferrer"`
- [ ] Reward callout (§4.3.1) renders with the four redemption steps; "Redeem your beta code" links to `BETA_REWARD_CODE_URL`, `target="_blank" rel="noopener noreferrer"`
- [ ] `BETA_URL` and `BETA_REWARD_CODE_URL` are constants at the top of the page file (no hardcoded URLs in markup)
- [ ] No `PLACEHOLDER_APP_ID` or production-listing link on the page
- [ ] All six FAQ items present, copy per §4.5
- [ ] Umami events `cta-beta-*` (incl. `cta-beta-redeem`) fire on click (verify in Umami dashboard or via devtools network on the umami script)
- [ ] Footer identical to homepage
- [ ] Copy accuracy: none of the forbidden claims in §5 appear anywhere on the page; reward copy matches §4.3.1 verbatim
- [ ] `title`, description, canonical, OG/Twitter tags present per §2
- [ ] Mobile + desktop pass Lighthouse (accessibility ≥ 90)
- [ ] No changes to existing homepage files (diff shows only additive files)

---

## 9. Open decisions (user must confirm before/while building)

| # | Decision | Default | Notes |
|---|---|---|---|
| D-1 | Beta reward mechanism | **RESOLVED — Play Console custom promo code** | Create a custom (vanity) promo code for `com.fivex.pro.lifetime` (managed product — promo codes support one-time products, NOT subscriptions), e.g. `FIVEXBETA`, multi-redeemable up to ~500 (verify current cap in Console; ~500 codes/app/quarter documented), 90-day validity window. Redemption is a real zero-cost purchase of the lifetime SKU against the tester's Google account — survives reinstall, exercises the real billing pipeline, works with the app's existing reconciler (`PRO_SKUS` allowlist) with zero app code changes. NO new IAP. Swap `FIVEXBETA` in `BETA_REWARD_CODE_URL` for the real code. User must test one redemption with their own tester account before publishing the page |
| D-2 | Tester cap messaging | Omit | Optionally add "First 500 testers" urgency; open testing supports up to 10k |
| D-3 | Feedback channel | `support@decoherance-interactive.com` (existing address) | If a Discord/board is created later, swap the string |
| D-4 | Hero video | Omit on /beta | Reuse gradient only; lighter page |
| D-5 | Homepage FAQ accuracy fix | Out of scope for this build | Flagged for a separate cleanup |

---

## 10. Handoff notes for the build agent

- This is an **additive page** on the existing Astro site. Match the existing file structure (the homepage's route/component layout) for `/beta`.
- Read the homepage source first; reuse its components/styles rather than recreating tokens.
- If the open-testing URL is not yet live (track not published), use a clearly marked `BETA_URL` constant at the top of the page file so the user can swap it in one place when the track is ready. Same for `BETA_REWARD_CODE_URL` (the promo-code redemption link — the code must be created in Play Console before the link resolves).
- Do not commit the app's repo or marketing repo changes together; keep the marketing change self-contained.
