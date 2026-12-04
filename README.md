# rhYmusic.com — Cloudflare-ready static site

This package is a complete static replacement for the former Weebly site. It has no build step, no framework, no database, and no third-party font downloads.

## Publish with Cloudflare Pages

1. Sign in to Cloudflare and open **Workers & Pages**.
2. Create a Pages application and choose **Direct Upload**.
3. Upload the contents of this folder, or drag in the supplied ZIP after extracting it.
4. Set the custom domain to `rhymusic.com`.
5. No build command or output directory is needed.

## Important contact-form note

The old Weebly form did not expose a public booking email. The replacement form therefore formats and copies an inquiry instead of sending personal information to a guessed address. To make it send mail directly, add the real booking address and a mail service or Cloudflare Pages Function later.

## Video behavior

YouTube embeds are click-to-load for speed and privacy. The first player uses the `rhYkhanz` user-upload feed so future channel uploads appear automatically. Three catalog videos are also featured directly.

## Content preservation

The redesigned pages retain the full album list, download links, biography, performance details, teaching history, donation addresses, news timeline, original Links-page destinations, lyrics, quotes, and historical captions. `archive.html` holds material condensed elsewhere.

## Files

- `index.html` — home
- `music.html` — full discography and downloads
- `videos.html` — current upload feed, selected videos, performance information
- `story.html` — biography and photo history
- `news.html` — rewritten update archive
- `links.html` — audited, categorized links page
- `contact.html` — booking and EPK
- `archive.html` — preserved legacy copy
- `_headers` / `_redirects` — Cloudflare security, caching, and old-URL redirects
