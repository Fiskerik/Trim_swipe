# Tinder for Photos — Product Strategy & Roadmap

---

## 1. Vision & Positioning

**One-line pitch:** The only photo cleaner that doesn't just delete — it *slims* your library while protecting your privacy.

Your competitors are fighting over the same ground: swipe left/right, find duplicates, delete. You win by owning the lane nobody has claimed — **on-device metadata stripping as a first-class gesture**. Every design, marketing, and monetization decision should reinforce two words: **slim** and **private**.

---

## 2. Target Users

### Primary: "The Overwhelmed Archivist"
- 2,000–10,000+ photos on device
- Knows they need to clean up, keeps putting it off
- Shares photos regularly (to family groups, social media) — privacy matters
- Storage warnings are a recurring frustration

### Secondary: "The Privacy-Conscious Sharer"
- Actively thinks about metadata in photos (location, device info)
- Shares photos with people they don't fully trust (colleagues, acquaintances)
- Would pay for a tool that strips EXIF data before sharing

### Tertiary: "The Streak Chaser"
- Motivated by gamification and daily habits
- Responds to nudges, streaks, and progress stats
- Likely to share milestone ("I've deleted 1,000 photos!") on social media — free marketing

---

## 3. Competitive Positioning

| Competitor | Their Strength | Your Edge Over Them |
| :--- | :--- | :--- |
| **Swipewipe** | Best UX, large user base, streaks | You add Slim (compression + metadata strip) — they have none |
| **Clever Cleaner** | Free, Heavies tab, no subscription | You own the privacy/slim angle; their free model limits their ability to invest in UX |
| **CleanMy®Phone** | AI, brand trust, offline | Too complex, subscription-heavy; you are lighter and more focused |
| **Easy Cleaner** | Gamified feel, casual users | No metadata tools; no "Heavy Hitters" sort |
| **Unroller** | Growing Swipewipe replacement | Early-stage, no differentiation yet |

**Your moat:** The Up Swipe / Slim gesture is the only feature in the market that combines compression *and* metadata stripping in a single, frictionless action. That is your product identity — protect it.

---

## 4. Core Feature Set (by priority)

### Must-Have at Launch (v1.0)
- Swipe left → Keep
- Swipe right → Delete (batched, single iOS permission prompt at session end)
- Swipe up → Slim (strip EXIF + JPEG compression to ~80% quality)
- Sort by: file size (largest first), date (oldest first), random
- Session summary screen: photos processed, MB/GB freed
- Daily push notification — "Clean 10 Photos" streak

### Post-Launch (v1.1–v1.5)
- "Heavy Hitters" view: top 50 largest files surfaced immediately on open
- Slim history log: see which photos have been slimmed and how much was saved
- Share-safe mode: automatically trigger Slim before iOS share sheet
- Streak Shield consumable purchase
- Onboarding flow with permission explanation (builds trust before the ask)

### Future / v2.0
- Video support (trim, compress, delete)
- Live Photo → Still conversion
- iCloud library support
- Widget: storage status + one-tap to start Daily 10
- Batch Slim: select multiple photos, slim all at once

---

## 5. Monetization Model

### Structure: Freemium + One-Time Pro Unlock

| Tier | Price | Included |
| :--- | :--- | :--- |
| **Free** | $0 | Swipe keep/delete, session stats, daily streak, random sort |
| **Pro** | $4.99 one-time | Slim gesture, sort by file size, batch deletions, Slim history |
| **Streak Shield** | $0.99 consumable | Protect streak for 1 missed day |

### Why one-time over subscription
Subscription fatigue is the #1 complaint in App Store reviews across every competitor. A $4.99 lifetime unlock is a pattern-interrupt in a sea of "$3.99/week" paywalls. It will generate goodwill, word-of-mouth, and higher conversion from users who have been burned before.

### Secondary Revenue: iCloud Affiliate
After each session summary, surface a contextual prompt for users still low on storage. Apple's affiliate program pays a commission on iCloud upgrades. Copy example: *"You freed 800 MB — need more headroom? iCloud starts at $0.99/mo."* No friction, no ads, passive revenue.

### What to avoid
- Weekly or monthly subscriptions (triggers uninstalls and negative reviews)
- Unskippable ads in the free tier (destroys the "low friction" brand promise)
- Paywalling the core swipe experience (kills top-of-funnel)

---

## 6. Go-to-Market Strategy

### Phase 1 — Organic / Zero Budget
- Launch on Product Hunt with a clear "Tinder for your camera roll — with a privacy twist" hook
- Post the concept + screenshots to r/productivity, r/ios, r/privacy
- Short-form video: screen record a 30-second session showing the Up Swipe Slim in action — this is the visual hook nobody else has
- Pitch to privacy-focused newsletters (e.g., The Privacy Advisor, Techlore)

### Phase 2 — App Store Optimization (ASO)
- Primary keyword targets: "photo cleaner", "swipe delete photos", "remove photo metadata", "clean camera roll"
- Screenshots should lead with the Slim gesture — it's the differentiator, not the swipe (everyone has swipe)
- Solicit early reviews by surfacing a review prompt after a user hits their first streak milestone (high intent, positive moment)

