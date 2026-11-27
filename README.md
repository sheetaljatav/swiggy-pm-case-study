# Improving Swiggy: A Product Case Study

**Author:** Sheetal Jatav · Product Management portfolio project

> **Task:** Identify customer problems on Swiggy and propose three new features. Explain why they matter and how to measure their success.

## Contents

- [Overview](#overview)
- [User research and personas](#user-research-and-personas)
- [Customer problems](#customer-problems)
- [Feature 1: "Decide for Me"](#feature-1-decide-for-me-3-picks-in-3-taps)
- [Feature 2: Group Order with Split Pay](#feature-2-group-order-with-split-pay)
- [Feature 3: Honest ETA and On-Time Promise](#feature-3-honest-eta-and-on-time-promise)
- [Prioritization (RICE)](#prioritization-rice)
- [Risks and rollout plan](#risks-and-rollout-plan)

## Overview

This case study proposes three features for Swiggy Food that target the biggest leaks in the order journey: choosing what to eat, ordering for a group, and trusting the delivery time. Together they aim to lift order frequency and cut post-order complaints.

**Goal:** increase orders per monthly active user (MAU) without raising discounts.

**Approach:**

1. Map the customer journey: discover, decide, order, wait, receive, resolve.
2. Gather pain points from app-store reviews, social media and short user interviews.
3. Prioritize problems by frequency and business impact.
4. Design one feature per top problem, with success metrics and guardrails.
5. Rank features with RICE and plan a phased rollout.

*Note: figures marked "assumed" are working estimates for this exercise, not Swiggy data.*

## User research and personas

Three personas cover most urban food-delivery orders. Research inputs: recent Play Store and App Store reviews (1-3 stars), Twitter/X and Reddit complaints, and short interviews with people who order weekly.

| Persona | Who | Orders | Main goal | Main frustration |
| --- | --- | --- | --- | --- |
| Busy professional (Priya, 28) | Works in Bengaluru, lives alone or with flatmates | 4-6 a week, mostly dinner | Get good food fast with little effort | Spends 10+ minutes scrolling and still can't decide |
| Group organiser (Rahul, 32) | Orders for team lunches, house parties, family | 1-2 group orders a week | Everyone gets what they want, cost is split fairly | Collecting choices on WhatsApp and settling payments |
| Student on a budget (Ananya, 21) | Hostel or PG, price-sensitive | 2-3 a week, late night | Value for money, reliable delivery | ETA keeps slipping; no clear reason or compensation |

**Interview questions:**

1. Walk me through the last time you ordered on Swiggy. What happened?
2. When did you last close the app without ordering? Why?
3. Tell me about the last time an order went wrong. What did you do?
4. How do you order when it's for more than one person?

## Customer problems

Three problems stand out because they are frequent, hurt revenue directly, and are not solved well by Swiggy or its competitors today.

| # | Problem | Journey stage | Evidence | Business impact |
| --- | --- | --- | --- | --- |
| 1 | **Decision fatigue:** too many options, users scroll and leave without ordering | Discover / decide | Common review theme: "takes forever to choose"; assumed 30-40% of app sessions end without an order | Lost orders from users who already intended to buy |
| 2 | **Group ordering is painful:** choices collected over WhatsApp, one person pays, splitting is manual | Order | Interviewees describe 15-20 minute coordination; payment chasing is a recurring complaint | Group orders have high basket value but low frequency; friction pushes users to call restaurants or use other apps |
| 3 | **Unreliable ETA and poor delay communication:** ETA jumps from 25 to 45 minutes with no reason | Wait / receive | Most frequent 1-star theme in reviews; frequent support tickets about "where is my order" | Support cost per order, refunds, and churn after a bad experience |

**Problems noted but not prioritized:** high platform and delivery fees (pricing decision, not a product gap), food quality issues (restaurant-side), and refund delays (operations).

## Feature 1: "Decide for Me" (3 picks in 3 taps)

**Problem:** Users open the app hungry but leave after long scrolling because there are too many choices.

**Solution:** A button on the home screen that asks three quick questions and returns three ready-to-order meals.

1. Mood: "Something light", "Comfort food", "Healthy", "Surprise me".
2. Budget: under ₹200, ₹200-400, ₹400+.
3. Time: "Need it in 30 min" or "Can wait".

The app shows three full meals (dish + restaurant + price + ETA), using order history, ratings, time of day and live restaurant load. Each card has a one-tap "Order" button with saved address and payment.

**Why it matters:**

- Turns browsing sessions into orders without extra discounts.
- Helps Priya (busy professional) most; she wants to save time, not compare 50 menus.
- Promotes reliable, fast restaurants, which also helps the ETA problem.

**Success metrics:**

| Type | Metric | Target (assumed) |
| --- | --- | --- |
| North star | Session-to-order conversion for users who tap "Decide for Me" | +10% vs control |
| Adoption | % of weekly active users who use it at least once | 15% within 3 months |
| Engagement | % of Decide for Me sessions that end in an order | 35% |
| Efficiency | Median time from app open to order placed | -30% (e.g. 8 to 5.5 min) |
| Guardrail | Average order value and order rating | No drop |

## Feature 2: Group Order with Split Pay

**Problem:** Ordering for a group means collecting choices on WhatsApp, one person paying, and chasing others for money afterwards.

**Solution:** A shared cart that anyone can join with a link.

1. The host picks a restaurant and taps "Start group order", then shares a link on WhatsApp.
2. Friends open the link (app or web, no login needed to browse) and add their own items, each tagged with their name.
3. The host sets a cut-off time; the cart locks automatically.
4. Payment options: host pays all, or "split by item" where each person pays their share by UPI request before the order is placed. Delivery and platform fees are split equally.

**Why it matters:**

- Group orders have 2-4x the basket value of solo orders (assumed), so even small growth matters for revenue.
- Each shared link brings non-users into the app, a free acquisition channel.
- Solves Rahul's real job: "keep everyone happy and don't make me the bank."

**Success metrics:**

| Type | Metric | Target (assumed) |
| --- | --- | --- |
| North star | Group orders per week | +25% in 6 months |
| Adoption | % of orders with 3+ people that use the feature | 30% |
| Growth | New users acquired via shared links | 5% of new sign-ups |
| Efficiency | Time from cart creation to order placed | Under 10 minutes |
| Guardrail | Cart abandonment rate for group carts; payment failure rate | Abandonment under 40%; no rise in failures |

## Feature 3: Honest ETA and On-Time Promise

**Problem:** The ETA shown at checkout often slips by 10-20 minutes with no explanation, so users lose trust and contact support.

**Solution:** Three changes that work together.

1. **ETA range, not a single number:** show "30-38 min" based on live kitchen load, rider availability, weather and distance. A range set honestly is missed less often than a point estimate.
2. **Proactive delay reasons:** if the order is running late, push a short update before the user asks, e.g. "Restaurant is busy, food is 8 min behind. New ETA 42 min."
3. **Automatic credit:** if delivery is more than 10 minutes past the top of the range, Swiggy credits ₹25-50 to the wallet automatically. No support chat needed.

**Why it matters:**

- "Where is my order" is a top support contact; proactive updates reduce ticket volume and cost.
- One bad, unexplained delay is a common reason users switch to a competitor. Automatic credit turns a bad moment into a recovered one.
- Fixes Ananya's problem: she doesn't need a faster delivery, she needs an accurate one.

**Success metrics:**

| Type | Metric | Target (assumed) |
| --- | --- | --- |
| North star | % of orders delivered within the shown ETA range | 90%+ |
| Support | "Where is my order" tickets per 1,000 orders | -30% |
| Retention | 30-day reorder rate after a delayed order | +10% vs control |
| Satisfaction | Delivery rating for delayed orders | +0.3 stars |
| Guardrail | Credit cost per order; conversion at checkout (wider ranges may scare users) | Credit cost under a set budget; no conversion drop |

## Prioritization (RICE)

Build Honest ETA first: it reaches the most users and fixes a trust problem that also weakens the other two features. All inputs are assumed estimates.

| Rank | Feature | Reach (users per quarter) | Impact (0.25-3) | Confidence | Effort (person-months) | RICE score |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Honest ETA and On-Time Promise | 10M | 2 | 80% | 8 | 2.0M |
| 2 | Decide for Me | 8M | 1 | 70% | 4 | 1.4M |
| 3 | Group Order with Split Pay | 2M | 2 | 60% | 6 | 0.4M |

RICE score = Reach x Impact x Confidence / Effort. Group Order scores lowest on reach, but it is worth a small test because of its high basket value and its role in bringing in new users.

## Risks and rollout plan

**Risks and mitigations:**

| Feature | Risk | Mitigation |
| --- | --- | --- |
| Honest ETA | Wider ranges lower checkout conversion | A/B test range width; keep ranges under 10 minutes |
| Honest ETA | Auto-credit cost grows too fast | Cap credits per user per month; fund part of it from restaurants that cause delays |
| Decide for Me | Picks feel random or repetitive | Use order history; add "Show me 3 more"; learn from skips |
| Group Order | Friends don't pay their share, order stalls | Host can cover unpaid shares; reminders before cut-off |

**Rollout plan:**

1. **Month 1-2:** Honest ETA ranges and delay notifications in 2 cities, A/B test against current ETA. Auto-credit for 10% of users.
2. **Month 3:** Decide for Me as a home-screen test for 10% of users in the same cities.
3. **Month 4:** Group Order beta for office areas, where group lunches are common.
4. **Month 5-6:** Scale whatever hits its north-star target; fix or kill what doesn't.

---

*This is an independent portfolio project and is not affiliated with Swiggy.*
