---
name: tiktok-ads-spark-review
description: 'Checks whether creator permissions for TikTok Spark Ads cover the whole campaign, how much spend depends on posts that will expire, and how Spark Ads compare with other ads in the same ad group. Use when asked "which Spark Ads authorizations expire soon", "are my creator posts cleared for this campaign", "do Spark Ads work better for us". For worn-out videos use tiktok-ads-creative-fatigue.'
---

# Spark Ads review

Spark Ads promote a real TikTok post, often a creator's, with permission that can end. The user learns which posts are ready, blocked or need renewal, and the spend behind each.

## Before you start

- Ask for the planned first and last day of the campaign and for a list of Spark Ads: ad ID or ad name, creator alias, permission status, start date and end date. The server returns no permission details and does not mark Spark Ads.
- A table or a screenshot from TikTok Ads Manager or Content Suite is fine, without authorization codes or contact details. If a code is pasted, do not repeat it.
- Default dates for spend: the last 14 complete days. State them. Before a launch there is no spend: skip checks 4 to 6.
- This skill reads and advises. It changes nothing without a clear yes.

## Get the data

**Live data (preferred for spend and status).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first, ask which one, and pass it as `workspace` in every call.
2. If TikTok Ads is not connected, call `ryze_create_connection_link` with provider `tiktok_ads` and give the user the link, or offer files.
3. Call `tiktok_ads_list_accounts` and ask which account if there are several. Permission must be given to this exact account.
4. Call `tiktok_ads_list_ads` for the ad group, status, delivery status and display name of each ad.
5. Call `tiktok_ads_get_performance` with level `ad` for the 14 days.

If a result says `incomplete` or has exactly 200 rows, repeat it per campaign with `campaign_id`. If a tool says a plan is needed, say so once and offer files.

**From files.** The permission list is enough for checks 1 to 3. Add an ad report (ad name, ad group, status, cost, impressions, clicks, conversions) for the rest.

## Checks

1. **Match.** Match each row of the list to an ad by ID, then by exact name. No match is "unknown": ask, do not guess. Ask whether other running ads are Spark Ads too.
2. **Status.** Pending, denied or revoked means "blocked". A missing status or date means "unknown", never "ready". Posts from the brand's own linked account may be set up differently: ask for a screenshot.
3. **Dates.** Permission must cover every day from the first to the last day of the campaign, in the account's time zone. Days short = last campaign day minus permission end date. Example: permission to 27 November, campaign to 30 November: 3 days short.
4. **Spend at risk.** Spend of the ad / 14 × days short. Call it an estimate; it is too low if the ad ran fewer than 14 days.
5. **What is left without it?** In each affected ad group, list other ads with status ENABLE and their share of spend. If the expiring ad is the only one on, put it first.
6. **Spark against other ads.** Compare only inside the same ad group and dates. For click rate (clicks / impressions), each side needs 1,000 impressions and 30 clicks. For cost per conversion (spend / conversions), each side needs 10 conversions. Below these rules of thumb, say "not enough data". A difference does not prove that the Spark format caused it.
7. **Other rights.** TikTok permission is not a contract. Ask whether the creator agreement and music rights cover paid use on these dates. Report this separately.

| Verdict | When |
|---|---|
| Ready | Permission confirmed and covers all days |
| Renew | Permission confirmed but ends before the last day |
| Blocked | Pending, denied, revoked, or ends before the first day |
| Unknown | Status, date or match is missing |

## Output

1. Two or three sentences: how many posts are ready, which needs action first, and its spend.
2. Table: ad, creator alias, ad group, permission end, days short, verdict, spend in 14 days, spend at risk, who must act.
3. If compared: Spark and other ads per ad group, with counts next to rates.
4. Up to three next steps with dates, such as "ask creator A to extend to 30 November".

## Changes

After a yes, this skill can switch one ad off or on with `tiktok_ads_set_ad_status`, for example when permission has ended or was renewed. It cannot request permission or create a Spark Ad.

1. Read the ad again with `tiktok_ads_list_ads`. Check whether another ad in the group stays on.
2. Show the account, ad name and ID, old status, new status and its average daily spend. Switching on can spend money.
3. Wait for a clear yes to that exact ad.
4. Make the change, read the status back and report it.

Switch off rather than delete.

## Limits

Permission data is only as fresh as the user's list or screenshot; state its date. An ad that is running now does not prove permission for the coming days.
