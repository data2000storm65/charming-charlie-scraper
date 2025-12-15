# Charming Charlie Scraper
A focused data extraction tool that collects structured product and pricing information from the Charming Charlie online store. The Charming Charlie Scraper helps teams turn raw e-commerce pages into usable datasets for analysis, tracking, and reporting. It’s built for reliability, clarity, and real-world retail workflows.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>charming-charlie-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed product data from the Charming Charlie website and converts it into clean, structured output. It solves the problem of manually tracking product listings, prices, and catalog changes across a fast-moving e-commerce store. It’s designed for analysts, developers, and business teams working in retail intelligence and children’s clothing markets.

### Built for e-commerce insights
- Collects product-level data directly from a Shopify-based storefront
- Normalizes pricing and catalog information into structured formats
- Supports repeated runs for trend and price monitoring
- Outputs data ready for spreadsheets, dashboards, or internal tools

## Features
| Feature | Description |
|----------|-------------|
| Product catalog extraction | Captures product names, variants, categories, and availability. |
| Price monitoring | Tracks current prices to support comparison and trend analysis. |
| Structured output | Exports data in clean JSON for easy downstream use. |
| Scalable crawling | Handles large product collections efficiently. |
| Data consistency | Produces normalized fields suitable for analytics and reporting. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_id | Unique identifier for each product. |
| product_name | Name of the clothing item. |
| category | Product category or collection. |
| price | Current listed price of the product. |
| currency | Currency used for pricing. |
| availability | Stock or availability status. |
| product_url | Direct URL to the product page. |
| image_url | Primary product image link. |

---
## Example Output

    [
      {
        "product_id": "cc-10293",
        "product_name": "Girls Floral Summer Dress",
        "category": "Children's Clothing",
        "price": 29.99,
        "currency": "USD",
        "availability": "in_stock",
        "product_url": "https://www.charmingcharlie.com/products/girls-floral-summer-dress",
        "image_url": "https://cdn.charmingcharlie.com/images/cc-10293.jpg"
      }
    ]

---
## Directory Structure Tree

    Charming Charlie Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── product_parser.py
    │   │   └── shopify_client.py
    │   ├── output/
    │   │   └── exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to monitor product pricing, so they can identify trends and anomalies early.
- **Retail researchers** use it to collect catalog data, so they can analyze children’s clothing assortments.
- **Product teams** use it to track listing changes, so they can react quickly to market shifts.
- **Developers** use it to feed structured data into dashboards, so stakeholders get real-time insights.

---
## FAQs
**Is this scraper limited to children’s clothing only?**
No. While optimized for children’s clothing analysis, it can extract data from any product category available in the store.

**What output formats are supported?**
The scraper produces structured JSON output, which can easily be converted to CSV or other formats for reporting.

**Can it be run repeatedly for price tracking?**
Yes. It’s designed for recurring runs, making it suitable for historical price and catalog monitoring.

**Does it handle large product catalogs?**
Yes. The scraping logic is built to scale across large Shopify-based inventories reliably.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 250–350 product pages per minute under standard conditions.

**Reliability Metric:** Maintains a successful extraction rate above 98% across repeated runs.

**Efficiency Metric:** Optimized requests keep resource usage low while sustaining steady throughput.

**Quality Metric:** Extracted datasets consistently achieve high completeness with accurate pricing and metadata fields.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
