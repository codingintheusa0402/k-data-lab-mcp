# K-Data Lab MCP: Korean data and e-commerce tools for AI agents

Give Claude, ChatGPT, Cursor, VS Code or any MCP client direct tools for data that is hard to get elsewhere:
**Korean music charts (Melon, Genie, Bugs, FLO, VIBE), Korean apartment prices (KB부동산, 부동산114)**, Amazon ratings,
Google Play and App Store reviews, Google Ads Transparency and Trends, Agoda and Airbnb prices, live Alaska Airlines award seats, Amazon reviews, search ranks and Best Sellers, TikTok, YouTube, X and Pinterest, Google Maps leads, food delivery menus, job listings and public Telegram channels.

Every tool is a [K-Data Lab](https://apify.com/k-data-lab) actor on the Apify Store, served through
[Apify's hosted MCP server](https://mcp.apify.com). Nothing to install or host: add one URL to your client and the
tools appear by name, so the agent doesn't have to search for them.

- No login or cookies needed for the data (except Seller Central, which reads your own account).
- Pay per result on your own Apify account; the Apify Free plan includes $5 of credit every month.
- Results come back as clean JSON rows the agent can read, filter or export.

## Quick start

1. Get an Apify API token: [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations) (free account).
2. Add the server to your client. The example below loads the Korea bundle; see [all bundles](#bundles).

**Claude Code**
```bash
claude mcp add --transport http k-data-lab "https://mcp.apify.com?tools=actors,docs,k-data-lab/korean-music-chart-scraper,k-data-lab/melon-scraper,k-data-lab/genie-scraper,k-data-lab/bugs-scraper,k-data-lab/flo-scraper,k-data-lab/vibe-scraper,k-data-lab/kbland-scraper,k-data-lab/r114-scraper" \
  --header "Authorization: Bearer <YOUR_APIFY_TOKEN>"
```

**Claude Desktop, Cursor, VS Code, Windsurf** (any client that takes `mcpServers` JSON):
```json
{
  "mcpServers": {
    "k-data-lab-korea": {
      "url": "https://mcp.apify.com?tools=actors,docs,k-data-lab/korean-music-chart-scraper,k-data-lab/melon-scraper,k-data-lab/genie-scraper,k-data-lab/bugs-scraper,k-data-lab/flo-scraper,k-data-lab/vibe-scraper,k-data-lab/kbland-scraper,k-data-lab/r114-scraper",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

Clients that support OAuth can drop the header: they will open an Apify sign-in the first time.

3. Ask in plain words:
   - "What's #1 on Melon, Genie and Bugs right now? Is it an all-kill?"
   - "지난주 멜론 주간 차트 TOP 10 보여줘"
   - "What is the KB price for 은마아파트 76㎡, and how did it change over 5 years?"
   - "Check the rating and review count of B0F497T8NG on Amazon US, UK and Japan."
   - "Get the 1★ and 2★ Google Play reviews of com.spotify.music from the last 7 days."
   - "Which ads is hubspot.com running on YouTube?"
   - "Cheapest 4★+ Agoda hotels in Shinjuku for 2 adults, Dec 20–23."
   - "Find business class award seats from LAX to Tokyo in December on Alaska miles."
   - "What did public Telegram channels say about this topic this week?"
   - "Which Amazon US bestsellers in Phone Cases moved up this week?"
   - "Pull the top comments on this YouTube video and summarize the complaints."
   - "Find dentists in Austin with phone numbers and emails."

## Tools

| Data | Actor (tool) | What you get | Price (as Apify shows it) |
|---|---|---|---|
| K-pop charts, all platforms | [`k-data-lab/korean-music-chart-scraper`](https://apify.com/k-data-lab/korean-music-chart-scraper) | Melon, Genie, Bugs, FLO and VIBE charts in one table, with all-kill detection | from $0.15 / 1,000 결과 행 (unified or platform chart row) |
| Melon | [`k-data-lab/melon-scraper`](https://apify.com/k-data-lab/melon-scraper) | Melon TOP100/HOT100/daily/weekly charts, songs, likes, albums, artists | from $0.15 / 1,000 곡 (song) |
| Genie | [`k-data-lab/genie-scraper`](https://apify.com/k-data-lab/genie-scraper) | Genie charts with total plays and unique listeners per song | from $0.15 / 1,000 곡 (song) |
| Bugs | [`k-data-lab/bugs-scraper`](https://apify.com/k-data-lab/bugs-scraper) | Bugs realtime/daily/weekly charts, likes, credits | from $0.15 / 1,000 곡·차트 항목 (song / chart row) |
| FLO | [`k-data-lab/flo-scraper`](https://apify.com/k-data-lab/flo-scraper) | FLO charts with chart score and popularity index | from $0.15 / 1,000 곡·차트 항목 (song / chart row) |
| NAVER VIBE | [`k-data-lab/vibe-scraper`](https://apify.com/k-data-lab/vibe-scraper) | VIBE charts, past charts, ISRC | from $0.15 / 1,000 곡·차트 항목 (song / chart row) |
| KB부동산 (KB Land) | [`k-data-lab/kbland-scraper`](https://apify.com/k-data-lab/kbland-scraper) | Korean apartment KB prices (sale, 전세, 월세) per unit type, last deals, 20-year monthly price history, region prices | from $4.50 / 1,000 단지 kb시세 (complex with kb prices) |
| Amazon ratings | [`k-data-lab/amazon-asin-rating-scraper`](https://apify.com/k-data-lab/amazon-asin-rating-scraper) | Star rating, review count, 5★–1★ split, BSR, "bought in past month" for any ASIN on 19 marketplaces | from $1.60 / 1,000 asin scraped |
| Amazon Seller Central reviews | [`k-data-lab/amazon-seller-central-review-scraper`](https://apify.com/k-data-lab/amazon-seller-central-review-scraper) | Your own brand's customer reviews from Seller Central, for monitoring | from $4.00 / 1,000 reviews |
| Google Play | [`k-data-lab/google-play-scraper`](https://apify.com/k-data-lab/google-play-scraper) | App details, exact installs, reviews with stars, version and developer reply | from $0.04 / 1,000 reviews |
| Google Ads Transparency | [`k-data-lab/google-ad-library-scraper`](https://apify.com/k-data-lab/google-ad-library-scraper) | Every ad a domain or brand runs on Search, YouTube, Shopping, Maps and Play; monitor mode returns only new ads | from $0.60 / 1,000 ads scraped |
| 부동산114 (R114) | [`k-data-lab/r114-scraper`](https://apify.com/k-data-lab/r114-scraper) | Korean apartment R114 sale and jeonse prices per unit type, up to 10 years of weekly prices, actual deals, district price lists | from $3.00 / 1,000 단지 r114 시세 (complex with r114 prices) |
| Agoda | [`k-data-lab/agoda-scraper`](https://apify.com/k-data-lab/agoda-scraper) | Hotel prices per night and total with taxes, every room and rate plan, cancellation terms, reviews | from $1.00 / 1,000 hotels |
| Airline award seats | [`k-data-lab/airline-award-seat-scraper`](https://apify.com/k-data-lab/airline-award-seat-scraper) | Live Alaska Airlines award search, with partner awards: points, taxes, seats left, cabin and flights for any route and date | from $0.60 / 1,000 awards option |
| Telegram | [`k-data-lab/telegram-channel-scraper`](https://apify.com/k-data-lab/telegram-channel-scraper) | Keyword search across public channels and channel message history, with views and reactions, no account needed | from $0.90 / 1,000 keyword matches |
| Amazon reviews | [`k-data-lab/amazon-reviews-scraper`](https://apify.com/k-data-lab/amazon-reviews-scraper) | Reviews by ASIN or URL on 20 Amazon sites: rating, text, date, variant, verified badge, photos, star split and Amazon's AI "Customers say" summary | from $0.80 / 1,000 reviews scraped |
| Amazon search | [`k-data-lab/amazon-search-scraper`](https://apify.com/k-data-lab/amazon-search-scraper) | Keyword search results on 22 marketplaces: organic and sponsored rank, ASIN, price, rating, reviews; track keyword rank changes between runs | from $0.25 / 1,000 search results |
| Amazon Best Sellers | [`k-data-lab/amazon-bestsellers-scraper`](https://apify.com/k-data-lab/amazon-bestsellers-scraper) | Top 100 of any Best Sellers or New Releases list on 22 marketplaces, with rank changes since your last run | from $0.25 / 1,000 ranked products |
| App Store | [`k-data-lab/app-store-scraper`](https://apify.com/k-data-lab/app-store-scraper) | iOS app details, reviews past the 500 RSS cap, rating histogram, version history, search ranks and top charts in 72 countries | from $0.04 / 1,000 reviews |
| Google Trends | [`k-data-lab/google-trends-scraper`](https://apify.com/k-data-lab/google-trends-scraper) | Interest over time, regions, related and rising queries, compare up to 5 keywords, Trending now by country | from $1.50 / 1,000 keyword reports |
| Airbnb | [`k-data-lab/airbnb-scraper`](https://apify.com/k-data-lab/airbnb-scraper) | Listings by city or link with the real price for your dates, availability calendar and occupancy, details and guest reviews | from $0.80 / 1,000 listings |
| TikTok | [`k-data-lab/tiktok-scraper`](https://apify.com/k-data-lab/tiktok-scraper) | Video stats, engagement rate, transcripts and exact follower counts from links or usernames | from $0.20 / 1,000 videos |
| TikTok comments | [`k-data-lab/tiktok-comments-scraper`](https://apify.com/k-data-lab/tiktok-comments-scraper) | Comments and replies from TikTok video links, with likes, authors and dates | from $0.15 / 1,000 comments or reply |
| YouTube | [`k-data-lab/youtube-scraper`](https://apify.com/k-data-lab/youtube-scraper) | Video and channel stats and metadata by link, search, channel or playlist: exact views, likes, comment count, subscribers | from $0.30 / 1,000 results |
| YouTube comments | [`k-data-lab/youtube-comments-scraper`](https://apify.com/k-data-lab/youtube-comments-scraper) | Comments and replies from any video or Short: text, likes, reply count, date, author, pinned, creator heart | from $0.20 / 1,000 comments or reply |
| X (Twitter) | [`k-data-lab/x-tweet-scraper`](https://apify.com/k-data-lab/x-tweet-scraper) | Tweet data and MP4 video links from tweet URLs or IDs: text, likes, replies, media, threads, polls, Community Notes | from $0.07 / 1,000 tweets |
| Pinterest | [`k-data-lab/pinterest-scraper`](https://apify.com/k-data-lab/pinterest-scraper) | Pins, video pins, boards and profiles from search terms or links: saves, outbound links, images, product prices | from $0.70 / 1,000 pins |
| Google Maps | [`k-data-lab/google-maps-scraper`](https://apify.com/k-data-lab/google-maps-scraper) | Business leads by search, area, link or place ID: phone, website, emails and socials, address, hours, rating | from $0.20 / 1,000 places |
| Uber Eats and Deliveroo | [`k-data-lab/uber-eats-deliveroo-scraper`](https://apify.com/k-data-lab/uber-eats-deliveroo-scraper) | Restaurants, full menus, dish prices, delivery fees, ratings and hours by address or link | from $1.40 / 1,000 uber eats restaurants with full menu |
| ATS jobs | [`k-data-lab/ats-jobs-scraper`](https://apify.com/k-data-lab/ats-jobs-scraper) | Open jobs from company career sites on Greenhouse, Lever, Ashby, Workday, Workable, Rippling and more | from $0.60 / 1,000 jobs |
| NaukriGulf jobs | [`k-data-lab/naukrigulf-jobs-scraper`](https://apify.com/k-data-lab/naukrigulf-jobs-scraper) | Jobs in the UAE, Saudi Arabia, Qatar, Kuwait, Oman and Bahrain: title, company, salary, skills, full description | from $0.20 / 1,000 jobs |

Prices are the per-event prices on the Apify Free plan at the time of writing; other Apify plans have their own tier prices.
Each actor's Store page shows the current price for your plan. A small start fee applies per run.

## Bundles

Load only what you need. Fewer tools keep the agent's context small.

| Bundle | Config file | MCP URL |
|---|---|---|
| `korea` | [configs/korea.json](configs/korea.json) | `https://mcp.apify.com?tools=actors,docs,k-data-lab/korean-music-chart-scraper,k-data-lab/melon-scraper,k-data-lab/genie-scraper,k-data-lab/bugs-scraper,k-data-lab/flo-scraper,k-data-lab/vibe-scraper,k-data-lab/kbland-scraper,k-data-lab/r114-scraper` |
| `kpop-charts` | [configs/kpop-charts.json](configs/kpop-charts.json) | `https://mcp.apify.com?tools=actors,docs,k-data-lab/korean-music-chart-scraper,k-data-lab/melon-scraper,k-data-lab/genie-scraper,k-data-lab/bugs-scraper,k-data-lab/flo-scraper,k-data-lab/vibe-scraper` |
| `korean-real-estate` | [configs/korean-real-estate.json](configs/korean-real-estate.json) | `https://mcp.apify.com?tools=actors,docs,k-data-lab/kbland-scraper,k-data-lab/r114-scraper` |
| `amazon-seller` | [configs/amazon-seller.json](configs/amazon-seller.json) | `https://mcp.apify.com?tools=actors,docs,k-data-lab/amazon-asin-rating-scraper,k-data-lab/amazon-seller-central-review-scraper,k-data-lab/amazon-reviews-scraper,k-data-lab/amazon-search-scraper,k-data-lab/amazon-bestsellers-scraper` |
| `app-and-ads` | [configs/app-and-ads.json](configs/app-and-ads.json) | `https://mcp.apify.com?tools=actors,docs,k-data-lab/google-play-scraper,k-data-lab/app-store-scraper,k-data-lab/google-ad-library-scraper,k-data-lab/google-trends-scraper` |
| `travel` | [configs/travel.json](configs/travel.json) | `https://mcp.apify.com?tools=actors,docs,k-data-lab/agoda-scraper,k-data-lab/airbnb-scraper,k-data-lab/airline-award-seat-scraper` |
| `telegram` | [configs/telegram.json](configs/telegram.json) | `https://mcp.apify.com?tools=actors,docs,k-data-lab/telegram-channel-scraper` |
| `social-media` | [configs/social-media.json](configs/social-media.json) | `https://mcp.apify.com?tools=actors,docs,k-data-lab/tiktok-scraper,k-data-lab/tiktok-comments-scraper,k-data-lab/youtube-scraper,k-data-lab/youtube-comments-scraper,k-data-lab/x-tweet-scraper,k-data-lab/pinterest-scraper,k-data-lab/telegram-channel-scraper` |
| `jobs` | [configs/jobs.json](configs/jobs.json) | `https://mcp.apify.com?tools=actors,docs,k-data-lab/ats-jobs-scraper,k-data-lab/naukrigulf-jobs-scraper` |
| `local-business` | [configs/local-business.json](configs/local-business.json) | `https://mcp.apify.com?tools=actors,docs,k-data-lab/google-maps-scraper,k-data-lab/uber-eats-deliveroo-scraper` |
| `all` | [configs/all.json](configs/all.json) | `https://mcp.apify.com?tools=actors,docs,k-data-lab/korean-music-chart-scraper,k-data-lab/melon-scraper,k-data-lab/genie-scraper,k-data-lab/bugs-scraper,k-data-lab/flo-scraper,k-data-lab/vibe-scraper,k-data-lab/kbland-scraper,k-data-lab/r114-scraper,k-data-lab/amazon-asin-rating-scraper,k-data-lab/amazon-seller-central-review-scraper,k-data-lab/amazon-reviews-scraper,k-data-lab/amazon-search-scraper,k-data-lab/amazon-bestsellers-scraper,k-data-lab/google-play-scraper,k-data-lab/app-store-scraper,k-data-lab/google-ad-library-scraper,k-data-lab/google-trends-scraper,k-data-lab/agoda-scraper,k-data-lab/airbnb-scraper,k-data-lab/airline-award-seat-scraper,k-data-lab/telegram-channel-scraper,k-data-lab/tiktok-scraper,k-data-lab/tiktok-comments-scraper,k-data-lab/youtube-scraper,k-data-lab/youtube-comments-scraper,k-data-lab/x-tweet-scraper,k-data-lab/pinterest-scraper,k-data-lab/ats-jobs-scraper,k-data-lab/naukrigulf-jobs-scraper,k-data-lab/google-maps-scraper,k-data-lab/uber-eats-deliveroo-scraper` |

`actors,docs` keeps Apify's own search and docs tools available next to ours. Remove them for a minimal tool list.

<!-- directory:start (generated, do not edit) -->
## All Actors

Every K Data Lab Actor on Apify, with what it returns and its price as Apify shows it. Each runs from the web, the API or MCP.

### Music

- [Bugs Music Scraper](https://apify.com/k-data-lab/bugs-scraper): Bugs Music (벅스) charts: rank, rank change, title, artist, album, cover and 19+ flag. From $0.15 per 1,000 곡·차트 항목 (song / chart row). [details](https://www.kdatalab.org/actors/bugs-scraper)
- [FLO Scraper](https://apify.com/k-data-lab/flo-scraper): FLO (플로) charts: rank, rank change, new entry, FLO chart score, title, artist and album. From $0.15 per 1,000 곡·차트 항목 (song / chart row). [details](https://www.kdatalab.org/actors/flo-scraper)
- [Genie Music Scraper](https://apify.com/k-data-lab/genie-scraper): Genie Music (지니) charts: rank, rank change, title, artist, album, cover and 19+ flag. From $0.15 per 1,000 곡 (song). [details](https://www.kdatalab.org/actors/genie-scraper)
- [K-pop Chart Scraper](https://apify.com/k-data-lab/korean-music-chart-scraper): K-pop chart rankings from Melon, Genie, Bugs, FLO and NAVER VIBE: rank per platform, combined rank, all-kill flag, song search. From $0.15 per 1,000 결과 행 (unified or platform chart row). [details](https://www.kdatalab.org/actors/korean-music-chart-scraper)
- [Melon Chart Scraper](https://apify.com/k-data-lab/melon-scraper): Melon (멜론) charts: rank, rank change, title, artist, album, likes and cover. From $0.15 per 1,000 곡 (song). [details](https://www.kdatalab.org/actors/melon-scraper)
- [Naver Vibe Scraper](https://apify.com/k-data-lab/vibe-scraper): NAVER VIBE (바이브) charts: rank, rank change, new entry, title, artist, album, genre, label and ISRC. From $0.15 per 1,000 곡·차트 항목 (song / chart row). [details](https://www.kdatalab.org/actors/vibe-scraper)
- [Spotify Scraper: Play Count, Monthly Listeners, Playlist Export](https://apify.com/k-data-lab/spotify-scraper): Spotify scraper and playlist scraper: playlist tracks to CSV/Excel with play counts, artist monthly listeners and followers, albums, search. From $0.35 per 1,000 results. [details](https://www.kdatalab.org/actors/spotify-scraper)

### Jobs

- [ATS Jobs Scraper](https://apify.com/k-data-lab/ats-jobs-scraper): Open jobs from company career sites on Greenhouse, Lever, Ashby, Workday and more: title, location, remote, pay, description and apply link. From $0.60 per 1,000 jobs. [details](https://www.kdatalab.org/actors/ats-jobs-scraper)
- [LinkedIn Jobs Scraper](https://apify.com/k-data-lab/linkedin-jobs-scraper): LinkedIn jobs: title, company, location, post date, applicants, seniority, employment type, apply type, description. From $0.15 per 1,000 job with details. [details](https://www.kdatalab.org/actors/linkedin-jobs-scraper)
- [NaukriGulf Jobs Scraper](https://apify.com/k-data-lab/naukrigulf-jobs-scraper): NaukriGulf jobs in the UAE, Saudi Arabia, Qatar, Kuwait, Oman and Bahrain: title, company, location, experience, skills and link. From $0.20 per 1,000 jobs. [details](https://www.kdatalab.org/actors/naukrigulf-jobs-scraper)
- [StepStone Jobs Scraper](https://apify.com/k-data-lab/stepstone-jobs-scraper): German job postings from StepStone.de: title, company, location, post and end dates, benefits, link; full description on request. From $0.18 per 1,000 jobs. [details](https://www.kdatalab.org/actors/stepstone-jobs-scraper)

### Social & Video

- [LinkedIn Post Comments Scraper](https://apify.com/k-data-lab/linkedin-post-comments-scraper): LinkedIn post comments: text, exact time, likes, comment link and the post's reaction and comment totals. From $0.30 per 1,000 comments. [details](https://www.kdatalab.org/actors/linkedin-post-comments-scraper)
- [LinkedIn Profile Posts Scraper](https://apify.com/k-data-lab/linkedin-profile-posts-scraper): LinkedIn profile posts scraper: recent activity posts of public profiles with text, date, reactions, comments and media. From $0.30 per 1,000 posts. [details](https://www.kdatalab.org/actors/linkedin-profile-posts-scraper)
- [LinkedIn Profile Scraper](https://apify.com/k-data-lab/linkedin-profile-scraper): LinkedIn follower count, connections count and profile data by URL: name, location, current company, school, photo, latest posts. From $0.50 per 1,000 profiles. [details](https://www.kdatalab.org/actors/linkedin-profile-scraper)
- [Pinterest Scraper](https://apify.com/k-data-lab/pinterest-scraper): Pinterest pins: title, description, outbound link, full-size image, video URL, saves, pinner and board. From $0.70 per 1,000 pins. [details](https://www.kdatalab.org/actors/pinterest-scraper)
- [Telegram Scraper](https://apify.com/k-data-lab/telegram-channel-scraper): Public Telegram channel messages: text, date, views, reactions, media and channel details. From $0.90 per 1,000 keyword matches. [details](https://www.kdatalab.org/actors/telegram-channel-scraper)
- [Threads Scraper](https://apify.com/k-data-lab/threads-scraper): Threads scraper for posts, profiles and search: text, date, likes, replies, reposts, quotes, media and author from profiles (paged), keyword or tag search and post links with replies. From $0.70 per 1,000 posts. [details](https://www.kdatalab.org/actors/threads-scraper)
- [TikTok Ads Scraper](https://apify.com/k-data-lab/tiktok-ads-scraper): Top TikTok ads by country, industry, objective and period: ad text, video file, landing page, likes, comments, shares, CTR rank and budget level. From $0.60 per 1,000 ads. [details](https://www.kdatalab.org/actors/tiktok-ads-scraper)
- [TikTok Comments Scraper](https://apify.com/k-data-lab/tiktok-comments-scraper): TikTok comments and replies: text, exact date, likes, reply count, creator like or pin, language. From $0.15 per 1,000 comments or reply. [details](https://www.kdatalab.org/actors/tiktok-comments-scraper)
- [TikTok Profile Scraper](https://apify.com/k-data-lab/tiktok-profile-scraper): TikTok profile and influencer data: exact followers, total likes, video count, bio, bio link, verified, business category, plus the 10 latest videos with views and engagement rate. From $0.30 per 1,000 profiles. [details](https://www.kdatalab.org/actors/tiktok-profile-scraper)
- [TikTok Scraper](https://apify.com/k-data-lab/tiktok-scraper): TikTok video data: views, likes, comments, shares, saves, engagement rate, captions, music, author. From $0.20 per 1,000 videos. [details](https://www.kdatalab.org/actors/tiktok-scraper)
- [TikTok Video Scraper](https://apify.com/k-data-lab/tiktok-video-scraper): TikTok video data: views, likes, comments, shares, saves, caption, hashtags, author, music, date, plus the transcript from TikTok's own subtitles. From $0.20 per 1,000 videos. [details](https://www.kdatalab.org/actors/tiktok-video-scraper)
- [Twitter Scraper](https://apify.com/k-data-lab/x-tweet-scraper): Twitter scraper for tweet links or IDs: text, likes, replies, author, photos, MP4 video links, quoted tweet, polls, Community Notes. From $0.07 per 1,000 tweets. [details](https://www.kdatalab.org/actors/x-tweet-scraper)
- [Twitter User Scraper](https://apify.com/k-data-lab/twitter-user-scraper): X (Twitter) profiles: bio, followers, following, tweet count, verified type, joined date, website, location and pinned tweet. From $0.14 per 1,000 profiles. [details](https://www.kdatalab.org/actors/twitter-user-scraper)
- [YouTube Channel Scraper](https://apify.com/k-data-lab/youtube-channel-scraper): YouTube channel details and videos: subscribers, views, country, website, Instagram, TikTok and X links, plus each video's title, views, date and length. From $0.25 per 1,000 videos. [details](https://www.kdatalab.org/actors/youtube-channel-scraper)
- [YouTube Comments Scraper](https://apify.com/k-data-lab/youtube-comments-scraper): YouTube comments and replies: text, likes, reply count, date, author, pinned, creator heart. From $0.20 per 1,000 comments or reply. [details](https://www.kdatalab.org/actors/youtube-comments-scraper)
- [YouTube Playlist Scraper](https://apify.com/k-data-lab/youtube-playlist-scraper): Every video of a YouTube playlist in order: position, title, views, length, date, channel and links. From $0.20 per 1,000 playlist videos. [details](https://www.kdatalab.org/actors/youtube-playlist-scraper)
- [YouTube Scraper](https://apify.com/k-data-lab/youtube-scraper): YouTube videos, Shorts, streams, channels and playlists: titles, views, dates and links from a search, channel tab or playlist. From $0.30 per 1,000 results. [details](https://www.kdatalab.org/actors/youtube-scraper)
- [YouTube Search Scraper](https://apify.com/k-data-lab/youtube-search-scraper): YouTube search scraper and keyword rank tracker: results by keyword. From $0.20 per 1,000 search results. [details](https://www.kdatalab.org/actors/youtube-search-scraper)
- [YouTube Shorts Scraper](https://apify.com/k-data-lab/youtube-shorts-scraper): YouTube Shorts of any channel or search. From $0.12 per 1,000 shorts. [details](https://www.kdatalab.org/actors/youtube-shorts-scraper)

### E-Commerce

- [AliExpress Scraper](https://apify.com/k-data-lab/aliexpress-scraper): AliExpress search results as a table: title, price, discount, units sold, rating, shipping and delivery days. From $0.50 per 1,000 products. [details](https://www.kdatalab.org/actors/aliexpress-scraper)
- [Amazon Best Sellers Scraper](https://apify.com/k-data-lab/amazon-bestsellers-scraper): Top 100 of Amazon Best Sellers and New Releases lists on 22 marketplaces: rank, ASIN, title, price, rating, ratings count, image and category path. From $0.25 per 1,000 ranked products. [details](https://www.kdatalab.org/actors/amazon-bestsellers-scraper)
- [Amazon Brand Reviews Scraper](https://apify.com/k-data-lab/amazon-seller-central-review-scraper): Reviews of your own brand from Seller Central: all ratings with Order IDs, no ASIN list needed. From $4.00 per 1,000 reviews. [details](https://www.kdatalab.org/actors/amazon-seller-central-review-scraper)
- [Amazon Product Scraper](https://apify.com/k-data-lab/amazon-asin-rating-scraper): Amazon product data for a list of ASINs: star rating, review count, star split, Best Sellers Rank, price and units bought last month. From $1.60 per 1,000 asin scraped. [details](https://www.kdatalab.org/actors/amazon-asin-rating-scraper)
- [Amazon Reviews Scraper](https://apify.com/k-data-lab/amazon-reviews-scraper): Amazon reviews without login: up to 100 full reviews per product and site on 19 Amazon sites, with rating, text, date, country, variant, verified badge and photos. From $0.80 per 1,000 reviews scraped. [details](https://www.kdatalab.org/actors/amazon-reviews-scraper)
- [Amazon Search Scraper](https://apify.com/k-data-lab/amazon-search-scraper): Amazon search results by keyword on 22 marketplaces: position, organic and sponsored rank, ASIN, price, rating, reviews, bought past month, rank changes, ASIN tracking. From $0.25 per 1,000 search results. [details](https://www.kdatalab.org/actors/amazon-search-scraper)
- [Uber Eats Scraper](https://apify.com/k-data-lab/uber-eats-deliveroo-scraper): Uber Eats restaurants with full menus: every dish and price, address, hours, phone, fees and sample reviews, by address or link. From $1.40 per 1,000 uber eats restaurants with full menu. [details](https://www.kdatalab.org/actors/uber-eats-deliveroo-scraper)

### Travel

- [Agoda Reviews Scraper](https://apify.com/k-data-lab/agoda-scraper): Agoda guest reviews: rating, text, pros and cons, stay dates, hotel reply, Agoda and Booking.com scores. From $1.00 per 1,000 hotels. [details](https://www.kdatalab.org/actors/agoda-scraper)
- [Airbnb Scraper](https://apify.com/k-data-lab/airbnb-scraper): Airbnb listings by city or link: price for your dates, rating, reviews count, beds, badges, coordinates, photos. From $0.80 per 1,000 listings. [details](https://www.kdatalab.org/actors/airbnb-scraper)
- [Award Flight Scraper](https://apify.com/k-data-lab/airline-award-seat-scraper): Live award flights: miles, taxes, seats left and flights per cabin and date. From $0.60 per 1,000 awards option. [details](https://www.kdatalab.org/actors/airline-award-seat-scraper)
- [Google Flights Scraper](https://apify.com/k-data-lab/google-flights-scraper): Google Flights offers: price, airline, flight numbers, departure and arrival times, stops, layovers, duration, aircraft and CO2. From $0.35 per 1,000 flights. [details](https://www.kdatalab.org/actors/google-flights-scraper)
- [Google Hotels Scraper](https://apify.com/k-data-lab/google-hotels-scraper): Google Hotels prices: nightly and total price with and without taxes, rating, reviews, class, coordinates, website, photos. From $0.70 per 1,000 hotels. [details](https://www.kdatalab.org/actors/google-hotels-scraper)
- [TripAdvisor Reviews Scraper](https://apify.com/k-data-lab/tripadvisor-reviews-scraper): TripAdvisor reviews of hotels, restaurants and attractions: text, title, rating, dates, trip type, sub-ratings, owner response, reviewer, place rating. From $0.60 per 1,000 reviews scraped. [details](https://www.kdatalab.org/actors/tripadvisor-reviews-scraper)

### Real Estate

- [KB Land Scraper](https://apify.com/k-data-lab/kbland-scraper): KB Land (KB부동산) apartment prices: KB 시세 for sale, jeonse and monthly rent per unit type, recent deals, listing counts and specs. From $4.50 per 1,000 단지 kb시세 (complex with kb prices). [details](https://www.kdatalab.org/actors/kbland-scraper)
- [Korea Apartment Scraper](https://apify.com/k-data-lab/r114-scraper): Korean apartment prices from R114 (부동산114): sale and jeonse prices per unit type, up to 10 years of weekly history, real deals, jeonse ratio and specs. From $3.00 per 1,000 단지 r114 시세 (complex with r114 prices). [details](https://www.kdatalab.org/actors/r114-scraper)
- [Redfin Scraper](https://apify.com/k-data-lab/redfin-scraper): US home listings from Redfin, for sale or sold, by search link or ZIP code: price, address, beds, baths, size, status, coordinates. From $0.20 per 1,000 listings. [details](https://www.kdatalab.org/actors/redfin-scraper)

### Leads & Company

- [Contact Details Scraper](https://apify.com/k-data-lab/website-contact-scraper): One row per website with emails, phones and Facebook, Instagram, LinkedIn, X, TikTok, YouTube and WhatsApp links. From $0.40 per 1,000 website with contacts. [details](https://www.kdatalab.org/actors/website-contact-scraper)
- [Email Finder](https://apify.com/k-data-lab/email-finder): Most likely work email from a first name, last name and company domain, with a 0-100 confidence score and the evidence page. From $1.00 per 1,000 emails found. [details](https://www.kdatalab.org/actors/email-finder)
- [Email Verifier](https://apify.com/k-data-lab/email-verifier): One row per email: ok, risky or invalid, with the reason. From $0.30 per 1,000 emails verified. [details](https://www.kdatalab.org/actors/email-verifier)
- [Google Maps Email Extractor](https://apify.com/k-data-lab/google-maps-email-extractor): Google Maps businesses with an email from their own website: phones, social links, address, rating, Maps IDs, optional LinkedIn company data. From $0.60 per 1,000 business with an emails. [details](https://www.kdatalab.org/actors/google-maps-email-extractor)
- [Google Maps Scraper](https://apify.com/k-data-lab/google-maps-scraper): Google Maps places: name, address, phone, website, rating, hours, IDs. From $0.20 per 1,000 places. [details](https://www.kdatalab.org/actors/google-maps-scraper)
- [LinkedIn Company Posts Scraper](https://apify.com/k-data-lab/linkedin-company-posts-scraper): LinkedIn company posts (company updates): text, date, reactions, comments, media, hashtags, post link. From $0.50 per 1,000 posts. [details](https://www.kdatalab.org/actors/linkedin-company-posts-scraper)
- [LinkedIn Company Scraper](https://apify.com/k-data-lab/linkedin-company-scraper): LinkedIn company pages: website, industry, size, employees, followers, offices, latest posts and, if you want, the open jobs count. From $0.40 per 1,000 companies. [details](https://www.kdatalab.org/actors/linkedin-company-scraper)

### Research & Web

- [App Store Reviews Scraper](https://apify.com/k-data-lab/app-store-scraper): Apple App Store reviews: stars, title, text, date, version and developer reply, beyond the 500 RSS limit. From $0.04 per 1,000 reviews. [details](https://www.kdatalab.org/actors/app-store-scraper)
- [Eventbrite Scraper](https://apify.com/k-data-lab/eventbrite-scraper): Public Eventbrite events: name, date and time, venue, address, ticket price, sold-out status, organizer and category, by city, keyword and date. From $0.40 per 1,000 events. [details](https://www.kdatalab.org/actors/eventbrite-scraper)
- [Google Ads Transparency Scraper](https://apify.com/k-data-lab/google-ad-library-scraper): Competitor ads from the Google Ads Transparency Center: advertiser, format, first and last shown, days shown, preview and link. From $0.60 per 1,000 ads scraped. [details](https://www.kdatalab.org/actors/google-ad-library-scraper)
- [Google Play Reviews Scraper](https://apify.com/k-data-lab/google-play-scraper): Google Play reviews: stars, text, date, app version and developer reply. From $0.04 per 1,000 reviews. [details](https://www.kdatalab.org/actors/google-play-scraper)
- [Google Trends Scraper](https://apify.com/k-data-lab/google-trends-scraper): Google Trends data: interest over time, regions, related and rising queries, trend direction, plus Trending now searches. From $1.50 per 1,000 keyword reports. [details](https://www.kdatalab.org/actors/google-trends-scraper)
- [LinkedIn Ad Library Scraper](https://apify.com/k-data-lab/linkedin-ad-library-scraper): LinkedIn Ad Library API alternative: scrape competitor LinkedIn ads. From $0.40 per 1,000 ads. [details](https://www.kdatalab.org/actors/linkedin-ad-library-scraper)
- [RAG Web Browser](https://apify.com/k-data-lab/rag-web-browser): Top web pages for a search query or any URL, as Markdown for LLM agents and RAG. From $0.60 per 1,000 pages delivered. [details](https://www.kdatalab.org/actors/rag-web-browser)
- [Website Content Crawler](https://apify.com/k-data-lab/website-content-crawler): Website to Markdown crawler for AI agents and llms.txt generator: clean Markdown, text and metadata per page, optional RAG chunks, llms.txt and llms-full.txt. From $0.20 per 1,000 pages delivered. [details](https://www.kdatalab.org/actors/website-content-crawler)
- [Website Screenshot](https://apify.com/k-data-lab/website-screenshot): Screenshot a list of URLs as PNG, JPEG or PDF: full page or visible window, desktop, tablet or mobile size, dark mode. From $6.00 per 1,000 screenshots. [details](https://www.kdatalab.org/actors/website-screenshot)
<!-- directory:end -->

## FAQ

**Is this official?** No. These are independent tools. They are not affiliated with Melon, Genie, Bugs, FLO, NAVER, KB국민은행,
Amazon, Google, Apple, Agoda, Airbnb, 부동산114, Alaska Airlines, Telegram, TikTok, YouTube, X, Pinterest, Uber Eats, Deliveroo or NaukriGulf.

**Who pays?** You, on your own Apify account, only for the results returned. There is no subscription.

**Can I call them without MCP?** Yes. Every actor has a REST API, and integrations for n8n, Make and Zapier. See its Store page.

**Something broke or a field is missing?** Open an issue on the actor's Store page (Issues tab) or here.

## License

The configs and docs in this repository are MIT licensed. The actors are separate products on the Apify Store.
