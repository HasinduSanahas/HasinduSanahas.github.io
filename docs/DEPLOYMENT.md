# Deployment

## How it works
GitHub Pages serves this repository (`HasinduSanahas.github.io`).
Pushing to `main` publishes the site — there is no build step.

## Before pushing
1. Open changed pages locally in a browser.
2. Check internal links and the sitemap still match.
3. Verify meta description / JSON-LD if the page changed topic.

## After pushing
1. Wait a minute, then load the live page (hard refresh).
2. Check the page on mobile width.
3. If something is wrong, revert the commit — Pages redeploys
   the previous state automatically.

## Custom domain
None yet. The github.io address is the canonical URL in
sitemap.xml and structured data.
