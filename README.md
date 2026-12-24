# TikTok Ads by Ryze AI

Ask your AI assistant about your TikTok Ads and get an answer built on your own numbers: where money goes without results, which videos are wearing out, why costs rose, whether TikTok counts your sales correctly, and which creator posts are cleared for your next campaign. Each answer starts with the main point, shows the figures behind it and ends with a few next steps. Once you confirm a step, the assistant can switch campaigns, ad groups and ads on or off, or change a budget.

Ryze AI is independent of TikTok. TikTok does not make, sponsor or endorse this plugin.

## What you can ask

- "Audit my TikTok ads for the last 14 days. My target is 25 USD per purchase."
- "Which TikTok videos should I replace first?"
- "Why did my TikTok cost per sale go up this month?"
- "TikTok shows more purchases than Shopify. Which number is right?"
- "Which Spark Ads permissions end before our campaign does?"

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `tiktok-ads-audit` | "Where am I wasting money on TikTok?" | Problems ranked by the spend they touch, and up to three next steps |
| `tiktok-ads-creative-fatigue` | "Are my TikTok ads worn out?" | A verdict for each ad: keep, watch, replace or not enough data |
| `tiktok-ads-performance-drop` | "Why did results get worse?" | The ad groups behind the change, and what moved: ad price, clicks or sales after the click |
| `tiktok-ads-pixel-check` | "Can I trust TikTok's purchase count?" | TikTok purchases next to real orders, week by week, and what to fix |
| `tiktok-ads-spark-review` | "Are our creator posts cleared for this campaign?" | Posts that are ready, blocked or need renewal, and the spend that depends on them |

## What you need

- **For live data:** a Ryze AI account with an active plan or trial, and your TikTok Ads account connected in it. For the pixel check, Shopify and Google Analytics help too. Frequency, pixel events, learning status and Spark Ads permissions are not in the live data, so the assistant will ask for a screenshot or export.
- **For files:** CSV or XLSX reports from TikTok Ads Manager with cost, impressions, clicks and conversions. Screenshots work as well, with less detail.

## How it connects

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`, run by Ryze AI. When you first use live data, your AI assistant asks you to sign in to Ryze AI and choose a workspace. You never paste a password or API key into the chat. The assistant then sends requests to the server, and the server reads from the accounts you connected in Ryze AI.

## What the server can do

All Ryze AI plugins share one server, so it has more tools than this plugin needs. Your assistant can see them once you sign in. They work only on platforms you connected.

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; ads in the public Meta Ad Library; Google Analytics 4 and Search Console reports; Google Drive files and sheets; Shopify products, content and order totals; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups or ad sets, ads and keywords on or off, change budgets and keyword bids, add keywords, create and edit Google search ads, upload images to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch, change, pause and resume campaigns that Ryze AI manages for you, which spend your ad budget and carry a Ryze AI fee.
- **Publish and edit content:** publish WordPress drafts and edit live WordPress posts and pages, edit Shopify product descriptions and article texts, edit the search title and description of Shopify products, collections, pages and articles, and submit a sitemap to Search Console.
- **Edit Google Drive files:** create Google Sheets and Docs, and add or replace content in them.
- **Delete:** delete or archive campaigns, ad groups or ad sets, and ads on Meta, TikTok and LinkedIn, remove Google Ads and Microsoft Ads keywords, remove images and texts from Google Ads asset groups, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Send and schedule:** create scheduled tasks that Ryze AI runs on its own and emails the result, and send feedback to the Ryze AI team.
- **Change access:** create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser.

## Stay in control

The skills tell the assistant to read first, show you every change with its old and new value, and wait for your yes. That is an instruction, not a technical lock. You can also:

- open the connector settings in your AI app and, where the app allows it, block the tools you do not want or require a confirmation before they run;
- connect only the platforms you need;
- work from files and not sign in at all.

## Privacy and support

The plugin itself has no scripts, no hooks and no tracking, and it stores nothing. With live data, Ryze AI handles your data under its [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use). For help, go to https://help.get-ryze.ai/.

## License

MIT. See the LICENSE file.
