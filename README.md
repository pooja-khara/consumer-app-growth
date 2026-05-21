# Consumer App Growth — Frameworks & Teardowns

A collection of growth frameworks, teardowns, and hypotheses built from hands-on work across SaaS, eCommerce, and AI products — with a focus on consumer app acquisition, activation, and subscription retention.

---

## Why This Repo Exists

Most growth content online is generic. This is a working document — things I've actually tested, observed, or built hypotheses around. It will keep growing.

---

## 1. Consumer Subscription Growth — The Activation Problem

The biggest lever in consumer subscription apps is almost never acquisition. It's the gap between **sign-up** and **first meaningful use**.

Most apps lose 60–70% of new users before they experience the core value. The ones that don't share one pattern:

> They reduce the time-to-value to under 5 minutes and make the first output feel personal.

### What "first meaningful use" looks like by category

| App Type | First Meaningful Use |
|---|---|
| Music creation | First generated track that sounds like *you* |
| Language learning | First conversation you understood |
| Fitness | First workout you actually finished |
| Productivity | First task you completed faster than before |

### Activation framework I use

```
Day 0:  Sign-up → Immediate wow moment (under 5 min)
Day 1:  Re-engagement trigger (push/email based on what they did)
Day 3:  Habit loop introduction (make them come back for a reason)
Day 7:  Social proof or progress nudge ("you've created X")
Day 14: Conversion window — trial ending or upgrade prompt
```

The key insight: **Day 3 is more important than Day 0.** Most teams over-invest in onboarding and under-invest in the Day 3 re-engagement.

---

## 2. Creator Economy Growth — Acquisition Patterns

Studied across music, video, writing, and design platforms.

### The 3 acquisition loops that actually scale without paid spend

**Loop 1 — Content virality**
User creates → shares publicly → viewer discovers platform → signs up
*Works when: the output is shareable and the platform watermark/link is non-intrusive*

**Loop 2 — Community pull**
Power users build communities (Discord, Reddit, TikTok) around the tool → community members convert
*Works when: the tool has a learning curve that benefits from peer support*

**Loop 3 — Search/SEO demand capture**
Users search "how to make X" → find tutorial using your tool → sign up to try
*Works when: the use case has high search intent and low existing tutorials*

### Hypothesis on AI music specifically

AI music creation has an unusual dynamic: the **barrier to creation** has collapsed but the **barrier to sharing** (fear of judgment) hasn't. 

Growth unlocks when platforms reduce the sharing friction — not the creation friction.

---

## 3. Retention — What I've Observed Across Consumer Apps

### The retention killers no one talks about

1. **Notification fatigue** — most apps send too many notifications too early before the user has formed a habit. Result: unsubscribe or uninstall.

2. **Progress invisibility** — users don't see how far they've come. A "you've created 12 tracks this month" notification retains better than any discount offer.

3. **Feature overwhelm at re-engagement** — when a churned user returns, showing them new features first is wrong. Returning them to their last action is right.

### The retention metric I watch before LTV

**D7 retention rate** — if less than 25% of users return on Day 7, no amount of monetisation optimisation fixes the business. Fix this first.

---

## 4. Subscription Conversion — What Moves the Needle

Based on observation across B2C SaaS and consumer app funnels:

| Lever | Impact | Effort |
|---|---|---|
| Shorten trial length (14→7 days) | High — creates urgency | Low |
| Add usage-based upgrade prompts | High — contextual, not interruptive | Medium |
| Show "what you'll lose" not "what you'll get" | High — loss aversion | Low |
| Personal check-in during trial | Very high — but doesn't scale | High |
| Social proof at paywall | Medium | Low |
| Discount offer at cancellation | Medium | Low |

---

## 5. Internationalisation — Growth Considerations

Working across US, UK, India, and South Asia markets taught me that growth strategies don't translate directly.

Key differences that change growth strategy by market:

- **Payment methods** — UPI in India, SEPA in Europe. Friction at payment = drop-off.
- **Price sensitivity** — PPP pricing increases conversion significantly in price-sensitive markets.
- **Channel preference** — WhatsApp for nurture in South Asia > email. Push notifications > email in mobile-first markets.
- **Creator culture** — what motivates sharing differs. Status-driven in some markets, utility-driven in others.

---

## Tools I Use for Consumer Growth Analysis

- **Claude / ChatGPT** — hypothesis generation, copy testing, user research synthesis
- **GA4** — funnel analysis, cohort retention
- **Mixpanel / Amplitude concepts** — event-based retention analysis
- **SimilarWeb** — competitor traffic and channel analysis
- **App Store reviews** — qualitative signal mining for activation and churn reasons

---

*This is a living document. Updated as I build, test, and learn.*
