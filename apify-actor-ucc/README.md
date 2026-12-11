# UCC Lien Search by Debtor or Secured Party (38 States + D.C.)

Search UCC liens by business (debtor) name in 38 states and D.C., or by secured party (the lender) in 6 of them, from each state's official filing office. See active, lapsed and terminated filings, the lenders on active ones, filing and lapse dates, collateral and later amendments.

Built for merchant cash advance funders and lenders checking for stacking before they fund. This Actor is a thin client of the [Clerkfield](https://clerkfield.com) API: it doesn't scrape anything itself. The full API is at [clerkfield.com/ucc-search-api](https://clerkfield.com/ucc-search-api).

## How to use it

1. Create a free Clerkfield account at [clerkfield.com/app](https://clerkfield.com/app#signup) and an API key in your profile (it starts with `cf_live_`).
2. Paste the key into **Clerkfield API key** (stored as a secret input).
3. Set the **State**, choose **Search by** (business or lender) and enter the **name**.
4. Run it. The result is one row in the dataset, with the full API response in `result`.

Without a key, the run lists which states each search covers.

## Example

Input:

```json
{ "apiKey": "cf_live_…", "lienState": "FL", "lienSearchBy": "debtor", "lienName": "DIY Automotive LLC" }
```

Output (shortened; the lender name and numbers are placeholders, your run returns the state's real filings):

```json
{
  "operation": "searchLiens",
  "input": { "state": "FL", "debtor": "DIY Automotive LLC" },
  "summary": "2 filings (1 active, 1 lapsed, 0 terminated). Lenders on active filings: EXAMPLE FUNDING LLC.",
  "source": "<the state's filing office> · data as of <date>",
  "result": { "summary": { "total": 2, "active": 1 }, "filings": [ { "fileNumber": "…", "filedOn": "…", "lapseDate": "…", "securedParties": [ "…" ] } ] }
}
```

## Coverage

Search by business works in 38 states and D.C.; search by lender in Arkansas, California, Connecticut, Florida, New Mexico and Rhode Island. A state without lien search returns a clear "not covered" error, never an empty "no liens" answer. The live list: [clerkfield.com/coverage](https://clerkfield.com/coverage).

A clean search lowers the risk of stacking but doesn't rule it out: not every funder files, and filings take time to appear.

## Pricing

The Actor is free to run (you pay only Apify's normal platform usage). Clerkfield is free during its beta; after the beta it will cost US$29.90 a month for unlimited searches, with 30 days' notice.

## Data and limits

The Actor sends the state, the name you enter and your API key to `https://clerkfield.com` over HTTPS; nothing else. See the [privacy policy](https://clerkfield.com/privacy) and [terms](https://clerkfield.com/terms). Clerkfield reports on businesses only and is not a consumer reporting agency.

## More

- [UCC search API](https://clerkfield.com/ucc-search-api)
- [UCC lien search, state by state](https://clerkfield.com/ucc-lien-search)
- [How to check a merchant for MCA stacking](https://clerkfield.com/learn/how-to-spot-mca-stacking)
- [How to search UCC filings by lender (secured party) with an API](https://dev.to/justtranscribe/how-to-search-ucc-filings-by-lender-secured-party-with-an-api-4hol) (dev.to)
- [Secretary of State and UCC lien search in one Actor](https://apify.com/bramont_ventures/clerkfield)

Support: hello@clerkfield.com · Made by Bramonti Ventures LLC.
