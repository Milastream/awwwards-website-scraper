[Awwwards Website Scraper](https://apify.com/easyapi/awwwards-website-scraper?fpr=data)

Extract comprehensive website data from Awwwards.com - the world's leading platform for design inspiration and creative excellence. This powerful scraper helps you collect detailed information about award-winning websites, creative agencies, and design trends.

## Features ✨

- 🌐 Scrape website details including titles, URLs, and thumbnails
- 👨‍🎨 Extract author information with profile links and PRO status
- 🏷️ Collect comprehensive tags and categories
- 📅 Get creation dates and timeline information
- 🖼️ Access high-quality thumbnail images
- ⚡ Support for multiple search URLs
- 🔄 Automatic pagination handling
- 🚀 Built-in proxy support

## Use Cases 💡

- Research design trends and creative directions
- Monitor award-winning websites and agencies
- Build design inspiration databases
- Track creative industry developments
- Analyze popular design patterns and techniques
- Discover top creative professionals and studios

## Output Format 📊

The actor provides data in a clean JSON format, including:

- Website title and URL
- High-resolution thumbnail images
- Creative tags and categories
- Author details (name, URL, thumbnail, PRO status)
- Creation timestamps
- Unique identifiers

### Input Example

A full explanation of an input example in JSON.

```
{
    "searchUrls": [
        "https://www.awwwards.com/websites/animation/"
    ],
    "maxItems": 50
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "searchUrl": "https://www.awwwards.com/websites/animation/",
        "id": 60621,
        "url": "https://www.awwwards.com/sites/my-pet-hooligan",
        "thumbnail": "https://assets.awwwards.com/awards/submissions/2025/03/67d855fb021b6467650215.png",
        "title": "My Pet Hooligan",
        "tags": [
            "Games & Entertainment",
            "Technology",
            "Web & Interactive",
            "Animation",
            "Clean",
            "Colorful",
            "3D",
            "Footer Design",
            "Contentful"
        ],
        "createdAt": "2025-04-01T06:03:00.000Z",
        "author": "Wonder Makers",
        "authorUrl": "https://www.awwwards.com/wondermakers/",
        "authorThumbnail": "https://assets.awwwards.com/awards/media/cache/thumb_user_70/avatar/510990/67d945f93699a930077962.jpg",
        "isPro": "PRO"
    },
    ...
]
```

## Related Actors 🤝

Here are some complementary actors that might interest you:

- 🎨 [Pinterest Search Scraper](https://apify.com/easyapi/pinterest-search-scraper) - Discover visual content on Pinterest with customizable search options
- 🎥 [YouTube Video Data Scraper](https://apify.com/easyapi/youtube-video-data-scraper) - Extract comprehensive metadata from YouTube videos
- 🖼️ [Unsplash Image Scraper](https://apify.com/easyapi/unsplash-image-scraper) - Fetch high-quality images with detailed information
- 🎮 [Steam Reviews Scraper](https://apify.com/easyapi/steam-reviews-scraper) - Collect game reviews and user feedback
- 🎨 [Dribbble Designer Scraper](https://apify.com/easyapi/dribbble-designer-scraper) - Find and analyze designer profiles
- 🎯 [Article Content Extractor](https://apify.com/easyapi/article-content-extractor) - Extract clean article content and metadata
- 🖼️ [Adobe Stock Search Scraper](https://apify.com/easyapi/adobe-stock-search-scraper) - Extract image and illustration data
- 🎨 [AI Art Generator](https://apify.com/easyapi/ai-art-generator) - Generate stunning AI art with custom prompts
- 🎨 [AI Art Prompt Generator](https://apify.com/easyapi/ai-art-prompt-generator) - Generate creative AI art prompts
- 🔍 [Keyword Discovery Tool](https://apify.com/easyapi/keyword-discovery-tool) - Discover new keyword ideas
- 📊 [Social Media Influencer Scraper](https://apify.com/easyapi/social-media-influencer-scraper) - Discover top influencers across platforms
- 🎯 [URL Metadata Crawler](https://apify.com/easyapi/url-metadata-crawler) - Extract comprehensive metadata from web pages
- 🔍 [Keyword Suggestions Scraper](https://apify.com/easyapi/keyword-suggestions-scraper) - Get keyword suggestions from multiple platforms
- 🔍 [Keyword Density Checker](https://apify.com/easyapi/keyword-density-checker) - Analyze webpage content for keyword optimization
- 🎨 [Image to Prompt Generator](https://apify.com/easyapi/image-to-prompt-generator) - Transform images into detailed text descriptions