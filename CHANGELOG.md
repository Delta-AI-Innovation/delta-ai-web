# Changelog

All notable changes to [deltaaiinnovation.in](https://deltaaiinnovation.in).

## Unreleased

### ✦ Added
- **Digital Marketing service** — a page for SEO, Google and Meta ads, social media and WhatsApp campaigns, linked from the home page, footer, contact form and the salon, retail and coaching pages. Clinics are left out on purpose: medical advertising rules limit them to factual details
- Two FAQs, on digital marketing and ad budgets, which the website chat and WhatsApp assistant also answer from
- **A page for each open role** — with the details, the perks and the application form with that role already chosen. Google for Jobs asks for one page per job, so the job data moved there from the careers list
- **Pricing, contact and FAQ pages** — `/pricing` adds how work outside a package is priced, `/contact` adds what happens after you write, and `/faq` shows every answer open, each with its own address such as `/faq#payment`. The menu, buttons, chat and WhatsApp assistant point to them. The home page sections stay, so old links still work

### ✦ Changed
- **Fuller service pages** — each page now explains how the service works, what it costs and what customers ask. Package prices come from `packages.json`, so they always match the home page
- Legacy Modernization shows Microsoft's current .NET support dates
- **Clearer home heading and page titles** — the heading now says what we build and for whom, and the titles of 11 pages say what is on the page. The typed word no longer changes the page text that Google and AI tools read
- Web & Mobile Apps no longer says marketing sites “rank well”, because nobody can promise a position on Google
- The data that marks up the common questions for search engines moved from the home page to `/faq`, because Google wants it on one page only
- **Pages no longer jump while loading** — text first shows in a font the device already has, scaled to the width of ours, and the main font loads earlier

### ✦ Security
- **Code packages updated** — all 30 open security warnings are fixed. `package.json` asks for safe versions of `ws`, `css-select` and `css-what` until the tools that use them do so themselves

## v1.0.0 — Delta AI goes live (October 2026)

### ✦ Added
- **AI assistant everywhere** — website chat and WhatsApp auto-replies in English, Hindi and Hinglish, answering only from the site's own content (Cloudflare Workers AI)
- **“Try our AI” demo** — turns a messy customer message into a clean booking and a reply in the customer's language
- **WhatsApp-first conversion** — page-aware floating button, package buttons with pre-filled messages, “Continue on WhatsApp” from the chat
- **Packages & pricing** — starter packages with starting prices, delivery times and GST notes; care plans from ₹1,499/month
- **Two clear paths** — ready-made packages for small businesses and custom software for growing companies
- **Scroll story, ownership section and partner programme** pages
- **Trust details** — Udyam and GST registration, business details, phone in the footer, nine FAQs

### ✦ Changed
- Plain-language service descriptions; claims limited to what we deliver today
- Contact form accepts any email and budgets from under ₹25,000
- Privacy policy covers the AI chat and WhatsApp

### ✦ Security
- WhatsApp webhook verified with HMAC-SHA256, duplicate deliveries ignored, chats deleted after 30 days
- Same-origin checks, size limits, validation and rate limits on every API route
- Hash-based Content-Security-Policy, HSTS and Turnstile on forms
