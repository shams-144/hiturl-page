# HitUrl — Landing Page

Static marketing and landing page for **[HitUrl](https://hiturl.at/)**, a smart link management platform. The page turns messy URLs into short, trackable smart links, and showcases HitUrl's core products: link shortening, bio pages, dynamic QR codes, and link analytics.

The entire site lives in a single self-contained file, [`index.html`](./index.html), with no build step, no dependencies, and no JavaScript framework.

---

## Who HitUrl Is For

HitUrl is a freemium platform: anyone can start free (no credit card required) and upgrade to Pro or Enterprise as their needs grow. The landing page speaks to three main audiences:

### Agencies & marketing teams

- **One workspace for every client's marketing URLs** — create, organize, and brand short links per client with custom branded domains, so every campaign, ad, and printed asset uses a consistent, recognizable link instead of a long UTM-stuffed URL.
- **Analytics that prove ROI** — clicks, growth, countries reached, and per-link performance are tracked in one dashboard (the page mockup shows a typical campaign view). Exportable reports help agencies show clients what is working.
- **Team collaboration** — share link access across team members so account managers, designers, and media buyers work from the same library.
- **Dynamic QR codes for print and digital** — a single QR code can be placed on packaging, flyers, posters, menus, or digital ads and its destination URL can be changed later without reprinting, while every scan is tracked.
- **Pixel integration (Facebook, Google, LinkedIn, GTM, GA4, and more)** — fire conversion pixels from short links and QR codes so ad platforms can attribute traffic, retarget visitors, and optimize campaigns. The blog card on the LinkedIn Insight Pixel explains how that tag tracks conversions.
- **Geo, device, and language targeting** — route visitors by location, device type, or language to the right landing page or app deep link, so a single campaign link serves multiple markets.
- **Enterprise-ready** — white-label, unlimited team members, SSO, full Developer API access, SLA, and a dedicated account manager.

### Small businesses

- **Look bigger with a free branded presence** — a free plan with up to 50 short links, a bio page, and standard QR codes lets a small shop or local business share a professional link on social profiles, receipts, or signage from day one.
- **Measure what marketing actually does** — basic click analytics show which channels (social, email, print, Google Business) drive visits, without needing a dedicated analyst.
- **Printed and digital QR codes that stay valid** — link a QR code to a menu, booking page, or offer and update the destination whenever it changes; no reprinting costs.
- **Pro when you're ready** — unlimited links, custom branded domain, dynamic QR codes with tracking, advanced analytics, geo/device targeting, pixel integrations, and 5 bio pages for $12/month.

### Influencers & creators

- **Bio pages for "link in bio"** — a mobile-optimized page consolidates every link a creator shares (shop, socials, affiliate links, latest video) and is the focus of the TikTok link-in-bio help article on the page.
- **Branded short links build recognition** — custom domains turn long affiliate or campaign URLs into trustworthy links followers are more likely to click, and clicks are trackable in real time.
- **QR codes for offline growth** — creators can add dynamic, customizable QR codes (including logo-branded codes, covered in the help article) to merch, event booths, or video end cards.
- **Freemium path** — start free with one bio page and standard QR codes; upgrade to Pro for unlimited links, 5 bio pages, advanced analytics, tracking QR codes, and targeting as the audience grows.

### Capability summary

| Capability | What it does | Where it helps |
| --- | --- | --- |
| Link shortener | Turns long URLs into short, memorable links | Email, SMS, ads, social posts, print |
| Custom branded domains | Uses your own domain for short links and bio pages | Agencies (per client), small business branding, creators |
| Dynamic QR codes | Customizable, logo-brandable QR codes whose destination can be changed anytime | Printed menus, packaging, flyers, posters, events, digital ads |
| Click analytics & reports | Tracks clicks, growth, countries, and per-link performance | Reporting ROI, choosing channels |
| Geo & device targeting | Routes visitors by location or device type | Local offers, multi-market campaigns, app deep linking |
| Language targeting | Sends visitors to the right language/landing page | Multilingual campaigns and regional audiences |
| Pixel integrations | Connects Facebook, Google, LinkedIn, GTM, GA4, and other tracking pixels | Conversion attribution, retargeting, ad optimization |
| Bio pages | Mobile landing page collecting multiple links | Instagram, TikTok, and creator profiles |
| Deep linking | Opens links directly in mobile apps | Commerce and app-growth campaigns |
| CTA overlays | Adds call-to-action banners over linked pages | Boosting conversions on any destination |
| Team collaboration | Shared link access for team members | Agencies and growing marketing teams |
| Developer API | Integrates HitUrl into existing workflows | Automation, custom dashboards, Enterprise |

*Some capabilities are part of paid plans — see the Pricing section on the landing page or https://hiturl.at/ for the current plan breakdown.*

---

## Live Site

- **HitUrl product:** https://hiturl.at/
- **Landing page repo:** https://github.com/shams-144/hiturl-page

---

## Page Sections

The landing page is a one-page layout with smooth-scroll navigation:

| Section | ID | What it covers |
| --- | --- | --- |
| Navigation | `#navbar` | Logo, Solutions, Pricing, Blog, Resources, Login / Get Started CTAs, mobile hamburger menu |
| Hero | `#hero` | Headline, free signup CTA, animated long-URL → short-URL demo, animated stat counters |
| Solutions | `#products` | Link Shortener, Bio Pages, QR Codes |
| Features | `#features` | Custom branded domains, advanced analytics, geo & device targeting, team collaboration, deep linking, CTA overlays, pixel integration, developer API — plus an animated analytics dashboard mockup |
| Integrations | `#integrations` | Slack, Zapier, GTM, Facebook, WordPress, GA4, LinkedIn, Pinterest |
| Pricing | `#pricing` | Free ($0), Pro ($12/mo), and Enterprise (Custom) tiers |
| Blog / Help | `#blog` | Three cards linking to HitUrl help articles (LinkedIn Insight Pixel, branded QR codes with logo, TikTok link in bio) |
| CTA banner | — | Final signup prompt |
| Footer | — | Brand blurb, social icons, Solutions / Resources / Legal link columns, copyright |

### Primary calls to action

All conversion links point to the live HitUrl app:

- Sign up: https://hiturl.at/register
- Log in: https://hiturl.at/login
- Contact sales: https://hiturl.at/contact
- Privacy: https://hiturl.at/privacy
- Terms: https://hiturl.at/terms

---

## Design & Implementation

- **Single file:** all HTML, CSS, and vanilla JavaScript are inline in `index.html` (~1,400 lines).
- **Typography:** `Outfit` (display) and `Plus Jakarta Sans` (body), loaded from Google Fonts.
- **Brand palette:** CSS custom properties in `:root` — primary blue `#1a56db`, deep navy `#0a1628`, indigo `#4338ca`, plus gold/green accents.
- **Logo:** loaded remotely from `https://hiturl.at/content/logo-white-trans.png`.
- **Animations (vanilla JS, no libraries):**
  - Sticky navbar state on scroll
  - Accessible mobile hamburger menu
  - Scroll-reveal via `IntersectionObserver` (`.reveal` → `.visible`)
  - Animated hero stat counters (customers, links powered, clicks served)
  - Smooth scrolling for in-page anchor links
- **CSS effects:** animated grid overlay, floating gradient orbs, gradient shimmer headline, glassmorphism cards, animated dashboard bar chart.
- **Responsive:** fluid `clamp()` typography, adaptive grids, and a dedicated mobile menu.

---

## Project Structure

```
hiturl-page/
├── index.html      # Entire landing page (markup + styles + scripts)
├── README.md       # This file
└── .gitattributes  # Line-ending normalization
```

---

## Running Locally

No installation or build is required.

**Option 1 — open directly:** double-click `index.html` in a browser.

**Option 2 — local server (recommended):**

```bash
# Python 3
python -m http.server 8000

# or with PHP / XAMPP
php -S localhost:8000

# or Node
npx serve .
```

Then visit http://localhost:8000.

Because it's a static page, it can also be placed in an XAMPP `htdocs` folder and served through Apache.

---

## Deployment

The repository is intended for **GitHub Pages** (per project history). Any static host works equally well — Netlify, Cloudflare Pages, Vercel, S3, or standard shared hosting.

To publish with GitHub Pages, push to `main` and enable Pages for the repository root in **Settings → Pages**. No workflow or build configuration is needed.

---

## Customization Guide

| What to change | Where in `index.html` |
| --- | --- |
| Colors, fonts, radii, shadows, transitions | `:root` CSS variables (near the top of `<style>`) |
| SEO title and meta description | `<title>` and `<meta name="description">` in `<head>` |
| Headline, subheadline, trust points | `.hero` section |
| Animated stat values | `animateCounter(...)` calls near the bottom `<script>` (currently `1311`, `1811`, `193659`) |
| Pricing tiers and feature lists | `#pricing` section |
| Blog cards | `#blog` section (each card links to a HitUrl help article) |
| CTA URLs | Search for `https://hiturl.at/register`, `/login`, `/contact` |
| Logo image | Two `<img src="https://hiturl.at/content/logo-white-trans.png">` tags (nav and footer) |
| Footer social links | `.footer-social` links |

---

## Content Maintenance Notes

A few items in the current page are placeholders or may drift from the live product:

- **Resources** in the navbar and mobile menu uses `href="#"` — point it to a real page or section when available.
- **Footer social icons** (`Facebook`, `Instagram`, `LinkedIn`) currently use `href="#"`; the Instagram button also renders the text "in".
- **Product "Learn more" links** and several footer links point to the hiturl.at homepage rather than dedicated product/help pages.
- **Stats** (`1,311+` customers, `1,811+` links, `193,659+` clicks in the hero counters and CTA text) are hardcoded marketing figures — update as needed.
- **Pricing** shown on the page (Free / Pro $12 / Enterprise Custom) is hardcoded; keep it in sync with https://hiturl.at/pricing or the app's actual plans.
- **Footer copyright** reads `© 2024 HitUrl` — update the year if desired.
- Logo images are hot-linked from hiturl.at; if that path ever changes, the page will show broken images.

---

## License

No license file is included in this repository. Contact the repository owner before reusing the page or its content.
