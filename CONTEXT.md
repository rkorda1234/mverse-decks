# Marketingverse Decks — Session Handoff Context

## Repository & Deployment

- **GitHub:** `rkorda1234/mverse-decks`, branch `claude/amazing-euler-9wxawd`
- **Live URL:** `https://mverse-decks.vercel.app` (auto-deploys on push to above branch)
- **Local path (Claude Code sessions):** `/home/user/mverse-decks`
- **Owner email:** hello@the-marketingverse.com

---

## File Structure

```
mverse-decks/
├── index.html                        ← Landing page (all 6 deck cards)
└── decks/
    ├── deck-agents.html              ← Real Estate Agents deck (dark)
    ├── deck-agents-light.html        ← Real Estate Agents deck (light)
    ├── deck-broker.html              ← Broker Engine deck (dark)
    ├── deck-broker-light.html        ← Broker Engine deck (light)
    ├── deck-smallbiz.html            ← Small Business deck (dark)
    ├── deck-smallbiz-light.html      ← Small Business deck (light)
    └── assets/
        ├── mverse-logo-light.png     ← Logo used in sidebar + index
        ├── screenshots/              ← 22 CRM screenshots (broker deck carousel)
        │   ├── opportunities-pipelines.png
        │   ├── email-marketing.png
        │   ├── ai-agent-templates.png
        │   ├── website-builder.png
        │   ├── email-builder.png
        │   ├── ads-manager.png
        │   ├── automation-workflows.png
        │   ├── automation-workflows-2.png
        │   ├── ai-agents.png
        │   ├── ai-agent-analytics.png
        │   ├── multi-channel-conversations.png
        │   ├── smart-dashboard.png
        │   ├── documents-contracts.png
        │   ├── reputation-management.png
        │   ├── payment-console.png
        │   ├── app-integrations.png
        │   ├── dynamic-forms.png
        │   ├── dashboard.png
        │   ├── competitor-analysis.png
        │   ├── google-my-business.png
        │   ├── course-creation.png
        │   └── chat-widget.png
        └── team/                     ← Team member photos (agents + smallbiz decks)
            ├── ricky.jpg
            ├── mari.jpg
            ├── nati.jpg
            ├── vale.jpg
            ├── leo.jpg
            └── adri.jpg
```

---

## Brand Colors

### Dark Theme
| Token | Value | Usage |
|-------|-------|-------|
| `--or` / `--lime` | `#CFFF5E` | Accent (lime green) |
| `--dark` | `#0A0A0A` | Page background |
| `--mid` | `#121212` | Card/section bg |
| `--surface` | `#1A1A1A` | Elevated surfaces |
| `--text` | `#E8EAF0` | Body text |
| `--muted` | `#6B7280` | Secondary text |
| `--border` | `rgba(255,255,255,0.08)` | Borders |
| `--sidebar` | `262px` | Sidebar width |

### Light Theme
| Token | Value | Usage |
|-------|-------|-------|
| `--or` | `#FF6240` | Accent (orange, replaces lime) |
| `--or2` | `#E8552E` | Darker orange |
| `--cream` | `#FAFAF8` | Page background |
| `--cream2` | `#F2F0EC` | Section bg |
| `--surface` | `#FFFFFF` | Card bg |
| `--text` | `#0A0A0A` | Body text |
| `--muted` | `#555555` | Secondary text |
| `--border` | `rgba(0,0,0,0.1)` | Borders |

---

## Features Built

### All 6 Decks
- **Mobile responsive**: hamburger `#mob-toggle` button (fixed top-left), sidebar slides in with `transform:translateX(-100%)`, dark overlay `#sb-overlay`, JS toggles `.open` class
- **"← All Decks" back-link**: in `.sb-footer` above CTA button, links to `../index.html`
- **Favicon**: `https://assets.cdn.filesafe.space/CFAAUO2gnPooyim4LdoM/media/6a35b094c50697c4118de259.png`
- **Popup booking modal**: `openPopup()` function embeds booking URL in iframe overlay

