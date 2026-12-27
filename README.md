# CK PIXEL STUDIO — Agency Website

**Tagline:** *"Creative Designs, Powerful Impression!"*

A modern, responsive black, gold, and white graphic design agency website with zero build requirements — open `index.html` directly in any browser or host it on Netlify, Vercel, GitHub Pages, or Cloudflare Pages.

## Features Included

1. **Home Page**
   - Custom vector **CK PIXEL STUDIO** brand mark and luxury black/gold/white identity.
   - Full-bleed dark obsidian & gold hero section with **"Creative Designs, Powerful Impression!"**.
   - Action CTAs: **Order Now**, **View Portfolio**, **Contact Us**.
   - Popular services highlights, featured portfolio showcase, and client testimonials.
2. **Services (Exact Pricing)**
   - Basic Poster Design – Rs. 1,000
   - Birthday Poster – Rs. 1,200
   - Tuition Class Poster – Rs. 1,500
   - Business Advertisement – Rs. 2,000
   - YouTube Thumbnail – Rs. 800
   - Facebook Cover – Rs. 1,000
   - Logo Design – Rs. 2,500
   - Flyer Design – Rs. 1,500
3. **Design Packages**
   - **BASIC PACKAGE** – Rs. 4,000 (4 Posters, Social Media Designs, 1 Revision per Design)
   - **STANDARD PACKAGE** – Rs. 7,500 (6 Posters, 1 Facebook Cover, Business Advertisements)
   - **PREMIUM PACKAGE** – Rs. 12,000 (10 Posters, 1 Facebook Cover, 1 Profile Design, Monthly Promotional Designs)
4. **Filterable Portfolio Gallery**
   - Categories: *Tuition Posters*, *Birthday Designs*, *Business Advertisements*, *Logos*, *Social Media Designs*, *YouTube Thumbnails*.
   - Fullscreen lightbox preview with direct **Order Similar Design** and WhatsApp inquiry links.
   - Live sync with Admin Dashboard uploads, edits, and deletions.
5. **Customer Order System**
   - Individual Service vs Design Package toggle with live automatic price calculation.
   - Full Name, WhatsApp Number, Design Category, Preferred Deadline, Design Requirements, and drag-and-drop Reference Image uploads (up to 5 images).
   - Unique Order ID generation (e.g., `CKP-2026-XXXX`).
   - Instant confirmation modal with Copy Order ID button and one-click **Send Order via WhatsApp**.
6. **WhatsApp & Phone Integration**
   - Business WhatsApp: **0788973866** (`wa.me/94788973866`)
   - Normal Phone: **0720887467** (`tel:+94720887467`)
   - Persistent floating WhatsApp widget with quick chat & call popup.
   - Pre-filled WhatsApp order message including Customer Name, Selected Service, Package, Price, Order ID, Deadline, and Design Requirements.
7. **Admin Dashboard** (click the lock icon in the header or visit `index.html#admin`)
   - Default credentials: Username `admin` / Password `CKPixel@2026` (salted SHA-256 hash; changeable in **Settings**).
   - **Overview**: KPI counters (Total Orders, Pending Orders, Estimated Revenue, Portfolio Count) and recent orders.
   - **Orders Manager**: Search, filter by status, update status (`Pending`, `In Progress`, `Completed`, `Cancelled`), inspect full details & reference images, reply on WhatsApp, export CSV, delete orders.
   - **Portfolio Manager**: Upload new designs (file upload or URL), edit titles/categories/descriptions/images, toggle Featured, delete items.
   - **Settings**: Change admin password, export/import full JSON backups, restore sample gallery.

## Folder Structure

```
ck pixel studio/
├── index.html
├── README.md
├── css/
│   └── styles.css
├── js/
│   ├── data.js      # Services, packages, categories, WhatsApp helpers
│   ├── db.js        # IndexedDB persistence, SHA-256 auth, image compression
│   ├── app.js       # Public storefront & order form controller
│   └── admin.js     # Admin dashboard controller
└── assets/
    └── images/      # Generated hero, service, and portfolio visuals
```

## Notes on Storage & Hosting

This website runs completely client-side with **IndexedDB** (and automatic `localStorage` fallback), so orders and portfolio edits persist inside the browser without needing a server or database setup.

> **Important for public deployment:** When hosted publicly, customer orders submitted on a visitor's device are saved in that visitor's browser AND sent directly to your Business WhatsApp (`0788973866`) when they click **Send Order via WhatsApp**. To collect orders centrally from multiple visitors' devices inside one shared online Admin Dashboard (with true server-side authentication), connect `js/db.js` to a backend such as Firebase, Supabase, or a Node/Express API.
