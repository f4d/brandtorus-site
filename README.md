# brandtorus-site

GoHighLevel HTML site build for [brandtorus.com](https://brandtorus.com).

## Design Principles
- Pure HTML5 / CSS / JS — no build tools or heavy frameworks
- Mobile-first, cross-browser
- Inline SVG and CSS effects (no canvas/WebGL)
- Self-contained CSS and JS (GHL-compatible)
- Swap CTAs with GHL funnel/calendar/login URLs before deploy

## Structure
```
pages/         # Individual page HTML files
assets/
  css/         # Shared styles
  js/          # Shared scripts
  images/      # Logos, icons, SVGs
```

## Pages
| File | Purpose |
|------|---------|
| index.html | Homepage |
| platform.html | Full feature breakdown |
| plans.html | Pricing & plan comparison |
| about.html | Rezon8 LLC story |
| contact.html | Form + booking |
