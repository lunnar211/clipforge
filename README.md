# ClipForge

Free clip-planning site for creators.

Static site (single `index.html`). Creators upload a long video or paste a link
and get a downloadable clip plan — timestamps, hooks and clip lengths — to cut
themselves in any editor. The planner never cuts video itself. Also includes a
hook/title/hashtag generator, hook score checker, 7-day posting calendar,
60-hook library and guides, including GTA 6 gameplay clips.

Orders come in via the on-page brief form.

Ads: Google AdSense Auto Ads only (script in `<head>`). There are no static
ad placeholder slots on the page.

Update 2026-12-14: images moved out of the HTML into compressed, cacheable
`assets/*.jpg` files (page 4.4 MB → ~128 KB); the last clip plan is saved in
`localStorage` on the visitor's device only (never the video) and restored on
refresh, with a Clear button; canonical/Open Graph/Twitter/JSON-LD tags and
`robots.txt` added; downloaded plans now include on-screen-text and caption
starter lines.

## Security headers on GitHub Pages (honest limit)

Live: https://lunnar211.github.io/clipforge/

GitHub Pages does not let a repo set HTTP response headers, so
`X-Frame-Options` / `frame-ancestors`, `X-Content-Type-Options`, HSTS
and similar headers cannot be added there. What the page does carry is
a `<meta http-equiv="Content-Security-Policy">` (inline script/style
allowed because this is a single-file site; HTTPS allowed for Google
Fonts, AdSense and embeds; `object-src 'none'`) and
`<meta name="referrer" content="strict-origin-when-cross-origin">`.
Full response headers need a host that supports them.
