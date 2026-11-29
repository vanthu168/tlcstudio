# Facebook pages and groups

Sources: `kind = facebook_page` (value = page username, or the numeric page id when the page
has no username) and `kind = facebook_group` (value = group id or group slug).
Run in task `tlc-facebook-hunt`. Tool: your Facebook read access (Meta tools) first, the browser
only if the tool cannot read the page.

STRICT: read only. Never post, comment, react, share, follow, like, join a group, answer group
questions, or message anyone. If a page or group cannot be read without joining or following,
skip it and say so in the run report. Never send or ask for a verification code: if Facebook asks
for one, stop the Facebook part of the run and say so.

LIST ONLY: hunt only the pages and groups in `/hunt-sources`. No broad search on Facebook, no
"pages that look relevant". To suggest a new page or group, write it in the run report; the owner
adds it on the Dash.

## Finding new posts (timeline is blocked)

Listing a page timeline through the Facebook CLI returns 403 (checked 15/11/2026); reading one
post by its permalink works. So find the post links first, then read each one:

1. Try the CLI timeline once per run. If it works, use it and skip step 2.
2. Otherwise open the page in the browser (logged-in session, read only) and collect post
   permalinks from the last 48 h. If the browser also fails, use web search restricted to the page,
   e.g. `site:facebook.com/<value>` with the last 2 days, and keep only links whose path starts
   with `/<value>/` or `/reel/` and that the post read confirms belongs to this page.
3. Read every candidate with the post-read tool. Drop it if the author is not this page or the post
   is older than 48 h.
4. In the run report, say per page which method found the links (cli, browser, search) and how
   many. A page with 0 links from every method is "no new posts", not an error.

## Pages (`facebook_page`)

1. Read posts from the last 48 h (respect `cadence_min`), found as above.
2. One item per post:
   - `source_type: facebook`, `signal_type: post`
   - `publisher: "@<value>"` exactly as in `/hunt-sources` (the gateway grades the item from it)
   - `evidence.author_handle`: the same `<value>`
   - `url`: the post permalink. Accepted shapes, best first:
     `https://www.facebook.com/<value>/posts/<id>`, `.../<value>/videos/<id>`,
     `https://www.facebook.com/permalink.php?story_fbid=<id>&id=<page id>`.
     `https://www.facebook.com/reel/<id>` is also accepted (tested 15/11/2026).
     Never send `/share/...` short links, `l.facebook.com` redirects, or the page home.
     Drop tracking parameters (`__cft__`, `__tn__`).
   - `title`: first line of the post (max 500), `body`: full post text (max 3000)
   - `quote_verbatim`: the sentence that carries the news
   - `media_urls`: images in order, taken from the post itself, as direct `fbcdn.net` image
     file links (not photo page links). Video post: the thumbnail.
   - `engagement`: reactions, `comments`: comment count
   - `top_comments`: up to 10 `{body, score}`, NO names
   - `published_at` from the post time
3. Classification:
   - Official TLC/show page or a cast member's own page: `fact` for their own statements,
     `announcement` for premieres, trailers, cast reveals.
   - A page that only reposts other outlets: `claim`, and put the original outlet in `raw.origin`.
   - Shared links to articles: send the post, and ALSO the article itself as `source_type: news`
     only if its site is in `/hunt-sources`.

## Groups (`facebook_group`)

Only groups that appear in `/hunt-sources` AND that your account can already read.

1. Use the same link finding as pages (group feed, then browser, then search). Read posts from the
   last 24 h, sorted by comment count, highest first.
2. Send ONLY posts with **30 comments or more**, at most 5 per group per run, highest comments
   first. The gateway keeps the first 3 posts with 30+ comments per group per day (Vietnam time)
   and marks the rest ignored, so the order you send matters.
   The CLI group feed (newest first, limit 20, 24 h minimum timestamp) can still return older
   posts: filter again by post time. Skip posts with no text, posts that only point at a picture
   and say nothing on their own, and posts repeating one already sent this run (also from another
   group): keep the copy with more engagement.
   `engagement`: reactions, `comments`: comment count. `show` comes from each post's content: in
   general 90 Day groups do not default to "90 Day Fiancé"; Sister Wives and 1000-Lb Sisters
   groups use the group's show.
3. One item per post: `source_type: facebook`, `signal_type: post`,
   `publisher: "@<value>"`, `url: https://www.facebook.com/groups/<value>/posts/<id>`.
4. **Images (required when the post has them).** In group posts the image is what drives the
   comments, so send it:
   - `media_urls`: the full-size image files of the post itself, in order, as direct
     `https://scontent-...fbcdn.net/...` links (open the photo and take the image file link, not
     the `/photo/?fbid=` page). Max 10. The links expire in a few days; the gateway saves them
     within minutes.
   - Send: show screenshots and stills, promo pictures, pictures a cast member posted publicly,
     meme cards (keep them as they are, watermark included; never crop or edit).
   - Do NOT send: personal photos of the poster or of any private person (selfies, family,
     their home), screenshots of comments or messages that show a private person's name or
     avatar, the poster's profile picture. If you are not sure who is in the picture, leave the
     image out and still send the post.
   - Video posts: send the video thumbnail as the one image. No thumbnail link obtainable: send
     the post without an image and say so in the run report.
   - If a login dialog covers the permalink in the browser, close it; do not sign in to anything new.
5. `top_comments`: 3 to 5 comments with the most reactions, `{body, score}` only, NO names,
   NO tags of people (remove `@name`). Skip comments that are only a name tag or an emoji.
6. Privacy: group posters are private people. Do NOT send their names or profile links.
   `body` = post text only. If the post is about a private person (not cast), skip it.
7. Classification: `rumor`, `reaction` or `opinion`. Never `fact`, even if it sounds sure.
   A group post that links to a cast member's own post: send the cast post instead (from the
   cast page) if that page is in the list.

## Run order and batching

- Pages first (official, then cast), groups last.
- Batches of about 8 posts: read, build items, `POST`, then record HTTP code, inserted,
  duplicates, rejected in your run note before the next batch.
- Report one line: pages read, groups read, skipped (why), items sent, inserted, duplicates,
  rejected.
