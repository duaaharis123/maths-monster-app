# Maths Monster — Project Roadmap

> **Total Duration:** ~6 Months  
> **Platform:** Android & iOS (Flutter)  
> **Last Updated:** June 2026  

---

## Overview

| Phase | Name | Timeline | Goal |
|---|---|---|---|
| 1 | MVP — Core Loop | Month 1–2 | Playable prototype |
| 2 | Progression System | Month 3 | Reason to return daily |
| 3 | Game Modes & Content | Month 4 | Depth & replayability |
| 4 | Polish & Launch | Month 5 | App Store ready |
| 5 | Growth & Expansion | Month 6+ | Revenue & retention |

---

## Phase 1 — MVP (Month 1–2)
**Goal:** A working, playable prototype with the core math loop

### Tasks
- [ ] Flutter project setup + folder structure
- [ ] Basic monster character on screen (static art)
- [ ] Math question engine (addition & subtraction, locally generated)
- [ ] Number pad UI — large buttons, child-friendly tap input
- [ ] Correct answer: monster eats animation + coin reward
- [ ] Wrong answer: funny monster reaction, question repeats (no penalty)
- [ ] Coin counter displayed on screen
- [ ] Local score save using Hive database
- [ ] Basic sound effects (correct / wrong)

### Milestone
> ✅ **Deliverable:** Playable prototype — core math loop works end to end

---

## Phase 2 — Progression System (Month 3)
**Goal:** Give the child a reason to open the app every day

### Tasks
- [ ] XP system — earn XP per correct answer
- [ ] Level system (Level 1–50)
- [ ] Monster hunger bar — fills with correct answers
- [ ] Coin earn logic — coins per answer + streak bonuses
- [ ] Monster evolution system: Egg → Baby → Teen → Adult → Legendary
- [ ] 3 starter monsters with 5 evolution stages each
- [ ] Monster accessory shop (20+ items: hats, colors, wings)
- [ ] Achievement badge system (First 10 correct, 100 streak, etc.)
- [ ] Settings screen: sound on/off, difficulty, age group selector
- [ ] Background music (bundled, plays offline)

### Coin Economy
| Action | Coins |
|---|---|
| Correct answer | +1 |
| 5-answer streak | +5 bonus |
| Level up | +20 bonus |
| Daily first session | +10 |
| Boss battle win | +50 |

### Milestone
> ✅ **Deliverable:** Full core loop with monster growth, coins, and shop

---

## Phase 3 — Game Modes & Full Content (Month 4)
**Goal:** Add depth, replayability, and complete the math curriculum

### Game Modes
- [ ] **Feed Mode** (default) — No time pressure, answer to feed monster
- [ ] **Speed Rush** — Answer as many as possible in 60 seconds
- [ ] **Survival Mode** — 3 lives, wrong answer loses a life
- [ ] **Boss Battle** — Harder questions, defeat a rival monster

### Math Topics
- [ ] Counting (1–20) — Age 4–5
- [ ] Addition single digit — Age 5–6
- [ ] Subtraction single digit — Age 6–7
- [ ] Addition & subtraction double digit — Age 7–8
- [ ] Multiplication tables — Age 8–10
- [ ] Division — Age 9–11
- [ ] Fractions (basic) — Age 10–12
- [ ] Mixed operations — Age 10–12

### Content
- [ ] 10 unlockable monster species total
- [ ] Monster idle animations (breathing, blinking, wiggling)
- [ ] Level-up celebration animation + sound
- [ ] Haptic feedback on correct answers

### Milestone
> ✅ **Deliverable:** Feature-complete app, all modes and topics working

---

## Phase 4 — Polish & Launch (Month 5)
**Goal:** Parent trust, quality polish, App Store submission

### Parent Features
- [ ] Parent dashboard (PIN-locked entry)
- [ ] Daily time played tracker
- [ ] Accuracy rate per math topic
- [ ] Daily play time limit setting
- [ ] Difficulty override for parent

### Polish
- [ ] Accessibility: large tap targets, high contrast mode, font size options
- [ ] Test on minimum spec Android devices (low RAM, small screen)
- [ ] Test on older iPhones (iPhone SE, iPhone 11)
- [ ] Performance profiling — no frame drops during animations
- [ ] App icon (all required sizes)
- [ ] App Store screenshots (6 screens, all device sizes)
- [ ] App preview video (15–30 seconds)
- [ ] Privacy policy page (zero data collected statement)

### Submission
- [ ] Google Play Store submission + review
- [ ] Apple App Store submission + review
- [ ] Set pricing: $2.99–$4.99 one-time purchase
- [ ] Write App Store description (ASO optimized)

### Milestone
> ✅ **Deliverable:** App live on Google Play Store & Apple App Store

---

## Phase 5 — Growth & Expansion (Month 6+)
**Goal:** Build revenue streams and long-term retention

### Post-Launch (Month 6)
- [ ] Monitor App Store reviews daily — respond to feedback
- [ ] Bug fixes from real user reports
- [ ] Track Day-7 and Day-30 retention rates
- [ ] Reach out to parenting blogs for reviews/features

### Content Expansion (Month 7–8)
- [ ] Monster Pack DLC #1 — 5 new monster species ($0.99)
- [ ] New math topic: Word Problems
- [ ] Seasonal event: Halloween monster skins
- [ ] 10 new shop accessories

### Platform Expansion (Month 9–12)
- [ ] School / classroom license tier (bulk pricing)
- [ ] Localization: Spanish
- [ ] Localization: French
- [ ] Localization: Arabic
- [ ] Seasonal event: Christmas skins & holiday mode

### Milestone
> ✅ **Deliverable:** Active DLC revenue + localized for 3 new markets

---

## Success Targets

### 6 Months Post-Launch
| Metric | Target |
|---|---|
| Downloads | 5,000+ |
| App Store Rating | 4.5+ stars |
| Day-7 Retention | 30%+ |
| Day-30 Retention | 15%+ |
| Avg. Session Length | 8–12 minutes |
| Revenue | $10,000–$15,000 |

### Year 2–3
| Metric | Target |
|---|---|
| Total Downloads | 50,000+ |
| School Licenses | 100+ classrooms |
| Monster Packs Sold | 5,000+ |
| Total Revenue | $50,000+ |

---

## Tech Stack

| Layer | Tool |
|---|---|
| Framework | Flutter (Dart) |
| Local database | Hive |
| Animations | Rive or Lottie |
| Audio | audioplayers package |
| State management | Riverpod |
| CI/CD | GitHub Actions + Fastlane |

---

*See [maths-monster-document.md](maths-monster-document.md) for full product document including competitive analysis and market gaps.*
