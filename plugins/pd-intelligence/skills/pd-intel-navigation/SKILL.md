---
name: pd-intel-navigation
description: Use whenever working with PD Intelligence data (the PD Intelligence MCP connector) — any question about tracked social media posts, accounts, creators, comments, datasets, tags, or metrics. Explains how the data is organized, which tool to use for what, what a zero or absent metric actually means on each platform, and the pitfalls that cause wrong numbers and wrong caveats in reports.
---

# PD Intelligence — Data Model & Tool Guide

PD Intelligence is Public Democracy's social media intelligence platform. The
MCP server exposes tools over tracked posts, accounts, creators, and comments
across platforms, plus global news coverage tools. Most reading goes through
one tool, `run_analytics_sql`; a small write surface covers tags, creators,
accounts, posts, and documents.

## Always start here

1. Call `list_datasets` first. Every dataset-scoped tool requires a
   `dataset_id` (integer `id` from the results). The exceptions are the
   news and podcast tools, which are global — see their rows below — and
   the email tools, which start from `get_email_context` instead.
2. Match the user's request to a dataset by name/description. If it's
   ambiguous which dataset they mean, ask — don't guess.
3. Datasets can be empty or newly created. If a query returns nothing,
   check `get_totals` before concluding "no activity" — the whole
   dataset may have no data yet.

## Data model

```
Dataset
├── Creators (people/orgs; aggregate stats across all their accounts)
│   └── Accounts (one per platform handle; linked via creator_id)
│       └── Posts (views, likes, comments, shares, engagement_rate)
│           └── Comments ──> Commenters (audience members, not creators)
└── Tags (label posts, accounts, creators, comments, commenters)
```

- **Creators vs accounts**: a creator is a person; their accounts are platform
  handles. Creator stats aggregate all linked accounts. Commenters are a
  separate population (the audience), not linked to creators.
- **Platform keys**: read the `platforms` map from `get_totals` to
  see which platforms a dataset actually carries — coverage grows over time
  and varies per dataset, so don't assume a fixed list. The one gotcha worth
  memorizing: the key is `x_twitter`, **not** `twitter`. Filters too:
  `platform: "twitter"` returns nothing, even where a tool's description uses
  it as the example.
- **Two kinds of ids on posts**: `id` (internal — the `post_id` every other
  tool accepts and returns) and `platform_post_id` (the platform's native id,
  as in the post URL; never a join key). Always pass the internal `id`.
  Exception: `get_leaderboard` post rows carry `post_id` = the platform's
  id; take their `id` for other tools.
- **Main channel**: each creator has at most one per dataset, the account
  their audience knows them by (`main_channel_account_id` on
  `search_creators`, `is_main_channel` on `search_accounts` and the SQL
  `accounts` table). Use it when the user names a creator by a channel or asks
  for their main channel; a question about the creator still covers every
  account.

## Before any number goes in a report

**A zero is a fact about the platform, not about the audience or our data.**
Each platform publishes a different subset of metrics; where one is not
published it is stored as `0`, not null. Bluesky never publishes view counts;
Threads reports them only on posts from September 2026 on (older Threads posts
carry `0`); Instagram publishes them on Reels only, and publishes no share or save
counts at all; comment text is not collected for X/Twitter.

Never write these zeros up as missing data, a coverage gap, or a "what the data
can't tell you" caveat — that is the most common defect in reports built on
this data. Explain instead which metric was used per platform and
why.

Two traps that produce wrong conclusions about specific people:

- **Post-level `engagement_rate` is forced to `0.0` when views are `0`.** Never
  average it yourself and never sort ascending to find underperformers — you
  will surface Threads and Instagram photos, not weak performers. Aggregate as
  `sum(engagements) / sum(views)` over posts that reported views, or use
  `get_leaderboard` with `mode: "needs_attention"`, which applies a views
  floor and the ascending sort for you.
- **Account and creator engagement rates are both views-matched** — each
  drops engagements from no-view posts out of its numerator, so the two grains
  are comparable and a creator's rate is the views-weighted aggregate of their
  accounts. Still say which grain you used; a creator-vs-account gap is a real
  mix effect across their handles, not a data error.

Read `references/metric-semantics.md` before writing a cross-platform
comparison, an engagement-rate claim, or any caveat about missing metrics. It
carries the per-platform table, the banned framings with their replacements,
and the queries that verify coverage in the actual dataset.

