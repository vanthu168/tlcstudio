---
name: tlc-hunter-bootstrap
version: 3
updated: 2026-11-29
owner: TLC Post (Javis)
---

# BOOTSTRAP: rebuild the TLC news hunter from zero

Use this file when the current hunter (Muse account 1) is locked or gone, to bring up a new one
fast: a new Muse account, or any other AI agent that can browse the web, call HTTP APIs and run
scheduled tasks. Everything the hunter needs lives in this repo and in Supabase. Nothing lives
only inside the old account.

Scope: news hunting only (news sites, Reddit, YouTube, Instagram, Facebook). The TLC briefings
at 06:00 / 18:00 and the heartbeat task are NOT part of this bootstrap.

## Phần chủ làm (owner checklist, tiếng Việt)

Giả định xấu nhất: cả tài khoản Meta của Muse cũ bị khoá, nên mọi tài khoản đọc nối với nó coi như mất.

1. Tạo tài khoản mới cho bên săn: một tài khoản Meta mới (email và số điện thoại khác) rồi đăng nhập
   https://muse.ai/. Nếu dùng AI khác thì đăng nhập AI đó.
2. Nhắn Javis: "cấp khoá ingest cho <tên>" (vd `muse_acc2`). Javis tạo khoá mới, lưu băm vào bảng
   `ingest_executors`, thu hồi khoá cũ, rồi đưa khoá cho bạn. Bạn tự dán khoá vào phần cài đặt riêng
   (secret) của bên săn mới. Khoá KHÔNG được nằm trong repo hay trong tin nhắn công khai.
3. Nối tài khoản đọc (chỉ đọc, KHÔNG dùng tài khoản chính của bạn, KHÔNG chung Accounts Center với Muse cũ).
   Instagram đang tắt từ 26/11 nên bỏ qua phần IG:
   - Reddit: Composio Reddit (chỉ đọc). Nếu không có Composio thì bên săn đọc Reddit công khai.
   - Instagram: một IG phụ trống, chỉ để xem bài cast.
   - Facebook: một Facebook phụ. Page và nhóm công khai đọc được không cần vào nhóm.
   - GitHub: quyền đọc repo `vanthu168/tlcstudio` là đủ (repo công khai).
4. Dán LỆNH KHỞI ĐỘNG ở cuối file này vào khung chat của bên săn mới.
5. Nhắn Javis "đã khởi động <tên>". Javis kiểm tin vào kho theo từng mảng (cột `source_executor`).

## Gateway and key

- `{GATEWAY}` = `https://txlesggxvribpwsqzrod.supabase.co/functions/v1/ingest` (version 22+).
- Every call sends header `x-ingest-key: <YOUR KEY>`. One key per executor; the owner gives it to you.
  Keep it in your private settings only.
- The gateway records you as role `muse` (the hunter role, whatever AI you are) and as your own
  executor name (for example `muse_acc2`). The response of every POST echoes both.
- `GET {GATEWAY}/contract` returns the accepted values. `401` means the key is wrong or revoked:
  stop and tell the owner, do not retry in a loop.

## Tasks to create

All behaviour lives in `muse/san-tin/`. A task prompt is ONLY the line below: never paste rules
into the task itself and never edit a task in place. To change behaviour, change the repo.

Task prompt template:

> Pull https://github.com/vanthu168/tlcstudio and read `muse/san-tin/SKILL.md`. Run it as task `<TASK NAME>`, read only. Use the gateway key from your private settings.

| Task name | Platforms (`kind`) | Schedule (Vietnam time, UTC+7) |
|---|---|---|
| `tlc-reddit-hourly-hunt` | subreddit | every hour at :31 |
| `tlc-news-hunt` | news_site, rss, youtube (each channel only when its `cadence_min` is due) | every hour at :45 |
| `tlc-social-hunt` | instagram | OFF: do not create (account 1: every 3 hours at :15, paused) |
| `tlc-facebook-hunt` | facebook_page, facebook_group | every 3 hours at :05 |

TikTok stays off. Instagram is off too (owner, 2026-11-26: all instagram sources disabled), so a new
hunter creates only the 3 other tasks and needs no Instagram login. Report each run's one-line summary per platform back to the owner's chat.

Checked against Muse account 1 on 2026-11-26 20:49: the 4 names and schedules above matched its live
tasks, all Active. Account 1 is a legacy exception: its task prompts are long (written before this
file) and `tlc-reddit-hourly-hunt` does not read the repo at all. Its procedure was copied into
`platforms/reddit.md` v2 the same day, so nothing is lost if account 1 dies. Its paused task
`tlc-dashboard-write-hourly` and the briefings are out of scope and must not be recreated.

Checked again on 2026-11-29: names and schedules match; Reddit, news and Facebook are Active,
`tlc-social-hunt` is Paused (expected, Instagram off). Rules found only in the live prompts were
copied into `san-tin/` (SKILL v6.4).

## Tool mapping (what each platform needs)

| Platform | Needs a login | Muse | Any other AI |
|---|---|---|---|
| News sites | No | web search + page read | web search + HTTP fetch of the original article |
| YouTube | No | web | channel RSS `https://www.youtube.com/feeds/videos.xml?channel_id=<id>` |
| Reddit | No (Composio optional) | Composio Reddit | public `https://www.reddit.com/r/<sub>/new.json` (respect rate limits) |
| Instagram | Yes, secondary account | browser, logged in | logged-in browser; skip the platform if none |
| Facebook | Yes, secondary account | Meta tools, then browser | logged-in browser; skip the platform if none |

A platform you cannot reach is skipped and named in the run report. Never invent items.

## State that is lost with the old account (accepted)

- Instagram "deleted post / unfollow" notes kept in task memory (`platforms/instagram.md` step 3).
  The first run on a new account just records fresh notes; detection resumes on the second run.
- `cadence_min` timestamps per source: the first run checks every source once.
- Duplicates from re-sending are harmless: the gateway ignores links it already has.
- Muse account 1 helper scripts in its own workspace (`custom.tlc-ingest/bin/client.py`,
  `news-hunt/get_hunt_sources.py`, the Composio helper). A new hunter calls the gateway directly over
  HTTP (`GET /hunt-sources`, `POST /`) with the header above; no helper is required.
- `hunt-log.jsonl`, which only feeds the Muse briefings (out of scope).

## Verify after the first run

1. `GET {GATEWAY}/hunt-sources` and `/shows` return lists (key works).
2. Each task's first run reports inserted / duplicates per platform.
3. Javis checks `stories_incoming` for rows with the new `source_executor` on each platform.
   Watchdog `tlc_gac_cong_muse.py` alerts if a platform stays silent past its threshold.

## Startup command (paste into the new hunter, one message)

> You are the TLC news hunter. Clone https://github.com/vanthu168/tlcstudio, read `muse/BOOTSTRAP.md` and `muse/san-tin/SKILL.md`. Create the scheduled tasks exactly as in the "Tasks to create" table (skip rows marked OFF), each with the one-line task prompt. The gateway key is in your private settings: never write it anywhere else. Then run each task once now, read only, and reply with one line per platform: sources checked, items sent, inserted, duplicates, rejected, and any platform you could not reach and why. Hard rules: never post, comment, react, follow, join, message, buy or change any account setting; if any site asks for a verification code, stop that platform and tell me.

## Keeping this file true

Every Sunday Javis asks the hunter to list its scheduled tasks with schedule and prompt, and
compares them with the table above. Any drift is fixed HERE (and the hunter is told to match),
then reported to the owner in one line.
