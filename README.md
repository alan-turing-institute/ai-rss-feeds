# AI RSS Feeds

This project generates RSS 2.0 feeds for AI news/blog sites that do not publish feeds directly.

You can import all of these feeds into your RSS reader with this [feeds.opml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds.opml) file.

Or you can import selected feeds by copying the URL of the XML files in the below table.

## Feeds

| Name | File |
|---|---|
| [AI RSS Feeds News](#news) | [feeds/ai-rss-feeds-news.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/ai-rss-feeds-news.xml) |
| [Ai2 News (Allen Institute for AI)](https://allenai.org/news) | [feeds/allenai-news.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/allenai-news.xml) |
| [AISI Blog (AI Security Institute)](https://www.aisi.gov.uk/blog) | [feeds/aisi-blog.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/aisi-blog.xml) |
| [Anthropic News](https://www.anthropic.com/news) | [feeds/anthropic-news.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/anthropic-news.xml) |
| [Anthropic Research](https://www.anthropic.com/research) | [feeds/anthropic-research.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/anthropic-research.xml) |
| \* [The Batch](https://www.deeplearning.ai/the-batch/) | [feeds/the-batch.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/the-batch.xml) |
| \* [CETaS Analysis (Alan Turing Institute)](https://cetas.turing.ac.uk/research-and-analysis/analysis) | [feeds/cetas-analysis.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/cetas-analysis.xml) |
| \* [CETaS Research (Alan Turing Institute)](https://cetas.turing.ac.uk/research-and-analysis/research) | [feeds/cetas-research.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/cetas-research.xml) |
| [Claude News](https://claude.com/resources/articles) | [feeds/claude-news.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/claude-news.xml) |
| [Cohere Blog](https://cohere.com/blog) | [feeds/cohere-blog.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/cohere-blog.xml) |
| [Cosine Blog](https://cosine.sh/blog) | [feeds/cosine-blog.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/cosine-blog.xml) |
| [Mila News (Quebec AI Institute)](https://mila.quebec/en/news) | [feeds/mila-news.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/mila-news.xml) |
| [Mistral News](https://mistral.ai/news) | [feeds/mistral-news.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/mistral-news.xml) |
| [SpaceX SI News](https://spacexsi.com/news) | [feeds/spacex-ai-news.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/spacex-ai-news.xml) |
| [TLDR AI](https://tldr.tech/ai/archives) | [feeds/tldr-ai.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/tldr-ai.xml) |
| \* [Turing Blog (Alan Turing Institute)](https://www.turing.ac.uk/blog) | [feeds/turing-blog.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/turing-blog.xml) |
| \* [Turing News (Alan Turing Institute)](https://www.turing.ac.uk/news) | [feeds/turing-news.xml](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/turing-news.xml) |

\* These feeds are currently broken and not updating.

## News

Subscribe to [AI RSS Feeds News](https://raw.githubusercontent.com/alan-turing-institute/ai-rss-feeds/refs/heads/main/feeds/ai-rss-feeds-news.xml) to get these updates in your RSS reader.

- 8 Dec 2026: SpaceX AI News renamed SpaceX SI News and moved: x.ai/news now redirects to spacexsi.com/news, so the feed scrapes the new site. Item links have changed, so your reader may show older posts as new once.
- 15 Oct 2026: Marked Turing News feed as broken.
- 8 Oct 2026: Added the AI RSS Feeds News feed, carrying the news below.
- 8 Oct 2026: Added Claude News feed, replacing the deprecated Claude Blog feed (claude.com/blog now redirects to claude.com/resources/articles). The old `feeds/claude-blog.xml` remains but will no longer be updated.
- 1 Oct 2026: Marked Turing Blog, CETaS Research and CETaS Analysis feeds as broken.
- 28 Aug 2026: Added CETaS Analysis, CETaS Research and Cosine Blog feeds.
- 25 Aug 2026: Added SpaceX AI News feed.
- 14 Jul 2026: Fixed Turing Blog feed.
- 6 Jul 2026: Marked The Batch feed as broken.
- 26 May 2026: Marked Turing Blog feed as broken.
- 14 Apr 2026: Added Cohere Blog and Mistral News feeds.
- 10 Apr 2026: Initial release, with feeds for AISI Blog, Ai2 News, Anthropic News, Anthropic Research, Claude Blog, The Batch, Mila News, Turing Blog, Turing News, and TLDR AI.

## Developer Guide

### Generate Feeds

Use the generator script:

```bash
uv run python generate_feeds.py
```

Generated feed files are written to `./feeds`.

By default all feeds are generated, but you can specify which to generate:

```bash
uv run python generate_feeds.py aisi-blog allenai-news
```

Options:

- `--no-cache`: disable Scrapy HTTP cache for that run
- `--skip-unchanged`: skip writing a feed file if its only change would be `lastBuildDate`

The scheduled GitHub Actions workflow uses `--skip-unchanged`, so it does not create a commit when feeds are otherwise unchanged.

### Validation and Failure Behavior

Feed generation is fail-fast.

- If the source URL does not return HTTP 200, that spider raises an error.
- If `item_container_selector` matches nothing, that spider raises an error.
- If too few items are extracted, that spider raises an error.

Each spider enforces `min_item_count` (default 1; set a sensible per-feed floor in `feeds.toml`, roughly 75% of the usual item count).

This prevents silently writing empty or unexpectedly tiny feeds when page markup changes.
`uv run python generate_feeds.py` exits with a non-zero status if any spider errors.

### HTTP Cache

Scrapy HTTP cache is enabled by default in `src/settings.py`.
Use `uv run python generate_feeds.py --no-cache` to disable cache for a single run.

To refresh cached source pages, delete:

```bash
rm -rf .scrapy/httpcache
```

### Bot-Protected Sources

Some sources sit behind bot protection that scores the TLS and HTTP/2
fingerprint of the client rather than its request headers. Scrapy uses Python's
TLS stack, so these return HTTP 403 no matter which headers are sent, and no
selector work can get past it.

Such a feed can opt in to being fetched through `curl_cffi`, which reproduces a
real browser's fingerprint:

```toml
impersonate = "chrome"
```

This is handled by `ImpersonateDownloaderMiddleware` in `src/middlewares.py`,
registered after Scrapy's `HttpCacheMiddleware` so cache hits still avoid the
network. Feeds without `impersonate` are fetched by Scrapy as normal.

Note that a datacenter IP (such as a GitHub Actions runner) may still be blocked
even with a matching fingerprint, so a feed that works locally can fail in CI.

### Add A New Feed

1. Add a new `[feeds.<feed-key>]` table in `feeds.toml`.
2. Set required fields for HTML feeds:
	- `feed_title`
	- `source_url`
	- `item_container_selector`
	- `item_title_selector`
	- `item_link_selector`
3. For feeds backed by embedded JSON (Next.js `__NEXT_DATA__`/Flight data and/or JSON-LD `<script type="application/ld+json">` blocks), set:
	- `format = "json"`
	- `item_container_selector` as a jq query returning item objects, evaluated independently against every JSON blob found on the page (for example `.. | objects | select(._type == "post") | .` or `.. | objects | select(has("posts")) | .posts[]`) — matches from different blobs are unioned, and items with the same resolved link are deduped, keeping whichever record has the later date (first-seen wins on a tie, so scan order matters if one source has richer fields)
	- `item_title_selector`, `item_link_selector`, and optional `item_date_selector` / `item_description_selector` as jq queries scoped to each item; use `//` to fall back across differently-shaped sources (for example `.title // .headline`)
4. Set optional fields as needed:
	- `item_date_selector`, `item_date_regex`, `item_description_selector`, `feed_description`, `language`
	- `item_guid_is_permalink`, `min_item_count`
	- `impersonate` (see [Bot-Protected Sources](#bot-protected-sources))
	- save a local source snapshot in `snapshots/` and develop selectors against that copy
	- comments above the feed table to keep source/structure notes alongside selectors
5. Add the new feed entry to the table above, keeping it sorted by name (below AI RSS Feeds News, which stays at the top).
6. Run `uv run python generate_feeds.py` and verify output in `feeds/`.
7. Run `uv run python generate_opml.py` to regenerate `feeds.opml`.
8. Announce it in the [News](#news) section and in `feeds/ai-rss-feeds-news.xml` (see below).

### Maintain The News Feed

`feeds/ai-rss-feeds-news.xml` is written by hand, not generated, and is not in `feeds.toml`. It mirrors the [News](#news) section, so whenever a news line is added there, add a matching `<item>` at the top of the feed:

- `title`: short; name the feed(s) if only one or two are affected (e.g. "Added Cohere Blog and Mistral News", "The Batch broken"), otherwise summarise (e.g. "Three new feeds").
- `description`: slightly more detail, e.g. the names and filenames of the feeds affected. Written as HTML inside `<![CDATA[...]]>`: feed names in `<b>`, filenames as `<a>` links to their raw GitHub URLs.
- `guid` (`isPermaLink="false"`): unique and never changed, e.g. `2026-10-08/claude-news`.
- `pubDate`: the date of the news, in RFC 822 format.
- No `link`: readers that follow item links show the whole README instead of the description.

Also bump the channel's `lastBuildDate`.
