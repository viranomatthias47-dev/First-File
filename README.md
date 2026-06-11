# Elite Sports PNG — Landing Page

This project is a production-ready, responsive landing page for Elite Sports PNG, a sporting goods and merchandise supplier located in Lae, Morobe Province, Papua New Guinea.

Features
- Modern responsive design (mobile-first)
- HTML5, CSS3, Vanilla JavaScript (ES6)
- Dark mode with localStorage persistence
- Sticky header, mobile menu, and accessible navigation
- Hero with typing effect and animated floating icons
- Animated counters, scroll reveal animations (Intersection Observer)
- Interactive product cards with Add-to-Cart (localStorage)
- Product showcase slider and testimonial carousel (vanilla JS)
- Image gallery with filtering and lightbox (Unsplash images)
- Special offers with countdown timer
- Contact form with client-side validation
- Newsletter subscription form
- Lazy loading images, accessible markup, ARIA attributes
- SEO meta tags and dynamic footer year

Technology
- No frameworks. No jQuery or Bootstrap.
- Font Awesome (CDN) and Google Fonts

Project Structure
```
Web Test(2.0)/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── images/
│   ├── hero/
│   ├── products/
│   ├── gallery/
│   ├── testimonials/
│   └── logo/
├── assets/
│   ├── icons/
│   └── videos/
└── README.md
```

Usage
1. Open `index.html` in a modern browser.
2. For best results, host via a static server (optional):
   - `npx http-server` or `python -m http.server` in project root.

Accessibility & SEO
- Semantic HTML5 elements used
- ARIA labels for interactive widgets
- Keyboard navigation supported
- Alt text on images and form labels

Customization
- Update contact details and meta tags in `index.html`.
- Replace stock Unsplash URLs in the gallery and hero with local images placed in the `images/` folder.

Notes
- This is intentionally framework-free and minimalistic while including production-ready UI patterns.
- Replace placeholder map embed with correct Google Maps place-id or embed key if required.

Owner: Mathias Virano — Elite Sports PNG
Tagline: "Equipping PNG Athletes for Success"

License: Free to use and adapt for this SME demonstration.
