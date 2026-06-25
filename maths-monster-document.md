# Maths Monster — Product Idea Document

> **Version:** 1.0  
> **Date:** June 2026  
> **Status:** Concept / Pre-Development  

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Market Overview](#2-market-overview)
3. [Competitive Analysis](#3-competitive-analysis)
4. [Market Gaps & Opportunities](#4-market-gaps--opportunities)
5. [App Concept & Vision](#5-app-concept--vision)
6. [Target Audience](#6-target-audience)
7. [Feature List](#7-feature-list)
8. [Game Design & Mechanics](#8-game-design--mechanics)
9. [Offline-First Architecture](#9-offline-first-architecture)
10. [Monetization Strategy](#10-monetization-strategy)
11. [Tech Stack Recommendation](#11-tech-stack-recommendation)
12. [Development Roadmap](#12-development-roadmap)
13. [Risk & Mitigation](#13-risk--mitigation)
14. [Success Metrics](#14-success-metrics)

---

## 1. Executive Summary

**Maths Monster** is an offline-first mobile game for children that teaches mathematics through a monster-feeding gameplay loop. Children solve math problems to feed, grow, and evolve their personal monster character. The app requires no internet connection, no account creation, and no recurring subscription — making it the privacy-safe, parent-friendly alternative to ad-heavy and paywall-driven competitors.

| Property | Detail |
|---|---|
| **App Name** | Maths Monster |
| **Category** | Kids Educational Game |
| **Platform** | Android & iOS |
| **Target Age** | 4–12 years |
| **Core Mechanic** | Solve math → Feed monster → Monster grows |
| **Connectivity** | 100% Offline |
| **Monetization** | One-time purchase |
| **USP** | No ads, no subscription, no internet, no account |

---

## 2. Market Overview

### Market Size

| Metric | Value |
|---|---|
| Math Learning Apps for Kids Market (2026) | **USD 93.37 million** |
| Projected Market Size (2035) | **USD 205.29 million** |
| CAGR (2026–2035) | **9.4%** |
| Gamified Math Apps CAGR (2025–2030) | **21.39%** |
| Global Education App Market Revenue (2026) | **$10+ billion** |

### Key Market Drivers

- **69%** of parents actively choose educational apps to supplement school learning
- **63%** of parents prefer gamified learning structures over traditional drill-based apps
- Growing demand for **screen-time-conscious** apps with no ads
- Post-pandemic normalization of mobile learning for children
- Rise of **offline-first** apps due to data privacy concerns from parents
- Increasing parental preference for **one-time purchase** over subscriptions

### Market Trend Highlights (2026)

- Gamification is the #1 engagement driver in kids' education apps
- Personalized learning paths are becoming expected, not a premium feature
- Parents are increasingly rejecting apps that use manipulative upselling toward children
- Offline capability is becoming a trust signal for parent-facing apps
- STEM learning demand is rising globally across all age groups

---

## 3. Competitive Analysis

### Top Competitors

| App | Strengths | Weaknesses | Price Model |
|---|---|---|---|
| **Prodigy Math** | Large content library, RPG-style game, school integration | Heavy paywall manipulation, features locked behind $9.91/month subscription, accused of "manipulative upselling" toward children | Free + $4.91–$9.91/month |
| **SplashLearn** | High App Store rating (4.5★), engaging games, curriculum-aligned | Subscription required for full access, refund issues, requires internet | Free + Subscription |
| **IXL Math** | Comprehensive curriculum, used in schools | Trustpilot score of 1.2/5, considered "dry" and stressful by kids, no gamification, no instruction | $9.95–$19.95/month |
| **Khan Academy Kids** | Free, no ads, high quality content | Requires internet, account needed, less game-like | Free |
| **Duolingo Math** | Strong brand, gamified, habit-forming design | Internet required, limited depth for older kids, subscription for full access | Free + subscription |
| **DreamBox Learning** | Adaptive learning, curriculum aligned | Expensive, school-focused, not consumer-friendly | School license |
| **Mathletics** | Structured curriculum, certificates | Boring UI, internet required, expensive subscription | Subscription |
| **Zearn** | Free for core, teacher-focused | Not game-like, designed for classrooms not homes | Free (limited) |

### Competitive Positioning Map

```
                    HIGH ENGAGEMENT / FUN
                            |
              Prodigy   Maths Monster ← (target position)
                   \         |
    SUBSCRIPTION ---+---------+--- ONE-TIME / FREE
                   /         |
              IXL        Khan Academy
                            |
                    LOW ENGAGEMENT / BORING
```

**Maths Monster targets the top-right quadrant: High Fun + No Subscription.**

### Feature Comparison Table

| Feature | Maths Monster | Prodigy | SplashLearn | IXL | Khan Academy |
|---|---|---|---|---|---|
| Works Offline | ✅ | ❌ | ❌ | ❌ | ❌ |
| No Account Required | ✅ | ❌ | ❌ | ❌ | ❌ |
| No Ads | ✅ | ⚠️ Upsell | ⚠️ | ✅ | ✅ |
| One-Time Purchase | ✅ | ❌ | ❌ | ❌ | ✅ (free) |
| Gamified | ✅ | ✅ | ✅ | ❌ | ⚠️ |
| Monster/Character System | ✅ | ✅ | ❌ | ❌ | ❌ |
| No Manipulative Upsells | ✅ | ❌ | ⚠️ | ✅ | ✅ |
| Parent Dashboard | ✅ | ✅ | ✅ | ✅ | ✅ |
| Multi-age Support | ✅ | ✅ | ✅ | ✅ | ✅ |
| Privacy Safe | ✅ | ❌ | ⚠️ | ⚠️ | ⚠️ |

---

## 4. Market Gaps & Opportunities

These are the pain points the market has NOT solved — where Maths Monster can win:

### Gap 1 — Subscription Fatigue
**Problem:** Every top math app charges $5–$20/month. Parents are exhausted by subscription stacking.  
**Opportunity:** A one-time purchase app priced at $2.99–$4.99 stands out immediately. Parents pay once and forget it — no billing anxiety.

### Gap 2 — Manipulative Upselling to Children
**Problem:** Prodigy was publicly accused by a child protection nonprofit of "manipulative upselling" — locking gameplay rewards behind paywalls to pressure children into asking parents to pay.  
**Opportunity:** Maths Monster earns all unlocks purely through gameplay. Zero in-game purchase prompts shown to children. This is a strong trust and PR differentiator.

### Gap 3 — Internet Dependency
**Problem:** 100% of top competitors require internet. This fails in: rural areas, low-data households, airplanes, car trips, areas with poor signal.  
**Opportunity:** Fully offline app fills a real need. Parents frequently mention "works without WiFi" as a major positive in app reviews.

### Gap 4 — Privacy & No-Account Requirement
**Problem:** 47% of parents are concerned about data privacy in kids' apps. Most apps require email registration.  
**Opportunity:** Zero data collection, zero account creation. Maths Monster stores everything locally on-device. A strong pitch to privacy-conscious parents.

### Gap 5 — Stress-Free Learning (IXL Problem)
**Problem:** IXL's Trustpilot score is 1.2/5. Kids find it stressful — wrong answers reduce progress scores significantly, causing anxiety.  
**Opportunity:** Maths Monster uses positive-only reinforcement. Wrong answers get a fun monster reaction and a second chance — never a score penalty.

### Gap 6 — Offline Monster Progression
**Problem:** No current app combines offline gameplay with a monster evolution/collection system (Prodigy has this but requires internet).  
**Opportunity:** The monster growth system is the emotional hook. Kids get attached to their monster, driving daily use without internet.

### Gap 7 — Single Age Group Lock-in
**Problem:** Many apps are too narrow — good for one age group, useless 2 years later.  
**Opportunity:** Maths Monster adapts difficulty across ages 4–12, meaning a child grows with the app for years. Better lifetime value per download.

---

## 5. App Concept & Vision

### Vision Statement
> *"Make every child excited to do math — without needing the internet, a credit card, or a parent standing over them."*

### Core Gameplay Loop

```
Child opens app
       ↓
Monster appears on screen (hungry!)
       ↓
Math question appears
       ↓
Child answers correctly → Monster eats, gets happy, earns coins
Child answers wrong   → Monster shakes head, question repeats (no penalty)
       ↓
After enough correct answers → Monster levels up / evolves
       ↓
New monster unlocked or customization earned
       ↓
Child wants to play again tomorrow
```

### Emotional Design Principles

1. **Positive reinforcement only** — Never punish. Wrong answer = funny reaction, try again.
2. **Monster attachment** — Kids name their monster, watch it grow. Emotional investment drives return visits.
3. **Visible progress** — Every correct answer does something visible (monster eats, coins appear, XP bar fills).
4. **Short sessions** — Designed for 5–15 minute sessions, not hours. Parent-friendly.
5. **No pressure** — No timers on default mode (Speed Rush is opt-in).

---

## 6. Target Audience

### Primary Users (Children)

| Segment | Age | Math Level | Behavior |
|---|---|---|---|
| Pre-schoolers | 4–6 | Counting, basic addition | Short attention, needs bright visuals |
| Early primary | 6–9 | Addition, subtraction, multiplication | Loves collecting/unlocking things |
| Upper primary | 9–12 | Division, fractions, word problems | Competitive, likes challenge modes |

### Secondary Users (Parents)

- Ages 28–45
- Concerned about screen time quality
- Distrustful of subscription apps and ads in kids' content
- Look for: offline capability, no ads, educational value, value for money
- Discovery channels: App Store search, parenting blogs, school recommendations, word of mouth

### Psychographic Profile — Parent Buyer

> *"I want my child to learn something useful on the tablet, not just mindlessly watch videos. I don't want to pay every month. I don't want ads popping up. And I don't want the app to stop working when we're on a road trip."*

---

## 7. Feature List

### Core Features (MVP)

- [ ] Monster character displayed on home screen
- [ ] Math question engine (generates infinite questions locally)
- [ ] Number pad input (no keyboard — child-friendly)
- [ ] Correct answer: monster eats animation + coin reward
- [ ] Wrong answer: funny monster reaction, question repeats
- [ ] Score tracker (stored locally)
- [ ] Level system (questions get harder as player progresses)
- [ ] 3 starter monsters to choose from
- [ ] Settings: sound on/off, difficulty, age group

### Progression Features

- [ ] Monster hunger/happiness bar
- [ ] XP system — earn XP per correct answer
- [ ] Monster evolution at XP milestones (egg → baby → teen → adult → legendary)
- [ ] Coin system — earn coins per correct answer
- [ ] Monster shop — spend coins on accessories (hats, colors, wings)
- [ ] Monster collection — unlock new monster species through gameplay
- [ ] Achievement badges (First 10 correct, 100 streak, etc.)

### Game Modes

- [ ] **Feed Mode** (default) — No time pressure, answer to feed monster
- [ ] **Speed Rush** — Answer as many as possible in 60 seconds
- [ ] **Survival Mode** — 3 lives, wrong answer loses a life
- [ ] **Boss Battle** — Harder questions, defeat a rival monster

### Math Topics

- [ ] Counting (1–20) — Age 4–5
- [ ] Addition (single digit) — Age 5–6
- [ ] Subtraction (single digit) — Age 6–7
- [ ] Addition & Subtraction (double digit) — Age 7–8
- [ ] Multiplication tables — Age 8–10
- [ ] Division — Age 9–11
- [ ] Fractions (basic) — Age 10–12
- [ ] Mixed operations — Age 10–12

### Parent Features

- [ ] Parent dashboard (locked with PIN)
- [ ] Daily time played
- [ ] Topics completed
- [ ] Accuracy rate per topic
- [ ] Daily play time limit setting
- [ ] Difficulty override

### Accessibility Features

- [ ] Large tap targets (child-friendly)
- [ ] High contrast mode
- [ ] Font size adjustment
- [ ] Sound-only mode (answers read aloud)
- [ ] Left/right hand mode

### Polish Features

- [ ] Monster idle animations (breathing, blinking, wiggling)
- [ ] Celebratory animations on level up
- [ ] Background music (offline, bundled)
- [ ] Sound effects for every interaction
- [ ] Haptic feedback on correct answers

---

## 8. Game Design & Mechanics

### Monster Evolution System

```
Level 1-5   : Egg (cracks more with each level)
Level 6-15  : Baby Monster (small, cute)
Level 16-30 : Teen Monster (medium, starts showing personality)
Level 31-50 : Adult Monster (full design, unique abilities)
Level 51+   : Legendary Monster (rare visual effects, glowing)
```

### Coin Economy

| Action | Coins Earned |
|---|---|
| Correct answer | +1 coin |
| 5-answer streak | +5 bonus coins |
| Level up | +20 bonus coins |
| Boss battle win | +50 bonus coins |
| Daily first login | +10 coins |

### Monster Shop (Coin Costs)

| Item | Cost |
|---|---|
| Hat (basic) | 20 coins |
| Color change | 50 coins |
| Accessory (wings, glasses) | 100 coins |
| New monster egg | 200 coins |
| Legendary skin | 500 coins |

### Difficulty Scaling Algorithm

Questions are generated procedurally based on the player's current level:

- **Level 1–5:** Single digit addition (1+1 to 9+9)
- **Level 6–10:** Single digit subtraction
- **Level 11–15:** Double digit addition (no carry)
- **Level 16–20:** Double digit addition (with carry)
- **Level 21–30:** Multiplication tables (2×, 5×, 10×)
- **Level 31–40:** Full multiplication tables (1–12)
- **Level 41–50:** Division (inverse of multiplication)
- **Level 51+:** Mixed operations + fractions

---

## 9. Offline-First Architecture

All data is stored and generated locally on the device:

| Component | Offline Solution |
|---|---|
| Question generation | Algorithm-based, infinite, no database needed |
| Monster assets | Bundled in app at install time |
| Audio/music | Bundled in app at install time |
| Progress data | Local device storage (SQLite or shared preferences) |
| Parent dashboard | Local data, no cloud sync |
| Achievements | Local tracking |

**No server, no API, no account, no internet — ever.**

App size estimate: **40–80 MB** (including all monster art, sounds, and music)

---

## 10. Monetization Strategy

### Primary Model: One-Time Purchase

| Tier | Price | Includes |
|---|---|---|
| **Full App** | $2.99 – $4.99 | Everything. No limits, no ads, no upsells |

**Why one-time purchase:**
- Parents are fatigued by subscriptions
- Kids' apps with one-time pricing get more positive reviews
- No server costs means no recurring cost pressure
- Matches the offline-first trust positioning

### Optional Secondary Revenue (Post-Launch)

| Method | Details |
|---|---|
| **Monster Packs DLC** | Additional monster species for $0.99–$1.99 (purely cosmetic) |
| **Free version** | Limited to 2 monsters and 3 levels — paid unlocks everything |
| **School license** | Bulk pricing for classrooms ($1/student/year) |

### What We Will NEVER Do

- ❌ Ads of any kind
- ❌ In-app purchase prompts shown to children
- ❌ Monthly/annual subscriptions
- ❌ Locking educational content behind payment
- ❌ Data collection or sale

---

## 11. Tech Stack Recommendation

### Recommended: Flutter

| Reason | Detail |
|---|---|
| Cross-platform | One codebase → Android + iOS |
| Animation support | Excellent for monster animations and effects |
| Offline-first | Strong local storage support (SQLite, Hive) |
| Performance | Near-native performance on both platforms |
| Community | Large community, many kids app examples |
| Cost | Free and open source |

### Full Stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart) |
| Local database | Hive (fast, lightweight, no SQL needed) |
| Audio | flutter_soloud or audioplayers package |
| Animations | Rive (for monster animations) or Lottie |
| State management | Riverpod or Provider |
| Testing | Flutter Test + Integration Tests |
| Build & deploy | Fastlane + GitHub Actions |

### Alternative: Unity
If richer 3D monster animations are desired, Unity with C# is an option. However, it increases app size, complexity, and learning curve significantly. **Recommended only if you have Unity experience.**

---

## 12. Development Roadmap

### Phase 1 — MVP (Months 1–2)
**Goal:** Playable core loop

- [ ] Flutter project setup
- [ ] Basic monster character on screen (static image)
- [ ] Math question engine (addition & subtraction)
- [ ] Number pad UI
- [ ] Correct / wrong answer detection
- [ ] Basic coin counter
- [ ] Local score save
- [ ] Sound effects (correct / wrong)

**Deliverable:** A working prototype you can play

---

### Phase 2 — Progression System (Month 3)
**Goal:** Reason to keep playing

- [ ] Level system (1–50)
- [ ] Monster hunger bar
- [ ] XP and coin earn logic
- [ ] 3 starter monsters with basic evolution (3 stages each)
- [ ] Monster accessory shop (5 items)
- [ ] Settings screen (sound, difficulty, age group)
- [ ] Background music

**Deliverable:** Full core gameplay loop with progression

---

### Phase 3 — Game Modes & Content (Month 4)
**Goal:** Depth and replayability

- [ ] Speed Rush mode
- [ ] Survival mode
- [ ] Boss Battle mode
- [ ] All math topics (counting through fractions)
- [ ] Achievement badge system
- [ ] 10 monster species total
- [ ] 20+ shop items
- [ ] Monster idle animations

**Deliverable:** Feature-complete app

---

### Phase 4 — Parent & Polish (Month 5)
**Goal:** Parent trust + app store ready

- [ ] Parent dashboard (PIN-locked)
- [ ] Play time tracking & limits
- [ ] Accuracy reports per topic
- [ ] Accessibility features
- [ ] Performance optimization
- [ ] App icon & store screenshots
- [ ] Privacy policy (no data collected)
- [ ] App Store & Play Store submission

**Deliverable:** Published app

---

### Phase 5 — Post-Launch (Month 6+)
**Goal:** Growth & revenue expansion

- [ ] User feedback collection (via app store reviews)
- [ ] Bug fixes & performance tweaks
- [ ] Monster Pack DLC #1
- [ ] New math topic: Word Problems
- [ ] School/classroom license tier
- [ ] Localization (Spanish, French, Arabic)

---

## 13. Risk & Mitigation

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| App too small to compete with big brands | High | Medium | Focus on offline + no-ads niche — don't compete directly |
| Low discoverability on App Store | High | High | ASO optimization, parent blog outreach, school partnerships |
| Monster art quality looks unprofessional | Medium | High | Hire a freelance illustrator for monster designs |
| Kids lose interest after first monster | Medium | High | Regular free content updates, seasonal events |
| Flutter performance issues on low-end Android | Low | Medium | Test on budget Android devices early |
| Copycat apps | Medium | Low | Build brand loyalty early, monster designs are IP |

---

## 14. Success Metrics

### 6-Month Targets (Post-Launch)

| Metric | Target |
|---|---|
| Downloads | 5,000+ |
| App Store Rating | 4.5+ stars |
| Day-7 Retention | 30%+ |
| Day-30 Retention | 15%+ |
| Average Session Length | 8–12 minutes |
| Revenue | $10,000–$15,000 |

### Long-Term (Year 2–3)

| Metric | Target |
|---|---|
| Total Downloads | 50,000+ |
| School Licenses | 100+ classrooms |
| Monster Packs Sold | 5,000+ |
| App Store Rating | 4.6+ stars |
| Total Revenue | $50,000+ |

### Key Health Indicators

- **Retention > Acquisition** — A retained user is worth more than a new download
- **Review sentiment** — Monitor "no ads", "offline", "no subscription" mentions as positive signals
- **Session frequency** — Target 4+ sessions per week per active user

---

## Sources & Research

- [Gamified Math Apps Market – OpenPR](https://www.openpr.com/news/4439290/gamified-math-apps-market-is-booming-so-rapidly-duolingo-math)
- [Apps for Kids Market Size & Growth – Global Growth Insights](https://www.globalgrowthinsights.com/market-reports/apps-for-kids-market-100707)
- [Education App Revenue & Usage Statistics 2026 – Business of Apps](https://www.businessofapps.com/data/education-app-market/)
- [Math Learning Apps for Kids Market Analysis – Market Growth Reports](https://www.marketgrowthreports.com/market-reports/math-learning-apps-for-kids-market-118690)
- [Prodigy Reviews – Trustpilot](https://ca.trustpilot.com/review/play.prodigygame.com)
- [SplashLearn Review 2026 – MyEngineeringBuddy](https://www.myengineeringbuddy.com/blog/splashlearn-reviews-alternatives-pricing-offerings/)
- [IXL Alternatives 2026 – Brighterly](https://brighterly.com/blog/ixl-alternatives/)
- [Prodigy Manipulative Upselling Allegations – NBC News](https://www.nbcnews.com/tech/tech-news/child-protection-nonprofit-alleges-manipulative-upselling-math-game-prodigy-n1258294)
- [Can Maths Apps Add Value to Learning? – UCL CEPEO](https://repec-cepeo.ucl.ac.uk/cepeow/cepeowp23-02.pdf)
- [Kids Education App Ideas – NicheMetric](https://www.nichemetric.com/blog/kids-education-app-ideas-2026)

---

*Document prepared for internal planning purposes. Version 1.0 — June 2026.*
