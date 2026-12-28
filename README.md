# Jaridor | 10 n8n workflows for Apify

Start with [syndicated news](workflows/03.json) if your summarizer processes the same article twice. Use [URL-only matching](workflows/04.json) when merging related headlines would hide important updates.

**Want to check the output before importing a workflow?** [See how four articles become two stories](https://github.com/Jaridor/apify-integration-examples#try-four-articles-in-apify). You can inspect the sample without an account or use the [Python, JavaScript, Google Sheets and Make.com examples](https://github.com/Jaridor/apify-integration-examples) without n8n.

## Run a sample

1. Download one JSON file and import it into n8n using Import from File. A self-hosted instance works.
2. In Compare on Apify, select an n8n Header Auth credential. Set the name to `Authorization` and the value to `Bearer YOUR_APIFY_TOKEN`. Never paste secrets into the workflow or commit them.
3. Run manually. Check the HTTP node for raw rows and the last node for the review table. No email, CRM or spreadsheet writes occur.
4. Replace sample data in Sample input. Use only data you may send to Apify. Restrict access to execution logs. Start with small batches. Empty matches may produce zero workflow items.

## Choose a workflow

| Import | Apify Actor and use case | Actor rows → final rows |
|---|---|---|
| [01](workflows/01.json) | [Review CRM changes by email](https://apify.com/jaridor/dataset-merge-deduplicate-change-tracker) | 4 → 4 |
| [02](workflows/02.json) | [Find new businesses by place ID](https://apify.com/jaridor/dataset-merge-deduplicate-change-tracker) | 1 → 1 |
| [03](workflows/03.json) | [Group syndicated stories before AI summaries](https://apify.com/jaridor/rss-news-deduplicator-for-n8n-ai-briefings) | 2 → 2 |
| [04](workflows/04.json) | [Remove tracked URLs without merging headlines](https://apify.com/jaridor/rss-news-deduplicator-for-n8n-ai-briefings) | 3 → 3 |
| [05](workflows/05.json) | [Select distinct video frames for vision](https://apify.com/jaridor/video-frame-extractor-ai-vision-optimizer) | 3 → 3 |
| [06](workflows/06.json) | [Label screenshots by actual timestamp](https://apify.com/jaridor/video-frame-extractor-ai-vision-optimizer) | 3 → 3 |
| [07](workflows/07.json) | [Find competitor domains cited across three answers](https://apify.com/jaridor/ai-citation-change-monitor) | 3 → 1 |
| [08](workflows/08.json) | [Audit brand mentions without backlinks](https://apify.com/jaridor/ai-citation-change-monitor) | 4 → 1 |
| [09](workflows/09.json) | [Shortlist SaaS comparison keywords](https://apify.com/jaridor/autocomplete-keyword-monitor) | 36 → 7 |
| [10](workflows/10.json) | [Group local service searches by seed](https://apify.com/jaridor/autocomplete-keyword-monitor) | 41 → 3 |

## Reading the results

- **01** A saved owner and note survive an incoming change. Two conflicting rows go to review. A missing row is not a deletion. When customizing, include every protected column, including opt-outs.
- **02** Only B is new. Replace both arrays with complete snapshots and keep placeId as a string.
- **03** Four articles become two summaries to prepare. Keep all source links. Supply one array of articles per run.
- **04** Four articles become three links. Use this stricter rule for news where similar headlines can describe different events.
- **05** Use a direct public MP4 or WebM, not a player page. Three is a ceiling. Save images before storage expires.
- **06** Request 0, 1.5 and 3 seconds. The nearest available frame can differ. Keep timestamps in ascending order for this comparison.
- **07** Three fictional answers for one prompt. Inspect the rival domain across all pages. Supply your own answers, no AI calls are made.
- **08** A fictional invoicing brand appears three times without an owned link. Compare mentions with citations at prompt level.
- **09** US English suggestions with free, cheap or open source. Preview does not save history. This does not measure traffic.
- **10** One row per seed with watch matches. Preview is on. Repeat with preview off and a dedicated project to build a history.

## Costs and validation

These examples use paid Jaridor Actors. I maintain them and can earn from usage. The Actor charge cap per sample is $0.01, or $0.03 for 07 and 08. Check current Apify pricing and your platform allowance. Increasing inputs can hit the cap and produce incomplete results. Check run status before using results. A timeout may leave a run active.

Counts are from 21 December 2026. We tested the inputs on Apify and replayed the results through the JavaScript steps locally. Video links were replaced with placeholder URLs for replay. No end-to-end n8n execution was performed. Suggestions and video content can change. Examples 07 and 08 assume one prompt per execution.
