# Bangkok Garden Sauces — Launch Website

**30+ Years of Authentic Thai Flavor, Now in Every Bottle.**

## Quick Start

```bash
cd "/Users/invinciblelude/bankok garden sauces"
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

## Project Structure

```
bankok garden sauces/
├── index.html          # Main landing page
├── css/
│   └── styles.css      # Brand stylesheet (Thai Gold / Emerald / Charcoal)
├── js/
│   └── main.js         # Scroll animations, nav, form handling, video lazy-load
├── images/             # Place product photos, restaurant images here
└── README.md
```

## Sections

1. **Hero** — Brand headline + CTAs
2. **Our Story** — 30+ year heritage timeline
3. **The Sauce Line** — 10 product cards (4 curry bases + 6 signature sauces)
4. **Thai Heritage** — Cultural history of curries, stir-fries, noodles, salads
5. **Cook Our Classics** — 6 hero dishes paired with their sauce + cooking steps
6. **Watch & Cook** — Embedded YouTube documentaries on Thai food culture
7. **Curated Sets** — 3 sauce bundles for themed cooking nights
8. **Why Bangkok Garden** — Comparison table + market stats
9. **Testimonials** — Customer proof
10. **Where to Buy** — Retail, restaurant, online
11. **Pre-Order** — Email capture with 15% launch discount
12. **Footer** — Links, social, contact

## Customization

- **Images**: Replace placeholder gradients in product cards and culture blocks with real photography
- **Videos**: YouTube embeds are live; add your own "30-Second Thai" series URLs
- **Form**: Currently logs to console; connect to Mailchimp, Supabase, or your email service
- **Colors**: Edit CSS custom properties in `:root` to adjust brand palette

## Tech

- Pure HTML/CSS/JS — no build step, no dependencies
- Google Fonts: Playfair Display, Inter, Noto Serif Thai
- IntersectionObserver for scroll animations
- Responsive down to 320px
- Lazy-loaded YouTube iframes for performance
