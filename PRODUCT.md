# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Prospective Marketingverse clients evaluating whether to buy. Three audiences, one deck each:
- **Real estate agents** (`decks/deck-agents*.html`): solo agents who are invisible online and rely on cold calling.
- **Brokers / brokerage owners** (`decks/deck-broker*.html`): running a fragmented brokerage on many tools with no visibility.
- **Small businesses and personal brands** (`decks/deck-smallbiz*.html`): owners whose brand is quiet and who chase clients.

The Marketingverse team presents the decks live on calls (Zoom or in person), and the same decks are sent afterwards as a link for prospects to read on their own, often on a phone. Both uses matter equally.

## Product Purpose
Sales decks that move a prospect from "where you are now" to "what life looks like with Marketingverse", then get them to **sign up for a plan**. Success means a prospect clicks through to a plan's subscribe/billing link.

## Positioning
Marketingverse is a marketing agency plus an all-in-one CRM platform. Agents and small businesses get a brand that shows up every day and brings inbound clients. Brokers get "Broker Engine": one platform replacing a stack of tools, with AI working 24/7, plus a 6-month implementation program.

## Operating Context
- Static HTML pages, deployed to Vercel (`https://mverse-decks.vercel.app`, also linked from `presentations.the-marketingverse.com`).
- `index.html` lists all decks; each deck has a sidebar of sections and a booking popup.
- Must work presented full-screen on a laptop and read on a phone.

## Capabilities and Constraints
- Each deck exists in a dark version and a light version; changes usually apply to both.
- Primary action: plan sign-up (billing links at `billing.the-marketingverse.com`). The booking link (`api.leadconnectorhq.com/widget/bookings/marketingverse-demo`) is secondary.
- Open item: the 6 Vimeo videos in the Agents deck are not yet in their intended sections; the Broker and Small Business decks have no videos.

## Brand Commitments
- Name: Marketingverse (product name for brokers: Broker Engine).
- Logo: `decks/assets/mverse-logo-light.png`.
- Existing palettes documented in `CONTEXT.md` (dark: lime `#CFFF5E` on near-black; light: orange `#FF6240` on cream).
- Voice: second person, story arc ("You saw the real cost… You find Marketingverse… You became…").

## Evidence on Hand
Locked. Do not change any of these without asking the owner first:
- **Pricing** in every deck (for example the Broker plan at $2,995/mo and the Growth and Dominance plans).
- **Team photos and names**: Ricky, Mari, Nati, Vale, Leo, Adri (`decks/assets/team/`).
- **CRM screenshots**: 22 real screenshots in `decks/assets/screenshots/`.
- **Results and case studies** shown in the decks.

Do not invent testimonials, results, prices or client names.

## Product Principles
1. Every deck ends at a plan sign-up; nothing should distract from that path.
2. It must read well both when presented live and when opened alone on a phone.
3. Speak to one audience per deck, in their words and their problems.
4. Real proof only: actual product screenshots, team, prices and results.