### Phase 3 — Paid / Influencer (post-revenue)
- Micro-influencer partnerships with privacy YouTubers (Techlore, The Hated One, Sun Knudsen)
- TikTok/Reels screen recordings perform extremely well in the utility app category — lean into satisfying "before/after storage" content

---

## 7. Risk Register

| Risk | Likelihood | Mitigation |
| :--- | :--- | :--- |
| Apple tightens photo library permissions | Medium | Follow iOS best practices; batch all deletes; monitor developer forums |
| Competitor copies the Up Swipe | Medium | Ship fast; build brand around "Slim" before it becomes generic |
| EXIF strip saves too little space to impress users | High | Always pair metadata strip with JPEG compression in the same action; lead with storage saved, not metadata |
| Streak mechanic feels manipulative | Low | Make streak opt-in; never guilt-trip; position as "a helpful nudge" |
| App Store rejection for deletion functionality | Low | Frame around user control and privacy; reference Apple's own Photos app deletion flow |

---

## 8. Roadmap

### Phase 0 — Foundation (Weeks 1–3)
**Goal:** Validate the core loop before writing production code.

- [ ] Build a clickable Figma prototype of the swipe deck + Up Swipe Slim gesture
- [ ] Test prototype with 5–10 real users (friends, Reddit DMs) — does the Up Swipe feel intuitive?
- [ ] Confirm `expo-media-library` can read EXIF data and that you can write back a stripped version
- [ ] Confirm image recompression (JPEG quality 70–80%) is achievable on-device with acceptable speed
- [ ] Define your "Slim" algorithm: strip GPS + device tags, recompress to 75% quality, measure average space saving per photo

---

### Phase 1 — MVP (Weeks 4–8)
**Goal:** A working app with the core swipe loop, Slim, and session summary.

- [ ] Set up Expo project with `expo-media-library`, `react-native-reanimated`, `gesture-handler`
- [ ] Build swipe card deck with left / right / up gesture detection
- [ ] Implement photo queue: load by file size descending (largest first as default)
- [ ] Build Slim function: strip EXIF using `piexifjs` or equivalent, recompress with `expo-image-manipulator`
- [ ] Implement batch delete: collect right-swipe IDs, trigger single `MediaLibrary.deleteAssetsAsync()` call at session end
- [ ] Build session summary screen (photos reviewed, deleted, slimmed, MB freed)
- [ ] Add iOS permission request flow with plain-language explanation screen before the system prompt
- [ ] Internal TestFlight build — test on real devices (iPhone SE through iPhone 15 Pro)

---

### Phase 2 — Polish & Notifications (Weeks 9–11)
**Goal:** App feels fast, reliable, and habit-forming.

- [ ] Implement image pre-fetching / thumbnail caching so card transitions feel instant
- [ ] Add sort options: by size, by age, random shuffle
- [ ] Set up `expo-notifications` for daily "Clean 10 Photos" push at a user-chosen time
- [ ] Build streak counter with local storage persistence
- [ ] Add haptic feedback on each swipe (critical for "satisfying" feel)
- [ ] Add undo gesture (shake or button) for accidental swipes — reduces anxiety about deletion
- [ ] Performance test on large libraries (5,000+ photos) — thumbnail load, memory usage

---

### Phase 3 — Monetization (Weeks 12–13)
**Goal:** Ship the Pro paywall cleanly without harming free experience.

- [ ] Gate Slim gesture behind Pro; show a clear, non-aggressive upgrade prompt on first Up Swipe attempt
- [ ] Gate "sort by file size" behind Pro (keeps free tier useful but incentivizes upgrade)
- [ ] Implement one-time purchase via `expo-in-app-purchases` or RevenueCat
- [ ] Build Streak Shield consumable purchase flow
- [ ] Add iCloud affiliate prompt to session summary screen (show only when storage < 20% free)

---

### Phase 4 — Launch (Week 14)
**Goal:** Public App Store release with initial traction push.

- [ ] App Store listing: write keyword-optimized title, subtitle, and description
- [ ] Create 6 App Store screenshots — lead with Slim gesture visual, show storage savings numbers
- [ ] Record 30-second App Preview video showing a satisfying swipe session
- [ ] Submit to App Store review (allow 1–3 days)
- [ ] Post on Product Hunt, Reddit (r/ios, r/productivity, r/privacy)
- [ ] DM 3–5 privacy/productivity micro-influencers with promo codes

---

### Phase 5 — Post-Launch Iteration (Weeks 15–20)
**Goal:** Fix, retain, grow.

- [ ] Monitor crash logs and App Store reviews daily for first 2 weeks
- [ ] A/B test paywall placement (first Up Swipe vs. after session summary)
- [ ] Add video support if it appears in top user requests
- [ ] Implement Share-Safe Mode (auto-Slim before iOS share sheet opens)
- [ ] Push update with any critical UX fixes within 2 weeks of launch

---

## 9. Success Metrics (90-Day Post-Launch)

| Metric | Target |
| :--- | :--- |
| App Store rating | ≥ 4.5 stars |
| Day-7 retention | ≥ 30% |
| Free → Pro conversion | ≥ 5% of active users |
| Daily active streak users | ≥ 20% of installs |
| Average session length | 3–8 minutes |
| Total storage freed (aggregate, for marketing) | Track and publish |

---

*Last updated: April 2026*
