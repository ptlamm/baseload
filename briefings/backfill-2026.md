# Backfill: 1 January to 13 October 2026

The site now covers 2026 from 1 January. This file records what was added, what was corrected or dropped, and what still needs a decision.

## What was added

| | Before | Added | After |
|---|---|---|---|
| Stories | 54 | 243 | 297 |
| Deal rows | 56 | 273 | 329 |

Depth matches the weekly briefings: about two stories per live section per week, plus deal rows without a story.

| Month | Sustainable finance | Energy | Infrastructure |
|---|---|---|---|
| Jan | 9 | 9 | 9 |
| Feb | 8 | 8 | 8 |
| Mar | 9 | 9 | 10 |
| Apr | 9 | 9 | 9 |
| May | 9 | 9 | 9 |
| Jun | 9 | 9 | 8 |
| Jul | 8 | 9 | 9 |
| Aug | 8 | 9 | 8 |
| Sep to 13 Oct | 12 | 12 | 11 |

(Story counts before the two duplicates below were removed.)

## Fact-check results

Every story and deal row was checked against its source page by a separate checker. Each story was then either:

- passed as written;
- corrected (wording that went beyond the source was removed or narrowed);
- dropped (source outside the window, secondary with no named original, or a promotional page).

About a dozen items were dropped this way. Examples:

- **CIX and Carbonplace merger.** The only source was dated 2 September.
- **Phoenix Tower $6.5bn financing.** The article was dated 1 September.
- **Acumen fund (July).** There was no original source.
- **Baranduda battery.** The source was an aggregator.
- **ICBC China-Arab green bonds.** The source named no origin for the $713m.
- **African transmission story.** The source was a conference promotion.

## Reconciliation

These duplicates were removed:

- **Laos–Singapore power wheeling.** Two sections wrote the same story. One copy was kept.
- **NRW.BANK €1.5bn European Green Bond.** It appeared in May (issuer release) and in June (adviser release). The May copy was kept.
- **EDPR sale of 80% of 384 MW to Ares.** It appeared in July and August. The July row was kept, because it has the story and the price.
- **Vision Ridge.** The deal row appeared twice. One copy was kept.

Some deals appear at more than one stage. Each keeps one row, and later news either updates that row or becomes a policy story:

- **responsAbility Asia Climate fund:** now Closed at $461m. The update came on 18 August.
- **ETAF / FAST-P:** commitments now US$345m, as of 29 June. The status stays Open.
- **Philippines GEA-5 offshore wind auction:** the July story about the new December date is tagged Policy & regulation. The March row stays the deal record.
- **Philippines waste-to-energy auction:** the September story about the 14 qualified bids is tagged Policy & regulation. The May row stays the deal record.

## Judgement calls left in place

- **Uncertain dates.** Some dates come from the page URL or a weekly round-up. The ADB Asia Bond Monitor story uses 1 September, but the report gives only the month. The HDBank (July) date has no year on the source.
- **Secondary sources.** These stories rest on secondary sources that name the original:
  - Climate Fund Managers SA-H2 fund (Blackridge Research);
  - Value Nature (farmlandgrab repost);
  - Hedgehog (Unite.AI).
- **Loose tags.** Some tags are loose fits:
  - fund-flow and loan-volume reports filed under existing themes;
  - New Zealand assets tagged "Australia";
  - Canadian issuers tagged "Global".
- **Status of fund first closes.** BlueOrchard's $250m first close is marked Closed. Open would fit the status definition better.

## Suggested changes to the site's tags and themes

These gaps came up across many months:

- **Region tags:** Canada and New Zealand have no tag of their own.
- **Themes:** no theme fits these well:
  - carbon markets;
  - gas and energy security;
  - labelled bonds outside the EU label;
  - contracted wind revenue.
- **Asset tag:** sustainable loans sit under "Green & transition bonds". A "Sustainable loans" asset tag would fit better.

## Appendix: method

For each month and section:

1. A writer drafted stories and deal rows from original sources.
2. A checker with no access to the writer's notes opened every source.
3. A fixer applied the checker's report without adding new facts.
4. A whole-year scan then looked for repeated events and for deals at more than one stage.
5. `node scripts/check-stories.js` passed on the merged result.
