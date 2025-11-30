# TikTok Trending Videos Scraper

![banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/tiktok-trends.png)

Discover what resonates on TikTok and enhance your engagement with your audience.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/zKZGQORXyyBBeJtdg/JoEEu0RmScNHfNfXM-videos.png" alt="Tiktok Trending Videos Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/tiktok-trending-videos-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## What is TikTok Trending Videos Scraper?

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.9` |
| **Last Update** | Nov 30, 2025 |

---



TikTok Trending Videos Scraper is a powerful tool that allows you to extract data from trending TikTok videos. To get that data, just insert the URL of the TikTok page or profile and click the "Save & Start" button.

## What TikTok videos data can I extract?

With this TikTok API, you will be able to extract the following data from TikTok videos:

- **Item ID:** Unique ID of the video.
- **Cover Image:** Image of the video.
- **Video URL:** URL of the video.
- **Video Title:** Title of the video.
- **Video Description:** Description of the video.
- **Video Duration:** Duration of the video.

and more!

## Why scrape TikTok videos?

- **Competition Monitoring:** Identify what successful videos are doing right, or wrong, and how you can improve your content strategy.

- **Market Research:** Analyze popular trends and content within your niche and country

- **Data-Driven Strategy:** Use the extracted data to inform your content and marketing strategy.

- **Trend Analysis:** Monitor trends and brand sentiment, using the data to make informed decisions.

## How do I use TikTok Trending Videos Scraper?

TikTok Trending Videos Scraper is designed to be user-friendly, even if you've never extracted data from the web before. Here's how you can scrape TikTok data with this tool:

1. **Create a free Apify account** using your email.
2. **Open TikTok Trending Videos Scraper**.
3. **Choose the input parameters** you want to use.
4. **Click "Start"** and wait for the data to be extracted.
5. **Download your data** in JSON, XML, CSV, Excel, or HTML format.

## 📥 Input

The input for TikTok Trending Videos Scraper should be URLs of TikTok profiles you want to scrape data from. Here's a sample input in JSON format:

```json
{
  "countryCode": "TR",
  "sortBy": "like",
  "maxItems": 100,
  "period": "7",
  "includeDetailedVideoData": false
}
```

`includeDetailedVideoData` (optional) fetches each video page to add engagement stats and playable video links. Enabling it makes the run slower and more expensive.

## 📤 Output

The results will be wrapped into a dataset which you can find in the Storage tab. Here's an excerpt from the dataset you'd get if you apply the input parameters above:

```json
[
  {
    "country_code": "TR",
    "cover": "https://p16-vod-sign-useast2a.tiktokcdn-eu.com/tos-useast2a-p-0037-euttp/oIfnDw9AhAAia2ovygBEnzIvIExVGKKXZiKB9u~tplv-noop.image?x-expires=1721486181&x-signature=vwWfG22Qyit1LHAvvdif58DPmUE%3D",
    "duration": 15,
    "id": "7368780573407448352",
    "item_id": "7368780573407448352",
    "item_url": "https://www.tiktok.com/@mnm_pipi/video/7368780573407448352",
    "region": "Turkey",
    "title": "Join us in our Paris lab and meet VISIA, our skincare tool that captures the evolution of your skin! ​👀 #Botanicalskincare #ActBeautiful​ #yvesrocher #behindthescenes"
  }
]
```

When `includeDetailedVideoData` is `true`, each item also includes engagement stats and a direct video link, for example:

```json
{
  "likes": 12345,
  "comments": 456,
  "bookmarks": 789,
  "shares": 1011,
  "videoUrl": "https://v16-webapp.tiktok.com/video/tos/.../video.mp4"
}
```

You can choose in which format to download your TikTok data: CSV, Excel spreadsheet, JSON, JSONL, HTML table, or XML.

---

For further assistance, feel free to reach out to our support team or consult the [documentation](#). Happy scraping!

## Why use the TikTok Ads Scraper?

- ⚡️ **Fast** - The scraper is fast and efficient, allowing you to scrape ads in a programmatic way.

- 🤙 **Easy to use** - The scraper is easy to use and requires no coding knowledge. All you need to do is input the query you want to scrape and the scraper will do the rest.

- ☑️ **Well-Maintained** - The scraper is maintained by the Lexis Solutions team, ensuring that it is always up-to-date and working properly.

## FAQ

- **How to find trending videos on TikTok?**

  To find trending videos on TikTok, you can use the TikTok Trending Videos Scraper. This tool allows you to search for videos by country, follower count, and more.

- **Is there a trending videos API for TikTok?**

  Currently, there is no official API for TikTok trending videos. However, you can use the TikTok Trending Videos Scraper to extract data from trending videos on TikTok.

- **How to scrape TikTok videos data?**

  To scrape TikTok videos data, you can use the TikTok Trending Videos Scraper on Apify. Simply input the TikTok profile URL you want to scrape and the scraper will do the rest.

- **Is scraping TikTok data legal?**

  Scraping TikTok data is legal as long as you comply with TikTok's terms of service. Make sure to read and understand TikTok's terms of service before scraping any data.

- **How much does it cost?**
  The cost for using the TikTok Trending Videos Scraper is shown on the top of this page. You can also check the Apify Store page for more information.

## Need to scrape more trends on TikTok?

👉 [TikTok Trending Creators API/Scraper](https://apify.com/lexis-solutions/tiktok-trending-creators-scraper)

👉 [TikTok Trending Songs API/Scraper](https://apify.com/lexis-solutions/tiktok-trending-songs-scraper)

👉 [TikTok Trending Hashtags API/Scraper](https://apify.com/lexis-solutions/tiktok-trending-hashtags-scraper)

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!
