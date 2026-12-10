# Appe Junction – www.appejunction.com

Static "Coming Soon" brand website for **Appe Junction**, a cloud kitchen in Indore serving 10+ varieties of healthy, homemade appe with homemade chutneys. Launching **1 January 2027** on Swiggy & Zomato.

Hosted on GitHub Pages with the custom domain `www.appejunction.com` (see `CNAME`).

## Files
| File | Purpose |
|---|---|
| `index.html` | The page: content, SEO meta tags, Open Graph, schema.org JSON-LD (Restaurant, Organization, FAQ) |
| `404.html` | Not-found page |
| `robots.txt`, `sitemap.xml` | Search-engine crawling |
| `site.webmanifest`, `favicon.ico`, `assets/icon-*.png` | Icons / add-to-home-screen |
| `assets/og-image.jpg` | Preview image when the link is shared on WhatsApp, Facebook, X |

## Updating
Edit `index.html` and push to `main`; GitHub Pages redeploys in about a minute.
When you change content, update `<lastmod>` in `sitemap.xml`.

At launch: replace the "coming soon" Swiggy/Zomato pills with links to your restaurant pages,
and add `"sameAs": [...]` (Swiggy, Zomato, Instagram URLs) to the Organization block in the JSON-LD.
