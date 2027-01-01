# Florida legislature: 2025, Special Session C, raw scrape (archived)

**Archived. Nothing runs here.** This repo holds the raw output of Govbot's one OpenStates scrape of this
finished session, on 2027-01-01. It is not the data most people want: **for the bills and votes, use
[`govbot-archive/fl-2025c`](https://github.com/govbot-archive/fl-2025c)**, which was formatted from this scrape.
Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/fl-2025c/blob/HEAD/PROVENANCE.md)
says how it was run, formatted and checked.

## What this repo is
- The scrape: one run, 2027-01-01 04:25 to 04:26 UTC, on Govbot's home runner (Ida): OpenStates'
  `fl` scraper. Run [53088133890](https://github.com/govbot-archive/fl-2025c-scraper/actions/runs/53088133890) wrote commit
  [`f5193e5e`](https://github.com/govbot-archive/fl-2025c-scraper/tree/f5193e5e67bb584430d5ddb02f42f68d7367bba8).
- It was `govbot-openstates-scrapers/fl-2025c-scraper` until 2027-01-01, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/fl/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).
- `.windycivi/`: the pipeline's own bookkeeping from the scrape (warning history).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
