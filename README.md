# Job Scraper

A job hunting tool for entry-level SWE and quant roles. It watches the career pages of **96 top companies** (15 quant firms, 81 tech companies) plus the big job boards, and notifies you the moment something new goes up so you can apply first.

Two independent scripts:

- **Company Scraper**: polls 66 company career pages and emails you new entry-level roles.
- **Board Scraper**: scrapes LinkedIn, GitHub (SimplifyJobs/New-Grad-Positions), and Simplify.jobs, and posts new jobs to Discord.

## Companies covered

**Quant (15):** Jane Street, Jump Trading, DRW, IMC Trading, Optiver, Akuna Capital, Five Rings, Tower Research Capital, XTX Markets, Point72, PDT Partners, Squarepoint Capital, Virtu Financial, Old Mission Capital, Flow Traders

**Big tech and established (26):** Amazon, Apple, Google, Meta, Microsoft, Netflix, NVIDIA, Salesforce, Adobe, Uber, Intel, PayPal, Zoom, Spotify, Intuit, Twitch, DoorDash, HubSpot, Lyft, Dropbox, Zillow, Workday, Twilio, Okta, GitLab, Elastic

**AI / unicorns / startups (55):** OpenAI, Anthropic, xAI, Databricks, Stripe, SpaceX, Anduril, Palantir, Snowflake, Airbnb, Coinbase, Robinhood, Figma, Notion, Scale AI, Waymo, Cloudflare, Datadog, MongoDB, Reddit, Discord, Roblox, Pinterest, Vercel, Brex, Instacart, Affirm, Duolingo, Asana, Airtable, Cursor, Linear, Perplexity, Ramp, Sierra, Cohere, ElevenLabs, Harvey, Zapier, Zoox, Samsara, Klaviyo, Braze, Flexport, Postman, Wiz, Glean, Nuro, Gusto, Chime, Neuralink, Together AI, Mercury, Carta, Temporal

## How it works

- 11 companies with bespoke career sites (Amazon, Google, Meta, Apple, Microsoft, Netflix, Uber, Intuit, Twitch, DoorDash, HubSpot) have hand-written scrapers.
- Everyone else goes through **generic adapters** for the four big applicant tracking systems, using their public JSON APIs: **Greenhouse**, **Lever**, **Ashby**, and **Workday**. Adding another company on one of these platforms is a two-line change.
- Jane Street gets a dedicated scraper for their jobs feed, including normalizing the look-alike Unicode glyphs they use in job titles.
- Every job is filtered twice: the title must match a role keyword (`TITLE_KEYWORDS` in `config.py`), and it must look entry-level (no senior/staff/lead/experienced titles, max ~1 year required experience).
- Seen jobs are tracked in `seen_jobs.json` files so you are only notified once per posting.

## Setup

1. Clone and enter the repo:

   ```bash
   git clone <your-repo-url>
   cd job-scraper
   ```

2. Create a virtual environment and install dependencies:

   ```bash
   python -m venv venv
   # macOS/Linux
   source venv/bin/activate
   # Windows
   venv\Scripts\activate

   pip install -r requirements.txt
   ```

3. Configure credentials:

   ```bash
   cp .env.example .env
   ```

   - **Email alerts** (company scraper): use a Gmail app password from `myaccount.google.com/security` under 2-Step Verification, then App Passwords.
   - **Discord webhooks** (board scraper): Discord, Channel Settings, Integrations, Webhooks, New Webhook, copy the URL.

## Run

From the repo root:

```bash
# Company scraper: emails new entry-level roles, checks every 30 minutes
python -m company_scraper.main

# Board scraper: posts LinkedIn/Simplify/GitHub results to Discord
python -m boards_scraper.boards_scraper
```

Run both in separate terminals to operate concurrently.

Note: on the first run every current posting is treated as new, so expect a burst of notifications while `seen_jobs.json` gets populated. Subsequent cycles only alert on genuinely new jobs.

## Configuration

- `company_scraper/companies.json`: the company list. For any company hosted on Greenhouse, Lever, Ashby, or Workday, add an entry with its board URL, then map the company name to the matching adapter in `SCRAPERS` at the bottom of `company_scraper/scrapers.py`:

  ```json
  { "Company": "Datadog", "URL": "https://boards.greenhouse.io/datadog", "Location": "US" }
  ```

  ```python
  "Datadog": GreenhouseScraper,
  ```

- `config.py`:
  - `TITLE_KEYWORDS`: which role titles you care about (software, quant, trading, research, etc.)
  - `SLEEP_MINUTES`: polling interval for the company scraper (default 30)
- `boards_scraper/board_urls.json`: the LinkedIn/Simplify searches the board scraper runs.

## Troubleshooting

- **SSL certificate errors on a corporate laptop**: your machine likely intercepts TLS. Point requests at your company CA bundle, e.g. `export REQUESTS_CA_BUNDLE=/path/to/company-ca-bundle.crt`.
- **No emails arriving**: check the log output, confirm `EMAIL_ADDRESS` and `EMAIL_APP_PASSWORD` are set, and that the app password is valid.
- **A company returns zero jobs**: run the tests in `test_is_entry_level.py` and loosen `TITLE_KEYWORDS`, or the board may have moved; check the URL in `companies.json` still resolves.

## Notes

This is a personal-use tool. Polling intervals are deliberately gentle (one request per company per cycle for ATS-hosted boards). Be considerate with the sites you scrape and check their terms before cranking the frequency.
