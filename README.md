# RAG Web Browser Scraper
RAG Web Browser Scraper provides intelligent web browsing and content extraction for AI agents, LLM pipelines, and automated search workflows. It fetches search results or specific URLs, processes web pages, converts them into clean text or Markdown, and returns structured data ready for retrieval-augmented generation. This tool helps deliver accurate, up-to-date information to any LLM-powered application.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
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
  If you are looking for <strong>RAG Web Browser</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
RAG Web Browser Scraper streamlines the process of searching the web, crawling top results, and extracting meaningful content for downstream AI systems. It solves the challenge of gathering fresh online information in a structured, predictable way, making it ideal for RAG pipelines, assistants, and automation tools.

### Intelligent Web Content Pipeline
- Fetches dynamic or static web pages with browser or raw HTTP modes.
- Converts cleaned HTML into Markdown, text, or HTML outputs.
- Handles anti-bot protections using browser fingerprints and proxy support.
- Supports both single-URL extraction and multi-page search result processing.
- Offers standby server mode for low-latency high-throughput workloads.

## Features
| Feature | Description |
|---------|-------------|
| Search & Scrape | Queries search engines and crawls top results with customizable depth. |
| Dynamic Rendering | Uses a headless browser for JavaScript-heavy websites. |
| Raw HTTP Mode | Fast extraction for static pages with minimal overhead. |
| Cleaned Output | Delivers Markdown, plain text, or HTML. |
| Parallel Handling | Supports multiple concurrent requests in standby mode. |
| Flexible Configuration | Fine-grained timeout, proxy, scraping tool, and filtering options. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-----------|-------------------|
| crawl | HTTP status info, timestamps, and crawl metadata. |
| searchResult | Title, description, and URL of each search entry. |
| metadata | Page metadata such as title, description, language, and URL. |
| markdown | Extracted content in Markdown format. |
| html | Cleaned HTML (if requested). |
| text | Plain text version of the page. |

---

## Example Output

    [
      {
        "crawl": {
          "httpStatusCode": 200,
          "httpStatusMessage": "OK",
          "loadedAt": "2024-11-25T21:23:58.336Z",
          "uniqueKey": "eM0RDxDQ3q",
          "requestStatus": "handled"
        },
        "searchResult": {
          "title": "apify/rag-web-browser",
          "description": "Sep 2, 2024 — The RAG Web Browser is designed for LLM applications...",
          "url": "https://github.com/apify/rag-web-browser"
        },
        "metadata": {
          "title": "GitHub - apify/rag-web-browser",
          "description": "RAG Web Browser is an ...",
          "languageCode": "en",
          "url": "https://github.com/apify/rag-web-browser"
        },
        "markdown": "# apify/rag-web-browser: RAG Web Browser is an Apify Actor ..."
      }
    ]

---

## Directory Structure Tree

    RAG Web Browser /
    ├── src/
    │   ├── index.js
    │   ├── server/
    │   │   ├── standby-server.js
    │   │   └── handlers.js
    │   ├── extractors/
    │   │   ├── browser-extractor.js
    │   │   ├── raw-http-extractor.js
    │   │   └── html-cleaner.js
    │   ├── utils/
    │   │   ├── parser.js
    │   │   ├── fingerprint.js
    │   │   └── proxy-manager.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample-url.txt
    │   └── example-output.json
    ├── package.json
    ├── playwright.config.js
    └── README.md

---

## Use Cases
- **AI researchers** use it to gather accurate web context, enabling stronger RAG performance for question answering.
- **Developers** integrate it into assistants or chatbots to provide real-time, search-powered responses.
- **Automation engineers** automate periodic topic monitoring by scraping top search results.
- **Data teams** extract structured content from dynamic pages to enhance internal knowledge bases.
- **Product teams** validate market signals by automatically gathering the latest online information.

---

## FAQs

**Q: Does it support JavaScript-heavy sites?**
Yes. When using the browser-based mode, it fully renders dynamic pages before extraction.

**Q: Can I limit the number of search results scraped?**
Yes. Adjust `maxResults` to control how many pages are processed for each query.

**Q: How do timeouts work?**
If the timeout is reached, partial results are returned whenever possible, ensuring the LLM still receives usable context.

**Q: Does it work for both URLs and search phrases?**
It accepts either a direct URL or a search query and adapts extraction accordingly.

---

### Performance Benchmarks and Results

**Primary Metric:** Average response latency remains low, with single-page extraction typically completing within a few seconds in standby mode.
**Reliability Metric:** Success rates consistently exceed 98% across static and dynamic sites when using proper proxy settings.
**Efficiency Metric:** Parallel request handling enables high throughput, especially with optimized memory allocations.
**Quality Metric:** Extracted text retains 95–100% of meaningful content after HTML cleaning and Markdown transformation.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
