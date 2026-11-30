# Forged Legends — info site

Public business site for **Forged Legends**, a brand of **Lu Core LLC** (Michigan LLC).
Product: personalized metal engraved collectible cards, playing-card size (~2.5 × 3.5 in).
Each person receives **2 randomly selected cards**; designs come in different rarities and can't be chosen.
Delivery 2–3 weeks. All sales final (no refunds). Contact: lucorellc1@gmail.com

Payments happen on the separate checkout site, the `lucorellc1/lus-checkout` repo. This site has no payment code.

## Files
Static HTML/CSS, no build step. Deploys on Vercel as-is.
- `index.html`: home (hero, how it works, card details, link to The Collection, pricing, FAQ, footer)
- `collection.html`: The Collection page, card designs grouped by rarity
- `policies.html`: shipping, refunds, terms of sale, privacy
- `site.css`: all styles
- `fonts/`: self-hosted **New Rocker** (headings) and **Manrope** (body)
- `logo.svg` / `logo.png`: gold medallion with anvil, crystal shard and FL hallmark (also the favicon)
- `images/`: card design images for The Collection (and real card photos later)

## Rules for content
Everything on this site must describe the real business accurately. It's reviewed by payment processors
(Stripe, Coinbase). Don't add invented testimonials, reviews, company history, stock photos of products
that aren't the owner's, or addresses the business doesn't use.

## Prices (must match the checkout site's `lib/tiers.js`)
Solo $120 · Group of 2–3 $95 · 4–6 $90 · 7–9 $85 · 10–19 $80 · 20+ $75 (per person).

## Open to-dos
- **Card photos:** The Collection currently shows 16 card designs cropped from AI-generated images (Nov 2026),
  not photos of produced cards. Replace or add real photos when the owner has them: put files in `images/`
  and list them in `const CARDS = [` in `collection.html` with a rarity id.
- **Checkout link:** replace `https://YOUR-CHECKOUT-SITE.vercel.app` in `CHECKOUT_URL` in `index.html`, `collection.html` and `policies.html`.
- Suggested to the owner, not yet decided: replacements for cards damaged or lost in shipping; publishing rarity odds.
- Possible custom domain: `forgedlegends.com` (and `shop.forgedlegends.com` for checkout); then switch contact email to the domain.
