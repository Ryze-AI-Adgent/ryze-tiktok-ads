---
name: tiktok-ads-pixel-check
description: 'Checks whether TikTok purchase numbers can be trusted: compares them with real shop orders and Google Analytics, and uses Events Manager screenshots to look for double counting between the Pixel and the Events API. Use when asked "TikTok shows more purchases than Shopify", "is my TikTok pixel working", "TikTok conversions stopped", "is the Events API counting twice". For weak results with healthy tracking use tiktok-ads-audit.'
---

# TikTok pixel and Events API check

The user learns whether TikTok's count can be trusted and who must fix what.

## Before you start

- Ask in one message: what counts as a conversion, where real orders or leads are recorded, whether the site sends events from the Pixel, the Events API or both, and the time zone of the TikTok account.
- Default dates: 28 complete days, ending at least 3 days ago, the same everywhere. State them.
- This skill changes nothing. Fixes happen on the website, in the shop app or in Events Manager.
- Never ask for access tokens, passwords or customer details.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first, ask which one, and pass it as `workspace` in every call.
2. If a needed platform is missing, call `ryze_create_connection_link` with provider `tiktok_ads`, `shopify` or `google_analytics` and give the user the link, or ask for a file.
3. TikTok: call `tiktok_ads_list_accounts` and ask which account if there are several. Call `tiktok_ads_list_ad_groups` for goals, then `tiktok_ads_get_performance` at level `ad_group`, once for each of the 4 weeks. The goal does not name the event, so ask which ad groups optimize for a purchase. Add up conversions only for those.
4. Shopify: call `shopify_get_shop` for currency and time zone, then `shopify_get_orders_summary` for the same weeks. If `truncated` is true, use shorter ranges and add them up.
5. Google Analytics: call `ga4_list_properties`, then `ga4_run_report` with metric `ecommercePurchases`: once by `date`, once by `date` and `sessionSourceMedium` with `limit` 500.

If a result says `incomplete`, narrow it. Missing rows are not zero. If a tool says a plan is needed, say so once and offer files.

**From the user, always.** Screenshots from Events Manager (Tools, Events): the purchase event per day for browser and server, and the Diagnostics tab. The server does not return these.

**From files.** Orders per day (date, count, total) and a TikTok report per day (cost, conversions, purchase value).

## Checks

The limits are rules of thumb.

1. **Total.** R = TikTok purchases / real orders. TikTok counts only purchases it credits to its own ads, so R is normally well below 1. R above 1.00 is a strong sign of double counting. First rule out different dates, time zones and order filters.
2. **Week by week.** Compare R between weeks. If a week is above 1.5 times the median week or below half of it, read TikTok and orders day by day (same `date_from` and `date_to`) to find the start.
3. **A gap.** Look for days with spend but 0 purchases in TikTok. Expected purchases = real orders x the usual R. When the zero days add up to 3 or more expected purchases, call it a break and give the first day. Ask what changed that day.
4. **Order value.** TikTok conversion value / conversions, against the shop's average order value, in the same currency. From 0.8 to 1.2 times is fine. About 100 or 0.01 times means cents mixed with whole units. No value: it may not be sent.
5. **Pixel plus Events API.** TikTok's documented rule: when both send a purchase, both must carry the same event name and the same `event_id`, or it may be counted twice. Browser plus server events at 1.3 or more per real order are a hint, not proof. Confirm with one test purchase in Events Manager, Test Events.
6. **Pixel only.** Ad blockers or cookie consent can hide some purchases. Having no Events API is not a fault.
7. **Google Analytics.** Its total should be about 0.8 to 1.02 of real orders; if not, do not rely on it. If rows with TikTok as the source drop to 0 for 2 days or more while TikTok still reports purchases, look for ads without UTM tags or a redirect that drops them. Sales may be fine.

For leads, use the CRM count and skip check 4.

## Output

1. Two or three sentences: can the number be trusted, the main problem, and since when.
2. Table: week, TikTok spend, TikTok purchases, real orders, R, Google Analytics purchases, verdict.
3. Findings: evidence, confirmed or possible, who fixes it, how to test it.
4. Affected spend: TikTok spend since the start date in ad groups that optimize for this event. It is not lost money.
5. What was not checked.

After a fix, repeat the comparison on the first 7 complete days. TikTok may then show fewer purchases, because duplicates are gone.

## Limits

- TikTok may credit a purchase to the day of the click or view, so single days can disagree.
- Shopify usually exposes only the last 60 days of orders. Its total is after edits and refunds; TikTok's may not be.
- The server does not split click and view credit. Ask for that export if it matters.
- Orders carry no ad source here, so no order can be proven to come from TikTok.
