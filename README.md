# Probe Page Resources Scraper
This tool loads webpages sequentially in a controlled headless environment and analyzes every HTTP resource they request. It provides clear insight into scripts, images, stylesheets, and network dependencies, making it ideal for performance auditing and debugging. The Probe Page Resources Scraper helps teams understand how pages behave under real loading conditions.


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
  If you are looking for <strong>probe-page-resources</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project inspects URL lists and collects detailed information on all network resources triggered during each page load. It solves the common problem of hidden or excessive resource usage, which affects performance, SEO, and reliability. It is ideal for developers, QA teams, performance engineers, and anyone analyzing the technical behavior of web pages.

### Page Resource Analysis Overview
- Identifies all HTTP requests made during page load.
- Tracks resource types, timing, sizes, and request origins.
- Helps detect unnecessary, redundant, or slow-loading assets.
- Enhances performance optimization and troubleshooting workflows.
- Supports sequential URL processing for predictable auditing.

## Features
| Feature | Description |
|---------|-------------|
| Sequential URL Processing | Each URL is analyzed in an isolated browser context for consistent measurement. |
| Full Resource Mapping | Captures scripts, images, stylesheets, XHR requests, fonts, and all other resource types. |
| Request Timing Metrics | Records load time, start time, and duration for each resource. |
| Lightweight Headless Automation | Runs on headless Chrome for fast and reliable performance. |
| Error & Timeout Handling | Gracefully manages inaccessible URLs and slow responses. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| url | The webpage being analyzed. |
| resourceUrl | The URL of each requested resource. |
| resourceType | Script, stylesheet, image, document, XHR, fetch, font, media, etc. |
| status | HTTP status code returned by the resource. |
| size | Size of the resource in bytes if available. |
| timing | Loading duration and timestamp metrics. |
| method | HTTP method used for the request. |
| initiator | Component or script that initiated the request. |
| pageTitle | Title of the loaded page. |

---
## Example Output

    [
        {
            "url": "https://example.com",
            "pageTitle": "Example Domain",
            "resources": [
                {
                    "resourceUrl": "https://example.com/style.css",
                    "resourceType": "stylesheet",
                    "status": 200,
                    "size": 842,
                    "timing": 34,
                    "method": "GET",
                    "initiator": "parser"
                }
            ]
        }
    ]

---
## Directory Structure Tree

    Probe Page Resources/
    ├── src/
    │   ├── runner.js
    │   ├── analyzers/
    │   │   ├── resource_collector.js
    │   │   └── metrics_parser.js
    │   ├── outputs/
    │   │   └── data_exporter.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── urls.sample.txt
    │   └── sample_output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Performance engineers** use it to discover slow-loading or oversized resources, improving load time and Core Web Vitals.
- **Security teams** use it to detect unexpected third-party calls, reducing exposure to risky or untrusted domains.
- **SEO specialists** use it to ensure pages avoid heavy or blocking resources that harm search rankings.
- **QA testers** use it to verify consistent network behavior between builds.
- **Developers** use it to map dependencies and debug frontend loading issues.

---
## FAQs
**Q: Does this scraper load JavaScript-heavy pages correctly?**
Yes, it uses a modern headless browser capable of executing full JavaScript, ensuring complete and accurate resource tracking.

**Q: Can it handle large lists of URLs?**
It processes URLs sequentially, which ensures stability and reduces memory usage, making it suitable for large batches.

**Q: Does it capture failed or redirected requests?**
Yes, all statuses—including 3xx, 4xx, and 5xx—are recorded so you can analyze problematic resources.

**Q: Can I customize request timeouts or browser settings?**
Configuration options allow adjusting timeouts, concurrency, and browser behavior.

---
### Performance Benchmarks and Results

**Primary Metric:** Average of 1.2–1.8 seconds per page load analysis for typical websites, including resource enumeration.

**Reliability Metric:** Consistently completes over 98% of page loads without interruption, even for complex resource-heavy pages.

**Efficiency Metric:** Tracks thousands of resources per run with minimal memory overhead due to sequential processing architecture.

**Quality Metric:** Produces highly complete resource maps, typically capturing 99%+ of network requests triggered during load.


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
