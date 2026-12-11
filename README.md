# Daily newsroom — a ranked RSS brief for n8n that survives a bad API day

An n8n workflow that reads a few RSS feeds every morning, removes what you already
read, ranks the rest with one model call, and emails a short brief. When the model
call fails, it still sends the brief using a deterministic ranking instead of dying.

- 20 working nodes, no community nodes required
- n8n 1.x and 2.x (built against 2.x)
- Workflow file: [`rss-newsroom.n8n.json`](rss-newsroom.n8n.json)

## The three problems this is built around

Almost every "RSS → AI summary → email" template breaks in the same three places:

1. **The same story arrives from three feeds** and gets summarised three times.
2. **The model returns prose instead of JSON** once a week, and the whole run dies.
3. **A feed goes down** and you get a silent half-empty digest, or nothing at all.

What this version does about them:

| Problem | Handling |
| --- | --- |
| Duplicate stories | The link is canonicalised (scheme, `www`/`m`/`amp` host, every query parameter, trailing slash) and keyed; a second key from the normalised title catches the same story syndicated under another link. Both keys are checked across feeds and across runs — the last 30 days of sent keys live in workflow static data |
| Model returns prose or partial JSON | Every field is validated. A missing or too-short summary is rebuilt from the feed excerpt and the run is marked `ai-repaired` |
| The model moves the whole score scale | The score is a deterministic baseline (recency, source, keywords) plus a delta the model may move by at most ±20. A different prompt or model cannot reorder the day on its own, and a failed call is just delta 0 |
| Model call fails entirely | The run continues on the same baseline with delta 0, marked `fallback`, and the third consecutive fallback day flags itself in the subject and body. The email still goes out |
| A fixed score threshold is wrong on most days | Selection is a low floor plus a percentile cut inside the batch, so a quiet day still surfaces its best one or two and a spike day does not flood the email; the cut, median and p90 are printed per run |
| Feed down | Retried three times; if it still fails, the other feeds run and the email header names the missing feed |
| All feeds down | Slack alert, run logged as `empty`, no email |
| Nothing new since yesterday | No email; a row with `status = empty` is written to the run log |
| Email send fails | Links are **not** committed to the sent list, so the next run retries them instead of dropping the news |

## What changed in v3 (2026-12-11)

v3 came out of the comments on the launch post, which is why each row below names the
node that carries it.

| Change | Node | What it actually does |
| --- | --- | --- |
| Canonical link key + title key | Build candidate list | `canonicalUrl()` drops scheme, `www`/`m`/`amp` host, the **whole** query string, `/amp`, `/index.html` and the trailing slash, then the normalised title (lowercase, punctuation to space, first 60 chars) is checked as a second key. `run.title_dupes_dropped` says how many that second key caught |
| Baseline + bounded delta | Build candidate list, Pack AI request, Parse and rank | The baseline is 0-100 from recency, source and keyword hits, computed once. The model returns `delta` in -20..20 with a one-sentence reason and never an absolute score; `clampDelta()` drops anything out of range or non-numeric to 0 |
| Floor + percentile cut | Parse and rank, Fallback rank | `k = max(1, ceil(n × percentile_cut / 100))`, the k-th score is the cut, and a story must clear both the cut and `score_floor`. On a two-story quiet day that keeps one instead of none; ties are kept and then capped by `max_items` |
| Consecutive fallback counter | Fallback rank, Compose email | The counter lives in static data, resets only on a run that had model ranking, and from the third consecutive fallback the subject starts `[model down 3x]` and the body says the ordering is the baseline only |

Still open, and on purpose: the 30-day key list and the fallback counter are still
workflow static data. `getWorkflowStaticData('global')` sits inside the workflow
definition, so a manual test run and the scheduled run do not share it, and two
overlapping executions in queue mode can both read the pre-send state. The fix (a
row per canonical key in the run log, state written before the send) needs a Sheets
node in front of the send, which changes the canvas — that is the next release, not
this one.

## How it works

```
Daily 07:00 ─┬─ Feed 1 ─┐
             ├─ Feed 2 ─┼─ Build candidate list ─ All feeds down? ─┬─ yes → Slack alert
             └─ Feed 3 ─┘        │                                └─ no  → Anything new? ─ no → Mark skipped → run log
                                 │                                                  └─ yes
                                 └─ Pack AI request ─ AI rank and summarize ─ Parse and rank ─┐
                                                          │ (on error)                       │
                                                          └────────── Fallback rank ─────────┴─ Compose email
                                                                                                ├─ Anything urgent? → Urgent ping (Slack)
                                                                                                ├─ Send digest (Gmail)
                                                                                                └─ Summarize run → Archive run (Google Sheets)
```

The model gets the whole day's candidates in **one batched call**, not one call per
story: cheaper, and no rate-limit roulette.

## Install

### 1. Import

n8n → **Workflows** → **Import from File** → `rss-newsroom.n8n.json`.

### 2. Config

Open the **Config** (Edit Fields) node:

