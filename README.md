# App Review Analysis: Your App vs Competitors

🥉 3rd place at Apify's **AI Tools that Earn** hackathon (Bengaluru, Nov 2026). Run it on the [Apify Store](https://apify.com/kuheli7/app-review-battlecard).

**Where are your competitors' users angry this week, and where are yours?** Give it your app and 1 to 3 competitor apps. It reads the latest Google Play (or App Store) reviews, sorts every recent 1–2★ review into a complaint theme, and returns one **battlecard**: opportunities, threats, issues to fix first and real quotes. A run takes about 15 seconds.

**Cost per run:** $0.49 per battlecard, plus the AI usage that Apify's OpenRouter Actor bills to your own Apify account. In our runs that was about **$0.04** for 2 apps on Apify's free plan. On paid plans it should be under 1 cent (estimated, not measured). No API key needed. A run that fails saves no battlecard, so the $0.49 isn't charged.

**Input:** `{"apps": ["Swiggy", "Zomato"]}` (your app first). **Output:** one JSON item, plus an HTML and a Markdown report. From a real run (24 Nov 2026, shortened):

```json
{
  "yourApp": "Swiggy",
  "rivals": ["Zomato"],
  "verdict": "Biggest risk: 39.5% of Swiggy's specific 1–2★ complaints are about delivery and fulfilment, vs 23.1% of Zomato's. Fix this before marketing against rivals.",
  "topOpportunity": "Users frustrated by stacked fees and higher menu prices: 17.9% of Zomato's specific 1–2★ complaints are about prices, fees & subscriptions, vs 9.2% of yours.",
  "fixFirst": ["Customer support slow, AI-only, unhelpful replies (mentioned in 19 of 100 recent 1–2★ reviews; owner: Support)"]
}
```

**Try it now:** click **Start** with the example input (Swiggy vs Zomato).

