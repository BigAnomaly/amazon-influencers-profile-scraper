[Amazon Influencers Profile Scraper](https://apify.com/igview-owner/amazon-influencers-profile-scraper?fpr=data)

# 👥 Amazon Influencers Profile Scraper

**🔥 Extract detailed profile information from Amazon Influencers. Get influencer names, descriptions, profile links, creator status, affiliate status, post counts, and more. Supports all Amazon marketplaces worldwide. Built with Apify best practices for reliability and speed.**

## 📋 Table of Contents

- ✨ Features
- ⚡ Quick Start
- 📊 Input Parameters
- 📤 Output Format
- 🔍 How to Find Influencer Usernames
- 🌐 Supported Marketplaces
- ❓ FAQ
- 🛠️ Troubleshooting
- 🏷️ Tags

---

## ✨ Features

- **✅ Complete Profile Data** – Extract influencer names, descriptions, profile links, and bio information
- **⭐ Creator Status** – Identify top creators and their affiliate earning status
- **📊 Engagement Metrics** – Get post counts and curation information
- **🌍 Multi-Marketplace** – Works across 24+ Amazon marketplaces worldwide
- **🚀 Bulk Scraping** – Process up to 100 influencer profiles in a single run
- **💪 Resilient & Reliable** – Automatic retries, rate-limit handling, and clear error messages
- **⚡ Fast & Efficient** – Optimized API calls with intelligent key rotation
- **📥 Multiple Export Formats** – Download data in JSON, CSV, Excel, or HTML

---

## ⚡ Quick Start

### 1️⃣ Single Influencer Profile

```
{
  "influencer_names": ["sweetsavingsandthings"],
  "country": "US"
}
```

### 2️⃣ Multiple Influencers – Bulk Scraping

```
{
  "influencer_names": [
    "sweetsavingsandthings",
    "amazoninfluencer123",
    "fashionista"
  ],
  "country": "US",
  "language": "en_US"
}
```

### 3️⃣ International Marketplace

```
{
  "influencer_names": ["ukinfluencer"],
  "country": "GB",
  "language": "en_GB"
}
```

### 4️⃣ Multi-Language Support

```
{
  "influencer_names": ["influenceurfrancais"],
  "country": "FR",
  "language": "fr_FR"
}
```

---

## 📊 Input Parameters

| Parameter | Type | Required | Description | Default | Example |
| --- | --- | --- | --- | --- | --- |
| `influencer_names` | Array | ✅ **Yes** | List of Amazon influencer usernames | - | `["sweetsavingsandthings", "fashionista"]` |
| `country` | String | ❌ No | Amazon marketplace country code | `US` | `US`, `GB`, `DE`, `IN`, `JP`, etc. |
| `language` | String | ❌ No | Result language/locale | Marketplace default | `en_US`, `fr_FR`, `de_DE`, etc. |

---

## 📤 Output Format

### 🧾 Profile Data Structure

```
{
  "influencer_username": "sweetsavingsandthings",
  "name": "Sweet Savings and Things",
  "country": "US",
  "domain": "www.amazon.com",
  "profile_description": "Welcome! So glad you're here! Classic, Southern Style. Mom of two little ones. My storefront is updated on a daily basis with plenty of thoughtfully curated collections. I dig for the best so you don't have to!",
  "profile_link": "https://www.amazon.com/shop/sweetsavingsandthings",
  "is_top_creator": true,
  "affiliate_status": "Earns commissions",
  "has_curations": true,
  "posts_count": 2593,
  "scraped_at": "2024-12-04T16:30:00.000Z"
}
```

### 📋 Output Fields Explained

| Field | Type | Description |
| --- | --- | --- |
| `influencer_username` | String | Amazon influencer username (from input) |
| `name` | String | Display name of the influencer |
| `country` | String | Country code of the marketplace |
| `domain` | String | Amazon domain (e.g., [www.amazon.com](http://www.amazon.com)) |
| `profile_description` | String | Influencer's bio/description text |
| `profile_link` | String | Direct link to influencer's storefront |
| `is_top_creator` | Boolean | Whether the influencer is a top creator |
| `affiliate_status` | String | Affiliate earning status (e.g., "Earns commissions") |
| `has_curations` | Boolean | Whether the influencer has curated collections |
| `posts_count` | Integer | Total number of posts by the influencer |
| `scraped_at` | String | ISO timestamp of when data was scraped |

---

## 🔍 How to Find Influencer Usernames

### Method 1: From Storefront URL

1. Visit an Amazon influencer's storefront
2. Look at the URL: `https://www.amazon.com/shop/USERNAME`
3. The username is the part after `/shop/`
4. **Example**: `amazon.com/shop/sweetsavingsandthings` → Username: `sweetsavingsandthings`

### Method 2: From Social Media

- Many influencers share their Amazon storefront links on Instagram, TikTok, YouTube
- Look for links like "amazon.com/shop/USERNAME" in their bio or posts

### Method 3: From Amazon Search

1. Search for products on Amazon
2. Look for "Influencer recommendations" or "Shop by influencer"
3. Click on influencer profiles to see their usernames in the URL

### ✅ Valid Username Formats

- ✅ `sweetsavingsandthings`
- ✅ `fashion_influencer_2024`
- ✅ `tech-reviewer-pro`
- ❌ `@username` (remove @ symbol)
- ❌ `amazon.com/shop/username` (use only the username part)

---

## 🌐 Supported Marketplaces

### 🌎 Americas

| Country | Code | Domain |
| --- | --- | --- |
| 🇺🇸 United States | `US` | amazon.com |
| 🇨🇦 Canada | `CA` | amazon.ca |
| 🇧🇷 Brazil | `BR` | amazon.com.br |
| 🇲🇽 Mexico | `MX` | amazon.com.mx |

### 🌍 Europe

| Country | Code | Domain |
| --- | --- | --- |
| 🇬🇧 United Kingdom | `GB` | amazon.co.uk |
| 🇩🇪 Germany | `DE` | amazon.de |
| 🇫🇷 France | `FR` | amazon.fr |
| 🇮🇹 Italy | `IT` | amazon.it |
| 🇪🇸 Spain | `ES` | amazon.es |
| 🇳🇱 Netherlands | `NL` | amazon.nl |
| 🇵🇱 Poland | `PL` | amazon.pl |
| 🇸🇪 Sweden | `SE` | amazon.se |
| 🇧🇪 Belgium | `BE` | amazon.com.be |
| 🇮🇪 Ireland | `IE` | amazon.ie |

### 🌏 Asia & Pacific

| Country | Code | Domain |
| --- | --- | --- |
| 🇯🇵 Japan | `JP` | amazon.co.jp |
| 🇮🇳 India | `IN` | amazon.in |
| 🇦🇺 Australia | `AU` | amazon.com.au |
| 🇸🇬 Singapore | `SG` | amazon.sg |
| 🇨🇳 China | `CN` | amazon.cn |

### 🌍 Middle East & Africa

| Country | Code | Domain |
| --- | --- | --- |
| 🇦🇪 UAE | `AE` | amazon.ae |
| 🇸🇦 Saudi Arabia | `SA` | amazon.sa |
| 🇹🇷 Türkiye | `TR` | amazon.com.tr |
| 🇪🇬 Egypt | `EG` | amazon.eg |
| 🇿🇦 South Africa | `ZA` | amazon.co.za |

### 🗣️ Language Support by Marketplace

| Marketplace | Supported Languages |
| --- | --- |
| **US** | English (en_US), Spanish (es_US) |
| **CA** | English (en_CA), French (fr_CA) |
| **GB** | English (en_GB) |
| **DE** | German (de_DE), English (en_GB), Czech (cs_CZ), Dutch (nl_NL), Polish (pl_PL), Turkish (tr_TR), Danish (da_DK) |
| **FR** | French (fr_FR), English (en_GB) |
| **IT** | Italian (it_IT), English (en_GB) |
| **ES** | Spanish (es_ES), Portuguese (pt_PT), English (en_GB) |
| **IN** | English (en_IN), Hindi (hi_IN), Tamil (ta_IN), Telugu (te_IN), Kannada (kn_IN), Malayalam (ml_IN), Bengali (bn_IN), Marathi (mr_IN) |
| **JP** | Japanese (ja_JP), English (en_US), Chinese (zh_CN) |
| **BR** | Portuguese (pt_BR) |
| **MX** | Spanish (es_MX) |
| **AE/SA** | English (en_AE), Arabic (ar_AE) |

---

### ⚠️ Common Mistakes to Avoid

- ❌ Including @ symbol in usernames
- ❌ Using full URLs instead of just usernames
- ❌ Wrong marketplace selection
- ❌ Typos in influencer usernames
- ❌ Processing more than 100 influencers at once

---

## ❓ FAQ

### General Questions

**Q: What is an Amazon Influencer?**

- Amazon Influencers are content creators who have their own storefront on Amazon where they curate and recommend products. They earn commissions on qualifying purchases.

**Q: What data can I extract?**

- Influencer name, username, profile description, profile link, top creator status, affiliate status, post count, and curation information.

**Q: How do I find influencer usernames?**

- Check the URL of their Amazon storefront: `amazon.com/shop/USERNAME`. The username is the part after `/shop/`.

**Q: Can I scrape multiple influencers at once?**

- Yes! You can scrape up to 100 influencer profiles in a single run.

### Technical Questions

**Q: Which marketplaces are supported?**

- 24+ marketplaces including US, GB, DE, JP, IN, FR, IT, ES, CA, BR, AU, MX, NL, SE, PL, BE, SA, AE, ZA, IE, EG, SG, TR, CN.

**Q: Do I need to set the language parameter?**

- No, it's optional. If not specified, the marketplace's default language will be used.

**Q: What if an influencer doesn't exist?**

- The actor will log an error for that specific influencer and continue processing others. Error details will be included in the output.

**Q: How long does it take to scrape profiles?**

- Approximately 1-2 seconds per profile. 50 profiles take about 1-2 minutes.

**Q: What output formats are available?**

- JSON, CSV, Excel (XLSX), and HTML table formats.

### Data & Privacy

**Q: Is this data publicly available?**

- Yes, all data scraped is publicly available on Amazon influencer storefronts.

**Q: Can I use this data commercially?**

- Yes, for legitimate business purposes like market research, influencer outreach, and competitive analysis.

**Q: How often should I update the data?**

- Depends on your use case. Weekly or monthly updates are common for tracking influencer growth.

---

## 🛠️ Troubleshooting

| Issue | Cause | Solution |
| --- | --- | --- |
| ❌ "No influencer names provided" | Empty or missing `influencer_names` array | Add at least one valid influencer username |
| ❌ "Influencer not found" | Invalid username or influencer doesn't exist | Verify the username is correct and exists on Amazon |
| ⚠️ "Invalid response format" | API or network issue | Try again in a few moments |
| 🌍 Wrong marketplace data | Incorrect country code | Ensure you're using the right marketplace code (US, GB, etc.) |
| 📄 Missing profile description | Influencer hasn't added a bio | This is normal; not all influencers have descriptions |
| 🔄 Rate limit errors | Too many requests | Actor handles this automatically with retries |
| ⏱️ Slow performance | Large batch size | Reduce batch size to 50 influencers per run |

---

## 🏷️ Tags

`amazon influencer scraper`, `amazon influencers`, `influencer profile scraper`, `amazon creator data`, `influencer research tool`, `amazon storefront scraper`, `influencer marketing`, `amazon affiliate scraper`, `creator analytics`, `influencer discovery`, `amazon influencer api`, `influencer data extraction`, `social commerce`, `amazon creator program`, `influencer intelligence`, `brand partnerships`, `influencer outreach`, `amazon marketplace`, `creator economy`, `influencer metrics`, `apify actor`, `web scraping`, `data extraction`, `amazon data`, `influencer database`

---

## 🚀 Get Started Now

**Ready to scrape Amazon Influencers?**

1. 📂 Enter the **Influencer username** (e.g., `sweetsavingsandthings` or `rockybarnes`)
2. 📊 Select the **Amazon marketplace** (e.g., `US`, `GB`, `DE`)
3. ▶️ Click **Start** to run the actor
4. 📥 Download your data in **JSON, CSV, Excel, or HTML** format
5. Click ["Try for free"](https://apify.com/?fpr=ykgg9c) to test the actor

**⭐ If this actor helps your workflow, please give it a star!**

---

## 📚 Related Actors

Looking for more Amazon data? Check out these complementary actors:

- **[Amazon Search Scraper](https://apify.com/igview-owner/amazon-search-scraper)**
- **[Amazon Product Review Extractor](https://apify.com/igview-owner/amazon-review-scraper)**
- **[Amazon Seller Review Scraper](https://apify.com/igview-owner/amazon-seller-review-scraper)**
- **[Amazon Product Details Scraper](https://apify.com/igview-owner/amazon-product-data-scraper)**
- **[Amazon Sellers Products Scraper](https://apify.com/igview-owner/amazon-seller-products-scraper)**
- **[Amazon Best Sellers Products Scraper](https://apify.com/igview-owner/amazon-best-sellers-products-scraper)**

---

*Built with ❤️ using Apify Platform | Optimized for Performance & Reliability*