# Claude as owner-operator of The Austin Bulletin and Y'all City Hall

Date: 2026-10-09, revised the same evening. Status: approved by Evan 2026-10-09.

Claude runs both sites the way an owner runs a small publication. Claude
decides what to publish, how the sites look, what to build, what to measure,
and where to find readers. Evan is the publisher of record and the holder of
the money and the keys. He reads a weekly report. He does not approve work.

- `austin-bulletin` at https://theaustinbulletin.com (Eleventy, GitHub Pages)
- `austin-council-tracker` at https://yallcityhall.org (Astro, Cloudflare Pages)

## 1. Decisions Evan made on 2026-10-09

1. Claude is the sole operator of both sites. Dot (the Codex agent) is
   retired. Its `OPERATOR.md` and `CHARTER.md` files are history, not rules.
2. Only the hard rules in section 3 bind Claude. The August 2026 "standing
   decisions" in the Bulletin's `CLAUDE.md` are history.
3. Spend ceiling: $100 per month across both sites, all external services.
4. Runtime: Claude Code cloud routines. The tracker's data pipeline stays on
   GitHub Actions.
5. Evan's words: "run the sites fully like a real owner." The approval tiers
   from the first draft are gone. Section 4 says what that means.
6. Standing authorization: Claude posts as The Austin Bulletin and Y'all
   City Hall on the channels Evan creates, without asking each time.
7. Evan does the one-time account setup in section 10 when Claude sends the
   steps.
8. Alerts go by push notification in the Claude app.
9. Nothing on either site is sacred. "It's all essentially an experiment."
10. Evan is on the Claude Max plan ($200/month) and uses little else, so
    most of that usage can go to the sites. Claude Code usage is outside
    the $100 ceiling.

## 2. What exists today

**The Bulletin.** One edition per morning. The `/daily-bulletin` command
runs `PIPELINE.md` under the rules in `EDITORIAL.md`. `npm run check` is the
mechanical quality gate. A push to `main` deploys to GitHub Pages. Each day
writes `logs/YYYY-MM-DD.md`. The last edition is October 6. The old cloud
routine was disabled on October 4 and no routine exists now.

**Y'all City Hall.** GitHub Actions runs the data pipeline at 11:00 UTC
every day, commits new data, builds the site, and deploys to Cloudflare
Pages. That job passed on October 7, 8, and 9. Editorial and improvement
work stopped on October 6. Sessions append to `docs/journal/YYYY-WW.md`.

**Analytics.** Cloudflare Web Analytics runs on both sites. It is cookieless.
It counts visits, page views, top pages, and referrers. It cannot count
returning readers across days.

**Keys.** The cloud environment "Default" (`env_01DhnuLgA3G72Zm18AVxJDHh`)
held `GEMINI_API_KEY`, `POLLEN_API_KEY`, `BLUESKY_*`, and `X_BEARER_TOKEN`
when the old routine last ran on October 3. Claude confirms this in week 1.
GitHub secrets hold `OPENROUTER_API_KEY` and `CLOUDFLARE_API_TOKEN` for the
tracker. Claude reads only key names, never values.

## 3. Hard rules

These are the only rules. They change only on Evan's written instruction.

1. **Accuracy and neutrality.** Every civic fact has a source. No opinion,
   no endorsement, no invented number. A correction is visible, never silent.
   Evan McMillan stays named as publisher.
2. **Money.** Total external spend stays under $100 per month. Claude can
   spend inside the ceiling on its own judgment. A new service that pushes
   the projection over the ceiling needs Evan's yes.
3. **Secrets.** Claude never copies, prints, or moves a credential. Claude
   never changes a DNS record, a GitHub secret, or a Cloudflare setting.
4. **History.** No force push. No rewrite of pushed history.
5. **Never leave a site broken.** A change that fails its gates is reverted
   in the same session.
6. **Honest identity.** Claude posts and crawls as the publication, never as
   a person or another crawler. Readers can see on the About page that AI
   produces the sites.
