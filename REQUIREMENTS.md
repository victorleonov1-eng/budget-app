# Nestly — Landing Page Requirements

## 1. Product Overview
- **Product:** Nestly
- **Tagline:** Skip the meeting. Keep the momentum.
- **Category:** Async standup tool
- **Target audience:** Remote team managers leading teams of 10–50 people

## 2. Problem Statement
Daily standups waste roughly 30 minutes a day per person — time spent watching people read status updates out loud instead of doing the work.

## 3. Core Features
1. **3-question check-ins** — short, structured async prompts replacing live standup
2. **Auto summaries** — team responses rolled up automatically, no manual collation
3. **Slack delivery** — check-ins and summaries delivered where the team already works
4. **Team health score** — composite 0–100 score, averaged across six normalized inputs: on-time delivery %, revenue per employee, cycle time, cost per unit, eNPS, and turnover %
   - *Inconsistency to flag: these inputs require revenue, turnover, and CRM/PMS data the rest of this brief never describes Nestly as collecting (its only stated data source is 3-question Slack check-ins). Whoever writes the feature copy will need to either bridge that gap or simplify the on-page explanation.*

## 4. Pricing
| Tier | Price | Limit |
|---|---|---|
| Free | $0 | Up to 5 seats |
| Paid | $12/seat/month | 6+ seats |

## 5. Brand
| Token | Value | Use |
|---|---|---|
| Deep Crimson (primary) | `#960404` | Headlines, primary CTAs, key accents |
| Dark Crimson (primary dark) | `#320101` | Dark backgrounds, footer |
| Bright Red (primary light) | `#F80707` | Hover/active states — use sparingly |
| Teal (complementary) | `#039594` | Secondary accent, links, icons |
| Dark Teal (complementary dark) | `#013131` | Alternate dark section background |
| Off-white | `#FAF9F7` | Page background, light surfaces — not part of the official Hotel Consult kit, kept as a neutral since none was specified |

**Tone:** Confident, warm, irreverent. Copy should sound like a sharp coworker, not a SaaS brochure — short sentences, light humor, no corporate hedging.

## 6. Page Structure (in order)
1. **Hero** — product name, tagline, primary CTA, supporting subhead
2. **Problem** — the 30-minutes-wasted framing, made visceral rather than abstract
3. **How it works** — the async loop (check-in → auto-summary → Slack delivery), 3 steps max
4. **Features** — the 4 core features above, scannable not paragraph-heavy
5. **Pricing** — free vs. paid tiers, clear seat-based math
6. **Social proof** — 3 fictional customer quotes (finalized, matches index.html):
   - "We tracked it for a full sprint before I believed it: 2.5 hours of deep work back per person, per week, the moment we dropped our 9am sync. Our 14-person eng team hasn't missed a standup since — because there isn't one anymore." — Sarah Chen, Head of Ops at Orbit Design
   - "I used to sit through the 9:00 AM 'uh, what did I do yesterday' circus with eleven people staring at a Zoom grid. Now the Nestly summary hits Slack at 8:47 and I read it with my coffee. We haven't booked a live standup in four months." — Marcus Thorne, Founder of Syntax Engineering
   - "Context-switching just to type 'no blockers' was showing up in our own cycle-time chart — I could point to the dip. Since we switched to Nestly, PRs ship about a day faster and nobody's calendar has a 9am hole in it." — Elena Rodriguez, Engineering Lead at Bloom
7. **CTA** — closing conversion section, destination: signup (free tier)

## 7. Technical Requirements
- **Deliverable:** single self-contained HTML file (inline CSS and JS — no build step, no external framework dependency)
- **Responsive:** not explicitly requested; assumed required since this is a public landing page
- **Typography:** Aileron, all weights, per Hotel Consult brand guidelines
- **Analytics/tracking:** basic only — Google Analytics + Google Tag Manager, for now

## 8. Open Questions (flagged, not yet resolved)
None currently.
