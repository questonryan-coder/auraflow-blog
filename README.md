# AuraFlow Blog

Static blog for AuraFlow — sleep sounds, focus, and study.

- Posts live in `posts/` as markdown with simple front matter.
- `python3 build.py` renders the site (index, post pages, sitemap, robots, RSS feed, IndexNow key files) into the repo root.
- Served by GitHub Pages from the `main` branch root: https://blog.auraflowfocus.com/ (custom domain via `CNAME`; the old https://questonryan-coder.github.io/auraflow-blog/ URL redirects here)

The app itself lives at https://auraflowfocus.com

## Blog -> app funnel (UTM)

Every clickable blog link to the app is UTM-tagged by `build.py` (`app_url()`):
`utm_source=blog&utm_medium=referral`, `utm_campaign=free_10s_test` (free
10-second test / 60-second taste) or `utm_campaign=pro`, and
`utm_content=<post-slug>-<placement>` (header, inline, cta, footer; `index-*`
on the home page). Schema.org author/publisher URLs stay untagged.
Google Search Console verification/submission requires the owner's Google
sign-in and is not automated here.
