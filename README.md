<p align="center"><a href="https://apify.com/social_developer/instagram-reels-scraper"><img src="assets/logos/instagram.webp" alt="Instagram Reels Scraper logo" width="120"></a></p>

<p align="center"><a href="https://celine1515.github.io/instagram-reels-scraper/"><img src="assets/banner.jpg" alt="Instagram Reels Scraper for Views, Likes and Comments" width="100%"></a></p>

# Instagram Reels Scraper for Views, Likes and Comments

Check Instagram reel views by link, for one reel or a thousand.

[![Apify](https://img.shields.io/badge/Apify-Run%20scraper-246DFF?style=for-the-badge)](https://apify.com/social_developer/instagram-reels-scraper) [![Website](https://img.shields.io/badge/Website-Live%20guide-111827?style=for-the-badge)](https://celine1515.github.io/instagram-reels-scraper/) [![Price](https://img.shields.io/badge/Price-%241.00%20per%201K-0F9D58?style=for-the-badge)](https://apify.com/social_developer/instagram-reels-scraper/pricing) [![Login](https://img.shields.io/badge/Login-Not%20required-6B7280?style=for-the-badge)](https://celine1515.github.io/instagram-reels-scraper/#faq) [![MCP](https://img.shields.io/badge/MCP-Ready-7C3AED?style=for-the-badge)](https://celine1515.github.io/instagram-reels-scraper/#api)

**[Try the Instagram Reels Scraper free on Apify](https://apify.com/social_developer/instagram-reels-scraper)** or **[open the interactive website](https://celine1515.github.io/instagram-reels-scraper/)**.


## Contents

* [What is the Instagram Reels Scraper?](#what-is-the-instagram-reels-scraper)
* [Why use this Instagram reels scraper](#why-use-this-instagram-reels-scraper)
* [What data the Instagram reels scraper extracts](#what-data-the-instagram-reels-scraper-extracts)
* [How to scrape Instagram reels views from a link](#how-to-scrape-instagram-reels-views-from-a-link)
* [Input options](#input-options)
* [Ready to use examples](#ready-to-use-examples)
* [Instagram Reels Scraper use cases](#instagram-reels-scraper-use-cases)
* [Instagram reels scraper API for Python, JavaScript and cURL](#instagram-reels-scraper-api-for-python-javascript-and-curl)
* [Use the Instagram reels scraper with ChatGPT, Claude, Cursor and Codex](#use-the-instagram-reels-scraper-with-chatgpt-claude-cursor-and-codex)
* [Automation with n8n, Make, Zapier and Google Sheets](#automation-with-n8n-make-zapier-and-google-sheets)
* [Instagram reels scraper pricing](#instagram-reels-scraper-pricing)
* [Instagram views checker online without an extension](#instagram-views-checker-online-without-an-extension)
* [What the Instagram reels scraper costs](#what-the-instagram-reels-scraper-costs)
* [When to use a different Instagram scraper](#when-to-use-a-different-instagram-scraper)
* [Limitations](#limitations)
* [Instagram reels scraper FAQ](#instagram-reels-scraper-faq)
* [More scrapers by Celine](#more-scrapers-by-celine)
* [Related searches](#related-searches)
* [Contact](#contact)


## What is the Instagram Reels Scraper?

> The Instagram Reels Scraper by Celine is an Instagram reels scraper on Apify that reads public reel and post links. For each link it returns plays, views, likes, comments, caption, hashtags, music and the creator. It needs no Instagram login and costs 1 dollar per 1,000 results.

Checking Instagram reel views by hand is slow, and the number on screen is often rounded. This Instagram reels scraper takes the link and gives you the exact figures. Paste one reel or a whole campaign list and download the results as a spreadsheet.

It is built for people who already have the links. Agencies get them from creators, brands keep them in campaign trackers and analysts export them from listening tools. Instead of crawling entire profiles, this IG reels scraper goes straight to each reel you name.

The price is 1 dollar per 1,000 results with no separate platform usage charge. That makes it a cheap Instagram reels scraper for daily tracking, where you check the same reels again and again.

| Quick facts | |
| --- | --- |
| Platform | Instagram |
| Runs on | Apify cloud |
| Actor name | `social_developer/instagram-reels-scraper` |
| Actor ID | `GLcl7jwhshuWdvkiD` |
| Price | $1.00 per 1,000 results |
| Free trial | Yes, with the free Apify plan |
| Instagram login | Not required |
| Export formats | JSON, CSV, Excel, XML, HTML |
| Integrations | API, Python, JavaScript, MCP, n8n, Make, Zapier, Google Sheets |
| Publisher | [Celine on Apify](https://apify.com/social_developer) |

## Why use this Instagram reels scraper

| Feature | What it means for you |
| --- | --- |
| **Reel views by link** | Plays and views are returned as exact numbers in videoPlayCount and videoViewCount. |
| **Likes and comments** | Engagement counts come with every reel. |
| **Music and audio** | See the song, the artist and whether the reel uses original audio. |
| **Caption and hashtags** | Captions, hashtags, mentions and tagged users are included. |
| **One input** | The only thing you need to provide is a list of links. |
| **No login** | Public reels are read without your Instagram account. |

## What data the Instagram reels scraper extracts

Every result is one row in an Apify dataset. These are the main fields you will work with.

| Field | Description |
| --- | --- |
| `inputUrl` | The Instagram link you submitted |
| `url` | Canonical link to the post |
| `shortCode` | Instagram shortcode |
| `videoPlayCount` | Number of plays |
| `videoViewCount` | Number of views |
| `likesCount` | Number of likes |
| `commentsCount` | Number of comments |
| `caption` | Caption text |
| `hashtags` | Hashtags in the caption |
| `mentions` | Accounts mentioned in the caption |
| `ownerUsername` | Creator username |
| `ownerFullName` | Creator display name |
| `ownerId` | Creator ID |
| `videoUrl` | Video file link |
| `displayUrl` | Cover image link |
| `videoDuration` | Video length in seconds |
| `musicInfo` | Song and artist or original audio |
| `taggedUsers` | Accounts tagged in the post |
| `timestamp` | Publish time |
| `productType` | Type of post |
| `error` | Only present when that link failed |

### Sample output

This sample shows the shape of a result. The values are illustrative.

```json
{
  "inputUrl": "https://www.instagram.com/reel/DfO3rWXT4F7/",
  "shortCode": "DfO3rWXT4F7",
  "ownerUsername": "example_creator",
  "videoPlayCount": 254300,
  "videoViewCount": 254300,
  "likesCount": 18200,
  "commentsCount": 412,
  "videoDuration": 28.4,
  "caption": "Morning routine",
  "hashtags": [
    "morning",
    "routine"
  ]
}
```

## How to scrape Instagram reels views from a link

1. **Copy the reel links.** Use the share option on Instagram or copy links from your tracker.
2. **Open the scraper.** Open the Instagram Reels Scraper on Apify.
3. **Paste and start.** Add the links to the urls field and press Start.
4. **Export the views.** Download CSV, Excel or JSON with views, likes and comments.

Open the scraper here: [https://apify.com/social_developer/instagram-reels-scraper](https://apify.com/social_developer/instagram-reels-scraper)

## Input options

| Option | Type | Description |
| --- | --- | --- |
| `urls` | List | Public Instagram reel or post links. Required. |

### Example input

```json
{
  "urls": [
    "https://www.instagram.com/reel/DfO3rWXT4F7/"
  ]
}
```

## Ready to use examples

### Bulk reel check

Put every reel in the same run to keep costs down.

```json
{
  "urls": [
    "https://www.instagram.com/reel/DfO3rWXT4F7/",
    "https://www.instagram.com/reel/DbDp7T4olyC/"
  ]
}
```

### Reels and posts together

Regular post links work in the same list.

```json
{
  "urls": [
    "https://www.instagram.com/reel/DfO3rWXT4F7/",
    "https://www.instagram.com/p/DbDp7T4olyC/"
  ]
}
```


## Instagram Reels Scraper use cases

### Influencer campaign tracking

Verify the views a creator reports before you approve the invoice.

### Trend and audio research

Find out which sounds are attached to the best performing reels in your niche.

### Competitor benchmarking

Compare reel performance across brands using the same metrics for all of them.

### Automated reporting

Schedule a daily run and chart how views build up after publishing.


## Instagram reels scraper API for Python, JavaScript and cURL

You can run the Instagram Reels Scraper from your own code with the Apify API. Create a token in your Apify account settings and keep it in an environment variable called `APIFY_TOKEN`.

### Python

Install the client with `pip install apify-client`.

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("social_developer/instagram-reels-scraper").call(run_input={
    "urls": [
        "https://www.instagram.com/reel/DfO3rWXT4F7/"
    ]
})

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item)
```

### JavaScript and Node.js

Install the client with `npm install apify-client`.

```javascript
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor("social_developer/instagram-reels-scraper").call({
  "urls": [
    "https://www.instagram.com/reel/DfO3rWXT4F7/"
  ]
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### cURL

This request runs the scraper and returns the results in one response. It suits smaller jobs.

```bash
curl -X POST "https://api.apify.com/v2/actors/social_developer~instagram-reels-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://www.instagram.com/reel/DfO3rWXT4F7/"]}'
```

## Use the Instagram reels scraper with ChatGPT, Claude, Cursor and Codex

The Instagram Reels Scraper is available as a tool through the Apify MCP server. Add the address below to any client that supports remote MCP servers and sign in with your Apify account when asked.

```json
{
  "mcpServers": {
    "instagram-reels-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=social_developer/instagram-reels-scraper"
    }
  }
}
```

Then ask your assistant in plain language. For example:

```text
Use the Apify Actor social_developer/instagram-reels-scraper with this input and summarise the results in a table: {"urls": ["https://www.instagram.com/reel/DfO3rWXT4F7/"]}
```

Coding agents such as Codex, Claude Code and Cursor can also call it from a script with the Python or JavaScript examples above. The exact Actor name to give an agent is `social_developer/instagram-reels-scraper`.

## Automation with n8n, Make, Zapier and Google Sheets

Apify has ready integrations for n8n, Make and Zapier, so you can add this Instagram reels scraper to a workflow without writing code. A common setup is a scheduled run that appends new rows to Google Sheets and posts a short summary to Slack or email. Inside Apify you can also save tasks, set schedules and attach webhooks that fire when a run finishes.

## Instagram reels scraper pricing

It costs $1.00 per 1,000 results, with no separate platform usage charge. A very small start fee also applies to each run. You can start for free with the monthly credit included in the free Apify plan, and there is no subscription for this scraper.

| Results | Cost |
| --- | --- |
| 100 | $0.10 |
| 1,000 | $1.00 |
| 10,000 | $10.00 |
| 100,000 | $100.00 |

Prices were checked on December 27, 2026. The [pricing tab on Apify](https://apify.com/social_developer/instagram-reels-scraper/pricing) always shows the current rate.

## Instagram views checker online without an extension

A lot of Instagram views checker tools are browser extensions or mobile apps that ask for your login. Handing over your account is a real risk. This scraper runs on Apify and only needs the public link. It also handles bulk lists, which most single link checkers cannot.

## What the Instagram reels scraper costs

Each result costs 0.001 dollars, so 1,000 reels cost 1 dollar. There is also a tiny start fee for each run. Because of that start fee it is cheaper to put all your reels in one run than to start a separate run for each link. A free Apify account includes monthly credit you can use to test it.

## When to use a different Instagram scraper

This tool does not browse a profile or search hashtags. If you want every reel from an account, first collect the links and then bring them here. If you only need follower counts, the Instagram Follower Count Scraper is the better fit.

## Limitations

* Works from reel and post links. It does not crawl profiles or hashtags.
* Shares and saves are not publicly available for other accounts.
* It returns comment counts, and the text of comments is not included.
* Private accounts cannot be read.

## Instagram reels scraper FAQ

### How do I check Instagram reel views by link?

Paste the reel link into the Instagram Reels Scraper on Apify and run it. The videoPlayCount field shows the number of plays.

### Is there a free Instagram reels scraper?

You can try this one free with the monthly credit on a free Apify account. After that it costs 1 dollar per 1,000 results.

### Do I need an Instagram login?

No. Public reels are read without logging in.

### Can I scrape many Instagram reels at once?

Yes. Add all the links to the urls list in a single run.

### Is there an Instagram reels scraper API?

Yes. Call social_developer/instagram-reels-scraper through the Apify API from Python, JavaScript or any HTTP client.

### Does it show which music a reel uses?

Yes. The musicInfo field includes the song name, the artist and whether it is original audio.

### Can it get shares and saves?

No. Instagram does not make shares and saves public for other accounts.

### Does this increase reel views?

No. It only reads the current numbers.

### Can I schedule the Instagram reels scraper to run automatically?

Yes. Save your input as a task in Apify and add a schedule, for example every morning or once a week. Each run creates a new dataset that you can download or send on to another app.

### Which file formats can I export?

Apify datasets can be downloaded as JSON, CSV, Excel, XML, HTML or RSS. You can also send them to Google Sheets, a database or a webhook.

### Does this GitHub repository contain the scraper code?

No. This repository is the documentation and guide for the Instagram Reels Scraper. The scraper itself is hosted and maintained on Apify, where you can run it in your browser or through the API.

### Is it legal to scrape Instagram data?

The scraper only collects publicly available data. Public data can still include personal information, which is protected by laws such as the GDPR. Make sure you have a legitimate reason to collect it, respect the terms of Instagram and ask a lawyer if you are unsure.


## More scrapers by Celine

| Scraper | Guide | Run |
| --- | --- | --- |
| <img src="assets/logos/instagram.webp" alt="" width="28" align="absmiddle"> Instagram Post Scraper | [Website](https://celine1515.github.io/instagram-post-scraper/) and [GitHub](https://github.com/Celine1515/instagram-post-scraper) | [Apify](https://apify.com/social_developer/instagram-post-link-scraper) |
| <img src="assets/logos/instagram.webp" alt="" width="28" align="absmiddle"> Instagram Follower Count Scraper | [Website](https://celine1515.github.io/instagram-follower-count-scraper/) and [GitHub](https://github.com/Celine1515/instagram-follower-count-scraper) | [Apify](https://apify.com/social_developer/instagram-follower-count-scraper) |
| <img src="assets/logos/facebook.webp" alt="" width="28" align="absmiddle"> Facebook Reels Play Count Scraper | [Website](https://celine1515.github.io/facebook-reels-play-count-scraper/) and [GitHub](https://github.com/Celine1515/facebook-reels-play-count-scraper) | [Apify](https://apify.com/social_developer/facebook-playcount-scraper) |
| <img src="assets/logos/facebook.webp" alt="" width="28" align="absmiddle"> Facebook Posts and Reels Scraper | [Website](https://celine1515.github.io/facebook-post-scraper/) and [GitHub](https://github.com/Celine1515/facebook-post-scraper) | [Apify](https://apify.com/social_developer/facebook-posts-links-scraper) |
| <img src="assets/logos/facebook.webp" alt="" width="28" align="absmiddle"> Facebook Profile and Page Scraper | [Website](https://celine1515.github.io/facebook-page-scraper/) and [GitHub](https://github.com/Celine1515/facebook-page-scraper) | [Apify](https://apify.com/social_developer/facebook-profile-page-scraper) |
| <img src="assets/logos/x.webp" alt="" width="28" align="absmiddle"> X Scraper Studio | [Website](https://celine1515.github.io/twitter-x-scraper/) and [GitHub](https://github.com/Celine1515/twitter-x-scraper) | [Apify](https://apify.com/social_developer/x-scraper-studio) |
| <img src="assets/logos/x.webp" alt="" width="28" align="absmiddle"> X Twitter Profile Timeline Scraper | [Website](https://celine1515.github.io/twitter-profile-scraper/) and [GitHub](https://github.com/Celine1515/twitter-profile-scraper) | [Apify](https://apify.com/social_developer/x-twitter-profile-timeline-scraper) |
| <img src="assets/logos/reddit.webp" alt="" width="28" align="absmiddle"> Reddit Scraper | [Website](https://celine1515.github.io/reddit-scraper/) and [GitHub](https://github.com/Celine1515/reddit-scraper) | [Apify](https://apify.com/social_developer/reddit-scraper) |
| <img src="assets/logos/reddit.webp" alt="" width="28" align="absmiddle"> Reddit Post and Comment Scraper | [Website](https://celine1515.github.io/reddit-comment-scraper/) and [GitHub](https://github.com/Celine1515/reddit-comment-scraper) | [Apify](https://apify.com/social_developer/reddit-post-scraper) |
| <img src="assets/logos/threads.webp" alt="" width="28" align="absmiddle"> Threads Profile and Posts Scraper | [Website](https://celine1515.github.io/threads-scraper/) and [GitHub](https://github.com/Celine1515/threads-scraper) | [Apify](https://apify.com/social_developer/threads-profile-scraper) |
| <img src="assets/logos/youtube.webp" alt="" width="28" align="absmiddle"> YouTube Video and Shorts Scraper | [Website](https://celine1515.github.io/youtube-video-scraper/) and [GitHub](https://github.com/Celine1515/youtube-video-scraper) | [Apify](https://apify.com/social_developer/youtube-video-link-scraper) |
| India Instagram Influencer Scraper | Search Indian Instagram creators | [Apify](https://apify.com/social_developer/india-instagram-influencer-scraper-modashs) |

## Related searches

People find this page when they look for instagram reels scraper, instagram reel scraper, ig reels scraper, instagram reel views checker, instagram views checker by link, instagram views checker online, scrape instagram reels, instagram reels scraper free, instagram reels scraper api, instagram reels scraper apify, instagram reels views scraper, ig views checker, cheap instagram scraper, instagram reel views count or instagram scraper no login.

## Contact

Questions, custom scrapers and partnerships are welcome at [socialdeveloperx@gmail.com](mailto:socialdeveloperx@gmail.com). For a problem with a specific run, open an issue on the [Apify page](https://apify.com/social_developer/instagram-reels-scraper/issues) and include the run link.

<sub>This is an independent tool built by Celine. It is not affiliated with or endorsed by Instagram. Last updated December 27, 2026.</sub>