![The battlecard report: Swiggy vs Zomato scoreboard with the share of 1–2★ reviews, star mix, ratings and reply rates](https://raw.githubusercontent.com/kuheli7/app-review-battlecard/main/docs/report-scoreboard.png)

## At a glance

| | |
|---|---|
| **Buyer** | Product-marketing, growth and ops teams at consumer apps; agencies; analysts |
| **Input** | Your app + 1–3 rivals (a name is enough), store, country |
| **Output** | Verdict, 3 opportunities, 3 threats, fix-first list, complaint-mix table. HTML page + Markdown + JSON |
| **Basis of comparison** | Each theme's share of an app's *own* specific 1–2★ complaints (vague "worst app" reviews left out), not star averages |
| **How it helps you do better** | Opportunity = a rival's weak spot you can message. Threat = your weak spot, with the owner team and a first action |
| **Data** | Public Google Play reviews (App Store optional). No API key needed |
| **Pricing** | **$0.49 per battlecard** (one per run) + AI usage on your Apify account (about $0.04 per 2-app run on the free plan). A failed run saves no battlecard, so you don't pay the $0.49 |

## What you get

- 🟢 **Opportunities:** themes where a rival's users complain much more than yours, with a ready marketing line and real quotes.
- 🔴 **Threats:** themes where your users complain more than a rival's, with the team that owns the fix.
- 🛠 **Fix-first list:** up to 6 named issues in your app ("Refund not issued for missing items") with owner team, review count and a real quote.
- 🔁 **Switching signals:** unhappy reviews that name another app ("use Blinkit, their support is better"), counted both ways.
- ⚖️ **Verdict:** one sentence you can paste into Slack, written in code so every number sits next to the right app.
- 📊 **Complaint-mix table:** every theme, every app, side by side.

![Opportunity cards: the gap in points, confidence, both apps' shares, a fix-first warning, a ready message and a real quote](https://raw.githubusercontent.com/kuheli7/app-review-battlecard/main/docs/report-moves.png)

## Works for any app category, not just food

Type app names. The Actor finds them on Google Play and compares them the same way. The 8 complaint themes (bugs, payments, delivery/fulfilment, quality, pricing, support, UX, account) fit any consumer app.

| Category | Try this input |
|---|---|
| Food and grocery delivery (default) | `Swiggy`, `Zomato` |
| Ride-hailing | `Uber`, `Ola`, `Rapido` |
| UPI payments | `PhonePe`, `Google Pay`, `Paytm` |
| Fashion shopping | `Myntra`, `Ajio` |
| Travel booking | `MakeMyTrip`, `Goibibo` |

## Why "complaint mix", not star ratings

In-app rating prompts push happy users to rate, so averages say little. Swiggy and Zomato both show about 4.5★ on Google Play, yet a third of Swiggy's latest reviews are 1–2★. This Actor compares **what people complain about**: if 18% of Zomato's complaints are about support but only 6% of yours, that's a message you can run.

Opportunities and threats come from the numbers (gap of 3+ points and 2+ reviews). The AI labels reviews and writes a few short lines without numbers; the verdict and every number are written in code.

## How accurate is it?

- **Numbers are computed in code**, not by the AI: counts, shares, gaps, reply rates, switching signals. The verdict is also written in code.
- **AI lines are checked before use.** A line with a number, a claim the data can't back ("fastest", "guaranteed") or too many words is replaced by a plain template, and the count is in `aiLinesReplaced`. Threat headlines and low-confidence cards always use templates.
- **Each gap has a confidence level** (high / medium / low) from a two-proportion test. It is always low when either app has fewer than 15 specific complaints.
- **Second-pass label check:** a second AI pass re-labels a sample of reviews. In our test runs the two passes agreed on 73–90% of reviews, and 56% on a small 16-review App Store sample (the score is in `labelCheck` and in the report).
- **Vague reviews are left out** of theme shares, so an app with many "worst app" reviews doesn't create fake gaps.
- Tested on food delivery, rides, payments, shopping, a US app pair and the App Store. Results are in the [test-runs folder](https://github.com/kuheli7/app-review-battlecard/tree/main/test-runs).

## Who it's for

- **Product marketing and growth teams** at consumer apps (food delivery, quick commerce, fintech, travel) writing competitive messaging and battlecards.
- **Product and ops leads** who want to know which complaints are theirs and which are industry-wide.
- **Agencies** pitching or running campaigns for an app.
- **Analysts** tracking consumer-tech companies through customer sentiment.

## Output fields

| Field | What it is |
|---|---|
| `verdict` | One-sentence takeaway, written in code from the gaps |
| `opportunities[]` | Up to 3 rival weaknesses: theme, rival, both shares, confidence, headline, marketing message, 2 real quotes. If the same theme is also on your own fix-first list, the card carries a `caution` ("fix before you advertise this") and is listed last |
| `threats[]` | Up to 3 of your weaknesses: theme, rival, both shares, confidence, headline, suggested action, owner team, 2 real quotes |
| `fixFirst[]` | Your app's top 3 issues to fix, each with review count and owner team |
| `yourIssues[]` | Up to 6 named issues for your app: title, theme, owner team, review count, share of 1–2★, count on the current version, quotes |
| `switching[]` | For each app: how many of its 1–2★ reviews name another compared app, with quotes |
| `apps[]` | Per app: reviews analysed, date range, star mix, % of 1–2★, recent vs store rating, developer reply rate to 1–2★ reviews (Google Play), latest-version health, theme shares |
| `reportUrl` | Shareable link to the one-page HTML battlecard (opens without logging in; also in the **Output** tab) |
| `classicReportUrl` | The same battlecard in a plain light layout |
| `markdownUrl` | Shareable link to the Markdown version |
| `labelCheck` | How often a second AI pass agreed with the theme labels (checked, agreed, %) |
| `skippedApps` | Apps from your input that were left out (not found, or too few reviews) |

Also saved to the run's key-value store:

- `BATTLECARD`: a formatted one-page HTML report to share with your team (dark/light switch).
- `BATTLECARD_CLASSIC`: the same report in a plain light layout.
- `BATTLECARD_MD`: the same report as Markdown, ready for Notion, Slack or a doc.

### Example output (real run, Swiggy vs Zomato, Google Play India, 24 Nov 2026, shortened)

```json
{
  "yourApp": "Swiggy",
  "rivals": ["Zomato"],
  "store": "Google Play",
  "verdict": "Biggest risk: 39.5% of Swiggy's specific 1–2★ complaints are about delivery and fulfilment, vs 23.1% of Zomato's. Fix this before marketing against rivals.",
  "topOpportunity": "Users frustrated by stacked fees and higher menu prices: 17.9% of Zomato's specific 1–2★ complaints are about prices, fees & subscriptions, vs 9.2% of yours.",
  "opportunities": [
    {
      "theme": "PRICING",
      "rival": "Zomato",
      "rivalShare": 17.9,
      "yourShare": 9.2,
      "confidence": "medium",
      "headline": "Users frustrated by stacked fees and higher menu prices",
      "message": "Clear pricing on every order, with fees shown upfront so you know what you pay before checkout.",
      "quotes": ["I don't know why the prices of food items are high priced than the actual price at the restaurants or hotel! you are charging delivery fee, and several taxes on us…"]
    }
  ],
  "threats": [
    {
      "theme": "FULFILMENT",
      "rival": "Zomato",
      "yourShare": 39.5,
      "rivalShare": 23.1,
      "confidence": "high",
      "owner": "Operations",
      "headline": "More of your complaints are about delivery and fulfilment than Zomato's",
      "action": "Operations should fix late-delivery and wrong-item root causes first, and make ETAs match real delivery times."
    }
  ],
  "aiCopy": true,
  "aiLinesReplaced": 0,
  "reportUrl": "https://api.apify.com/v2/key-value-stores/<id>/records/BATTLECARD?signature=<signature>"
}
```

The same run also found that:

- Swiggy replied to **100%** of its recent 1–2★ reviews on Google Play, while Zomato replied to about **49%**.
- **7** of Swiggy's 161 recent 1–2★ reviews name Zomato; only **3** of Zomato's 121 name Swiggy.
- Swiggy's fix-first list: slow or AI-only customer support (19 of 100 reviews), late deliveries (17), missing or wrong items (12).

## How to use it

1. Enter your app first, then 1 to 3 rivals. Use names (`Swiggy`), store URLs, Google Play package names (`in.swiggy.android`) or App Store IDs (`989540920`).
   A name is matched to the most-rated app whose title starts with it, so `Swiggy` means the customer app, not Swiggy Delivery Partner, and nicknames like `GPay` find Google Pay. To get one exact app, paste its store link.
2. Pick the store and country.
3. Click **Start**. Open the **Output** tab for the battlecard.

Run it on a **schedule** (for example every Monday) and connect Slack or email in **Integrations** to get a weekly competitor report.

## Input

| Field | Default | Notes |
|---|---|---|
| `apps` | none, **required** | 2 to 4 apps, yours first. Example: `["Swiggy", "Zomato"]` |
| `store` | Google Play | Or Apple App Store |
| `country` | India | Reviews are country-specific |
| `reviewsPerApp` | 500 | Most recent reviews read per app (50–500) |
| `maxNegativeReviewsForAI` | 100 | 1–2★ reviews the AI labels per app; caps cost and time |
| `model` | `anthropic/claude-haiku-5.5` | Any OpenRouter model ID |

## How it works

![How it works: input, Google Play reviews, code and AI steps, output](https://raw.githubusercontent.com/kuheli7/app-review-battlecard/main/docs/architecture.png)

1. **Data:** fetches each app's details and its newest reviews from Google Play, or from Apple's public review feed.
2. **Stats in code:** star mix, share of 1–2★, recent vs store rating, developer reply rate, and latest-version vs previous-version health.
3. **AI labelling:** an LLM tags every recent 1–2★ review with one of 8 fixed themes (bugs, payments, delivery, quality, pricing, support, UX, account), each mapped to an owner team.
4. **Gaps in code:** compares each theme's share across apps. Opportunities and threats come from the numbers, not from the AI.
5. **Switching signals in code:** a plain text match finds 1–2★ reviews that name another compared app.
6. **Bug triage:** a second AI call names concrete recurring issues in your app's 1–2★ reviews and points to the reviews behind each. Counts, shares and quotes are computed in code from those reviews. If this step fails, the battlecard still ships without it.
7. **AI copy, checked:** the AI writes opportunity headlines, marketing messages and threat actions, with no numbers. Each line is checked in code; one that fails gets a plain template. The verdict and threat headlines are templates filled with the computed numbers.

The AI runs through Apify's OpenRouter integration, so **you don't need an API key**. Model usage is billed to your own Apify account (see Pricing).

## Pricing

**$0.49 per battlecard.** One run gives one battlecard. Apify's platform cost for this Actor is included.

The AI usage is billed separately to your Apify account by Apify's OpenRouter Actor:

| Your Apify plan | AI cost per run, default model, 2 apps |
|---|---|
| Free | about $0.04 (measured in two runs: $0.038 and $0.039) |
| Paid | under 1 cent (estimated: OpenRouter on Apify bills free-plan users 10x the model price) |

More apps means more reviews to label, so 3–4 apps cost more AI usage than 2. A larger model costs more too. To cap it, lower `maxNegativeReviewsForAI`.

Reading and sorting 1,000 reviews by hand takes hours. A weekly battlecard costs $1.96 a month (4 × $0.49) plus AI usage (about $0.16 a month for 2 apps on the free plan).

## Success and failure

- **Success:** one battlecard item in the dataset, and the HTML and Markdown reports in the key-value store. The status message says "Done".
- **No apps given:** an input without `apps` is rejected with "Field apps is required". An empty list gets a message showing the input format. Either way it stops before any store lookup or AI call, and no battlecard is charged.
- **Failure:** if your app can't be found, has too few recent reviews, or the AI step fails, the run **fails with a clear message** and no battlecard item is saved, so you're not charged for a broken result.
- If a rival can't be found, has too few reviews, or is the same app as another entry (`Swigy` and `Swiggy`), it's skipped and the rest of the comparison still runs. Skipped apps are named in the status message, the report and `skippedApps`.
- When a typed name was matched to an app with a different title (`GPay` → Google Pay), or other popular apps share the name, the status message says which app was used. Each `apps[]` entry also has `typedName`, `storeTitle`, `developer` and `otherMatches`.
- If the AI fails to write the headlines, plain template sentences are used and `aiCopy` is `false`. A single AI line that fails a check, or a card the AI left out, is replaced the same way and counted in `aiLinesReplaced`.

## Limits

- Up to 500 most recent reviews per app. For busy apps, that's the last few days. For smaller apps, it can be months.
- English reviews only for Google Play (`lang=en`).
- Apple's public review feed sometimes returns fewer reviews than asked for.
- Small samples give noisy shares. Each opportunity or threat needs at least 2 reviews and a 3-point gap.
- Headlines and messages are AI-written drafts based on the numbers and quotes. Check any claim about your own product before you publish it.
- Reviewer names and avatars are never stored. Quotes containing abusive language are skipped.
- Issue counts overlap: one review can mention several issues. The complaint mix table uses each review's main complaint only.

## How it's built

TypeScript on Node.js 22, packaged as an Apify Actor. The rule that shapes the code: the AI labels reviews and writes a few short lines, and code computes everything else.

| File | What it does |
|---|---|
| `src/main.ts` | The run: reads the input, finds the apps, fetches reviews, calls the analysis and saves the reports. A failed run saves no battlecard, so it isn't charged. |
| `src/play.ts`, `src/apple.ts` | Google Play (via `google-play-scraper`) and App Store (iTunes lookup and the public reviews feed): find an app, fetch its newest reviews. |
| `src/match.ts` | Decides which store app a typed name means ("GPay" finds Google Pay). |
| `src/llm.ts` | AI calls through Apify's OpenRouter Actor: labels reviews by theme, names issues, writes short copy. |
| `src/analysis.ts` | Every number: star mix, theme shares, gaps and their confidence (two-proportion test), reply rates. |
| `src/copy.ts` | The verdict and card text, written in code. Checks each AI line and swaps in a template when one fails. |
| `src/report.ts`, `src/report_studio.ts` | The HTML report (two layouts) and the Markdown version. |

`npm test` runs the Vitest unit tests for the analysis, copy checks, name matching and reports. They need no network. Saved outputs from the test runs are in `test-runs/`.

## Run it yourself

```bash
npm install
npm run build
apify push     # deploy to your Apify account (the AI step runs only on the platform,
               # because Apify's OpenRouter proxy rejects calls from outside a run)
apify call -i '{"apps":["Swiggy","Zomato"]}'
```

## FAQ

**How do I compare my app's reviews with a competitor's?** Enter your app and 1 to 3 competitors by name, for example `{"apps": ["Swiggy", "Zomato"]}`, and click Start. You get one battlecard with the complaint themes side by side.

**How much does a competitor review analysis cost?** $0.49 per battlecard, plus AI usage on your Apify account: about $0.04 for 2 apps on the free plan, less on paid plans. See Pricing.

**Do I need an OpenAI or OpenRouter API key?** No. The AI runs through Apify's OpenRouter Actor and is billed to your Apify account.

**Does it work for iPhone (App Store) reviews?** Yes. Set `store` to Apple App Store. Apple's feed sometimes returns fewer reviews than asked for.

**Which countries and languages are supported?** 19 store countries (India, US, UK, Germany, Brazil, Japan and more). Google Play reviews are read in English only.

**Can I get the raw reviews instead of a summary?** No. This Actor returns the analysis. Use a review scraper from Apify Store for raw rows.

**Can I get a weekly report in Slack or email?** Yes. Create a schedule (for example every Monday) and add a Slack or email integration to the Actor.

**Can an AI agent or MCP client run it?** Yes, through the Apify API or the Apify MCP server. The only required input is `apps`, and the result is one JSON item.

**Is scraping app reviews legal?** The Actor reads publicly visible reviews and stores only review text, rating, date and version, never reviewer names or images. Check your local rules for your use case.

**Can I compare apps from different stores?** Not in one run. Run once per store.

**Need another store or a custom theme list?** Open an issue on the Actor's Issues tab.
