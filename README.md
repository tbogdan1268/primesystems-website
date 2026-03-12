# Prime Systems — Website

Modern single-page website for **S.C. PRIME SYSTEMS S.R.L.** (primesystems.ro).

## Tech Stack

| Component | Technology |
|---|---|
| Structure | Semantic HTML5 |
| Styling | Vanilla CSS (custom properties, Grid, Flexbox) |
| Interactivity | Vanilla JavaScript (no dependencies) |
| Fonts | Google Fonts (Inter, Outfit) |
| Icons | Inline SVG |
| SEO | JSON-LD structured data, Open Graph, XML Sitemap |

**Zero build step. No Node.js or bundler required.**

---

## Project Structure

```
Primesys/
├── index.html          ← Single-page site (all sections)
├── css/
│   └── style.css       ← Design system + all component styles
├── js/
│   └── main.js         ← Smooth scroll, mobile menu, lightbox, cookies
├── images/             ← Photos from the original site
├── sitemap.xml         ← XML sitemap for Google
├── robots.txt          ← Crawler directives
└── README.md           ← This file
```

---

## Deploy to cPanel

1. **Login** to your cPanel dashboard
2. Open **File Manager**
3. Navigate to `public_html/`
4. **Delete** (or backup) the old site files
5. **Upload** all files from this `Primesys/` folder:
   - `index.html`
   - `css/` folder
   - `js/` folder
   - `images/` folder
   - `sitemap.xml`
   - `robots.txt`
6. Done! The site is live at your domain.

### Alternative: FTP Upload

```bash
# Using FileZilla or any FTP client:
Host: ftp.primesystems.ro
Username: (your cPanel username)
Password: (your cPanel password)
Port: 21
# Upload all files to /public_html/
```

---

## SEO Features

- **Meta tags**: Title, description, keywords, canonical URL
- **Open Graph**: Social media sharing preview
- **JSON-LD Structured Data**:
  - `LocalBusiness` schema (company info, services, contact)
  - `Product` schema (4 products with prices for Google Shopping/rich results)
- **XML Sitemap** at `/sitemap.xml`
- **robots.txt** allowing all crawlers
- **Semantic HTML5** with proper heading hierarchy (single `<h1>`)
- **Alt text** on all images
- **Lazy loading** on below-fold images

### Google Products / Rich Results

The site includes [Product structured data](https://developers.google.com/search/docs/appearance/structured-data/product) for:
- BFT Deimos 400 + Montaj + WiFi (2.900 Lei)
- Nice RD400 Kit (928 Lei)
- BFT Deimos A400 Kit (1.743 Lei)
- Barieră Nice WIDEM 4ml (4.530 Lei)

To verify: use [Google Rich Results Test](https://search.google.com/test/rich-results) with your live URL.

---

## Features

- **Sticky header** with phone number always visible
- **Smooth scroll** navigation
- **Responsive** design (mobile, tablet, desktop)
- **Dark premium** aesthetic with orange accents
- **Photo gallery** with lightbox
- **Cookie consent** banner (GDPR compliant, localStorage)
- **Floating phone CTA** button
- **Scroll animations** (fade-in on scroll)
- **Counter animation** for stats (17+ years, 400+ gates, 5 years warranty)
- **Mobile hamburger** menu

---

## How to Update Content

### Change phone number
Search and replace `0723 699 065` in `index.html`.

### Add gallery photos
1. Add images to the `images/` folder
2. Add a new gallery item in the `#galerie` section:
```html
<div class="gallery-item">
  <img src="images/your-photo.jpg" alt="Description" loading="lazy">
  <div class="gallery-overlay"><span>Label</span></div>
</div>
```

### Add a new product
1. Add in the `#produse` section (copy an existing `product-card` div)
2. Add a new Product entry in the JSON-LD `<script>` block in `<head>`

### Update monthly offer
Edit the `.product-card.featured` in the `#produse` section.

### Add Google Analytics
1. Get your GA4 Measurement ID (G-XXXXXXXXXX)
2. Open `js/main.js`
3. In the `loadAnalytics()` function, uncomment the code and replace `G-XXXXXXXXXX`

---

## Cookie Consent

The cookie banner:
- Appears on first visit (after 1.5s delay)
- Stores user preference in `localStorage` as `cookie-consent`
- Values: `accepted` or `rejected`
- Does **not** load analytics scripts until user accepts
- Won't reappear once a choice is made

To reset: clear `cookie-consent` from browser localStorage.
