[Jobteaser Scraper](https://apify.com/dltik/jobteaser-scraper?fpr=data)

# JobTeaser Scraper — Student Jobs, Internships, Alternance Across Europe

> Scrape **JobTeaser.com** — Europe's #1 platform for student jobs, internships, apprenticeships. Filter by keyword, country (FR/DE/ES/IT/UK/BE/NL), city, contract type (stage/alternance/CDI/VIE). Get title, company, location, duration, salary, full description, application URL. HTTP-only with stealth, **$0.001 per job** ($1 per 1,000).

⭐ **Bookmark this JobTeaser Scraper** — Apify ranks actors by bookmarks, so it directly helps the visibility of this scraper on the Apify Store.

## What is the JobTeaser Scraper?

The **JobTeaser Scraper** is an Apify actor that pulls live job postings from [JobTeaser](https://www.jobteaser.com/) — Europe's leading student career platform, integrated with 700+ universities. It's the go-to for stages, alternance, junior CDI, VIE, and graduate programs across France, Germany, Spain, Italy, UK, Belgium, Netherlands. This scraper accepts complex filters and returns structured JSON.

Especially valuable for student-focused recruitment, alternance prospecting, and tracking where young talent is being hired.

## Use cases

- **Junior-talent recruitment** — track new alternance/stage offers in your sector daily.
- **University career-services** — feed your students with filtered job alerts.
- **Education / coaching businesses** — send your alumni daily JobTeaser matches.
- **Salary benchmarking for juniors** — collect `stage rémunéré [field]` postings to set your own internship comp.
- **VIE program tracking** — VIE postings (`Volontariat International en Entreprise`) are a niche subset.
- **Labor-market research on early-career hiring** — track open junior positions per sector per quarter.

## Input

```
{
  "keywords": "data analyst",
  "country": "FR",
  "contractTypes": ["stage", "alternance"],
  "city": "Paris",
  "limit": 200
}
```

## Output

```
{
  "id": "JT-EXAMPLE-12345",
  "title": "Stagiaire Data Analyst H/F",
  "company": "Example Corp",
  "country": "FR",
  "city": "Paris",
  "contract_type": "stage",
  "duration_months": 6,
  "salary_eur": 1200,
  "starts_at": "2026-09-01",
  "description": "Mission detail and required skills...",
  "apply_url": "https://www.jobteaser.com/fr/job-offers/example",
  "posted_date": "2026-04-25"
}
```

## Pricing

**PAY_PER_EVENT — $0.001 per job** (= $1 per 1,000). Failed runs not charged.

## FAQ — JobTeaser API alternatives

**JobTeaser official API?** Only available to partner universities — not for general bulk scraping. This actor fills that gap.

**Multi-country in one run?** Run separately per country (the platform shards listings by country); concat datasets afterwards.

**VIE postings?** Yes — filter by `contractTypes: ["VIE"]`.

**Alternance vs apprentissage vs stage — what's the difference?** Stage = short-term internship (1-6 months). Alternance / apprentissage = work-study contract (12-24 months). Both are filterable.

---

⭐ **Found this useful? Bookmark this JobTeaser Scraper** — it's the strongest signal for Apify Store ranking.

### Related actors

- [Welcome to the Jungle Scraper](https://apify.com/dltik/welcome-to-the-jungle-scraper) — tech-focused FR/EU jobs
- [HelloWork Scraper](https://apify.com/dltik/hellowork-scraper) — French job board (#2)
- [France Travail Scraper](https://apify.com/dltik/francetravail-scraper) — public French job board (700K+)

License: MIT · Author: [dltik](https://apify.com/dltik)