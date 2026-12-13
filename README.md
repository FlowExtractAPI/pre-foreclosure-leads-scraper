**[Pre-Foreclosure Leads Scraper](https://apify.com/dz_omar/pre-foreclosure-leads-scraper?fpr=smcx63)** finds **pre-foreclosure, auction and bank-owned (REO) properties** in any US state, county, city or ZIP code — with the filing behind each lead: **filing type and date, lender, borrower, trustee and attorney, case number, loan and bid amounts and the auction date**, plus the owner, mailing address, equity and open loans.

Perfect for **foreclosure investors**, **wholesalers**, **real estate attorneys**, **title and mortgage professionals** and **direct-mail marketers** who need fresh distressed-property leads without searching county sites one by one.

## What does Pre-Foreclosure Leads Scraper do?

- **Pre-foreclosure by default** — leads with a recorded filing. Auction and bank-owned (REO) properties are there when you ask for them, de-duplicated.
- **The filing itself** — lis pendens, notice of default, notice of trustee sale or notice of foreclosure sale, with recording date, case number and the trustee or attorney named in it.
- **Money and dates** — original loan, default amount, judgment, opening bid, auction date and place.
- **Fresh or stale, stated plainly** — every lead says how old its filing is (`filing_age_days`) and whether its auction is `upcoming` or already `past`; keep only filings recorded since a date, auctions in a date range, or only auctions not yet held.
- **Owner and equity on every lead** — owner names, mailing address, estimated value and equity, open loans with balance and rate, tax and last sale.
- **Only new filings** — schedule it and get just the leads that are new or changed since the last run.

### What data can you extract from Propwire?

| Category | Fields |
|---|---|
| Filing | stage, filing type and code, recording date, filing age in days, case number, foreclosure type, auction date, place and status (upcoming or past) |
| Parties | lender, servicer, borrower, trustee or attorney (name, phone, address) |
| Amounts | original loan, default amount, judgment amount, opening bid |
| Property & owner | address, coordinates, property type, owner names and type, mailing address, years owned, owner portfolio |
| Equity & loans | estimated value and equity, open loans, total balance, combined loan-to-value, first loan details |
| Tax & sale | assessed value, tax billed, last sale date and price |

Each result has three parts: `search` and `details` are Propwire's own objects, exactly as returned (original keys and nesting, nothing dropped, renamed or corrected), and `_meta` is what this Actor adds — typed, flat fields read from them (owner, mailing address, loans, foreclosure, tax, listing agent…), data-quality notes, and the source and time. Fields a property does not have are `null`, never invented.

### Why use Pre-Foreclosure Leads Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, Google Sheets, webhooks) and **proxy rotation** without managing any infrastructure. A 100-lead run costs about **$0.30** on the FREE plan.

## How to scrape Propwire

1. Open Pre-Foreclosure Leads Scraper in Apify Console.
2. Pick a **state**, **county**, **city** or **ZIP code**.
3. Keep the foreclosure **stages** you want and, optionally, a **Filed on or after** date (start small: **Maximum results** `25`).
4. Click **Start** and wait for the run to finish.
5. Download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Propwire?

Pay only for what you get. Prices per event by Apify plan:

<!-- PRICES:START -->
| Event | FREE | BRONZE | SILVER | GOLD+ |
|---|---|---|---|---|
| Foreclosure lead | $0.003 | $0.0027 | $0.0023 | $0.002 |
| Run start (per GB of memory) | $0.002 | $0.002 | $0.0015 | $0.0015 |

- **1,000 foreclosure leads** cost **$3.00** on FREE and **$2.00** on GOLD (plus the start fee).
- **100 leads** cost about **$0.30** on FREE.
<!-- PRICES:END -->

- With **only new or changed** turned on, unchanged properties are neither returned nor billed.
- Inputs that cannot be run (a bad link, an address that matches nothing) are never charged. Set **Max cost per run** to cap spending; the Actor stops at the cap and delivers only what was charged.
- Test with `maxItems: 10` first.

## Input and output examples

### Input

```json
{
    "states": [
        "FL"
    ],
    "leadTypes": [
        "preforeclosure"
    ],
    "recordedSince": "2026-09-01",
    "maxItems": 25
}
```

| Input | What it does |
|---|---|
| `leadTypes` | The foreclosure stage: pre-foreclosure, auction, bank owned. Several stages are searched separately and combined. |
| `noticeTypes` | Keep only certain filings, e.g. `NOTICE OF TRUSTEE SALE`. Which one applies depends on the state. |
| `recordedSince`, `auctionFrom`, `auctionTo` | Date filters on the filing and the auction. |
| `monitoringMode` | Only leads that are new or changed since your last run. |

### Output

A result, `_meta` only (`search` and `details` hold Propwire's own objects and are not repeated here). Names, addresses and the property ID are replaced with placeholders; every other value is as returned:

```json
{
    "_meta": {
        "property_id": "999999999",
        "url": "https://propwire.com/realestate/100-Example-St/999999999/property-details",
        "address": "100 Example St, Exampletown, WY, 82600",
        "property_type": "SFR",
        "estimated_value": 446456,
        "estimated_equity": 225792,
        "estimated_equity_percent": 51,
        "lead_types": [
            "absentee_owner",
            "adjustable_loan",
            "assumable_loan",
            "auction",
            "cash_buyer"
        ],
        "owner_names": [
            "Example Holdings Llc"
        ],
        "owner_types": [
            "COMPANY"
        ],
        "owner_mailing_address": "200 Example Ave, Exampletown, WY 82600",
        "owner_mailing_differs": true,
        "absentee_owner": true,
        "ownership_years": null,
        "portfolio_properties_owned": 6,
        "loans_active": 3,
        "loans_total_balance": 303276.65,
        "combined_ltv_percent": 67.9,
        "first_loan_lender": "EXAMPLE BANK",
        "first_loan_rate": 3.88,
        "last_sold_date": "2025-05-08",
        "last_sold_price": null,
        "tax_billed_amount": 1942.68,
        "foreclosure_active": true,
        "foreclosure_stage": "NOTICE OF TRUSTEE SALE",
        "foreclosure_recording_date": "2026-10-27",
        "foreclosure_auction_date": "2026-12-03",
        "foreclosure_lender": null,
        "foreclosure_borrower": null,
        "foreclosure_case_number": null,
        "foreclosure_original_loan": null,
        "foreclosure_trustee_name": "EXAMPLE LAW GROUP",
        "foreclosure_trustee_phone": null,
        "detail_status": "ok",
        "data_notes": [
            "owner_portfolio_details.properties_purchased_last_6_months is a placeholder in the source (\"NEED TO MAP\"), not a value",
            "owner_portfolio_details.properties_purchased_last_12_months is a placeholder in the source (\"NEED TO MAP\"), not a value"
        ],
        "scraped_at": "2026-11-03T10:09:16.211Z",
        "source": "pre_foreclosure_leads_scraper"
    }
}
```

## Other Actors you might need


<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Realtor.com Scraper](https://apify.com/dz_omar/realtor-scraper?fpr=smcx63)** | Sold, Rentals & Risk Data |
| **[Zillow Scraper](https://apify.com/dz_omar/zillow-scraper?fpr=smcx63)** | No Result Cap, Full Photos & Zestimates |
| **[Crexi Scraper](https://apify.com/dz_omar/crexi-scraper?fpr=smcx63)** | Cap Rate, NOI, OM Status & Broker Emails |
| **[Keller Williams Scraper](https://apify.com/dz_omar/kw-scraper?fpr=smcx63)** | kw.com Sale, Rent & Sold Listings |
| **[Rent.com Scraper](https://apify.com/dz_omar/rent-com-scraper?fpr=smcx63)** | Floor Plans, Photos & Availability |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape Propwire?

The Actor collects publicly available property-record and listing data. Laws and Propwire's terms of use vary by country and use, and owner names and addresses are personal data in some jurisdictions — check your obligations before you contact owners or build a database. This is not legal advice.

### What is the difference between pre-foreclosure, auction and REO?

**Pre-foreclosure** (the default): a default or foreclosure filing has been recorded. **Auction**: a sale has been scheduled. **Bank owned (REO)**: the lender took the property back — these are owned by banks, carry no filing, and are far more numerous (in one test state they outnumbered pre-foreclosures nearly ten to one), which is why they are opt-in. Pick any combination.

### Which filings are included?

The foreclosure filing recorded for the property — for example lis pendens in court-driven states, or notice of default and notice of trustee sale in states such as California and Texas. The filing type is in `_meta.foreclosure_stage`.

### Why do some pre-foreclosure leads have an auction date that has already passed?

Filings stay on record after a sale date comes and goes (the sale may have been held, postponed or cancelled). The Actor does not guess: every lead carries `auction_status` (`upcoming` or `past`) and `filing_age_days`, and **Only auctions not yet held** removes the past ones. In one test state, 32 of 142 filings had an upcoming auction.

### How complete are the fields?

It depends on the filing type, and nothing is guessed — a field a filing does not carry is `null`. Measured on test runs:

| Filing (sample) | Recorded date | Auction date | Lender | Trustee / attorney | Trustee phone | Case number | Original loan | Owner + mailing address |
|---|---|---|---|---|---|---|---|---|
| Notice of trustee sale (Wyoming, 142 leads) | 100% | 100% | 49% | 98% | 34% | 0% | 0% | 100% |
| Lis pendens (Florida, 40 leads) | 100% | 0% | 100% | 98% | 93% | 100% | 88% | 100% |

The borrower's current loan (lender, balance, rate, estimated payment) comes from open-loan records and is present on 86–90% of leads in both samples, so a missing foreclosing lender does not leave you without the debt picture.

### Does every lead have a recorded filing?

Pre-foreclosure leads always do: a property that carries the tag without an active filing is left out. Auction and bank-owned leads are included as Propwire tags them — a bank-owned property has no filing left, so its filing fields are `null`. Filing filters (type, dates) return only properties with a recorded filing.

### Do I need a Propwire account?

No. Everything is collected without a Propwire login, cookies or API key — just tell the Actor what to look for.

### Does it return phone numbers or emails for property owners?

No. Owner contact data from skip tracing is not part of what this Actor collects. You get owner names and types, the **mailing address** and the owner's whole portfolio, which is what direct mail and list-matching need. Listing agents' business phone and email are included on actively listed properties, as the listing publishes them.

### How fast is it?

Every lead comes with its full property record, so a run reads the search list and then one record per lead. Measured on Apify: **1,000 Florida pre-foreclosure leads in about 2½ minutes**. Propwire can slow down on long pulls, so a run of several thousand leads can stop early with "Finished with gaps" — you pay only for the leads delivered. A run also stops on its own shortly before its timeout (1 hour by default) and keeps everything it delivered; raise the timeout in the run options for more. For a big market, run one county or ZIP code at a time, or schedule it with **Only new or changed** so each run reads only what changed.

### Why did my run return fewer results than I asked for?

The search had fewer matches, a filter removed some, a result was already delivered by another of your areas or links, or your max cost per run was reached. The run's status line and log say which, and a run with no results writes a `NO_RESULTS` record that explains why.

### What happens to unmatched addresses or invalid input?

They produce a guidance row that says what was wrong. Input that could not be run is never charged.

### What if Propwire changes its data?

`search` and `details` are passed through exactly as Propwire returns them, so new or renamed fields appear under Propwire's own names — nothing silently turns empty. Source values that are placeholders rather than data (Propwire sends the text `NEED TO MAP` in some portfolio fields) are left untouched and listed in `_meta.data_notes`.

### Can I use it in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, the Apify API and the client libraries for JavaScript and Python.

### What happens if a run is interrupted?

It saves progress and resumes where it left off, without delivering or charging the same result twice.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — processes publicly available property records and listing data.
- **Rate limiting** — respects source-service limits and terms of use.
- **Data protection** — owner names and mailing addresses are public-record data about property owners; you are responsible for using them lawfully (for example under CCPA, GDPR, TCPA and CAN-SPAM, and your local do-not-mail rules).
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by Propwire is implied.

---

*Pre-Foreclosure Leads Scraper — by FlowExtract API. Turn any website into structured data.*
