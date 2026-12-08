# AJ Hair Studio Salon — 3D Scroll Demo (NOT published)

A premium 3D scroll website for **AJ Hair Studio Salon, Koramangala, Bengaluru**.
Open `index.html` directly in a browser (double-click). No server, no publish,
no GitHub/Netlify — screenshot approval comes first. The parent publishes after
inspecting the screenshots.

## Why this one matters

The client replied on WhatsApp and said his website is already being made by
someone else ("Mera website par kaam chal Raha hai"). This demo has to be good
enough to win him over on design alone — a previous client (Rishis) rejected a
demo for design, so this build was checked at 7 desktop + 4 phone scroll
positions and fixed twice before delivery.

## What it is

- **3D salon interior (Three.js r149, bundled locally)** — dark walnut floor,
  charcoal + gold wainscot, reception counter, styling chairs, gold-frame
  mirrors, hair wash station, product shelves, plants, pendant lamps, rug,
  big back-wall "AJ HAIR STUDIO — HAIR • STYLE • GROOMING" sign.
- **Scroll-driven camera (GSAP ScrollTrigger)** — the camera walks through the
  studio as you scroll: entrance → style station → haircut station → wash
  station → styling → finale.
- **Two live studio scenes (the centrepieces):**
  1. A stylist (teal top, black apron) **straightening a client's hair** with a
     flat iron that glides down a hair lock — arms animate in a slow styling
     motion.
  2. A stylist (cream top, black apron) **cutting a client's hair** — caped
     client facing the big gold mirror, scissors animating open/close,
     cut-hair clippings on the floor.
- **Sections:** hero (name big, real address + phone) → services with demo
  prices → haircut scene → gallery (4 AI photos, bundled locally) → why
  choose us → straightening scene → 3 packages → booking (demo-only form) →
  FAQ → big footer.
- Charcoal-black + gold + warm cream palette, teal accents. Long, rich page.
- No word "pay" anywhere (grep-verified). No fake testimonials/reviews/
  ratings. Only the salon's real phone (+91 88977 72872) and real address.

## Real business details used (only these)

- Name: AJ Hair Studio Salon
- Address: First floor, 5th A Main Rd, near Wipro Park signal, opposite Iconic
  Fitness Gym, Koramangala, Bengaluru
- Phone: +91 88977 72872 (tel:+918897772872, wa.me/918897772872)
- Services (from its real listing): Advance Hair Cut, Hair Trim - Layer, Hair
  Straightening, Makeup Services, Body Art Services
- Demo prices (all marked DEMO PRICE): Advance Hair Cut ₹299, Hair Trim ₹199,
  Hair Straightening ₹1,499, Makeup ₹999, Body Art ₹499, Hair Spa ₹799,
  Bridal Makeup ₹4,999. Packages: Fresh Look ₹499, Smooth & Shine ₹1,999,
  Bridal Glow ₹5,499 (all DEMO PRICE).
- No opening hours were in the listing — the page says "Call for timings and
  appointments" instead of inventing hours.

## Files

- `index.html` — single page (inline CSS/JS), ~52 KB
- `assets/vendor/` — three.min.js (r149 UMD), gsap.min.js, ScrollTrigger.min.js
- `assets/images/` — 4 AI-generated photos (webp, bundled locally):
  gallery-interior, gallery-haircut, gallery-straightening, gallery-bridal
- `shot-desktop.jpg` — hero (desktop)
- `shot-phone.jpg` — hero (phone)
- `desk-*.jpg` / `phone-*.jpg` — full scroll-position evidence shots

## Verification

Rendered with headless Chrome via CDP (SwiftShader software WebGL) and
visually inspected. Final pass: **zero console errors**, no horizontal
overflow (desktop 1425 vs 1440 incl. scrollbar; phone 485 vs 500), all 7
services + 3 packages readable, DEMO PRICE tags legible on light panels
(fixed once — they were washed out), camera pulled back at the style/cut/
wash stations (fixed once — it was too close to the stylists' backs), gallery
images render, booking inputs readable, phone layout clean (single-column).

## Honest limits

- Characters are stylised low-poly primitives (Three.js capsules/spheres/
  boxes), not realistic humans; faces are simple (eyes only).
- The mirror is a painted canvas texture, not a real reflection.
- No real physics or hair simulation; animations are simple loops.
- Screenshots are software-rendered (SwiftShader); on a real phone/GPU the
  scene is smoother and brighter.
- The booking form is demo-only (shows a confirmation, sends nothing).
- At the "why us" scroll position the 3D view is mostly floor + wash basin —
  the panel is the focus there; the wash station reads better than in the
  first pass but is not a hero shot.
