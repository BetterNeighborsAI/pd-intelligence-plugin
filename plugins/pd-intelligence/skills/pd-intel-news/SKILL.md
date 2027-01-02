---
name: pd-intel-news
description: Use for questions about news coverage and media framing in PD Intelligence — "what's the news today", the daily news briefing, "how did outlets cover X", "what did the left/right miss", media ecosystem comparison, coverage gaps, blindspots, spin, one outlet's front page, "what's trending in the news", how often a term shows up in headlines over time, the weekly news roundup, headline word clouds, which dates have a briefing, or comparing the news cycle with social media activity. Covers get_news (briefing, roundup, outlet and dates views) and get_news_trends (trend and word_cloud modes). News is global, not dataset-scoped, and needs the `news` entitlement.
---

# PD Intelligence — News Coverage

Answer "how did the media cover this, who left it out, and what is rising"
from PD's news monitoring: the daily front pages of a fixed set of outlets,
grouped into media ecosystems, with an analysis of what each featured and how
it framed it.

## This is not the social data

Two habits from the rest of PD Intelligence are **wrong here**:

- **Do not call `list_datasets`, and do not pass a `dataset_id`.** News is
  global — not dataset-scoped. None of the news tools take a dataset,
  platform, tag, account, or creator filter, because news has no relationship
  to those entities. (The one exception is a news-vs-social comparison, where
  the *social* half needs a dataset — see the workflows.)
- **Do not confuse it with the dataset's daily brief** (the `daily_summaries`
  table in `run_analytics_sql`). That brief narrates a *dataset's* social
  activity for a day. The news tools cover *news outlets*. "What happened
  today" is ambiguous — if the user means tracked posts, use the daily brief;
  if they mean the press, use these. Ask if unclear.

## Access

Both tools need the user-global `news` entitlement, separate from MCP access
to any dataset. Being an admin does not grant it.

Two ways this shows up, and both mean the same thing:

- **The tools aren't in your available tools at all** — they're filtered out
  for users without the entitlement. This is the usual case.
- **Calling one errors** with `No MCP access to news (missing 'news'
  entitlement)`.

Either way: tell the user they need the `news` entitlement enabled and stop.
Don't retry, don't work around it, and don't substitute a web search while
implying the result came from PD.

## Which tool when

| Question | Tool |
|---|---|
| What's the news / how was an event covered on one day | `get_news(view="briefing", briefing_date?)` |
| Which days have a briefing | `get_news(view="dates", limit=30)` — newest first, `limit` 1–90 |
| Which outlets and ecosystems are monitored | `get_news(view="outlet")` with no `slug` |
| What one outlet put on its front page, and how | `get_news(view="outlet", slug, briefing_date?)` |
| The week in review | `get_news(view="roundup")` — no other arguments, latest week only |
| What's rising in headlines, or how often a term appears day by day | `get_news_trends(mode="trend", terms?, days=14 (1–30), briefing_date?, headlines="all")` |
| Which words a scope uses, or uses more than everyone else | `get_news_trends(mode="word_cloud", scope="all", method="frequency", days=1, briefing_date?, headlines="all")` |

Every date argument is `YYYY-MM-DD` and optional — omit it for the latest
briefing, which is almost always what you want.

## Shared vocabulary

- **Ecosystems.** `get_news(view="briefing")`, `get_news(view="roundup")`, `get_news_trends(mode="trend")`
  and `get_news(view="outlet")` with no `slug` return an `ecosystems` registry:
  `[{id, label, short_label, color, emoji}]` (`get_news(view="dates")`,
  `get_news_trends(mode="word_cloud")` and `get_news(view="outlet")` with a `slug` do not). Read
  names from it — never hardcode them — and use its `label` values in write-ups so your names match
  the product's. The `id`s are what `coverage`, `by_ecosystem` and
  `ecosystem_breakdown` are keyed on, and what `scope` accepts.
