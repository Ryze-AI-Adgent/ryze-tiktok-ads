---
name: tiktok-ads-performance-drop
description: 'Explains why TikTok Ads results got worse: compares two equal periods, finds the campaigns and ad groups behind the change, and shows whether ad prices, clicks or sales after the click moved. Use when asked "why did my TikTok CPA go up", "TikTok sales dropped this week", "what changed in my TikTok ads". For a general review without a sudden change use tiktok-ads-audit.'
---

# TikTok Ads performance drop

The user learns whether the drop is real, which ad groups caused it, and what to check first.

## Before you start

- Ask when the drop started, which result matters (purchase, lead) and what was edited around then: budgets, ads, audiences, prices, the website.
- Default dates: the last 14 complete days against the 14 days before. If sales take more than a few days to arrive, move both periods back by that delay. State the exact dates.
- This skill reads and advises. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first, ask which one, and pass it as `workspace` in every call.
2. If TikTok Ads is not connected, call `ryze_create_connection_link` with provider `tiktok_ads` and give the user the link, or offer files.
3. Call `tiktok_ads_list_accounts` and ask which account if there are several.
4. Call `tiktok_ads_get_performance` for each period at level `account`, `campaign` and `ad_group`.
5. Call `tiktok_ads_list_campaigns` and `tiktok_ads_list_ad_groups` for current status, goal, budget and the campaign of each ad group.

Ad group spend should add up to the account total. If so, an ad group without a row had no spend. If not, or a result says `incomplete`, repeat per campaign with `campaign_id` and name any gap. If a tool says a plan is needed, say so once and offer files.

**From files.** Two custom reports by ad group from TikTok Ads Manager, one per period: cost, impressions, clicks (destination), conversions.

## Checks

Work in this order. The limits are rules of thumb.

1. **Is the drop real?** Cost per conversion = spend / conversions. Investigate when it rose 15% or more and both periods have at least 20 conversions. With fewer, call every finding provisional. If conversions fell only because spend fell, it is a budget or delivery question.
2. **Did counting break?** Read 7 days around the named date, one day per call, level `account`. If conversions stop while clicks continue, suggest `tiktok-ads-pixel-check` and hold other conclusions.
3. **Which ad groups caused it?** For each ad group take `s`, its share of account spend, and `r`, its conversions per unit of spend. 0 is the earlier period, 1 the later.
   - Got worse inside: `(s0 + s1) / 2 × (r1 - r0)`
   - Spend moved between ad groups: `(r0 + r1) / 2 × (s1 - s0)`
   - New or stopped ad groups: `s1 × r1 - s0 × r0`

   Together the parts equal the change in the account's conversions per unit of spend. Check that, then rank the largest negative parts. A period without spend counts as 0. Include only ad groups that count the same event, and use their combined spend as the base.
4. **What moved inside the worst ad groups?** Compare the three rates in the table below.
5. **What was switched on or off?** List ad groups with spend in only one period, and good ones that are now off.
6. **Which ads?** For the worst campaign, call level `ad` for both periods with its `campaign_id`. One falling ad and all ads falling need different fixes.

| Rate | If it got worse | Check first |
|---|---|---|
| Price per 1,000 views = spend / impressions × 1,000 | Showing ads became more expensive | Audience, placement and bid edits; season |
| Click rate = clicks / impressions | Fewer viewers click | New or tired ads: `tiktok-ads-creative-fatigue` |
| Conversions / clicks | Fewer clicks become results | Landing page, stock, price, checkout, tracking |

These numbers show where the change is, not why. Call a cause "possible" until the user or other data confirms it. Conversions can include people who saw the ad and did not click.

## Output

1. Two or three sentences: dates, old and new cost per conversion, main driver, how sure you are.
2. Table: both periods with spend, impressions, clicks, conversions and the three rates.
3. Table: up to five ad groups, their share of the change, spend, and the rate that moved.
4. Up to three next steps, most useful first.

## Changes

After a yes, this skill can undo a recent edit: switch a campaign or ad group back on or off (`tiktok_ads_set_campaign_status`, `tiktok_ads_set_ad_group_status`), or restore a budget (`tiktok_ads_update_campaign_budget`, `tiktok_ads_update_ad_group_budget`).

1. Read the current value again. Ask for the earlier budget; the server shows only the current one.
2. Show the account, the object with its ID, old value, new value and possible extra spend per day.
3. Wait for a clear yes to that exact change. Make one change at a time.
4. Read the value back with the matching list tool and report it.

Recommend switching off, never deleting.

## Limits

The server returns no change history, attribution windows, learning status, placements, reach or frequency. If attribution settings changed between the periods, the comparison is not fair: ask. TikTok Shop GMV Max campaigns are not included.
