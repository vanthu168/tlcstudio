# Reddit

Version 2 (2026-11-26). Captured from the live `tlc-reddit-hourly-hunt` task of Muse account 1, so a
new hunter runs the same procedure. Task runs every hour at :31 Vietnam time.

Goal: collect NOT only news-like posts but EVERY lively debate (many comments or votes), because
the owner rewrites them into Facebook posts. The gateway computes the hot flag from score and comment
history: never send `hot`.

## Sources and thresholds

`kind = subreddit` rows from `GET /hunt-sources` (18 enabled on 2026-11-26). For each row use `value`
(subreddit), `show` and `min_score`. Keep a post when **score OR num_comments** reaches `min_score`.

## Tools

- Muse: Composio Reddit, free tools only (never paid search tools such as Serper or SerpApi). Look up
  the real tool slug and schema first (search tools, then get schemas); never invent slugs or params.
  Gallery data: the plain retrieve tool returns null `gallery_data` / `media_metadata`, so call the
  Reddit OAuth endpoint `/api/info.json?id=t3_<id>` through the Composio proxy (connected account),
  not a browser.
- Any other AI: public JSON, read only, with a clear User-Agent:
  `https://www.reddit.com/r/<sub>/top.json?t=day&limit=25`,
  `https://www.reddit.com/search.json?q=<query>&sort=new&t=day&limit=25&type=link`,
  `https://www.reddit.com/by_id/t3_<id>.json` (gallery fields included).
- Rate limit: about 1 request per second, sequential. On HTTP 429 retry once after a few seconds.
  A subreddit or search that fails or returns 0 is skipped and named in the report.

## Steps

**A. Most-discussed posts.** For each subreddit: listing sort `top`, time `day`, 25 results (not 10).
Keep if score OR comments reaches `min_score`. News-likeness is not required.

**B. Two searches per show** (across subreddits, sort `new`, time `day`, limit 25, links only). The
subreddit clause joins that show's subreddits with OR, for example
`subreddit:SisterWives OR subreddit:TLCsisterwives OR subreddit:SisterWivesFans OR subreddit:Sisterwivessnark`.
- B1 news signals: `(<clause>) (instagram OR tiktok OR youtube OR posted OR leaked OR spoiler OR spoilers OR arrested OR engaged OR split OR divorce OR divorced OR pregnant OR married OR breakup OR "broke up" OR lawsuit OR sued OR statement OR confirms OR reveals)`.
  Keep if score >= 5 or comments >= 5 AND the keyword really concerns news about cast (not a passing mention).
- B2 debates: `(<clause>)` with sort `comments`. Keep if comments >= 30 or score >= 40, any topic.
  Skip pinned megathreads.

**Filters for every part.** Skip stickied, NSFW (`over_18`) and mainly sexual posts. In
r/90dayfiance_FB_memes keep the title as posted; skip empty or meaningless titles (emoji only).

**Dedupe within the run.** Same post id, or same title case-insensitive (crossposts), is kept once.
Across runs do NOT dedupe yourself: send everything, the gateway reports what is new (`inserted`).

**Label** each kept post (for the report and top picks) with exactly one of: "Mạng xã hội" (screenshot
or report of a cast member's Instagram, TikTok, YouTube, X or live), "Tin tức" (article, official
statement, legal case, confirmed life event), "Spoiler", "Tin đồn" (unverified claim or fan theory),
"Tranh cãi tập" (reaction to an aired scene or episode), "Ảnh chế" (meme), "Thảo luận" (general).
Judge from title, flair and body.

## Item fields (send full content for every kept post, every run)

- `url`: full permalink with exactly ONE `https://www.reddit.com` prefix. A permalink starting with
  `/` gets the prefix once; collapse any doubled prefix. Check the link before sending.
- `source_type: reddit`, `signal_type: thread`, `publisher: r/<sub>`, `title` verbatim, `show` from
  `/hunt-sources`.
- `published_at`: `created_utc` as ISO 8601 (for example `2026-10-31T16:20:00Z`).
- `score` (integer, may be negative), `comments` (integer >= 0), `flair` (or null).
- `people_hint`: cast names you are sure of from title/body, else `[]`.
- `sensitive_hint`: true for death, illness, mental health, pregnancy loss, arrest or violence, abuse,
  child welfare, or posts mainly about looks or weight; else false.
- `body`: selftext up to 3000 chars, `""` when none.
- Images: direct image FILE links only, never a page link, never `preview.redd.it` (signed, expires).
  One image: `media_url` = `url_overridden_by_dest` or `url` (`i.redd.it` / `i.imgur.com`). Gallery
  (`is_gallery: true`): walk `gallery_data.items` in order, look up `media_metadata[<media_id>]`, skip
  entries whose status is not `valid` or whose `e` is `AnimatedImage`, map `m` (image/jpg, png, webp)
  to `https://i.redd.it/<media_id>.<ext>`; send all as `media_urls` (max 20) and the first as
  `media_url`. Video (`v.redd.it`) as is. No direct image found: leave both empty.
- `top_comments`: up to 10 top comments `{body (max 500 chars), score}`, skip bots (AutoModerator or
  "I am a bot"), NO usernames anywhere. No comments: `[]`.
- `claim_nature`: usually `reaction`, `rumor` or `opinion`; `fact` only for a screenshot of a cast
  member's own post (then also send that original post if reachable).
- Never send `hot`, `engagement`, `author`, `username` or any user info.

Max 100 items per POST; split if more. No posts found: do not POST an empty list.

## After sending

Read `inserted`, `metrics_updated`, `content_updated`, `rejected`. On an error or unclear result
(timeout, no body) check before resending; once failure is confirmed resend normally (duplicates are
free). Still unclear: say so in the report, do nothing more.

## Report (Vietnamese, to the task's result chat)

Posts found this run; gateway result (inserted, metrics_updated, content_updated, rejected); failed
subreddits or searches; and the 3 best posts for a video or Facebook post (real discussion first;
"Mạng xã hội" / "Tin tức" / "Spoiler" before debates), with links. Nothing found: one line.

Never post, comment or vote on Reddit. No Google Sheet, ever (owner, 2026-10-31).
