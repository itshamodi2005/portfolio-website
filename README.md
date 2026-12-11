# Mohamad Abbas | Portfolio Website

**[Visit the live portfolio](https://itshamodi2005.github.io/portfolio-website/)**

[![Pages deployment](https://github.com/itshamodi2005/portfolio-website/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/itshamodi2005/portfolio-website/actions)

Responsive, static portfolio for an Applied AI student in Halmstad, Sweden. It links to five deployed educational demos and one existing software utility. Built with HTML and CSS, without a frontend framework, analytics trackers or external scripts.

The demos are AI-assisted learning projects using fictional or synthetic examples. Four separate public-data experiments are linked with measured results and limitations. All project graphics are decorative illustrations, not screenshots. This site does not claim professional client work or production validation.

## Preview locally

```bash
python -m http.server 8000
```

Open http://localhost:8000.

## Deploy using GitHub Pages

Make the repository public after reviewing its contents. In Settings → Pages, select Deploy from a branch, main, / (root), then Save. Use the URL displayed by GitHub once the deployment succeeds. No custom domain or paid hosting is required.

## Accessibility

Semantic landmarks, keyboard focus indicators, skip navigation, responsive layout, and reduced-motion support. Visual project graphics are decorative illustrations, not screenshots.

## Search visibility and deployment checks

The homepage includes a canonical URL, descriptive title and meta description, Open Graph metadata, and Schema.org ProfilePage/Person JSON-LD linking the public GitHub and LinkedIn profiles. The [XML sitemap](https://itshamodi2005.github.io/portfolio-website/sitemap.xml) lists the canonical homepage.

After changing the site:

1. Check the latest GitHub Pages deployment under Actions.
2. Open the public homepage and sitemap to confirm the published files are accessible.
3. For significant content changes, use URL Inspection in Google Search Console to check the canonical homepage and request recrawling if needed. Keep the existing ownership verification file intact.

Sitemap submission and crawl requests help discovery but do not guarantee indexing speed or search rankings.

## Contact links

The Email me button opens Gmail's compose page in a new tab with the recipient prefilled, rather than relying on a locally configured mail application. Sending requires a signed-in Gmail account. GitHub and LinkedIn links provide alternative contact routes.
