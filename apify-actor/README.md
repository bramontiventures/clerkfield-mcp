# Secretary of State Business Search & UCC Lien Search API (50 States + D.C.)

Verify a U.S. business against its Secretary of State registry in 50 states and D.C., and search UCC liens by business name in 38 states and D.C. (by lender in 6 of them). Returns Pass, Review or Fail.

Every result carries the source and the date of the data. Full API: [clerkfield.com/ucc-search-api](https://clerkfield.com/ucc-search-api). This Actor is a thin client of the [Clerkfield](https://clerkfield.com) API: it doesn't scrape anything itself. Clerkfield reads each state's own business registry and UCC filing office and returns structured, verified results.

Built for merchant cash advance funders, lenders, brokers and fintech teams doing KYB (know your business).

## What it does

- **Verify businesses**: for each business (name + two-letter state of formation, optionally the applicant's name), get a **Pass, Review or Fail** verdict with the reasons: exact or close name match, active or inactive status, months in business against your minimum, and whether the applicant appears among the officers the state lists. The full state record comes back too: legal name, entity ID, status, formation date, addresses, registered agent and officers.
- **Search UCC liens**: list the UCC financing statements filed against a business, or every filing a lender has made in a state. You get totals (active, lapsed, terminated), the lenders on active filings (useful to spot stacking), and each filing's file number, dates, parties, collateral and later amendments.
- **Get coverage**: which states each check covers. No API key needed.

Coverage differs by check and state; see [clerkfield.com/coverage](https://clerkfield.com/coverage). An uncovered state returns a clear "not covered" error instead of guessed data.

## Examples

### Secretary of State business entity search, 50 states and D.C.

Choose *Verify businesses* and enter `[{"name": "DIY Automotive LLC", "state": "FL"}]`. Each row returns the Pass, Review or Fail verdict, the legal name, status, entity ID, formation date, registered agent and officers from the state's own registry.

### UCC lien search by business name

Choose *Search UCC liens*, set the state (for example `CT`), search by business and enter the debtor name. You get every filing against it, active, lapsed and terminated, with the lenders on active filings first.

### UCC filings by lender (secured party)

Choose *Search UCC liens*, set a state that supports lender search (Arkansas, California, Connecticut, Florida, New Mexico or Rhode Island), search by lender and enter the secured party's name. You get every filing that lender has made there.

## How to use it

1. Create a free Clerkfield account at [clerkfield.com/app](https://clerkfield.com/app#signup) and create an API key in your profile (it starts with `cf_live_`).
2. Paste the key into **Clerkfield API key** (stored as a secret input).
3. Choose **What to do** (it starts on *Get coverage by state*, which needs no key):
   - *Verify businesses*: fill **Businesses to verify**, for example `[{"name": "DIY Automotive LLC", "state": "FL", "owner": "Eric Vonfricken"}]`. Add as many as you need.
   - *Search UCC liens*: set the state, search by business or lender, and the name.
   - *Get coverage by state*: no other input needed.
4. Run it. Each result is a row in the dataset (the **Overview** view shows the verdict or summary and the source), with the full API response in `result`.

## Input and output example (Secretary of State business check)

Input:

```json
{ "operation": "verifyBusiness", "apiKey": "cf_live_…", "businesses": [ { "name": "DIY Automotive LLC", "state": "FL", "owner": "Eric Vonfricken" } ] }
```

Output:

```json
{
  "operation": "verifyBusiness",
  "input": { "name": "DIY Automotive LLC", "state": "FL", "owner": "Eric Vonfricken" },
  "verdict": "pass",
  "summary": "Eric Vonfricken is listed as Manager.",
  "source": "Florida Division of Corporations, Sunbiz bulk data · data as of 2026-11-10 · https://search.sunbiz.org/Inquiry/CorporationSearch/ByDocumentNumber?searchTerm=L22000110053",
  "result": { "verdict": "pass", "matchQuality": "exact", "match": { "legalName": "DIY AUTOMOTIVE LLC", "status": "active", "formedOn": "2022-03-03", "...": "..." } }
}
```

`summary` joins the reasons behind the verdict; when everything checks out, only the owner confirmation (if you gave an owner) appears.

## Input and output example (UCC lien search)

Input:

```json
{ "operation": "searchLiens", "apiKey": "cf_live_…", "lienState": "FL", "lienSearchBy": "debtor", "lienName": "DIY Automotive LLC" }
```

Output (shortened):

```json
{
  "operation": "searchLiens",
  "input": { "state": "FL", "debtor": "DIY Automotive LLC" },
  "summary": "2 filings (1 active, 1 lapsed, 0 terminated). Lenders on active filings: EXAMPLE FUNDING LLC.",
  "source": "<the state's filing office> · data as of <date>",
  "result": { "summary": { "total": 2, "active": 1 }, "filings": [ { "fileNumber": "…", "filedOn": "…", "lapseDate": "…", "securedParties": [ "…" ] } ] }
}
```

The lender name and numbers above are placeholders; your run returns the state's real filings. More: [UCC search API](https://clerkfield.com/ucc-search-api).

## Pricing

The Actor is free to run (you pay only Apify's normal platform usage). Clerkfield itself is free during its beta; after the beta it will cost US$29.90 a month for unlimited searches, with 30 days' notice. Each check counts as usage on your Clerkfield account.

## Data and limits

The Actor sends the names and states you enter, and your API key, to `https://clerkfield.com` over HTTPS; nothing else. Clerkfield's handling of that data is in its [privacy policy](https://clerkfield.com/privacy) and [terms](https://clerkfield.com/terms). Clerkfield reports on businesses only and is not a consumer reporting agency: don't use results to decide an individual's eligibility for personal credit, employment, housing or insurance.

## More

- [Business verification API](https://clerkfield.com/api): Secretary of State business search in 50 states and D.C.
- [UCC search API](https://clerkfield.com/ucc-search-api): UCC lien search by business name or secured party
- [UCC lien search](https://clerkfield.com/ucc-lien-search): how lien search works, state by state
- [MCP server](https://clerkfield.com/docs#mcp): setup for Claude and other AI assistants
- [Business monitoring](https://clerkfield.com/business-monitoring): daily re-checks of funded businesses
- [Guide: verify a business by API, Zapier or n8n](https://clerkfield.com/learn/verify-a-business-with-an-api)
- [How to search UCC filings by lender (secured party) with an API](https://dev.to/justtranscribe/how-to-search-ucc-filings-by-lender-secured-party-with-an-api-4hol) (dev.to)

## Support

hello@clerkfield.com · [API documentation](https://clerkfield.com/docs) · [OpenAPI spec](https://clerkfield.com/openapi.json)

Made by Bramonti Ventures LLC.
