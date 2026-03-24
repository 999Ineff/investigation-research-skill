# Research & Investigation API Reference

> Free and public APIs for the 10-dimension research pipeline.
> Most require no signup. All have been tested in production investigations.

---

## Fully Public APIs (No Key, No Signup)

### arXiv
- **What:** Preprint academic papers before peer review. Where researchers at Anthropic, Google DeepMind, Meta, and every major university publish first.
- **Search:** `https://export.arxiv.org/api/query?search_query=all:KEYWORD&max_results=10`
- **Returns:** XML with titles, abstracts, authors, dates, categories
- **Tips:** Use `all:` for broad search, `ti:` for title-only, `abs:` for abstract-only. Combine with `AND`/`OR`.

### Semantic Scholar
- **What:** 200M+ papers with AI summaries and citation networks. Great for finding seminal papers and tracking who cites whom.
- **Search:** `https://api.semanticscholar.org/graph/v1/paper/search?query=KEYWORD&limit=10&fields=title,abstract,year,citationCount`
- **Returns:** Paper titles, abstracts, citation counts, years
- **Gotcha:** Rate limits aggressively (HTTP 429). Add 1-2 second delays between requests.

### USPTO DS-API (Patents)
- **What:** 14 patent datasets — office actions, litigation, citations, rejections. The primary patent search tool.
- **Swagger docs:** `https://data.uspto.gov/swagger/index.html#/`
- **CRITICAL syntax — use `--compressed` and form-data (NOT JSON):**
```bash
curl -s --compressed -X POST \
  'https://developer.uspto.gov/ds-api/oa_actions/v1/records' \
  -H 'Accept: application/json' \
  -d 'criteria=inventionTitle:machine+learning&start=0&rows=20'
```
- **Get available fields for any dataset:**
```bash
curl -s 'https://developer.uspto.gov/ds-api/oa_actions/v1/fields' \
  -H 'Accept: application/json'
```
- **Best datasets:**
  - `oa_actions/v1` — 56 fields including full examiner text, invention titles, rejection reasons
  - `oce_patent_litigation_cases/v1` — case names, courts, dates, judges
- **Gotcha:** Response is gzip-compressed. Without `--compressed` flag, JSON parsing fails silently.

### PubMed / NCBI E-utilities
- **What:** Every biomedical study ever published. Abstracts, citations, MeSH terms.
- **Search:** `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=KEYWORD&retmax=20&sort=date&retmode=json`
- **Fetch abstracts:** `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=COMMA_SEPARATED_IDS&retmode=xml&rettype=abstract`
- **Rate limit:** 3 requests/sec without key, 10/sec with free NCBI key
- **Returns:** PMIDs, abstracts, author info, journal, dates, MeSH terms

### OpenFDA
- **What:** FDA adverse events, drug recalls, labels, enforcement actions.
- **Adverse events:** `https://api.fda.gov/drug/event.json?search=patient.drug.openfda.generic_name:"DRUG"&count=patient.reaction.reactionmeddrapt.exact&limit=20`
- **Deaths:** `https://api.fda.gov/drug/event.json?search=patient.drug.openfda.generic_name:"DRUG"+AND+seriousnessdeath:1&limit=10`
- **Recalls:** `https://api.fda.gov/drug/enforcement.json?search=openfda.generic_name:"DRUG"&limit=20`
- **Labels:** `https://api.fda.gov/drug/label.json?search=openfda.generic_name:"DRUG"&limit=10`
- **Rate limit:** 240 requests/min without key

### ClinicalTrials.gov API v2
- **What:** Every registered drug trial globally. Including terminated and buried trials.
- **All trials:** `https://clinicaltrials.gov/api/v2/studies?query.term=DRUG&pageSize=50&format=json`
- **Terminated:** `https://clinicaltrials.gov/api/v2/studies?query.term=DRUG&filter.overallStatus=TERMINATED&pageSize=20&format=json`
- **Withdrawn:** `https://clinicaltrials.gov/api/v2/studies?query.term=DRUG&filter.overallStatus=WITHDRAWN&pageSize=20&format=json`
- **Pro tip:** Find completed trials with NO results section — these are potentially buried negative data.

### SEC EDGAR Full-Text Search
- **What:** Every SEC filing (10-K, 10-Q, 8-K). Revenue, litigation reserves, risk factors.
- **Search:** `https://efts.sec.gov/LATEST/search-index?q=%22KEYWORD%22&dateRange=custom&startdt=2015-01-01&enddt=2026-12-31&forms=10-K,10-Q`
- **Gotcha:** May return HTTP 403. Try with a browser-like User-Agent header.