- **Outlets.** Get slugs from `get_news(view="outlet")` with no `slug`; it returns
  `{briefing_date, ecosystems, outlets: [{slug, name, ecosystem_id, url,
  has_analysis, has_screenshot}]}`. Never guess a slug — an unknown one
  returns `{available: false}`, which is indistinguishable from "no analysis
  that day".
- **Briefing days, not calendar days.** `days` counts *briefing* days, and
  `get_news(view="dates")` has gaps, so a 7-day window can span more than seven
  calendar days. Read the `dates` array in the response and report the window
  it actually covers.
- **`headlines: "primary"`** restricts to top-of-page stories; `"all"` (the
  default) includes everything on the front page. Use `primary` when the
  question is about what outlets led with.

## The tools in detail

### `get_news(view="briefing")` — one day, event by event

| Field | What it is |
|---|---|
| `briefing_date` | The date actually resolved. Empty string if nothing exists |
| `available` | Whether a briefing exists for that date |
| `overall_summary` | The day's cross-ecosystem summary |
| `events` | `[{event_name, coverage: [...]}]` — the day's events |
| `gaps_and_overlaps` | The pipeline's own observations, as strings |
| `markdown` | Full human-readable briefing |
| `ecosystems` | The registry |

Each event's `coverage` has **one entry per ecosystem**, in registry order:
`{ecosystem_id, covered, text}`. When `covered` is false, `text` is null.

### `get_news(view="outlet")` — one front page

With a `slug`, returns the outlet's `headlines` (each with `text`,
`prominence` of `primary`/`secondary`/`tertiary`, `associated_imagery` and
`position_description`), `total_headline_count`, and an analysis of the page:
`overall_visual_impression`, `visual_analysis`, `agenda_setting` (including
`marginalized_or_absent_topics`), `dominant_narratives`, `emotional_valence`
and `target_audience_signals`.

