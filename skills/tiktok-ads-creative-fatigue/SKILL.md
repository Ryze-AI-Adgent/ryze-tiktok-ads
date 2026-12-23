---
name: tiktok-ads-creative-fatigue
description: 'TikTok Ads creative fatigue check with Ryze AI: find video ads that are wearing out compared with their own first weeks, and see whether to replace the video or widen the audience. Use when asked "are my TikTok ads fatigued", "which TikTok ads should I replace", "is this video worn out". For a full account review use tiktok-ads-audit; for a rise in cost across the account use tiktok-ads-performance-drop.'
---

# TikTok creative fatigue check

The user gets a verdict for each ad: keep, watch, replace, or not enough data.

## Before you start

- Ask which ad groups target people who already know the brand (retargeting), and read those separately.
- Ask how long a click usually takes to become a sale. If more than a few days, costs for the latest week are provisional.
- Default dates: the last 6 full weeks, Monday to Sunday. Leave out the current week. State the exact dates.
- This skill reads and advises. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first, ask which one, and pass it as `workspace` in every call.
2. If TikTok Ads is not connected, call `ryze_create_connection_link` with provider `tiktok_ads` and give the user the link, or offer files.
3. Call `tiktok_ads_list_accounts` and ask which account if there are several.
4. Call `tiktok_ads_get_performance` with level `ad` **once per week**: `date_from` is the Monday, `date_to` the Sunday. Each call returns one total per ad for its whole range, so one call for 6 weeks shows no trend.
5. Call `tiktok_ads_list_ads` for the ad group, status, `video_id` and landing page of each ad.

If a result says `incomplete` or has exactly 200 rows, repeat that week per campaign with `campaign_id`. If a tool says a plan is needed, say so once and offer files.

**The missing half.** The server does not return frequency, reach or video views. After check 3, ask for one export for the slipping ads: TikTok Ads Manager, Analytics, Custom reports, by ad and week, with cost, impressions, reach, frequency, clicks (destination), 2-second video views and conversions. Without a weekly option, one export per week.

**From files.** The same export for all ads with spend. Do not compare live with exported clicks; they may be counted differently.

## Checks

The limits are rules of thumb.

1. **Broken, not tired?** Zero clicks in a week with 1,000 or more impressions points to a bad link or page. Zero conversions while clicks hold points to tracking: suggest `tiktok-ads-pixel-check`.
2. **Enough data?** An ad needs 4 full weeks, with 1,000 impressions and 30 clicks in each week you compare. Otherwise say "not enough data".
3. **Is the click rate falling?** Click rate = clicks / impressions. Compare the latest week with each of the ad's first two full weeks in the data. Down 25% or more against both means "slipping"; against one only, "watch".
4. **Is it only this ad?** If all other ads together fell by a similar share, the cause is probably wider: suggest `tiktok-ads-performance-drop`.
5. **Do people see it more often?** Compare weekly frequency from the export. A slipping ad with frequency up 20% or more against both first weeks is "fatigued"; otherwise "watch". Without frequency data, say "possible fatigue" at most. Never add or average weekly frequency.
6. **Replace or widen?** For fatigued ads, compare weekly reach. At 80% or more of both first weeks, replace the video. Below 80% of both, the audience is running out: widen it first, then add a new video. If they disagree, wait a week.
7. **Is the opening weaker?** 2-second views / impressions down 25% or more while the click rate holds: test a new first 2 to 3 seconds. An early sign, not fatigue.
8. **Same video elsewhere?** Group ads by `video_id`. If it holds up in another ad group, suspect the audience first.
9. **What does it cost?** Extra cost per week = latest spend minus (latest conversions x cost per conversion in the first two weeks). Skip it without early conversions.

A click rate that was low from week one means a weak ad, not a tired one.

## Output

1. Two or three sentences: ads checked, which to replace first, extra cost per week.
2. Table, worst first: ad, ad group, click rate and frequency (first weeks and latest, or "not provided"), verdict, extra cost per week.
3. Up to three next steps. New video first, then switch off the old ad, one ad group at a time.
4. Ads left out, with the reason and their spend.

## Changes

This skill can switch one ad off or on with `tiktok_ads_set_ad_status`. It cannot create or upload ads.

1. With `tiktok_ads_list_ads`, check that another ad in the ad group is on. If not, warn that the ad group will stop.
2. Show the account, ad name and ID, old status, new status, and the ad's spend last week. Switching an ad on can spend money.
3. Wait for a clear yes to that exact ad.
4. Make the change, read the status back and report it.

Switch off, never suggest deleting.

## Limits

If an ad ran before the first week in the data, its real start is unknown. Say so. The server does not show which ads are Spark Ads or their placement.