### Broker Deck (dark + light)
- **CRM Screenshot Carousel** (`#s7`): 22 slides, full-width breakout layout, scrollable thumbstrip (`sc-thumbs`, `sc-thumb`), JS `scStep()`/`scGo()`/`scUpdate()` with `scrollIntoView` on active thumb
- **CRM Tools Grid** (`#s7` subsection): 16 tools displayed in 4-col grid with emoji icons, `.crm-tools-wrap`
- **6-Month Implementation Plan** (`#s7b`): Gantt-style HTML table, 7 workstreams × 6 months, colored `.impl-cell` classes:
  - `.audit` (blue `#3B5BDB`), `.migrate` (orange `#E8602C`), `.build` (purple `#7048E8`)
  - `.train` (amber `#E8A020`), `.live` (green `#2EA84A`), `.coach` (teal `#1AAECC`), `.optim` (pink `#E8205C`)
- **Light version fix**: `.msg.bot .bubble{color:#1a1a1a}` and `.ai-book-row .v{color:#1a1a1a}` (AI chat text visibility)

### Agents + SmallBiz Decks
- Vimeo video reels with thumbnail fetch and modal playback
- Team photos in `assets/team/` with `object-fit:cover;object-position:center top`
- Paid Ads section (`#s6b`)
- Floating lime heart animation on hover

### Index Page
- Pure black background (`#000000`) matching deck sidebar
- Two rows of cards: "Dark Version" and "Light Version"
- Light version cards use orange `#FF6240` accent

---

## Booking / CTA URLs

| Button | URL |
|--------|-----|
| Strategy Call / Demo (broker deck) | `https://api.leadconnectorhq.com/widget/bookings/marketingverse-demo` |
| Growth plan billing | *(set in deck — check deck-broker.html)* |
| Dominance plan billing | *(set in deck — check deck-broker.html)* |

---

## Sections in Broker Deck

| ID | Label |
|----|-------|
| `#s1` | Hero / intro |
| `#s2` | The Problem |
| `#s3` | The Solution |
| `#s4` | How It Works |
| `#s5` | AI Capabilities |
| `#s5b` | AI Chat Demo |
| `#s6` | Pricing / Plans |
| `#s7` | CRM Screenshots + Tools Grid |
| `#s7b` | 6-Month Implementation Plan |
| `#s8` | ROI / Results |
| `#s9` | FAQ |
| `#s10` | Book a Demo CTA |

---

## Pending / Future Work

- **Video assignments for agents deck**: 6 Vimeo URLs were placed randomly in reel cards. The user intended to reassign them to the correct sections — this was never done. The reel cards currently have placeholder Vimeo IDs. Ask the user which video goes where.
- **Videos for broker & smallbiz decks**: No videos have been added to these decks. The carousel in the broker deck replaced what were originally video placeholders.
- **Any content updates**: Pricing numbers, team bios, case study results — all placeholder/example content.

---

## Technical Notes

### How to apply changes across multiple files
Use Python `str.replace()` or a short script — the Edit tool sometimes fails on large files if the target string isn't unique. Always `Read` the file first before `Edit`.

### Carousel full-width breakout pattern
```css
width: min(1400px, calc(100vw - var(--sidebar) - 80px));
margin: 0 calc((100% - min(1400px, calc(100vw - var(--sidebar) - 80px))) / 2);
```

### Mobile responsive block (identical in all 6 decks)
```html
<button id="mob-toggle" aria-label="Open menu"
  onclick="document.getElementById('sidebar').classList.toggle('open');
           document.getElementById('sb-overlay').classList.toggle('open')">&#9776;</button>
<div id="sb-overlay"
  onclick="document.getElementById('sidebar').classList.remove('open');
           document.getElementById('sb-overlay').classList.remove('open')"></div>
```

### Google Drive screenshots (MCP)
Downloaded via `mcp__Google_Drive__download_file_content` — returns base64 JSON.
Decode with Python: `base64.b64decode(data['content'])` then write to `assets/screenshots/`.

---

## Recent Commits (as of handoff)

```
86a16c3  Fix AI chat text colors in light broker deck
467491d  Add 6-Month Implementation Program section to broker deck (dark + light)
a8c0d2e  Add light theme versions of all three decks (white/off-white + orange #FF6240)
731ae44  Set index background to pure black #000 matching sidebar
6205350  Update favicon to new logo image
aedb367  Add mobile responsive layout to all three decks
995bbf3  Add All Decks back-link to sidebar footer on all three decks
b5ddcd4  Expand carousel to all 22 named screenshots, full-width layout, scrollable thumbstrip
b5f2ecf  Add real CRM screenshots to carousel and tools grid in broker deck
```