## Reads and writes

Almost everything here is read-only. The write surface is small and worth
recognizing before you call it: the tag tools, the creator tools, the account
and post tools, batch uploads and backfills, the document tools, the email
and broadcast tools, and the AI media tools. Writes touch shared org data — confirm
with the user before a bulk apply or any delete, and never write to explore
what a tool does.

Some writes cost money or cannot be undone. **Get an explicit yes from the user
before each of these calls**, naming the account or post and the consequence:

- `add_account` / `add_post` with `confirm=false` — a **paid** external lookup,
  even though nothing is written. With `confirm=true`, `add_account` **starts
  paid collection** (and may use one of the org's subscription slots);
  `add_post` saves the post.
- `configure_account(action="set_collection", tracking=true)` spends
  collection budget; `tracking=false` stops collection for the dataset.
- `erase_account` — erases the account's whole history **from this dataset**;
  irreversible, and every past total changes. Pausing is `configure_account(action="set_collection")`.
- `update_account` — edits the **pooled** record, so the change reaches every
  dataset that collects the account (system admin only).
- `manage_batch_upload(action="start")` (**paid** lookups) and
  `manage_batch_upload(action="approve")` (starts **paid** collection);
  `start_backfill` (a **paid** scrape).
- `send_broadcast` (`mode="live"` or `"retry"`), `send_email_edition` — real
  email that cannot be recalled. `save_email` with `is_enabled: true` starts
  scheduled sends. `manage_org_email(action="add_subscribers")` needs
  `consent=true`, which only the user can vouch for. `delete_email` and
  `manage_org_email(action="remove_subscriber")` are deletes.
  `send_email_test` emails you and any `also_send_to` addresses, and
  `manage_email_edition(action="discard")` throws away a waiting edition for
  good.
- `make_image` (also `task="layers"` for a layer split), `make_video`,
  `make_music` and `narrate` spend AI credits. Price it first with
  `estimate_ai` (`kind` = `image`, `video`, `music` or `voice`; free), show
  the user the cost, and call only after their yes. Pass an `idempotency_key` and reuse it on a retry,
  so a retry never pays twice.
- The `admin_*` tools change who can see and do what (users, organizations,
  dataset access, capabilities, entitlements, seat and email limits). The ones
  that take access away preview first: call without `expected_people`, show the
  user `people_affected`, and call again with that count only after their yes.
  `admin_add_user` and `admin_add_org_members` send invite emails.
  `set_org_member_permission` (org admins) grants or removes a member's
  `manage_emails`, `create_datasets` or `manage_ai`.

The account and post tools are covered in the `pd-intel-creators` skill.

**Retired tools.** If you remember a tool from older docs, it no longer exists:
`list_accounts` / `list_creators` → `search_accounts` / `search_creators` with
no filters; `search_posts`, `get_post_detail`, `get_account_detail` and
`get_daily_summary` → `run_analytics_sql`; `get_commenter_detail` →
`list_commenters(commenter_id=)` + `search_comments(commenter_id=)`;
`get_comment_thread` → `search_comments(root_comment_id=)`;
`get_dashboard_stats` → `get_totals(comparison_days=)`; `get_creator_detail`
→ `search_creators(creator_id=)`. Many single-purpose tools were merged into
one tool with an `action`, `view`, `mode` or `step` argument: the news tools →
`get_news(view=)` and `get_news_trends(mode=)`; smart tags →
`manage_smart_tag(action=)` and `inspect_smart_tag`; `create_tag`/`update_tag`
→ `save_tag`; `create_creator`/`update_creator` → `save_creator`;
`set_account_creator`/`set_main_channel`/`set_collection` →
`configure_account(action=)`; batch uploads → `manage_batch_upload(action=)`;
folders → `list_documents(view="folders")` and `manage_folders(action=)`;
document sharing, download links and comments → `read_document(view=)` and
`manage_document_comments`; large uploads → `upload_document(step=)`;
`list_email_places` → `get_email_context`; email and broadcast reads →
`get_emails` and `get_broadcasts`; the AI catalog, estimates and job polling →
`get_ai_catalog`, `estimate_ai` and `get_ai_job`. Paid-promotion fields
(`is_paid`, `amount_paid`, …) are no longer returned — PD records no payments.

## How these skills fit together

These skills are stages of one pipeline, not alternatives. More than one
loading at once is normal and correct — an artifact request needs the analysis
stage *and* the render stage.

| Stage | Skill | Loads when the user asks |
|---|---|---|
| **Foundation** | `pd-intel-navigation` | anything touching PD data — this skill |
| **Analysis** | `pd-intel-briefing` · `pd-intel-deep-dive` · `pd-intel-creators` | *a question*: what happened, what are people saying, how is X doing |
| **Render** | `pd-intel-report` | *an artifact*: a report, a document, a deck, an interactive story |
| **Distribute** | `pd-intel-documents` | *distribution*: publish, share, who can see this, revoke |

Analysis answers in chat and produces verified numbers. Render turns those into
something someone else reads, and asks which format if the request didn't say.
Distribute puts it in PD Docs. Curation (`pd-intel-tagging`), bulk extraction
(`pd-intel-bulk-pull`) and news (`pd-intel-news`) sit outside this pipeline.

## Which tool when

| Goal | Tool |
|------|------|
| See available datasets | `list_datasets` (always first) |
| Headline counts (all time or a window) | `get_totals` (`date_from`/`date_to`). For a reach question also give `estimated_views` (the dashboard's Estimated views: measured views plus an estimate for posts that report none, such as Instagram photos and carousels), labelled as an estimate next to measured `total_views`; `get_creator_overview` returns the same field for one creator or account |
| KPIs with period-over-period deltas | `get_totals` with `comparison_days` → `deltas` (`{value, delta, delta_label}` per metric, plus per platform). For the creator headcount quote `dataset.total_creators`; `deltas.total_creators.value` can be lower |
| The stored daily brief (AI narrative), today's or any past day's | `run_analytics_sql` on `daily_summaries` |
| Find/filter posts, one post by `id`, a day's top posts | `run_analytics_sql` — `posts` JOIN `post_metrics_latest`; keyword = `ILIKE` on `post_text`/`title` |
| Corpus-level stats: totals, medians, percentiles, distributions, cohorts, custom joins | `run_analytics_sql` — read-only DuckDB SQL, **the main read surface**. See `references/analytics-sql.md` for the lookup patterns; pass windows as the `date_from`/`date_to`/`platform`/`tag_names`/`account_ids` **arguments**, never as SQL `WHERE` clauses; name the text columns you need; aggregate in SQL (500-row result cap) |
| Top posts, or underperformers of any entity type | `get_leaderboard` (`entity_type`, `mode`) — no date window |
| Creators or accounts ranked by a chosen metric, optionally for a period | `search_creators` / `search_accounts` with `sort_by`, `sort_order`, `start_date`/`end_date` |
| Compare an account, creator or post with others its own size (big accounts dominate raw rankings) | pass `size_tiers` (`nano` <10K, `micro`, `mid`, `macro`, `mega` 1M+, `unknown`) to `search_accounts`, `search_creators` (sized by main channel, else biggest account), `get_leaderboard` (posts only) or `run_analytics_sql`; to read one size's audience, to `get_comment_summary`, `search_comments`, `list_commenters` or `get_rising_terms`. `search_accounts` rows carry `size_tier` |
| What a video says (spoken words) | `run_analytics_sql` with `post_ids` → `transcript_segments`, or `transcript_phrase` (plus dates) → `transcript_hits`; page with `transcript_pages` (`after_seq`, `before_published_at` / `before_post_id`). Only finished transcripts are searched: zero hits is not absence |
| Comment activity overview | `get_comment_summary` (dataset-wide or one post) |
| Find/filter comments | `search_comments` (reads the full comment tables) |
| Full reply thread of a comment | `search_comments(root_comment_id=…)` — root plus every reply, oldest first (see pitfall below) |
| Audience members ranked by activity | `list_commenters` |
| One commenter's profile + comments | `list_commenters(commenter_id=…)` + `search_comments(commenter_id=…)` |
| Accounts with stats + subscription state | `search_accounts` (no filters = every account with posts, paged) |
| One account's profile fields, full roster incl. zero-post accounts, tracking history | `run_analytics_sql` on `accounts` (+ `account_metrics_latest`, `subscriptions`) |
| Creators with aggregate stats | `search_creators` (no filters = every creator, paged) |
| One creator's profile (incl. contact fields) | `search_creators(creator_id=…)` — the one item carries `phone`, `generation`, `state`, `notes`, `w9_received`, `nda_status`, `cohort`, `is_org`, `tags` |
| Is a creator or account going up or down; best format and posting days | `get_creator_overview` (`creator_id` or `account_id`, optional dates/`platform`) — judged per post inside the window, so a backfill cannot fake a trend |
| A creator's or account's superfans and what they talk about | `get_audience` (one call), `list_superfans` (the full list, paged), `list_superfans_by_persona` and `get_shared_fandom` (need the `global_audience` entitlement) |
| What comments say more or less than the period before | `get_rising_terms` (`date_from`/`date_to`, tag and platform filters; computed in the warehouse) |
| Available labels | `list_tags` |
| Audience overlap between accounts | `get_cross_account_commenters` (reads the full table — do not reimplement in SQL) |
| Create/edit/delete tags, tag entities in bulk | `save_tag` (no `tag_id` creates, `tag_id` updates), `delete_tag`, `tag_entities` — **writes**; see the `pd-intel-tagging` skill |
| A tag that keeps applying a description (smart tag) | `manage_smart_tag` (`action` = `create`, `update` or `subtags`; review with `confirm=false`, apply with `confirm=true` after the user agrees), `inspect_smart_tag` (status; with `tag_id`, `entity_type` and `entity_id` it explains one item) — **writes**; see the `pd-intel-tagging` skill |
| Add/edit/remove creators | `save_creator` (no `creator_id` creates, `creator_id` updates), `delete_creators` — **writes**, need `creators_manage`; see the `pd-intel-creators` skill |
| Add many creators or accounts at once | `manage_batch_upload(action="start")` → `get_batch_upload` (poll until `ready`) → `manage_batch_upload(action="approve")` (or `"discard"`) only after the user's go-ahead (**paid** lookups and collection); see the `pd-intel-creators` skill |
| Pull older posts for tracked accounts | `start_backfill` (**paid**, needs `backfills_run`, one platform per run, get the user's go-ahead) and `get_backfill` to track it |
| Add an account, group it under a creator, mark the main channel, start/stop collection, erase it from the dataset | `add_account` (two-step, **paid**), `configure_account` (`action` = `set_creator`, `set_main_channel` or `set_collection`), `erase_account` (**irreversible**, OAuth only) — **writes**, need `accounts_manage`; `update_account` (pooled record, system admin). See the `pd-intel-creators` skill |
| Add a missing post by URL | `add_post` (two-step, **paid** check) — **write**, needs `content_edit`; see the `pd-intel-creators` skill |
| Find / re-read a document already published | `list_documents` (metadata, `query` full-text search over title, description and body), `read_document` (100,000 characters a page), `read_document(view="download_url")` (save a body to a file), `list_documents(view="folders")` — reads; drafts never appear |
| Publish / share / audit / file a document | `publish_document` (whole body, 5 MB cap), `edit_document` (small changes), `upload_document` (`step` = `begin` → `append` → `finish`; large or from a file), `share_document`, `manage_folders` (`action` = `create` or `move`), `manage_document_comments` — **writes**; `read_document(view="sharing")` and `read_document(view="comments")` read; see the `pd-intel-documents` skill |
| Custom emails | `get_email_context` **first** (no `organization_id` lists the places; with one, that org's datasets, members, subscribers and settings), then `get_emails` (list, `view="settings"` or `view="editions"`), `save_email` (no `email_id` creates, always saved Off; `is_enabled: true` turns it On — show a preview and get a go-ahead first), `preview_email` (`mode="live"` runs the AI writer, 2 per minute; `"design"` renders layout and look with no AI call; `"edition"` shows a saved edition); organization emails also use `manage_email_edition` (`action="update"` fixes a waiting draft or failed edition before sending), `send_email_edition`, `manage_org_email` (subscribers and settings; `mailing_address` is required before a newsletter can go On) and `upload_email_image` (the URL is public) (OAuth only). `send_*` tools send for real — never without an explicit yes |
| Broadcasts to PD users (no `get_email_context` step) | `save_broadcast_draft` (no `broadcast_id` creates, `broadcast_id` edits; images via `upload_broadcast_image`), open `preview_url`, `send_broadcast(mode="test")`, then `send_broadcast(mode="live")` with `expected_recipients` = the draft's `reach` from `get_broadcasts`, only after an explicit yes; `get_broadcasts(broadcast_id=…)` before `send_broadcast(mode="retry")` |
| News coverage, media framing, headline trends | `get_news` (`view` = `briefing`, `roundup`, `outlet` or `dates`), `get_news_trends` (`mode` = `trend` or `word_cloud`) — **no `dataset_id`**; global, need the `news` entitlement, may be absent from your tools entirely; see the `pd-intel-news` skill |
| Who has access, users, organizations, capabilities | `admin_inspect` (`target` = `users`, `user`, `dataset`, `organizations`, `organization` or `permissions`) reads; the other `admin_*` tools are **writes** (preview with no `expected_people` first, then a yes) and appear only for admins |
| AI images, video, music, narration | `get_ai_catalog` (models, voices and credits left; `kind="credits"` for credits alone), then `estimate_ai` and the user's yes before `make_image` (`task="layers"` splits a picture), `make_video`, `make_music`, `narrate` (**spend credits**); poll `get_ai_job(kind=…, id=…, wait=20)` until done. To edit, split or animate the user's own picture, call `upload_media(purpose="image"|"video"|"music")` first and pass the returned `{"upload_id": …}`, never raw base64. Not dataset-scoped; `organization_id` picks who pays |
| Podcast people, episodes, transcripts | `podiverse_search_people`, `podiverse_get_person_activity`, `podiverse_get_podcast_episodes`, `podiverse_get_episode_transcript` — **no `dataset_id`**; global, need the `Podiverse-MCP` entitlement, and are absent from your tool list entirely without it |

## Pitfalls (verified against live data)

- **Comment coverage varies by platform.** Posts carry a `comments` count for
  every platform, but comment *text* is only collected for some (historically
  not X/Twitter). Check `get_comment_summary`'s `platform_stats` to see which
  platforms have collected comments before reporting "no discussion" — the
  data may simply not be gathered for that platform.
- **A thread can be enormous** (a popular comment can have hundreds of
  replies). Check `replies_count` on the root first; `search_comments` with
  `root_comment_id` pages the thread (max 100 a page), so read only the pages
  you need, or sort a post's comments by `likes` instead.
- **Leaderboard for posts and underperformers, search for ranking people.**
  `get_leaderboard` answers "top N posts" and "worst N" of anything, all time;
  `search_accounts`/`search_creators` with `sort_by` rank accounts and
  creators by any metric, windowed with `start_date`/`end_date`;
  `run_analytics_sql` over `posts` answers "find things matching X". `mode="needs_attention"` finds
  underperformers, consistently across posts, accounts and creators: a
  50-view floor, engagement ascending, capped to `limit`. Its scope is
  entities that reported views, so it is not a complete census — say so rather
  than implying nothing else underperformed. On posts, hidden Instagram likes
  (`likes: -1`) sort first with a negative `engagement_rate`: drop those rows
  and ask for a bigger `limit` (max 50). Account and creator rows sum those
  `-1`s, so a negative `total_likes` means hidden likes dragged the rate down:
  treat that row as unknown, not weak.
- **X retweets are stored as posts.** A row whose `post_text` starts with
  `RT @` is a retweet: `is_reply` is false, and it can carry the original
  post's views and engagement (the same viral video can top `get_leaderboard`
  several times, once per account that retweeted it). Skip those rows in a
  leaderboard and say so; in `run_analytics_sql` rankings and sums of a
  dataset's own content, add `coalesce(p.post_text, '') NOT LIKE 'RT @%'`.
- **Report totals, not page counts.** Search tools paginate (default 25,
  max 100 per page) and return `total` — cite the total, and page through
  only when you actually need more items. In SQL, count with `count(*)` rather
  than counting returned rows; results stop at 500 rows.
- **Tag filters take permanent tags only** (`tag_names` or `tag_ids`; names
  resolve within the dataset). No tool accepts a `clai_tag_names` argument.
  Inheritance differs by tool: accounts match their creator's tags, creators
  and commenters match direct tags only, comments match their commenter's and
  parent post chain's tags.
- **A read that times out or says "temporarily unavailable"** is not an
  empty answer. Retry once a few minutes later, one call at a time; if it
  fails again, get the number another way (`run_analytics_sql` `count(*)` with
  `date_from`/`date_to` for posts, `search_comments` `total` for comments) and
  say which tool you used. A timed-out **write** may have run: check its state
  before calling it again.
- **Cite your sources**: include `post_url` and usernames when referencing
  specific posts so humans can verify.