The headlines are observations. **Everything after them is a model-generated
reading of the page** — attribute it ("the outlet analysis characterizes the
page as alarming") rather than stating it as fact.

**Check the capture before reading the analysis.** `has_analysis: true` does
not mean the front page was read. A capture can be a bot-block or paywall
page: one or two headlines such as "You have been blocked…", a low
`total_headline_count`, and an analysis that describes the block page (its
`marginalized_or_absent_topics` then says all news is absent). Treat that
outlet as not captured that day: leave it out of gap findings, and say which
outlet was missing.

`has_screenshot` means the product holds a screenshot; no MCP tool returns
it. Point the user to the News page in the app.

### `get_news(view="roundup")` — the latest week

Takes no arguments and returns **only the latest week** — there is no way to
request an earlier one. Check `available` first. Fields: `period_start`, `period_end`,
`days_with_data`, `total_headlines`, `total_outlets`, `week_in_one_sentence`,
`issues` (sorted by `total_prominence`, each with an `ecosystem_breakdown` and
`events` carrying `peak_date` and `days_covered`), `ecosystem_narratives`,
`most_divergent_event`, `strategic_memos`, and the registry.

- `ecosystem_breakdown` is **sparse**: an ecosystem that gave an issue no
  prominence is simply absent. Absent means zero — and that absence is often
  the finding.
- Some text fields — an event's `summary`, an ecosystem's `sentiment_summary`
  or `framing_patterns` — can come back as empty strings. Empty means the
  pipeline did not write one. Say nothing about it rather than filling it in.
- `strategic_memos` are the pipeline's own strategic recommendations —
  opinion, not measurement. Include them only when the user asks, and
  attribute them to the roundup.

For any week other than the latest, build it yourself from daily briefings:
`get_news(view="dates")` for the range, then `get_news(view="briefing")` per day.

### `get_news_trends(mode="trend")` — the term × day matrix

Two modes:

- **Discovery** (omit `terms`): the `top` terms (default 20, max 25) that the
  newest `recent_days` (default 3) use more than the rest of the window,
  ranked by `trend_score` = count × log2 lift. Two-word phrases by default;
  `bigrams: false` for single words.
- **Tracking** (`terms`: up to 25 words or phrases): whole-word,
  case-insensitive match on headline text. `trend_score` is null.

Returns `{available, discovered, dates, total_headlines, terms, ecosystems}`.
`dates` runs oldest first, and every per-day list is aligned to it. Each term
row is `{term, trend_score, total, daily, by_ecosystem}`.

- **Normalize before comparing days.** Headline volume varies day to day.
  `total_headlines` is a per-day list aligned to `dates`, and it follows the
  `headlines` filter (`primary` counts only top-of-page stories, a small subset). Divide `daily`
  by the same call's `total_headlines`, day by day, for a share of the day's
  headlines; never mix a `primary` count with an `all` denominator.
- **`by_ecosystem` is sparse** — an ecosystem that never used the term is
  omitted, not listed with zeros.
- **Discovery surfaces noise too**: names from a single story, a phrase that
  appeared five times. Check `total` and read the underlying headlines
  (`get_news(view="outlet")`, or the day's briefing) before calling it a trend.
- **Discovery splits one story into overlapping phrases** ("jensen huang",
  "jensen huang's", "huang's return"). Merge them into one story before
  ranking or counting trends, and don't add their totals: the same headline
  is counted under each phrase.

### `get_news_trends(mode="word_cloud")` — weighted headline words

`scope` is `"all"`, an ecosystem `id`, or an outlet `slug`. `method` is
`"frequency"` (most used) or `"distinctive"` (words this scope uses at least
twice and more than the other outlets). One outlet on one day often has too
few headlines for `"distinctive"` and returns no words: use `days: 7`. `days` is `1` or `7` only. Returns
`{briefing_date, available, dates, scope: {id, label, color}, headline_count,
words: [{text, weight}]}`.

- `"distinctive"` with `scope: "all"` is an error — there is nothing to be
  distinctive against.
- Size by `weight`. Don't rely on a per-word `count` being present.
- Check `headline_count` before reading anything into a cloud. One day of
  `primary` headlines for a single ecosystem can rest on a handful of
  headlines; widen to `days: 7` or `headlines: "all"` if it does.
  `available: true` with an empty `words` list means the scope had too few
  headlines to weigh, not that it used no words: widen the same way.
- To compare ecosystems, call once per ecosystem with `method: "distinctive"`
  and set the clouds side by side, each in its scope's `color`.
- Words come from everything on the front page, so non-news sections
  (horoscopes, sports, entertainment) show up. Outlets publishing in other
  languages produce words in those languages. Don't read either as a news
  finding.

## Workflows

1. **"What's the news?"** — `get_news(view="briefing")` with no date. Check
   `available`, lead with `overall_summary`, and name the `briefing_date`.
   When the user just wants to read it, hand them `markdown` rather than
   paraphrasing it into something worse.
2. **"How was X covered?"** — find the matching `event_name` in the briefing's
   `events` and walk its `coverage` per ecosystem, quoting `text`. For depth,
   `get_news(view="outlet")` on outlets in the ecosystems that matter shows placement
   and prominence. For how coverage moved over time, `get_news_trends(mode="trend")` with the
   event's key terms.
3. **Gaps and blindspots** — the asymmetry is the finding. `covered: false` in
   a briefing, an ecosystem absent from a roundup's `ecosystem_breakdown`, and
   an outlet's `marginalized_or_absent_topics` are all data. Say explicitly
   which side left it out. `gaps_and_overlaps` is the pipeline's own analysis —
   use it, attributed as the briefing's observation. Before calling an
   ecosystem's silence a blindspot, check its outlets were captured that day
   (`get_news(view="outlet")` per outlet; see the capture check above): a blocked
   outlet also thins that ecosystem in `get_news_trends(mode="trend")` `by_ecosystem` and the
   roundup's `ecosystem_breakdown`.
4. **The week in review** — `get_news(view="roundup")` for the latest week, and state
   its `period_start`–`period_end`: the latest roundup can end days before the
   newest briefing. If the user means the last seven days and `period_end` is
   older, or wants any other week, assemble it from daily briefings.
5. **"What's trending?"** — `get_news_trends(mode="trend")` in discovery mode, then confirm
   the top terms against the actual headlines before presenting them.
6. **News vs social** — the news tools and the social data do not join, so
   line them up **by date**:
   1. `get_news_trends(mode="trend")` with `terms` over the window — note the `dates`.
   2. `list_datasets`, then for the same terms and dates `run_analytics_sql`
      on `posts` (`strip_accents(post_text) ILIKE '%term%'`, the term typed
      without accents: plain `ILIKE` misses "Ábrego García" when searching
      "abrego garcia", which loses Spanish-language posts), with the window passed as the
      `date_from`/`date_to` arguments. Group on the Eastern Time day,
      `CAST(timezone('America/New_York', p.post_timestamp) AS DATE)`, not
      `CAST(post_timestamp AS DATE)`: the window is ET days but
      `post_timestamp` is UTC, so a plain cast moves evening posts to the
      next day and adds a bucket past `date_to`, which can flip who led.
   3. Compare timing: did headlines lead posts, or the reverse?

   Say that the connection is your inference from timing, not a relationship
   in the data. Headline matching is whole-word; `ILIKE` is substring, so the
   two counts are not measured identically. Posts with no `post_text` (common
   on Instagram and TikTok) cannot match, so the social count is a floor.

## Dates, and `available: false`

- **Find valid dates with `get_news(view="dates")`** before asking for a specific
  day. Coverage has gaps, so a requested date may simply have no briefing.
- **Date validation is inconsistent across the tools.** `get_news(view="briefing")`
  and `get_news(view="outlet")` answer a malformed or missing date with a quiet
  `available: false`. **`get_news_trends(mode="trend")` does worse**: given a malformed
  `briefing_date` it returns `available: true` for the *latest* days, ignoring
  the date, and it silently caps `days` above 30 at 30 — a real answer for the
  wrong window. Always send `YYYY-MM-DD`, and check that `dates` is the window
  you asked for before quoting a trend.
- When a date comes back unavailable, check `get_news(view="dates")` and report the
  nearest dates that do exist.

Never say "there was no news that day". Say "no briefing was published for
that date; the nearest available are …".

## Analysis standards

- **Coverage is not sentiment.** The tools describe *framing* — how an event
  was presented and by whom. Don't convert it into a sentiment score or claim
  to know what audiences felt.
- **Quote the framing, per ecosystem.** A claim that ecosystems diverged needs
  their actual `text` or headlines side by side, not your summary of the
  divergence.
- **Prominence is not volume.** One primary headline on a front page outweighs
  several tertiary ones. Say which you are counting.
- **Small counts are small.** A term that appears in five headlines across a
  week is a mention, not a trend. State totals and the denominator
  (`total_headlines`).
- **One day is one day.** Don't generalize an outlet's or ecosystem's posture
  from a single briefing; for a pattern, use a window and say how many days it
  covers.
- **Model-generated fields are readings, not facts.** Summaries, narratives,
  valence, audience signals and memos are all the pipeline's interpretation.
  Attribute them.
- **Say which date or window you're reporting.** "The latest briefing" is
  worthless in a document read next week.

## Pitfalls

- **Briefings are cached briefly upstream**, so a just-published briefing may
  take a few minutes to appear. If a user insists today's exists, that's the
  likely reason — not a bug worth chasing.
- **News does not join to posts, accounts, creators, or tags.** No linkage, no
  tag inheritance, no article-to-post mapping. Any comparison is two pulls
  lined up by date.
- **Don't bulk-pull news.** Responses are small and unpaginated.
  `pd-intel-bulk-pull` is for posts and comments and has nothing to do with
  this. Outlet pages are the heaviest responses, so for many outlets across
  many days, be selective — start from the briefing or the trend and pull only
  the outlets and days the question needs.