| Field | Default | What to put |
| --- | --- | --- |
| `feed_1` … `feed_3` | TechCrunch, The Verge, BBC Technology | any public RSS/Atom URL |
| `feed_1_label` … `feed_3_label` | TechCrunch, The Verge, BBC Technology | source line shown in the email |
| `window_hours` | `24` | how far back a story may be |
| `max_items` | `8` | stories in the email after ranking |
| `breaking_score` | `80` | score at or above this goes to **Needs action** and pings Slack |
| `score_floor` | `45` | nothing below this is mailed, whatever the cut says |
| `percentile_cut` | `20` | keep the top 20 percent of the batch (at least one story) |
| `model` | `gpt-4.1-mini` | any chat-completions model with JSON mode |
| `digest_title` | `Daily signal` | email heading |
| `digest_footer` | … | legal or editorial footer |
| `recipient_email` | `you@example.com` | where the digest goes |
| `slack_channel` | `#newsroom` | used by the two Slack nodes |

### 3. OpenAI credential

Create a **Header Auth** credential:

- Name: `Authorization`
- Value: `Bearer sk-...`

Open **AI rank and summarize** → Credential → select it. The key is never written into
a node parameter, so the workflow stays shareable.

### 4. Gmail

Open **Send digest** → create or select a Gmail OAuth2 credential. The account you
connect is the sender.

### 5. Google Sheets run log

1. Create a spreadsheet and a sheet named `runs`.
2. Paste this header row into `A1`:

```
date	status	feeds_ok	feeds_failed	new_count	sent_count	breaking_count	top_1	top_2	top_3	ai_status	errors
```

3. Open **Archive run** → select the document and sheet. The column mapping is already filled in.

`status` is `sent` or `empty`. `ai_status` is `ai`, `ai-repaired`, `fallback` or `skipped`.
**Archive run** maps those twelve columns and drops anything else, so the row also carries
`score_cut`, `score_median`, `score_p90` and `candidates` (visible in the execution output).
Add those as columns in the sheet and to the node mapping if you want the distribution
logged per run.

### 6. Slack (optional)

Pick a channel in **Feed down alert** and **Urgent ping**, or disable both nodes.
Nothing else depends on them.

### 7. First run

1. Press **When clicking Test**.
2. Check the email in the recipient inbox, not just the green execution check.
3. Look at the new row in `runs`: `feeds_ok` should be `3`, `ai_status` should be `ai`.
4. Activate the workflow. **Daily 07:00** uses the instance timezone.

## Customisation

- **More feeds** — copy an RSS node, add `feed_4` to Config, and add one line to the
  feed list at the top of **Build candidate list** (the names there must match your RSS
  node names).
- **Different reader** — edit `breaking_score` and the tier names in **Compose email**.
- **Weekly instead of daily** — change the schedule rule; set `window_hours` to `168`.
- **No Sheets** — disable **Archive run**. The sent list still lives in workflow static data.
- **Different delivery** — swap **Send digest** for Telegram, Slack or an HTTP request.
  The plain-text and HTML bodies are both produced by **Compose email**.

## Limitations

- Only what the feed publishes is read. Paywalled or JavaScript-rendered pages give you
  the feed excerpt only.
- Summaries inherit the quality of the excerpt; the workflow never fetches the article body.
- The sent list is workflow static data: per instance, per workflow, and it resets if you
  re-import the file or clear static data. Two overlapping executions can race it; a
  Sheets-backed state row is the next change (see v3 above).
- Static data is not encrypted. It stores the two keys per story (canonical URL, normalised
  title), never story text.
- Ranking is one model's judgement. Treat **Needs action** as a reading order, not advice.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `Cannot read properties of undefined (reading 'json')` in a Code node | A node was renamed. Names in **Build candidate list** must match the RSS nodes |
| Email arrives empty | `window_hours` too small for slow feeds, or every link was already sent. Clear the workflow's static data to test |
| `401` from OpenAI | Header Auth value missing the `Bearer ` prefix |
| Sheet append fails on first run | Sheet name is not exactly `runs`, or the header row is missing a column |
| Slack node error | The bot must be in that channel; use the channel picker, not a typed name |

## Files

```
rss-newsroom.n8n.json   the workflow (import this)
README.md               this guide
LICENSE                 MIT
```

Tested by importing into n8n 1.x/2.x and running the stored Code-node logic against
fixtures (dedupe, 30-day history, AI repair and fallback, HTML escaping, empty run,
commit-after-send). Live credentials and real model responses are not included.

## License

MIT — see [LICENSE](LICENSE).

---

More free n8n templates and operating notes: [OpsStack Guide](https://whdgus1021-png.github.io/opsstack-guide/?utm_source=github&utm_medium=readme&utm_campaign=n8n_v2) — plan limits and real prices for n8n Cloud vs self-hosted, Zapier and Make.

### Also from OpsStack Lab

- [geocheck-ci](https://github.com/whdgus1021-png/geocheck-ci) — AI-search readiness as a CI check: if you publish this digest to a page, it fails the build when robots.txt, llms.txt or JSON-LD regress (free, MIT).
- [GEO Check](https://whdgus1021-png.github.io/geo-check/) — the same checks in a browser tab, free, with fix snippets.
- [PyoHanjang](https://addons.mozilla.org/addon/%ED%91%9C%ED%95%9C%EC%9E%A5-%EC%9B%B9-%ED%91%9C%EB%A5%BC-%EC%97%91%EC%85%80%EB%A1%9C/) — a browser add-on that turns a web table (this workflow's run log, for instance) into Excel with merged cells intact.
