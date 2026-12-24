# HitUrl — Landing Page

Static marketing and landing page for **[HitUrl](https://hiturl.at/)**, a smart link management platform. The page turns messy URLs into short, trackable smart links, and showcases HitUrl's core products: link shortening, bio pages, dynamic QR codes, and link analytics.

The entire site lives in a single self-contained file, [`index.html`](./index.html), with no build step, no dependencies, and no JavaScript framework.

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
