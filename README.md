# microcap-offerings-tracker

**Every equity raise by a sub-$500M Nasdaq or NYSE company, pulled from SEC EDGAR, priced, classified and turned into a dashboard and a Monday email.**

![Overview](docs/overview.png)

> This repo is a showcase: architecture, screenshots and design notes. The source is private.
> Every issuer, agent and number in the screenshots is synthetic.

## The problem

Small public companies raise money constantly: registered directs, PIPEs, converts, unit deals, ATMs, equity
lines, warrant inducements. If you work in that market you want to know what's getting done, on what terms and
through whom. The commercial databases are expensive, lag by days, and are thin below $500M. The raw information is
free in EDGAR, but it's buried in 8-Ks, prospectus supplements and 6-Ks written by lawyers, one filing at a time.

## What it does

- **Finds every deal.** Roughly 18 months of filings across ~8,000 issuers: prospectus supplements, 8-Ks with financing
  items, 6-Ks from foreign issuers (found by full-text search), and later 10-Qs for ATM usage.
- **Turns filings into deals.** Links the 8-K, preliminary and final prospectus for the same raise into one record,
  classifies it into 13 structures, and extracts size, price, warrants, fees, agents and roles.
- **Prices it properly.** Pre-deal market cap from point-in-time share counts and split-aware closes, so "sub-$500M"
  and "discount to last close" mean what they say. Deals that can't be priced are set aside, not guessed.
- **Dashboard.** Overview with "what stands out", sector and playbook views (deal structure by market cap, terms
  trade-offs, repeat issuers, self-placed vs agented), an agent league table with your own desk pinned and benchmarked,
  ATM program tracking, "deals like this" comps, issuer histories and a filterable deal table. Every filter lives in
  the URL, so any view can be shared as a link.
- **Monday email.** A weekly financings summary: headline numbers vs the 4-week average, largest raises, who raised,
  new ATM programs.

## How it works

```mermaid
flowchart TD
    subgraph P[Python pipeline · GitHub Actions, weekly]
      direction TB
      A[discover<br/>ticker file · submissions · full-text search] --> B[screen<br/>market cap at filing date]
      B --> C[fetch + analyze<br/>HTML to text · rules extract fields]
      C --> D[build<br/>link filings into deals]
      D --> E[Claude fills gaps<br/>kept only with a verbatim quote]
      E --> F[validate + export<br/>SQLite · CSV · quality report]
    end

    S[(SEC EDGAR)] --> A
    F --> R[(State in object storage)]
    F --> SN[Snapshot<br/>small read-only SQLite]
    SN --> W[Next.js dashboard<br/>behind SSO]
    SN --> M[Weekly email<br/>Claude writes, code checks every number]
```

**Rules first, model second.** Most fields come from deterministic parsing of the filing text. Claude only sees compact
excerpts for deals that are missing key fields, and a value it returns is kept only if its quoted sentence appears
verbatim in the filing and contains the number. Anything that fails stays blank with a reason code.

**Every number has a provenance.** Each field records whether it was stated, derived, classified or left blank and why,
plus the source and quote it came from. Quality tiers (clean, flagged, uncertain) keep shaky deals out of headline
medians without hiding them.

**The email can't make things up.** The weekly summary is built from a facts file computed in code. Claude writes the
prose, then every number in that prose is checked against the facts; if anything doesn't match, or the week's data
looks incomplete, the email is held for review instead of sent.

**Incremental and cheap.** Raw filings are cached forever; only new filings are downloaded and parsed, and Claude only
sees deals it hasn't seen. The weekly run restores its state from object storage, rebuilds, does an add-only merge into
the live database, and pushes the dashboard snapshot.

## Screenshots

| | |
|---|---|
| ![Agent league table](docs/agent-league-table.png) | ![Playbook](docs/playbook.png) |
| Agent league table, with your own desk pinned and benchmarked against the all-agent median | Playbook: which structures get done at which market cap, with over- and under-indexed cells outlined |
| ![Issuer history](docs/issuer-history.png) | ![Weekly email](docs/weekly-email.png) |
| Issuer page: every raise, cumulative cash raised and market cap before each deal | Monday email: the week's raises vs the 4-week average |

## Stack

| Layer | Tools |
|---|---|
| Pipeline | Python 3.12, uv, SQLite, yfinance, SEC EDGAR (submissions, XBRL, full-text search) |
| LLM | Claude (Haiku for field extraction, headless Claude Code for the email narrative) |
| Automation | GitHub Actions (weekly cron), Cloudflare R2 for pipeline state, Resend for email |
| Dashboard | Next.js 16 (App Router), React 19, TypeScript, Prisma 7 over a read-only SQLite snapshot |
| Hosting | Vercel, behind single sign-on |

## What I learned

- **Filings lie in boring ways.** Unit prices that cover several securities, old warrant strikes on the cover page,
  closes on the wrong date, reverse splits nobody recorded. A 40-deal manual review of outliers found more parser
  bugs than genuine outliers, and each became a rule.
- **Make the model show its work.** Requiring a verbatim quote that contains the number turned the LLM from a source of
  silent errors into a useful gap-filler. Rejected answers just stay blank.
- **Never let generated text carry an unchecked number.** Separating "compute the facts" from "write the sentence"
  and checking one against the other is what made an automated email safe to send.
