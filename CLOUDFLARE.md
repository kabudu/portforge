# Website deployment

Publish https://portforge.deliberium.ai/ from a clean, reviewed master checkout.
Run in Bash with Wrangler 4 authenticated for Cloudflare Pages:

```bash
set -e
test ! -e public-site
mkdir -p public-site
cp -R docs/{index.html,assets,css,js,robots.txt,sitemap.xml} public-site/
wrangler pages deploy public-site --project-name portforge --branch master
```

Check HTTPS, images and navigation on desktop and mobile. GitHub Pages uses
.github/workflows/pages.yml to publish only github-redirect for old bookmarks.
Keep that workflow enabled. To roll back, redeploy the last working Cloudflare
Pages production deployment.
