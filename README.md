# matthewdance.ca

The site for Matthew Dance Consulting. One page, plain HTML and CSS, no build step. It's meant to be hosted on Cloudflare Pages and replaces the old Squarespace site.

The design was worked out in the "matthewdance.ca redesign" canvas on claude.ai. `index.html` is generated from that design, so if the design changes, regenerate the page rather than hand-editing both.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site |
| `img/contours-cavell.svg` | Hero contour lines, Mount Edith Cavell, Jasper (3,363 m) |
| `favicon.svg` | Browser tab icon, the orange summit triangle |
| `_redirects` | Cloudflare Pages redirects. Old Squarespace `/blog` and `/cart` addresses point back to the home page |
| `robots.txt`, `sitemap.xml` | For search engines |

## Still to fill in

- **Portrait.** The About section has a dashed placeholder. Drop a photo in `img/` and swap the placeholder for an `<img>`.
- **Writing.** The six post titles and the "All writing" button link to nothing yet. They wait on the Substack decision.

## Setting up Cloudflare Pages

1. In the Cloudflare dashboard, go to Workers & Pages, then Create, then Pages, then Connect to Git.
2. Pick this repo. Framework preset: None. Build command: leave empty. Output directory: `/`.
3. Deploy. You get a `*.pages.dev` address to check the site before anything changes on the real domain.

## Switch-over checklist (planned for the Christmas break)

Do these in order. The email steps matter most, because matt@matthewdance.ca runs through Google.

1. Find out where matthewdance.ca is registered (Squarespace or Bluehost).
2. Add matthewdance.ca to Cloudflare as a site. Cloudflare scans the existing DNS records.
3. Compare Cloudflare's copy against the current records line by line. Every MX record (Google), the SPF TXT record, any DKIM and DMARC records, and any Google verification TXT record must be there exactly. Missing ones mean lost email.
4. At the registrar, change the nameservers to the two Cloudflare gives you.
5. Once Cloudflare says the site is active, attach `matthewdance.ca` and `www.matthewdance.ca` as custom domains on the Pages project.
6. Send a test email to matt@matthewdance.ca from another account and reply to it. Check the site loads on both addresses.
7. Add the site to Google Search Console and submit `https://matthewdance.ca/sitemap.xml`.
8. Only then cancel Squarespace. Export the blog posts first.
