# N'LESS Digital Zone — one-page site

Static site: `index.html`, `css/style.css`, `js/main.js`. No build step — open
`index.html` in a browser or upload the folder to any static host.

Content comes from the main N'LESS site in the parent folder (home, about and
contact pages), laid out in the dark-purple agency design.

## Business details (from the N'LESS brochure)

| What | Value |
|---|---|
| Phone / WhatsApp | +91 75503 96714 (`917550396714` in `wa.me` links and the form's `data-whatsapp`) |
| Email | nlesspro24@gmail.com |
| Instagram | [@nlessdigitalzone](https://www.instagram.com/nlessdigitalzone/) |
| Website | https://nlessdigitalzone.vercel.app (used for the OG image URL) |
| City | Puducherry |

## Packages

| Package | Price | Includes |
|---|---|---|
| Starter | ₹7,999/month | 8 reels, 10 posts, graphic design, basic Meta ads, content creation |
| Business (most popular) | ₹9,999/month | 10 reels, 15 posts, premium graphic design, Meta ads management, content planning, monthly performance report |
| Premium | ₹13,999/month | 12 reels, 20 posts, premium graphic design, advanced Meta ads management, content planning, monthly performance report, promotional campaigns |

Every package includes one shoot a month: on location in Pondicherry, or
client-recorded videos edited by N'LESS for clients outside Pondicherry.

## Our Clients

Logos live in `assets/img/clients/` (cropped from the brochure): Kleoderma
Clinic, A.S. Nilam Agencies, Ray Smile, Pro White Dental Care, ADNA Skin &
Hair Clinic, Holistic Wellness Care Center. Add a new client by dropping a
`.webp` logo there and adding an `<li class="client">` in `index.html`.

## Contact form

No backend. The audit form validates, then opens WhatsApp with the enquiry
pre-filled, so nothing is stored on the website. "Start with <plan>" buttons
pre-fill the plan name in the message box.

## Look & feel

Brand colours are CSS custom properties at the top of `css/style.css`
(`--brand`, `--brand-lift`, `--accent`). Font: Poppins (Google Fonts).
