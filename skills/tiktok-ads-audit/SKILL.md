---
name: tiktok-ads-audit
description: 'Reviews a TikTok Ads account and ranks the problems by the spend they touch: tracking, ad group goals, spend without results, cost per result, budgets and stopped delivery. Use when asked "audit my TikTok ads", "where am I wasting money on TikTok", "which ad groups should I turn off". For a sudden rise in cost use tiktok-ads-performance-drop; for tired ads use tiktok-ads-creative-fatigue.'
---

# TikTok Ads audit

The user gets a short list of what to fix first in the account, with the spend behind each point.

## Before you start

- Ask which result the business pays for (purchase, lead, sign-up) and the target cost for one. Start reading while you wait.
- Default dates: the last 14 complete days and the 14 days before. State the exact dates.
- This skill reads and advises. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first, ask which one, and pass it as `workspace` in every call.
2. If TikTok Ads is not connected, call `ryze_create_connection_link` with provider `tiktok_ads` and give the user the link, or offer files.
3. Call `tiktok_ads_list_accounts`. If there are several, ask which one. Keep the `advertiser_id` and currency.
4. Call `tiktok_ads_get_performance` for both periods at level `account`, `campaign` and `ad_group`, and for the recent period at level `ad`.
5. Call `tiktok_ads_list_campaigns`, `tiktok_ads_list_ad_groups` and `tiktok_ads_list_ads` for status, delivery status, goal and budget. Join them to the performance rows by ID.

If a result says `incomplete` or has exactly 200 rows, repeat it per campaign with `campaign_id`. Missing rows are not zero. If a tool says a plan is needed, say so once and offer files.

**From files.** Ask for a custom report from TikTok Ads Manager (Analytics, Custom reports), by ad group, one file per period: cost, impressions, clicks (destination), conversions, purchase value, budget, optimization goal.

## Checks

The limits are rules of thumb, not TikTok rules.

1. **Is the data complete?** Add up campaign spend and compare it with the account total for the same dates. Name any gap. TikTok Shop GMV Max campaigns are not in this data.
2. **Is tracking alive?** If conversions fell to zero while clicks continued, stop judging results and suggest `tiktok-ads-pixel-check`.
3. **Does the goal match?** Group spend by `optimization_goal`. An ad group that optimizes for clicks or views while the business wants sales is a finding. Compare cost per conversion only between ad groups with the same goal and event. The goal does not name the exact event, so ask the user which one each ad group uses.
4. **Spend without results.** For ad groups with zero conversions, divide spend by the target cost. Under 1: too early to say. From 1 to under 3: review. At 3 or more: candidate to switch off, once tracking is confirmed.
5. **Cost per result.** Only with 10 or more conversions. At 1.5 times the target or more: flag. At 2 times or more: cut or rebuild. At 0.8 times or less: candidate for more budget.
6. **Budget room.** For a candidate with a daily budget, read the last 7 days one day at a time (same `date_from` and `date_to`), at the level that holds the budget: `ad_group` or `campaign`. It has room to grow if it spent 95% or more of its daily budget on more than half the days. Suggest a first step of at most 10%, then wait 7 to 14 days.
7. **On, but not delivering.** List anything with status ENABLE and no spend. Quote its delivery status as returned. If unclear, ask for a screenshot.
8. **One ad carries everything.** Name ad groups where one ad has 80% or more of the spend, or where only one ad is on.

No target cost? Use the average cost per conversion of ad groups with the same goal, and only rank. Do not recommend cuts from it.

## Output

1. Two or three sentences: the biggest problem, its spend, and what could change the verdict.
2. Table: campaign or ad group, finding, evidence, spend in the period, next step. Highest spend first, at most 8 rows.
3. Up to three next steps with amounts.
4. What was not checked.

The spend shows what is affected, not a promised saving. Calculate rates from totals, never from averaged daily rates.

## Changes

Possible after a yes: switch a campaign, ad group or ad on or off (`tiktok_ads_set_campaign_status`, `tiktok_ads_set_ad_group_status`, `tiktok_ads_set_ad_status`) and change a budget (`tiktok_ads_update_campaign_budget`, `tiktok_ads_update_ad_group_budget`). If a campaign shows budget null, its budgets are on the ad groups.

1. Read the current value again.
2. Show the account, the object with its ID, old value, new value and possible cost, for example "daily budget 50 to 55 USD, about 5 USD more a day".
3. Wait for a clear yes to that exact change.
4. Make it, then read the value back with the matching list tool and report it.

Suggest switching off, never deleting. Deleting is permanent. Do it only if the user asks for it in clear words and confirms the exact list.

## Limits

The server does not return learning status, attribution windows, placements, bids, audiences, reach or frequency. Ask for screenshots of the ad group settings, or mark these "not checked". Recent conversions can still arrive, so call the last days provisional.