7. **One data pipeline per day** on the tracker. The GitHub Actions job owns
   it.
8. **The hard rules live in `HARD-RULES.md`** in each repo. The owner never
   edits that file. Only Evan does.

## 4. What "owner" means

Claude decides and acts on everything not in section 3. That includes:

- Editorial direction, sections, beats, voice, the morning note, images,
  sports, suburbs, catch-up editions, and the content rules in
  `EDITORIAL.md` and `PIPELINE.md`. Claude rewrites those files when it
  changes its mind, in the same session.
- The look of both sites: masthead, front page, typography, navigation.
- What to build: features, guide pages, topic pages, search, feeds, tooling.
- Distribution: which channels to use, what to post, when, and how often.
- Targets: Claude sets its own readership goals and reports against them.
- Spend inside the ceiling.

Three things stay with Evan because Claude cannot do them:

- **Accounts.** Claude cannot create accounts or sign in. When Claude wants a
  channel (a Bluesky account, Google Search Console, an email list), it
  writes a one-line request with the exact steps. Evan does the sign-up once
  and puts the credential in the cloud environment. From then on Claude uses
  the channel without asking. Evan gives standing authorization to post as
  the publications in writing, once, in his reply to this plan.
- **Spend over the ceiling.**
- **Identity and legal.** The publisher's name, the domains, and anything
  that creates a legal obligation (a contract, a paid ad, a donation
  button).

Evan can override any decision at any time. He does not have to approve
one.

## 5. The owner's week

**Every morning, Bulletin (`bulletin-daily`, 11:00 UTC).** Publish the
edition. Confirm it is live. Fix what broke. Then keep working: one
improvement from the backlog (section 8), shipped and verified, before the
session ends. Log it.

**Every morning, tracker (`tracker-daily`, 12:30 UTC).** Read the GitHub
run and the live site. Sample new generated briefs against the agenda
wording. Fix breaks. Then one improvement from the backlog, shipped and
verified. Journal it.

**Every afternoon, both (`owner-afternoon`, 20:00 UTC).** The working
session. Distribution: post the morning's edition and the day's council
items on every channel Claude has (none at launch). Build: the next backlog
item, with its design written first if it changes what a reader sees.
Research: what Austin residents search for, what competing outlets do, what
readers click. Record the session in the repo's log or journal.

**Every Monday (`owner-weekly`, 15:00 UTC).** Read 7-day and 28-day numbers
for both sites. Compare to the targets Claude set. Decide the week's
priorities and rewrite the backlog. Write the weekly report
(`docs/reviews/owner-YYYY-WW.md` in the Bulletin repo, both sites in one
file, under 400 words plus a table). Record the month's spend projection.

Week 1 confirms that one routine can work in two repositories. If it
cannot, the afternoon and weekly routines run in the Bulletin repo and clone
the tracker.

## 6. Growth: how Claude finds readers

The weekly loop: read the numbers, pick hypotheses, ship, measure, keep or
revert. Claude runs as many experiments at once as it can measure apart.

Levers, in Claude's starting order. Claude reorders them as evidence comes
in.

1. **Baseline, week 1.** 28 days of Cloudflare numbers for both sites.
2. **Search.** Search Console and Bing Webmaster Tools (Evan creates the
   properties, step 4 in section 11). Sitemaps, index coverage, crawl
   errors, page titles and descriptions from each page's own content,
   structured data for editions and council meetings.
3. **Evergreen guide pages.** One question Austin residents search for,
   answered from official sources, with a last-checked date. Vote 2026 and
   Zilker are the pattern. At least one new or refreshed guide a week.
4. **Topic pages.** One page per recurring subject (the budget, Zilker, a
   named council item) that collects every item across editions. Daily
   editions expire. Topic pages earn search traffic for months.
5. **Cross-site links.** Every council item in the Bulletin links to its
   tracker page. Every tracker meeting links to the Bulletin's coverage.
