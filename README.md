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
