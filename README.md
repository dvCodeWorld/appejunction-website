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

## Connecting the Namecheap domain
Namecheap → Domain List → `appejunction.com` → **Manage** → **Advanced DNS**.

1. Delete the existing parking records (`CNAME www → parkingpage.namecheap.com` and the `URL Redirect @` record).
2. Add these records:

| Type | Host | Value | TTL |
|---|---|---|---|
| A Record | `@` | `185.199.108.153` | Automatic |
| A Record | `@` | `185.199.109.153` | Automatic |
| A Record | `@` | `185.199.110.153` | Automatic |
| A Record | `@` | `185.199.111.153` | Automatic |
| CNAME Record | `www` | `dvcodeworld.github.io.` | Automatic |

3. Wait 15 min – a few hours. Then in GitHub → repo **Settings → Pages**, tick **Enforce HTTPS** once the certificate is ready.

`appejunction.com` will redirect to `https://www.appejunction.com` automatically.

## Getting Google to index it
1. [Google Search Console](https://search.google.com/search-console) → Add property → **Domain** → `appejunction.com` → add the TXT record it gives you in Namecheap Advanced DNS → Verify.
2. Sitemaps → submit `https://www.appejunction.com/sitemap.xml`.
3. URL Inspection → `https://www.appejunction.com/` → **Request indexing**.
4. Create a free **Google Business Profile** (service-area business, Indore) and link the website – this matters most for "appe near me" searches.
5. Optional: [Bing Webmaster Tools](https://www.bing.com/webmasters) → import from Search Console.
