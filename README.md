# IEEE ICBT Student Branch — Contact Page

A single-page, static **contact / link-in-bio** page for the IEEE ICBT Student Branch, published with GitHub Pages.

**Live page:** <https://ridma-kithara.github.io/IEEE-ICBT-ContactInfo/>

The page is a dark glassmorphism card with animated blue/purple glow orbs, a subtle grid backdrop and pill-shaped link buttons. It uses no JavaScript and no build step.

---

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page: inline CSS, inline SVG-free background effects, contact links |
| `ieee-day-logo.webp` | IEEE Day logo (509 × 512 WebP), displayed at 120 × 121 px |
| `.gitignore` | Ignores `.DS_Store` |
| `README.md` | This file |

---

## What's on the page

- IEEE ICBT Student Branch chip, "CONTACT" heading and a short invitation to reach out for collaborations, events, technical activities or general inquiries
- Three working contact links (all open in a new tab with `rel="noopener noreferrer"`):

| Link | URL | Last checked |
|---|---|---|
| LinkedIn | <https://www.linkedin.com/company/ieee-icbt/> | 2026-12-24 — OK (IEEE ICBT company page, "IEEE Student Branch at ICBT Campus") |
| WhatsApp | <https://whatsapp.com/channel/0029VbDrXj0L2AU6kvoeLl0m> | 2026-12-24 — HTTP 200 (channel page; public content not verified) |
| Facebook | <https://web.facebook.com/ieee.icbt> | 2026-12-24 — HTTP 200 |

### Links removed during maintenance (2026-12-24)

- **Instagram button** — it pointed to a placeholder anchor (`href="#REPLACE_WITH_INSTAGRAM_URL"`) and no official IEEE ICBT Instagram URL could be confirmed, so the dead placeholder button was removed rather than guessing an account.
- **"Back to home" link** — it pointed to `https://ieee.y4z.dev`, which returned **HTTP 530** (origin/Cloudflare error) when checked on 2026-12-24. It was removed because a public contact page should not ship a dead link.

To add either back, edit `index.html` and insert a real, verified URL inside `.contact-links`:

```html
<a href="https://www.instagram.com/<official-account>/" target="_blank" rel="noopener noreferrer"><span>Instagram</span></a>
```

---

## Run locally

No dependencies or build tools are needed — open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000/
```

## Deployment

GitHub Pages is enabled for this repository and serves `index.html` from the repository root on the `main` branch. Pushing to `main` updates the live page within a minute or two.

To confirm the deployment after a change:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://ridma-kithara.github.io/IEEE-ICBT-ContactInfo/
# 200
```

---

## Design notes

- **Layout:** full-height flex container; card `max-width: 600px`; stacks vertically on mobile (`padding` and heading sizes reduce under 768px, chip under 480px).
- **Accessibility:** decorative backdrop elements are `aria-hidden="true"`; links have visible `:focus-visible` outlines; the page honours `prefers-reduced-motion: reduce` by disabling animations and keeping the card visible; the logo has `alt`, `width` and `height` attributes.
- **Fonts:** Inter loaded from Google Fonts; if it fails to load the page falls back to the system sans-serif font.
- **Browser support:** relies on CSS `backdrop-filter` and animated gradients. In browsers without `backdrop-filter`, the card still renders with its solid dark gradient background. Content is readable with CSS disabled.
- **No tracking/analytics/cookies** are included in the page.

## Testing

This is a static page with no automated test suite. Manual checks performed 2026-12-24:

- [x] GitHub Pages URL returns HTTP 200
- [x] No placeholder `href` values or commented-out dead links remain (checked after edit)
- [x] External links checked with `curl` (results in the table above)
- [x] HTML structure reviewed manually (single `<h1>`, `<main>` landmark, UTF-8 meta)
- [ ] Pixel rendering on desktop/mobile browsers — not visually re-verified in this maintenance pass

## Known limitations

- Contact links depend on third-party platforms; availability and page content are outside this repository's control.
- There is no contact form, email address, phone number or structured data (JSON-LD) on the page.
- `ieee-day-logo.webp` is the IEEE Day logo; confirm brand usage rules with the branch before broader distribution.
- The page is not a `<h1>`-first outline (`h3` chip appears before `h1`); this is intentional for the visual design but can be adjusted if strict heading order matters for accessibility.

## Future improvements

- Add the official Instagram profile and a working back/home link once verified URLs exist
- Add Open Graph/Twitter Card metadata (title, description, image) for nicer link previews
- Add a simple contact form or `mailto:` / official email if the branch wants direct inquiries
- Add a lightweight link checker in CI

---

## Credits and license

Built for the **IEEE ICBT Student Branch**. Contributor history is recorded in Git.

No open-source license is granted at this time; the page content and logo are shared for the IEEE ICBT Student Branch's official use and portfolio review only. Please contact the repository owner before reusing any part of it.
