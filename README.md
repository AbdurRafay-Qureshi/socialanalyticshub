# Social Analytics Hub

**Public audience intelligence, without the spreadsheet funeral.**

Paste a YouTube channel and get a dashboard. Reddit community analytics is coming soon.

> Live at **[socialanalyticshub.app](https://socialanalyticshub.app)** — no login, no setup, no API keys on your side.

---

## Why this exists

Public platforms like YouTube and Reddit are full of useful signal — and almost none of it is easy to read in one place.

YouTube's own studio is built for creators looking at *their own* channel. Reddit's native tools barely exist. Third-party suites bury basic insights under a paywall, a 14-day trial, a sales call, and a dashboard that takes ten minutes to load.

If you're a creator sizing up your niche, a marketer scoping a campaign, a founder testing demand, or just a curious person who wants to know why a video blew up — there's no clean, instant way to look at a channel or subreddit and answer "is this actually working?"

That's the gap this tool fills. One search box. Paste a link. Get a clean dashboard. Done.

---

## What it actually does

Social Analytics Hub gives you a deep YouTube channel dashboard today, with a matching Reddit community dashboard landing soon — both running off the same search-first interface.

You don't pick a plan. You don't sign up. You don't connect an account. You paste a public link and the dashboard renders. The recent searches stay in a dropdown at the top so you can bounce between channels without retyping anything.

Every chart, KPI, and table updates together when you change a filter. Pick a date range, narrow to a category, and the entire dashboard recalculates in front of you. No reload, no extra fetch — the data is in your browser, so filtering is instant.

---

## The YouTube dashboard

This is the deepest surface in the app. It's built around four ideas: **what's the channel doing**, **which videos are working**, **when is the channel posting**, and **what does the signal across all of it say**.

### What's the channel doing

The header carries the channel name. Below it, a KPI strip shows the numbers people actually want — subscribers, total views, total videos, average views per video, average likes, average comments, and the headline engagement rate. Underneath, a full-width **Performance over time** chart plots every video on a views axis. Hover any point and you get the title, upload date, likes, comments, engagement, and video length in a clean tooltip. Long titles scroll inside the tooltip so nothing gets clipped.

To the right of the performance chart sits an **engagement card stack** — like rate, comment rate, view-to-subscriber ratio, and recent-vs-lifetime averages — so you can see at a glance whether the channel is heating up or cooling off.

### Which videos are working

The **Top Videos** tab ranks the channel's strongest content. Thumbnails, titles, headline metrics, and a one-click jump straight into the Data Table for the full breakdown. If a video catches your eye, it'll be highlighted in the table when you land there.

The **Data Table** itself is the full, searchable, sortable list of every video — views, likes, comments, duration, engagement — with the same filters honored as the rest of the dashboard. Treat it like the spreadsheet you'd otherwise have to build yourself.

### When is the channel posting

The **Upload Schedule** tab shows when the channel actually publishes — a day-of-week by hour-of-day matrix. The hotter cells are the busier slots. Pair this with the Insights tab's "best upload times" to see not just *when* they post but *when their posts actually perform best* — those are often different.

### What does the signal say

The **Insights** tab is where it gets interesting. It's a six-card surface that turns scattered metrics into patterns:

- **Growth timeline** — view trajectory over time, with a toggle between full-history view and this-year view.
- **Best upload times** — engagement performance by day and hour, so you can see when the audience is actually showing up.
- **Video length impact** — does this channel do better with shorts, mid-length videos, or long-form? The chart answers that in seconds.
- **Engagement heatmap** — the density of high-engagement uploads across the calendar.
- **Performance matrix** — videos plotted by views vs. engagement, so you can spot the "high views, low engagement" duds and the "low views, high engagement" hidden gems.
- **Yearly upload heatmap** — a GitHub-contribution-style calendar of every upload, so consistency (or the lack of it) jumps out immediately.
- **AI summary — coming soon** — the card is wired in and visible in the Insights row. When it ships, it'll read all of the above and write you a plain-English brief: what the channel is doing right, where the momentum is going, where the gaps are.

There's also a **Predictions** tab reserved for forecasting and scenario testing — what happens if the channel ships more 12-minute videos? More uploads on Tuesdays? That tab is a stub right now while the prediction model is being built; the dashboard tells you so directly when you open it.

---

## The Reddit dashboard — coming soon

Reddit is the next platform on the roadmap. The dashboard is in active build but not live for users yet. When it ships, you'll get the same search-first flow as YouTube — paste a subreddit (`r/...`) or a username (`u/...`), get an instant analytics view.

What's planned for the first release:

- **Identity header** — subreddit or username with a type badge so you always know what you're looking at.
- **KPI cards** — member count, post count, and average engagement across the analyzed window.
- **Top posts** — the highest-performing posts in the window, ranked, with engagement detail.

After that, the deeper layer:

- **Sentiment direction** across the analyzed window — is the room hot or cold on a topic.
- **Keyword and topic clustering** — what the community is actually talking about, not just which posts won.
- **Cross-post engagement** — how content from one subreddit performs when it travels.

Until Reddit lands, the YouTube dashboard is the working surface.

---

## The search experience

Both dashboards share the same intentional flow:

1. Land on the homepage. You see the hero pitch and a search card for YouTube. A Reddit toggle is coming with the Reddit dashboard.
2. Paste a public YouTube link, handle, or channel ID. The input is forgiving — it'll accept full URLs, `@handles`, and `UC…` IDs. Subreddit and username inputs will arrive with the Reddit dashboard.
3. Hit **Analyze**. A short loading state, then the dashboard.
4. The top bar above each dashboard keeps the search box open so you can switch channels without leaving the page.
5. Click the **Recent** dropdown to jump back to any of your last 10 channels — they live in your browser, not on a server.

That's the whole loop. It's deliberately boring so the interesting part is the data, not the navigation.

---

## Who it's for

**Creators** sizing up the competition or their own niche. Pull up three channels next to each other in different tabs, compare upload cadence, see where the engagement is concentrated.

**Marketers and agencies** doing platform research before pitching a client or a campaign. You can answer "is this channel still active and growing" in under a minute. Subreddit research comes online with the Reddit dashboard.

**Founders and indie hackers** validating demand. YouTube shows you who's making content in a niche and how it performs. When Reddit lands, you'll also see what people in that niche are actually talking and complaining about — together, the two sides answer whether a problem has a real audience.

**Researchers and analysts** who need clean public-data snapshots without spinning up a Jupyter notebook. Open the Data Table, sort, filter, screenshot, move on.

**Curious people** who saw a video go viral, opened the channel, and wondered "what else is going on here." That works too. It's not gated.

---

## Coming soon

The roadmap, in priority order:

- **AI summaries** — the marquee feature. Plain-English briefs over every dashboard, built on top of the existing charts and KPIs. The card is already in place on the YouTube Insights tab marked *Coming soon* so you can see the slot it'll occupy.
- **Predictions tab** — forecasting for upload timing, content length, and topic mix. Currently a placeholder that says so honestly.
- **Reddit dashboard** — full community and user analytics: KPIs, top posts, sentiment, topic clustering, keyword trend signals, cross-subreddit performance.
- **Saved channels and side-by-side comparison** — pin two or three channels and diff them on every chart, not just guess from memory. Subreddit comparison will follow once Reddit ships.
- **Exports** — CSV / clean PNG snapshots of any chart or the full Data Table.

I'm building these in public against real usage. If you hit a wall in the dashboard, that's where the next feature comes from.

---

## What it isn't

To save you time:

- **It is not a YouTube Studio replacement.** It doesn't show you *your* private channel data — watch time, retention curves, RPM, audience demographics. Those only exist on platforms that own that data and you're already logged into.
- **It is not a social media management tool.** No scheduling, no posting, no DMs, no inbox.
- **It is not a paid analytics SaaS.** No accounts, no plans, no upsells. If you ever see a paywall pop up, something is very wrong.
- **It does not scrape private content.** Unlisted videos, private subreddits, deleted/removed posts, NSFW content gated behind auth — none of that is reachable, by design.

If you need any of the above, you need a different tool. Be glad someone told you upfront.

---

## FAQ

**Do I need to sign up?**
No. There's no account system at all. Open the link, search, done.

**Does this use my data?**
No. Recent searches live in your browser's local storage and never leave your device. There's no tracking, no analytics scripts on the dashboard pages, no email collection, no cookies you'd care about.

**Where does the data come from?**
The official public YouTube Data API for channels and videos. Reddit will use Reddit's public API once that dashboard ships.

**How fresh is what I see?**
Every search pulls live data from the platform at the moment you hit Analyze. There's no stale cache between you and the source.

**Can I analyze any channel?**
Any **public** YouTube channel. Subreddit and user analysis will be available once the Reddit dashboard ships. Unlisted channels, private subreddits, and removed/banned content can't be reached either way because they aren't part of the public surface area.

**What about rate limits?**
The backend rate-limits requests per IP to keep things stable. If you go really hard on it back-to-back, you might briefly get throttled. Wait a minute, you're fine.

**Why is the AI summary card empty?**
Because the AI summary feature isn't shipped yet. The card is intentionally visible so you can see exactly where the briefs will appear once the model is wired in.

**Does it work on mobile?**
Not yet — it's optimized for larger screens for now. The dashboard will load on a phone, but expect some spacing issues, cramped charts, and the occasional module that doesn't lay out cleanly. A proper mobile pass is on the roadmap. For now, use a desktop or tablet.

**I found a bug / I have a feature idea / a chart looks off.**
Hit the contact link in the footer. Real feedback from real users is what drives the roadmap.

---

## Privacy, in one paragraph

No accounts. No email collection. No tracking cookies on the dashboard pages. No third-party analytics watching what channels you look at. Your recent searches are saved on *your device* and stay there. The only data that crosses the wire is the channel name you typed in, sent to the backend so it can ask YouTube for the public version of that channel. The same applies to Reddit once that dashboard ships.

---

© 2026 SocialAnalyticsHub. All rights reserved.
