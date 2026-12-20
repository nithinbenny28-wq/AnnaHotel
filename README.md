# Anna Hotel & Coolbar — Menu Page

A single-page, mobile-friendly menu for **Anna Hotel & Coolbar**, Kottamparamba, Kozhikode.

Live site: https://nithinbenny28-wq.github.io/AnnaHotel/

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The menu page |
| `styles.css` | Compiled, minified Tailwind CSS (generated, commit it) |
| `src/input.css` | Tailwind entry file |
| `tailwind.config.js` | Colors, fonts and content paths |
| `package.json` | Build scripts |
| `robots.txt` | Crawler rules (points to the sitemap) |
| `sitemap.xml` | Sitemap for search engines |

## Menu sections

Soup, Al Faham, Porotta & Breads, Noodles, Fried Rice, Chicken, Vegetarian, Beef, Biriyani, Mandi.

## Features

- Sticky category navigation with active-section highlighting
- "Order on WhatsApp" button (`wa.me/917012997146`)
- Click-to-call numbers: 9605197051, 7012997146
- SEO meta tags and JSON-LD (`Restaurant`) structured data

## Run locally

Open `index.html` in a browser. No server or internet needed.

## Edit the menu / styles

1. Edit item names and prices in `index.html`, inside each section (`<h2 id="h-...">`). Keep nav links (`#soups`, `#alfaham`, …) matching the section ids.
2. Rebuild the CSS and commit `styles.css`:

```bash
npm install        # first time only
npm run build      # one-off build
npm run watch      # rebuild on every change
```

## Deploy (GitHub Pages)

1. Push the files to https://github.com/nithinbenny28-wq/AnnaHotel
2. Repo **Settings → Pages → Source: Deploy from a branch**, choose `main` and `/ (root)`, then Save.
3. Submit `https://nithinbenny28-wq.github.io/AnnaHotel/sitemap.xml` in Google Search Console.

> `robots.txt` is only honoured at a domain root. On a `github.io/AnnaHotel/` project URL crawlers won't read it; a custom domain fixes that.
