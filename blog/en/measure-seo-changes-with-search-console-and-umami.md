---
title: "Did a new title help? Check Search Console and Umami"
description: "Use a two-week sample CSV to check search CTR, GitHub referrals and repository clicks. Save the evidence in 1flowbase for the next review."
publishedAt: 2026-12-22
lang: en
slug: measure-seo-changes-with-search-console-and-umami
topic: field-notes
tags:
  - SEO
  - Umami
  - MCP
---

Weekly visits starting on an installation guide went from 50 to 80 after a title edit. Should you rewrite the rest of the guides? **Check where the 30 extra visits came from first.** In this example, GitHub referrals also grew by 30. Clicks from the target search query stayed at 10. Leave the other titles alone for now.

<a href="../assets/measure-seo-changes-with-search-console-and-umami/seo-weekly-review.csv" download>Download the two-week sample CSV</a>. Both rows are fictional. Start with a spreadsheet, then save the evidence in 1flowbase so a teammate or coding assistant can repeat the review.

## Pick one page and one query

On November 10, the demo site changed the title of `/install/` from “Setup guide” to “Install Demo Server on Linux”. Skip the release week and compare November 2–8 with November 16–22, 2026. For a real change, save the deployment time, commit and next crawl date. Searchers may still see the old title until the page is crawled again.

1. In the [Search Console performance report](https://support.google.com/webmasters/answer/7576553?hl=en), choose Web. Filter by the exact canonical URL and the exact query `install demo server`. Keep country and device filters constant. Export impressions and clicks for both weeks.
2. In [Umami](https://umami.is/docs), select the same site and count visits starting on `/install/`. Count GitHub visits within that group. For this example, use the first campaign source if present, otherwise the referrer host. A visit with both `utm_source=github` and a `github.com` referrer counts once.
3. Across all visits that started on the guide, count clicks to the repository and visits with at least one click. The example site tracks its repository link as `github_repo_click`. Configure the event before measuring it. Leave the visit count blank if your report only provides event totals.

Standard daily Search Console reports use Pacific time. This example uses the same time zone for both sources. Document any difference in day boundaries. Query clicks cover a narrower population than landing visits across all channels. The two reports cannot identify the same individual.

## Recalculate three metrics

| Metric | Before | After |
| --- | ---: | ---: |
| Target query impressions / clicks | 200 / 10 | 250 / 10 |
| Search click-through rate | 5% | 4% |
| Visits starting on the guide | 50 | 80 |
| Of those, visits from GitHub | 8 | 38 |
| All other sources combined | 42 | 42 |
| Clicks to the repository | 4 | 9 |
| Visits with at least one such click | 3 | 4 |
| Share of landing visits with a repository click | 6% | 5% |

Open the CSV in a spreadsheet. Add these formulas to row 2 and fill down to row 3.

- **K2** `=IF(OR(E2=0,F2=""),"",F2/E2)` Clicks divided by impressions. With no impressions, CTR is undefined.
- **L2** `=IF(COUNT(G2:H2)=2,G2-H2,"")` Landing visits from all sources other than GitHub.
- **M2** `=IF(OR(G2=0,J2=""),"",J2/G2)` Share of landing visits with a click. Three clicks in a single visit count once.

Format K and M as percentages. Impressions rose 25% while CTR fell one percentage point. For daily exports, sum clicks and impressions separately before dividing. These small counts cannot establish that the title hurt performance. Check average position, device mix, other queries and promotion dates.

## Save the evidence in 1flowbase

In a test workspace, open **Settings → Data sources**, choose the main data source and create a regular table named `seo_weekly_demo`. Follow the [table setup](https://1flowbase.taichuy.com/docs/first-order-table/) and [entry form](https://1flowbase.taichuy.com/docs/order-entry-page/) examples. Enter the two CSV rows manually. A fresh installation has no sample search history.

- Make `week_id` a unique short text field. This exercise covers one page and query. For multiple combinations, include the site, page, query and week start in the identifier.
- Store `page_path`, `target_query` and `page_title` as text. Use nonnegative whole numbers for the six counts. Leave unknown values blank and reserve zero for a confirmed count.
- For a real review, add the release time, commit and report filters. Keep credentials and visitor identifiers out of the table. If multiple query rows share page-level traffic, count that traffic once per page and week.

Adapt the [read-only MCP order lookup](https://1flowbase.taichuy.com/docs/order-lookup-mcp/) to the practice table. Expose only the list operation. Check that a limited reader can see both rows and an account without access cannot. Ask a connected assistant to run a read-only check.

> Read install-2026-11-02 and install-2026-11-16 from seo_weekly_demo. Show the original counts from each report. Calculate search CTR, visits from sources other than GitHub and the share of landing visits with a repository click. What explains the additional visits? What remains uncertain? Do not change any records.

Check for **5% → 4%, 42 → 42 and 6% → 5%**. If the answer calls nine clicks nine customers, ask it to inspect `repo_visits`. Revoke the test keys and disable the practice endpoint when finished.

## Decide what to do next

- **The page is missing from the index.** Use [URL Inspection](https://support.google.com/webmasters/answer/9012289?hl=en) to distinguish discovery, crawling and indexing. A successful live test shows eligibility. Indexing is a separate decision.
- **Impressions rose but clicks stayed flat.** Check the title shown in search, query intent, position and device. Watch a single page before expanding the change. One query covers only part of the page’s traffic.
- **GitHub brought in visitors.** Give each external README link a distinct campaign label. Keep internal links free of campaign parameters. Check whether readers continue to the [hands-on examples](https://1flowbase.taichuy.com/use-cases/) or [installation guide](https://1flowbase.taichuy.com/docs/docker-aliyun-deploy/).

A repository button records a click. Verify new stars separately on GitHub and use separate evidence for successful installations and qualified inquiries. Save the decision and a review date with the calculations so the next person knows what to check.