### GDELT Global News API
- **What:** Every news article globally in 100 languages. Narrative tracking, tone analysis.
- **Articles:** `https://api.gdeltproject.org/api/v2/doc/doc?query=KEYWORD&mode=artlist&maxrecords=50&format=json`
- **Volume timeline:** `https://api.gdeltproject.org/api/v2/doc/doc?query=KEYWORD&mode=timelinevol&format=json`
- **Tone analysis:** `https://api.gdeltproject.org/api/v2/doc/doc?query=KEYWORD&mode=timelinetone&format=json`
- **TV mentions:** `https://api.gdeltproject.org/api/v2/tv/tv?query=KEYWORD&mode=artlist&maxrecords=25&format=json`

### Wayback Machine
- **What:** Historical web snapshots. Check if labels, websites, or claims changed over time.
- **Check availability:** `https://archive.org/wayback/available?url=TARGETURL`
- **Get snapshots:** `https://web.archive.org/cdx/search/cdx?url=DOMAIN&output=json&limit=20&fl=timestamp,original,statuscode`

### USASpending
- **What:** Federal contracts, grants, and spending.
- **Method:** POST to `https://api.usaspending.gov/api/v2/search/spending_by_award/`
- **Body:** `{"filters":{"keywords":["KEYWORD"]},"fields":["Award ID","Recipient Name","Award Amount"],"limit":20}`
- **Gotcha:** Some endpoints return 405. POST format is very specific.

### OpenTargets
- **What:** Drug-disease-gene mapping. Shows what a drug targets molecularly.
- **Method:** POST GraphQL to `https://api.platform.opentargets.org/api/v4/graphql`

---

## Free with Quick Signup

### CourtListener
- **What:** Federal court dockets, case documents, litigation tracking.
- **Signup:** https://www.courtlistener.com/sign-in/ (free)
- **Auth:** `Authorization: Token YOUR_KEY`
- **Opinions:** `https://www.courtlistener.com/api/rest/v4/search/?q=KEYWORD&type=o&format=json`
- **Dockets:** `https://www.courtlistener.com/api/rest/v4/search/?q=KEYWORD&type=r&format=json`

### FRED (Federal Reserve Economic Data)
- **What:** Economic indicators — interest rates, employment, GDP, inflation.
- **Signup:** https://fred.stlouisfed.org/docs/api/api_key.html (free)
- **Python:** `pip install fredapi` then `Fred(api_key='YOUR_KEY').get_series('SERIES_ID')`

### BLS (Bureau of Labor Statistics)
- **What:** Employment, wages, unemployment by region and industry.
- **Signup:** https://data.bls.gov/registrationEngine/ (free)
- **Method:** POST to `https://api.bls.gov/publicAPI/v2/timeseries/data/`
- **Body:** `{"seriesid":["SERIES_ID"],"registrationkey":"YOUR_KEY","startyear":"2020","endyear":"2026"}`

---

## Optional Enhancements

These are not required but significantly improve results:

| Tool | What It Adds | Cost | Link |
|------|-------------|------|------|
| Firecrawl | Web scraping with LLM-optimized markdown output | Free tier | https://firecrawl.dev |
| DataForSEO | SERP analysis, keyword data, competitor backlinks | Pay per use | https://dataforseo.com |
| serper.dev | Google SERP results as clean JSON | 2,500 free/month | https://serper.dev |

---

## Recommended Investigation Order

For a general technology/product investigation:

1. **arXiv + Semantic Scholar** — Understand the academic landscape
2. **USPTO DS-API + Google Patents** — What's been patented and by whom
3. **GitHub repo mining** — Find 5-10 repos, categorize what each contributes
4. **Competitor scraping** — Who charges money, pricing, features, weaknesses
5. **GDELT + web search** — News, trends, what just happened
6. **Reddit + Hacker News** — Community ground truth
7. **Benchmarks** — Industry reports, performance data

For a pharma/health investigation, add:

3a. **PubMed** — Published studies
3b. **ClinicalTrials.gov** — Active and terminated trials
3c. **OpenFDA** — Adverse events, recalls
3d. **SEC EDGAR** — Follow the money

**The Investigative Journalist Move:** Find a terminated ClinicalTrials.gov trial with no results → search CourtListener for lawsuits against same company → pull their EDGAR 10-K → look for "litigation reserves" in footnotes.

---

## Browser-Only Sources (Playwright Required)

Some databases have no REST API and require browser automation:

### WHO VigiAccess
- **What:** Global adverse event reports from 130+ countries
- **URL:** https://vigiaccess.org
- **Method:** Accept disclaimer → type drug name → submit → capture data tables

### EMA EudraVigilance
- **What:** European adverse event database
- **URL:** https://www.adrreports.eu/en/index.html
- **Method:** Search substance → navigate tabs → capture tables