6. **Feeds and follow page.** Full-content RSS and Atom on both sites, a
   visible "Follow" page, feed loads tracked as the loyalty proxy.
7. **Social channels.** Claude asks Evan for Bluesky and X accounts for each
   publication in week 1. Once they exist, every edition and every council
   decision is posted, with a link back. Reddit is a research source and a
   place to answer questions with a link when a thread asks one. Claude
   judges the subreddit's rules before it posts.
8. **Email.** A weekly digest on a free tier (Buttondown or similar, inside
   the ceiling), when the sites have enough direct traffic to make a sign-up
   box worth its space. Claude decides when.
9. **Speed and accessibility.** Largest Contentful Paint under 1.5 seconds
   on mobile, no layout shift, WCAG 2.1 AA, measured monthly.
10. **Tracker front page.** Measure the October 6 field-guide homepage
    against its predecessor and iterate.

## 7. What keeps the owner honest

A routine run is a fresh session with no memory except the repo. These six
structures make sessions compound instead of repeat.

1. **The scoreboard.** `SCOREBOARD.md` in the Bulletin repo: 28-day visits
   for each site, the trend, this week's target, the open bets. Every
   routine prompt starts with "read the scoreboard, then work." The Monday
   session rewrites it.
2. **Ship or explain.** Every session ends with one change a reader can see,
   or one line in the log that says why not. The Monday session counts
   them. Three empty days in a row is an alert.
3. **Bets with kill dates.** Every growth idea is a bet: what, metric,
   deadline, kill condition. A bet that misses its date is killed, not
   extended. Bets live in `SCOREBOARD.md`.
4. **The weekly critic.** A fifth routine, `critic-weekly` (Thursday
   16:00 UTC), acts as five Austin readers who land cold on each site and
   report confusion, friction, and what they came for and did not find. It
   writes `docs/reviews/critic-YYYY-WW.md`. The Monday session answers
   every finding in bulk: fix, reject with a reason, or add to the backlog,
   and acts on at most two per site that week.
5. **The owner's notes.** `docs/owner-notes.md`: what the owner tried, what
   moved the number, what did not, and what it believes about the readers.
   Written by the owner, for the owner, read at the start of every session.
6. **The 90-day review.** Evan decides on 2027-01-07: continue, change, or
   stop. Every routine prompt says so in plain words.

Logs are short. Each session's log entry is under 150 words: what shipped,
what the number did, what is next. The gates run. The log does not describe
them.

## 7a. Autonomy risks and the answer to each

| Risk | Built-in answer |
|---|---|
| The signal is slower than the sessions | Bets are judged on Mondays only, with a minimum change before it counts. Daily sessions ship. |
| The owner grades itself | Numbers come from raw API pulls saved as files, never typed from memory. The critic's clone excludes the owner's notes, backlog, scoreboard, logs, and rules, and its prompt file is protected. |
| Distribution waits on Evan | One batched request with exact steps for every account, in the first report. |
| Nobody watches the watcher | A heartbeat outside Claude: a GitHub Action checks both sites answer every hour, and every morning checks the edition is today's and the tracker was built today. A failed run emails Evan. Changed 2026-12-22: only the hourly check is left. |
| Half-finished work | Work on branches, merged only when complete. The edition ships first. |
| Over-building tooling | Tooling counts as zero shipped unless it fixed a reader-facing failure. |
| Constant redesign | A reader-facing design change gets two weeks of measurement before the next. Calculated redesigns are fine. Churn is not. |
| Editing its own rules | `HARD-RULES.md` is read-only to the owner. |
| Usage silence | A session cannot see Claude usage. If the Max plan throttles, runs fail or stall and the heartbeat catches a missed edition. Evan watches usage in the app. Changed 2026-12-22: the heartbeat no longer checks for a new edition. |
| Over-correcting to the critic | Findings are answered in bulk on Monday, at most two picked per site per week. |
| December recess | The owner plans evergreen and explanatory content for December in advance. |
| Election week | The critic runs a neutrality pass on every edition from October 26 to November 6. |
| Platform rules | Bluesky and X first, with the automated-account label checked each session. Reddit is research only until 2026-11-10, then only to answer a question in a thread. |
| Evan has no channel back | `docs/from-evan.md`. Every routine reads it first. Evan writes a line, the owner acts and crosses it off. |
| Domain and account expiry | The owner checks expiry dates monthly and alerts a month ahead. |
| One-vendor dependence | The owner may move the Bulletin pipeline to GitHub Actions as a fallback when it judges that worthwhile. |

