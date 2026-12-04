# rhYmusic.com content and link audit

Audit date: July 2026

## Preserved content

- Home-page artist description, sound, booking call-to-action, and anti-corporate-music quote.
- Solo and group performance information, touring regions, PA flexibility, no-loop/no-sample statement, songwriting overview, instrument descriptions, genre and cover repertoire, and “Tumblin’ Down” lyrics.
- Complete album list from The Hooliganz through A Ship for One, including all surviving YouTube, Rumble, Archive.org, Amazon, and Google Drive destinations.
- Bitcoin and Venmo donation information.
- Biography, band roles, shared-stage list, teaching history, school-director roles, and historical photo captions.
- News posts and available archive headings from 2018 through 2025.
- Contact wording and Electronic Press Kit / stage-plot link.
- Every destination listed on the old Links page.

## Redesign decisions

- Replaced the Weebly theme and scripts with plain HTML, CSS, and a small JavaScript file.
- Converted photographs and album art to WebP; QR codes remain PNG for reliable scanning.
- Reorganized the site into Home, Music, Videos, Story, News, Links, Contact, and Archive pages.
- Marked dead or intermittent destinations as Legacy or Check Status instead of deleting them.
- Made YouTube players click-to-load. The leading player uses YouTube’s supported `user_uploads` embed mode for `rhYkhanz`, allowing the newest channel uploads to appear automatically.
- Featured three music-focused catalog selections rather than the recently indexed family/Nintendo Short, which was current but not appropriate for the artist-site front page.
- Added Cloudflare `_headers`, `_redirects`, `robots.txt`, and `sitemap.xml` files.

## Contact form limitation

The old public page did not reveal a booking email. The replacement form formats and copies a complete inquiry without transmitting it. This avoids sending visitor data to a guessed address. A direct-send function can be added after a real booking destination is supplied.
