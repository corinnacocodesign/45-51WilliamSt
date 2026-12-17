# 45–51 William St — Luxury accommodation in Lurgan

A responsive static website for **47B, 47C and 51B**, Lurgan town centre, County Armagh, Northern Ireland.

## GitHub Pages
Site URL when activated: https://corinnacocodesign.github.io/45-51WilliamSt/

**To publish:** In this repository, visit **Settings → Pages**, select **GitHub Actions** under *Build and deployment*, then run the **Deploy website to GitHub Pages** workflow under Actions. A successful run will publish the site.

## Before promotion

- **Logo:** The approved original 45–51 William St architectural illustration is not uploaded to GitHub yet. Save the file in this repo as `assets/william-st-logo.png` and incorporate it into the header or homepage. The site currently uses an illustrated architectural graphic in its heritage section.
- **Photography:** Replace the labelled placeholder images on the homepage, apartment cards and gallery with actual property photographs. The four image grid is designed to accommodate a photo/video reel.
- **Video:** Replace the "Coming soon" section with the final sales video or MP4.
- **Email and phone:** Supply a real contact email and phone number. In `script.js`, set `const destination='';` to your address to enable mail-app handoff. Until then, the enquiry form **does not send anything**; visitors can copy an enquiry.
- **Direct booking:** Connect a booking engine or hosted checkout with availability. The site currently collects **no payments** and makes **no confirmed reservations**.
- Verify facilities, policies, property details and the rights to the photographs before launch.

## Search engine visibility

The site includes a descriptive title, structured LodgingBusiness data, mobile layout, indexable copy about accommodation near **Craigavon Area Hospital**, **Armagh**, **Brownlow House** and **Lurgan**, plus a sitemap and robots.txt. For better visibility, register the deployed URL with **Google Search Console** and submit `sitemap.xml`. Google ranking is not guaranteed.

## Heritage sources

Lurgan Townscape Heritage dates 47 and 51 William Street to around 1890 and credits architect practice Young & Mackenzie:
- https://lurgantownscapeheritage.com/projects/47-william-street/
- https://lurgantownscapeheritage.com/projects/51-william-street/

## Structure

- `index.html` — homepage, sections, local guide, metadata
- `styles.css` — responsive design
- `script.js` — navigation and copyable enquiry form
- `robots.txt` / `sitemap.xml` — search engine discovery
- `.github/workflows/deploy.yml` — GitHub Pages deployment
