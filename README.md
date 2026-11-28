# How to get UK company officers and PSC data via API

You need the full UK company register record — company profile, officers, and persons with significant control (PSC) — for one company or for a thousand, as structured data. This guide shows the manual routes, where they grind, and the one-call route.

## The official ways, and their friction

Companies House data is public register data, and Companies House places no conditions on how register information is used. Getting it in bulk is the work:

- The **Companies House website** is a one-company-at-a-time lookup. Profile on one page, officers on another, PSC on a third — fine for a single check, unusable for a list.
- The **official API** is free and complete, but using it means registering for your own key and building the integration yourself: separate endpoints for profile, officers, and PSC, joined per company, plus pacing against the 600-requests-per-5-minutes allowance.
- Third-party snapshots go stale — the register changes daily as companies incorporate, officers rotate, and filings land.

## The Actor way

The [UK Companies House Actor](https://apify.com/apitory/uk-companies-house) on Apify pulls the **complete** record — profile **plus officers plus PSC** — live from the official Companies House API at run time. No pre-built index, no month-old snapshot: every record is fetched from the register seconds before it lands in your dataset.

Quickstart input (Console or Apify API, same JSON):

```json
{
  "companyNumbers": ["00445790"]
}
```

That returns the full record for Tesco PLC (00445790). Two more ways to choose companies: **advanced search** (incorporation date range, SIC codes, company status, company type, name contains — e.g. all companies incorporated in the last 30 days with SIC 47910), or **no input at all**, which returns companies incorporated in the last 30 days. A **Monitoring mode** remembers what it has already returned and emits only new companies per run, with an optional alert webhook — a new-registrations feed for a SIC code or company type. For bulk pulls you can paste your own free Companies House API key into the input to use your own rate allowance; out of the box it runs on a shared key.

Per company you get: number, name, status, type, jurisdiction, incorporation and dissolution dates, registered office address, SIC codes, previous names, accounts and confirmation-statement due dates with overdue flags — plus officers (name, role, appointed/resigned dates, occupation, nationality, month/year of birth, service address) and PSC (name, kind, natures of control, notified/ceased dates, month/year of birth, nationality, address).

## Sample output

One real record from a live run — the full record, including the officers and PSC arrays, is in [`sample-output.json`](sample-output.json):

```json
{
  "companyNumber": "17560060",
  "companyName": "4 CORNERS FINANCIAL PLANNING LIMITED",
  "companyStatus": "active",
  "companyType": "ltd",
  "dateOfCreation": "2026-11-03",
  "sicCodes": ["70221"],
  "officersCount": 2,
  "pscCount": 2
}
```

## What people use it for

- **New-company lead lists** — every company incorporated in your date window, filtered by SIC code, type, or status, with the officers who run them.
- **KYB and onboarding checks** — profile, officers, and persons with significant control for a company in one call, straight from the register.
- **Incorporation monitoring** — Monitoring mode on a schedule, receiving only newly incorporated companies in your niche.
- **Due-diligence data pulls** — bulk full records for a list of company numbers.

## Pricing

| Event | Price |
|---|---|
| Actor start | $0.00005 per GB |
| Company Record (profile) | $0.0007 per company |
| Officers + PSC included | $0.0003 per company |

A **full record costs $0.001 per company — $1.00 per 1,000**. Company-only records (officers and PSC off) cost $0.0007.

## Run it

**[UK Companies House — Full Records — Apify Store](https://apify.com/apitory/uk-companies-house)**

Two things worth knowing, from the listing: the register contains **no email addresses, phone numbers, or websites** — this Actor does not invent them. And officer and PSC entries are personal data held on a public register: use them for KYC/KYB, due diligence, and company research; you are responsible for your own UK GDPR / PECR compliance, and this data must not be treated as a marketing contact list. Support: apitoryhq@gmail.com.

---

## More from Apitory

Same family, different cut:

- [UK New Companies Feed — New Incorporations (Live)](https://github.com/Apitory/uk-new-companies-feed) — run it on Apify: https://apify.com/apitory/uk-new-companies-feed
- [UK Company KYB Check — Officers + PSC (Live)](https://github.com/Apitory/uk-company-kyb-check) — run it on Apify: https://apify.com/apitory/uk-company-kyb-check

- [UK Companies by SIC Code — Industry Finder (Live)](https://github.com/Apitory/uk-companies-by-sic) — run it on Apify: https://apify.com/apitory/uk-companies-by-sic

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