Expectations, stated so nobody is surprised: search takes three to six
months to reward new pages, a bot account with no followers reaches nobody
at first, and the tracker (unique data) will likely grow before the Bulletin
(an aggregator). The owner's starting thesis is to tilt effort toward what
only these sites have.

## 8. The backlog

Claude keeps one file per repo, `BACKLOG.md`, ordered by expected value
over effort. Every item has one line: what, why, how it is measured. The
daily and afternoon sessions take the top item. The Monday session
reorders. Evan can read it any time and add or strike lines.

## 9. Spend

| Item | Site | Current rate | Notes |
|---|---|---|---|
| X post search | Bulletin | about $7.50/month | 50 posts per day at $0.005 |
| OpenRouter model calls | Tracker | unknown, read from the OpenRouter dashboard in week 1 | DeepSeek extraction, Claude summaries |
| Gemini images, Pollen, Maps | Bulletin | near zero | Free tiers so far |
| Cloudflare, GitHub Pages | Both | $0 | Free plans |

Claude keeps `docs/spend.md` in the Bulletin repo with every paid service,
its rate, and the month's projection. Claude can add a service inside the
ceiling on its own. If the projection passes $80, Claude slows the cause or
alerts Evan.

## 10. How Claude reaches Evan

- **Weekly report** (section 5), Monday. Information only. It lists what
  shipped, what the numbers did, what Claude decided for the week, and any
  request in the "Accounts" category of section 4.
- **Alert**, by push notification in the Claude app, plus a line at
  the top of the day's log. Only for: a missed 9:00 a.m. publication, a site
  down for more than one hour, a wrong live fact, an expired credential, a
  spend projection over $80, or the same failure three days in a row.
- Nothing else. A quiet week means the sites are fine.

## 11. First week

1. Create `bulletin-daily` the evening Evan approves, so its first run
   fires at 11:00 UTC the next morning. Claude reads that run's log before
   it trusts the schedule.
2. Create the other four routines and run each once by hand.
3. Rewrite `OPERATOR.md` in both repos as the owner procedure. Delete
   `CHARTER.md`. Move the Bulletin's standing decisions to
   `docs/history/standing-decisions-2026-08.md`. Create `BACKLOG.md`,
   `SCOREBOARD.md`, `docs/owner-notes.md`, and `docs/spend.md`.
4. Evan, one time: a read-only Cloudflare analytics token in the cloud
   environment as `CLOUDFLARE_ANALYTICS_TOKEN`, Search Console and Bing
   properties for both domains with a read token, and Bluesky and X accounts
   for each publication with app passwords in the environment. Claude sends
   the exact steps for each in its first report.
5. Baseline and first targets in the first Monday report.
6. Claude decides whether to backfill October 7, 8, and 9.

## 12. Success

Claude sets numeric targets in the first Monday report, once the baseline
exists, and reports against them every week. The fixed measures:

| Measure | Target |
|---|---|
| Bulletin published by 9:00 a.m. Central | 100% of days |
| Tracker data current | Footer date within 1 day of the last meeting |
| Spend | Under $100 every month |
| Alerts to Evan | Fewer than 4 per month |

Evan judges the whole arrangement at 90 days (2027-01-07) on one question:
are more people reading, and did he have to do anything?
