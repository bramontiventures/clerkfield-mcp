# Secretary of State Business Entity Search (50 States + D.C.)

Check U.S. businesses against their Secretary of State registry in 50 states and D.C. Each check returns Pass, Review or Fail with the reasons, plus the legal name, status, entity ID, formation date, registered agent and, where the state lists them, the officers, members or managers.

Built for lenders, merchant cash advance funders and fintech teams doing KYB. This Actor is a thin client of the [Clerkfield](https://clerkfield.com) API: it doesn't scrape anything itself. Every result names its source and the date of the data. The full API is at [clerkfield.com/api](https://clerkfield.com/api).

## How to use it

1. Create a free Clerkfield account at [clerkfield.com/app](https://clerkfield.com/app#signup) and an API key in your profile (it starts with `cf_live_`).
2. Paste the key into **Clerkfield API key** (stored as a secret input).
3. Fill **Businesses to check**: a name and the two-letter state of formation for each, and optionally the applicant's name as `owner`.
4. Run it. Each business is one row in the dataset, with the full API response in `result`.

Without a key, the run lists which states each check covers.

## Example

Input:

```json
{ "apiKey": "cf_live_…", "businesses": [ { "name": "DIY Automotive LLC", "state": "FL", "owner": "Eric Vonfricken" } ] }
```

Output (shortened):

```json
{
  "operation": "verifyBusiness",
  "input": { "name": "DIY Automotive LLC", "state": "FL", "owner": "Eric Vonfricken" },
  "verdict": "pass",
  "summary": "Eric Vonfricken is listed as Manager.",
  "source": "Florida Division of Corporations, Sunbiz bulk data · data as of 2026-11-10 · https://search.sunbiz.org/Inquiry/CorporationSearch/ByDocumentNumber?searchTerm=L22000110053",
  "result": { "verdict": "pass", "matchQuality": "exact", "match": { "legalName": "DIY AUTOMOTIVE LLC", "status": "active", "formedOn": "2022-03-03" } }
}
```

A Pass covers these registry checks only; it is not an underwriting decision. Where a state's free records don't list officers, the owner check answers Review, never Fail.

## Pricing

The Actor is free to run (you pay only Apify's normal platform usage). Clerkfield is free during its beta; after the beta it will cost US$29.90 a month for unlimited searches, with 30 days' notice.

## Data and limits

The Actor sends the names and states you enter and your API key to `https://clerkfield.com` over HTTPS; nothing else. See the [privacy policy](https://clerkfield.com/privacy) and [terms](https://clerkfield.com/terms). Clerkfield reports on businesses only and is not a consumer reporting agency: don't use results to decide an individual's eligibility for personal credit, employment, housing or insurance.

## More

- [Business verification API](https://clerkfield.com/api)
- [Secretary of State business search by state](https://clerkfield.com/business-search)
- [What business statuses mean](https://clerkfield.com/learn/business-status-meanings)
- [Secretary of State and UCC lien search in one Actor](https://apify.com/bramont_ventures/clerkfield)

Support: hello@clerkfield.com · Made by Bramonti Ventures LLC.
