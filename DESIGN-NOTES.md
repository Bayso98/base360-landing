# Base360 · "The Thread" · design notes

Landing page for the new positioning: one system that unifies every B2C conversation, automates it with AI agents, and turns comments into customers. One self-contained `index.html`, no build step, importable into Figma via html.to.design.

## Phase 0 · extracted identity (verified against base360.ai, 2026-07-05)

Sources: base360.ai homepage HTML, the SiteGround-combined theme CSS (uicore theme variables), logo and icon color sampling with PIL, plus theflex.global for family DNA.

### Final token table

| Token | Value | Where it came from |
|---|---|---|
| `--navy` | `#283443` | `--e-global-color-uicore_primary`, `<meta theme-color>`, logo wordmark (sampled `#283040`) |
| `--navy-deep` | `#1C2531` | derived one step down from navy for hovers and the CTA gradient floor |
| `--blue` | `#5070FE` | `--e-global-color-uicore_secondary`, dominant icon color (sampled `#5070F8`). The Thread color |
| `--blue-deep` | `#1A35AF` | 17 occurrences in their theme CSS, used for hover and emphasis text |
| `--ink` | `#070707` | `--e-global-color-uicore_headline` |
| `--body-ink` | `#101315` | `--e-global-color-uicore_body` |
| `--slate` | `#5C6B7A` | derived navy-tinted gray for secondary text |
| `--ice` | `#F8FCFC` | `--e-global-color-uicore_light`, section surfaces |
| `--blue-tint` | `rgba(80,112,254,.05)` | their `#5070FE0D`, 16 occurrences, tinted surfaces |
| `--grad-icon` | `#4060F8 → #98A8F8` | sampled from base360-icon.png, used only for AI agent avatars |
| Radius | 12px buttons, 16px cards, 20px panels, 500px pills | their `--ui-e-radius: 12px` plus their pill and card radii |
| Shadows | navy-tinted, layered, soft | derived, never pure black |
| Headings | Inter Tight 600 to 650 | their Google Fonts link, sentence case with trailing periods (their H2 pattern) |
| Body | Inter 400 to 500 | same Google Fonts link |
| Platform colors | TikTok `#010101/#25F4EE/#FE2C55`, IG gradient, Messenger `#0084FF`, WhatsApp `#25D366`, SMS `#34C759`, badge red `#FF3B30` | real brand colors, used only inside channel marks and mocks |

The Flex (`#284E4C` green, cream, Helvetica) contributed temperature only: calm, editorial, expensive. No color was borrowed.

### Component patterns kept from their live site

"Book a demo" as the only primary CTA (links to `/book-demo`), badge pill over H1 hero, sentence case headings with trailing periods, a "Without / With Base360" comparison table, card-based feature blocks with product demos inside.

## The concept · The Thread

One continuous `#5070FE` line tells the whole story. It starts as the progress line under the hero loop, draws itself through the six beats of the journey as you scroll, passes through the "Deal won · $49" chip, ends in a period-sized dot above the closing line, and restarts in the final CTA as a small arc sweeping into a fresh comment bubble. Section eyebrows carry a small thread-node dot, so the device echoes across the page without repeating itself. It is the only loud element. Everything else is white, ice, navy, and type.

Anti-generic check: no purple gradient, no acid green on near-black, no cream and terracotta, no 3D blobs, no fake dashboard screenshot, no stock photos. Every visual is a hand-built HTML/CSS/SVG mock with one consistent cast (Mira K. recurs from the hero to the inbox, the pipeline, and the campaign composer).

## Per-section rationale

**Nav.** Sticky, white with blur, border appears only on scroll. Their logo untouched, their four anchors, their button. Under 760px the links move into a disclosure menu (animated burger, Escape to close, closes on link tap) while Book a demo stays visible. The page should read as Base360's own next release from the first pixel.

**Hero.** Ice-to-white gradient, badge pill in their pattern, H1 in Inter Tight at display size. On load the first stage assembles in a short cascade and a thread stub draws itself downward beneath the hero, ending in a node dot that invites the scroll: the Thread exists above the fold. The wow is the loop card: six compact mocks (comment, public reply, DM, CRM lead, AI voice call, email and won) crossfading on a 2.2s cadence over a six-node stepper: labeled thread nodes joined by links that fill as each stage plays. That stepper is the Thread's origin, in miniature, and it is a real control: each node is a labeled button that jumps the loop to its stage. The loop pauses on hover, focus, and whenever it leaves the viewport (an IntersectionObserver plus a position check on every tick), and collapses to one static, still clickable stage under reduced motion.

**Channel strip.** One quiet line and seven pills with real brand marks drawn as inline SVG. It answers the first objection (does it cover my channels) before the problem is even stated.

**The problem.** Copy left, a wall of scattered notification chips right: rotated, overlapping, red-badged, one per channel. The resolve is scroll-linked and reversible: as the wall crosses the middle of the viewport the chips collapse into a single clean inbox row ("All channels · 0 unanswered"), and scatter again if you scroll back. The section demonstrates the product's job instead of illustrating it.

**The journey (centerpiece).** Six beats on a center spine. The Thread is an SVG path built in JS from the real positions of the beat dots, so it survives any viewport, then drawn with stroke-dashoffset tied to scroll progress. Dots light as the line passes, and each beat opens with a display-size blue step number so the reading order is unmissable. Each mock uses the platform's own visual language: TikTok comment card with time-first meta and a like count that ticks from 24 to 25 after the brand reply, an iMessage-adjacent DM thread with a product card, a CRM lead whose intent flips from Warm to High on scroll, an iOS-style outbound call screen (mute, end, speaker) with an animated waveform, an email row whose open and click ticks stagger in. The "Deal won · $49" chip is the climax: deep blue, glowing, popping in on the line itself. The line ends in a period dot above "One comment. One customer. No one lifted a finger." with a Book a demo button at the moment intent peaks. On mobile the thread hugs the left rail and never crosses text.

**The platform.** Four alternating blocks, each with a focused vignette: inbox queue with per-channel badges and timestamps, the Agent Nova builder with toggles and a concrete handoff rule, a three-column pipeline with Mira in Qualified, and a campaign composer with subject, audience, and stats chips. The same cast and numbers as the journey, so features read as proof of the story.

**Why Base360.** Navy section, their comparison pattern with asymmetric treatment: the "Without" column is bare crossed-out lines dissolving into the dark, the "With" column is one raised white card. The layout itself encodes the argument. Book a demo beneath.

**Origin.** Small and typographic by instruction. The Flex story is the credibility, told in two sentences. No invented logos, testimonials, or numbers anywhere on the page.

**FAQs.** Their accordion pattern with full-row buttons, aria-expanded, smooth height, plus icon rotating to a navy close state. Four questions from the brief, verbatim.

**Final CTA.** Navy gradient. The comment bubble ("do you ship to the UK?") slides in beside the button, lifted and slightly rotated so it reads as a floating comment, not a second button. A short thread arc draws itself up into the bubble's tail: the story starting again.

**Footer.** Ice, logo, one line, anchors, social marks, copyright 2026. Quiet exit.

## Motion

IntersectionObserver reveals (opacity and 20px translate, 380ms, staggered via a custom property). Thread drawing on scroll with rAF throttling, rebuilt on resize and after font load. Hero loop on setInterval with hover, focus, and visibility pausing. All motion is transform and opacity only. `prefers-reduced-motion: reduce` shows everything fully drawn and static.

## Conversion and sharing furniture

- Every "Book a demo" link carries UTM parameters (`utm_campaign=the-thread`) with a distinct `utm_content` per placement: nav, hero, journey-payoff, comparison, final-cta. Demo attribution per section works out of the box.
- Open Graph and Twitter card meta are set with the hero headline and sub. `og:image` currently points at the live logo PNG; a purpose-made 1200 by 630 card image hosted on base360.ai would be the upgrade.
- The FAQ section ships as FAQPage JSON-LD for rich results.

## Process log

Two full critique passes were run on full-page screenshots at 1440 and 390 (plus 768), the second as a five-lens parallel review panel (typography, spacing, mock realism, mobile polish, story and conversion). Key fixes that came out of it: a grid auto-placement bug that pushed flipped-beat captions into a phantom second row, a 1fr min-content blowout that overflowed the platform section at 390, the thread crossing caption text on mobile (end dot moved onto the left rail), the call screen mixing incoming and outgoing call furniture, eyebrows reading as links (now thread-node kickers), heading widows (text-wrap balance plus targeted non-breaking spaces), low contrast in the "Without" column, and a missing CTA at the journey's payoff moment. Chanel rule cut: the radial glow behind the hero card, which added nothing the shadow was not already doing.

Panel suggestions rejected on purpose: invented stat strips and testimonials (the brief bans fabricated proof, so the origin section stays typographic), rewriting the badge line and the "Why Base360?" eyebrow (spec copy is verbatim), and uppercase eyebrows (the brief requires sentence case everywhere).

Copy audit: zero em or en dashes in both files, zero banned words, exclamation marks only inside the DM and reply mocks as specified.

## What I would A/B test first

1. Hero headline: "Turn every comment into a customer." vs a pain-first variant like "Your comments are full of customers you never answer." Same sub, same CTAs.
2. CTA copy: "Book a demo" vs "See it on your comments" (a demo personalized to the prospect's own social account is the natural sales motion for this product).
3. Journey length: six beats vs a tightened four (merge public reply into the comment beat, merge email into the won beat). Watch scroll completion and the payoff CTA's click rate.
4. Payoff CTA presence: the Book a demo under "No one lifted a finger." vs none (does a mid-page ask lift total demos or cannibalize the final CTA).
5. Problem section: reversible chaos-to-inbox animation vs a static before and after split (does the motion earn its scroll time on mobile).
6. Badge line: the spec's "The AI operating system for B2C brands" vs a mechanism-shaped line. The current one tested weakest in review for genericity, but it is the approved positioning line.

## Files

- `index.html` · the page, fully self-contained (fonts via Google Fonts link, logo and favicon embedded as base64)
- `assets/` · original and downscaled logo and icon PNGs from base360.ai
