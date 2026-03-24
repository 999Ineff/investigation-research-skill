# Investigation Research Skill

> Stop installing repos. Start investigating landscapes.

A Claude Code agent that runs a **10-dimension research pipeline** before you build anything. Patents, academic papers, competitor teardowns, repo audits, benchmarks, community intelligence, and more — synthesized into one intelligence package.

The average person sees a cool repo and installs it. This agent sees a cool repo and maps the entire space — then helps you build something informed by all of it.

---

## What It Does

Give it an idea, a repo you found, or a capability you want to add. It autonomously runs:

| # | Dimension | What It Finds | APIs Used |
|---|-----------|---------------|-----------|
| 1 | **Patent Search** | What big companies have already solved/claimed | USPTO DS-API, Google Patents |
| 2 | **Academic Papers** | Latest research, proven approaches, what's hype | arXiv, Semantic Scholar |
| 3 | **Competitor Analysis** | Who charges money for this, where they're strong/weak | Web scraping, SERP data |
| 4 | **Repo Mining (M&A Style)** | 5-10 repos that each contribute a different piece | GitHub search |
| 5 | **Industry Benchmarks** | What "good" looks like with real numbers | Reports, industry data |
| 6 | **Community Intelligence** | What Reddit and Hacker News say actually works in production | Reddit, HN |
| 7 | **Big Player Analysis** | What Google/Meta/Microsoft just shipped, acquired, or sunset | Live web search |
| 8 | **Legal/Compliance** | Regulatory considerations, licensing concerns | Regulatory databases |
| 9 | **News & Trends** | Latest developments (live search, not stale training data) | News APIs, web search |
| 10 | **Existing Arsenal Audit** | What you already have that's relevant | Your local system |

The output is a structured research library — not a wall of links, but synthesized findings with an INDEX.md, gap analysis, and implementation recommendations.

---

## Real Results

This agent has been used to build:

- **5-engine graph visualization system** — Researched 20+ libraries and 12 academic papers, built a skill that auto-routes to the right engine based on data scale
- **Intelligence analysis platform** — Analyzed 3,438 Palantir patents via USPTO, downloaded CIA analytical frameworks, indexed 4 open-source repos, defined a 7-layer architecture
- **AI content factory** — Dissected 4 commercial tools (Holo, AdCreative.ai, Predis, Pomelli), read 9 arXiv papers, studied a Columbia/Harvard 500M-impression study — replaced $1,300/year in SaaS tools

---

## Installation

### Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed and configured
- A Claude subscription (Max or API)

### Setup

1. **Clone this repo:**
   ```bash
   git clone https://github.com/999Ineff/investigation-research-skill.git
   ```

2. **Copy the agent file into your Claude Code agents directory:**
   ```bash
   # Create the agents directory if it doesn't exist
   mkdir -p ~/.claude/agents

   # Copy the agent definition
   cp investigation-research-skill/agents/investigation-research.md ~/.claude/agents/
   ```

3. **Copy the API reference guide:**
   ```bash
   # Create a reference location (or put it wherever your system reads from)
   mkdir -p ~/.claude/references
   cp investigation-research-skill/references/research-apis.md ~/.claude/references/
   ```

4. **Update the agent's API reference path** (if your setup differs):

   Open `~/.claude/agents/investigation-research.md` and update line references to `research-apis.md` to point to wherever you placed it.

That's it. The agent is now available in your Claude Code sessions.

---

## Usage

### In Claude Code

The agent triggers when you describe wanting to investigate a space before building:

```
You: "I just found this repo that does automated code review with LLMs.
      I want something like this but better."

Claude: Launching investigation-research agent...
        [Runs full 10-dimension pipeline autonomously]
        [Delivers structured research library with INDEX.md]
```

### Direct Examples

```
"I want to add real-time sentiment analysis to my system.
 What's the state of the art? What should I build?"

"Check out this company called Synthesia — AI video avatars.
 I want to build our own version that's better."

"I'm thinking about adding geospatial intelligence capabilities.
 Map the landscape for me before I commit to an approach."
```

### What You Get Back

```
~/.claude/research/<project-name>/
├── INDEX.md              # Master catalog — key findings, gap analysis, recommendations
├── papers/               # Academic papers (arXiv, Semantic Scholar)
├── patents/              # USPTO, Google Patents
├── competitors/          # Product/company teardowns
├── benchmarks/           # Industry reports, statistics
├── repos/                # GitHub repo audits (M&A style)
├── community/            # Reddit, HN, real-world opinions
└── [other as needed]/
```

The INDEX.md includes:
- **Investigation Summary** — what was researched and why
- **Key Findings** — the 5-10 most important discoveries
- **Gap Analysis** — what exists vs. what you need
- **Architecture Recommendation** — should this be a skill, agent, command, or tool?
- **Implementation Plan** — phased approach with priorities
- **Sources & Citations** — every source with access date

---

## Free APIs Used

Most of the research pipeline runs on **free, public APIs**. No enterprise subscriptions required.

### No Signup Required

| API | What It Provides | Rate Limit |
|-----|-----------------|------------|
| [arXiv](https://arxiv.org/help/api) | Preprint academic papers | Generous |
| [Semantic Scholar](https://api.semanticscholar.org/) | 200M+ papers, citation networks, AI summaries | Rate limited (add delays) |
| [USPTO DS-API](https://developer.uspto.gov/ds-api/) | 14 patent datasets — office actions, litigation, citations | No limit listed |
| [PubMed / NCBI](https://www.ncbi.nlm.nih.gov/books/NBK25501/) | Every biomedical study ever published | 3 req/sec (10 with free key) |
| [OpenFDA](https://open.fda.gov/apis/) | Drug adverse events, recalls, labels | 240 req/min |
| [ClinicalTrials.gov](https://clinicaltrials.gov/data-api/about-api) | Every registered drug trial globally | No limit listed |
| [SEC EDGAR](https://efts.sec.gov/LATEST/search-index) | Every SEC filing (10-K, 10-Q, 8-K) | Reasonable use |
| [GDELT](https://api.gdeltproject.org/api/v2/doc/doc) | Global news in 100 languages, tone analysis | No limit listed |
| [Wayback Machine](https://web.archive.org/) | Historical web snapshots | Reasonable use |
| [USASpending](https://api.usaspending.gov/) | Federal contracts, grants, spending | No limit listed |
| [OpenTargets](https://platform.opentargets.org/) | Drug-disease-gene mapping | No limit listed |

### Free with Quick Signup

| API | What It Provides | Signup |
|-----|-----------------|--------|
| [CourtListener](https://www.courtlistener.com/help/api/) | Federal court dockets and case documents | [Free account](https://www.courtlistener.com/sign-in/) |
| [FRED](https://fred.stlouisfed.org/docs/api/fred/) | Economic data (interest rates, employment, GDP) | [Free API key](https://fred.stlouisfed.org/docs/api/api_key.html) |
| [BLS](https://www.bls.gov/developers/) | Employment, wages, unemployment by region | [Free registration](https://data.bls.gov/registrationEngine/) |

### Optional (Enhance Results)

| Tool | What It Adds | Cost |
|------|-------------|------|
| [Firecrawl](https://www.firecrawl.dev/) | Web scraping, site crawling, LLM-optimized output | Free tier available |
| [DataForSEO](https://dataforseo.com/) | SERP analysis, keyword data, backlink profiles | Pay per use |
| [serper.dev](https://serper.dev/) | Google SERP results as JSON | 2,500 free/month |

---

## API Setup Guide

### USPTO DS-API (Patents)

No key needed. Critical syntax note — use `--compressed` and **form-data** (not JSON):

```bash
curl -s --compressed -X POST \
  'https://developer.uspto.gov/ds-api/oa_actions/v1/records' \
  -H 'Accept: application/json' \
  -d 'criteria=inventionTitle:machine+learning&start=0&rows=20'
```

Get available fields for any dataset:
```bash
curl -s 'https://developer.uspto.gov/ds-api/oa_actions/v1/fields' \
  -H 'Accept: application/json'
```

Best datasets:
- `oa_actions/v1` — 56 fields including examiner text, invention titles, rejection reasons
- `oce_patent_litigation_cases/v1` — case names, courts, dates, judges

### arXiv

No key needed:
```bash
curl 'https://export.arxiv.org/api/query?search_query=all:transformer+attention&max_results=10'
```

Returns XML with titles, abstracts, authors, dates.

### Semantic Scholar

No key needed (rate limited — add delays between requests):
```
GET https://api.semanticscholar.org/graph/v1/paper/search?query=KEYWORD&limit=10&fields=title,abstract,year,citationCount
```

### PubMed

No key needed (3 req/sec):
```
# Search
GET https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=KEYWORD&retmax=20&sort=date&retmode=json

# Fetch abstracts
GET https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=COMMA_IDS&retmode=xml&rettype=abstract
```

### OpenFDA

No key needed (240 req/min):
```
# Adverse events
GET https://api.fda.gov/drug/event.json?search=patient.drug.openfda.generic_name:"DRUG"&count=patient.reaction.reactionmeddrapt.exact&limit=20

# Recalls
GET https://api.fda.gov/drug/enforcement.json?search=openfda.generic_name:"DRUG"&limit=20
```

### GDELT (Global News)

No key needed:
```
# Articles
GET https://api.gdeltproject.org/api/v2/doc/doc?query=KEYWORD&mode=artlist&maxrecords=50&format=json

# Volume timeline
GET https://api.gdeltproject.org/api/v2/doc/doc?query=KEYWORD&mode=timelinevol&format=json
```

---

## Customization

### Adapting to Your System

The agent is designed to be modified. Key things to customize:

1. **Dimension 10 (Arsenal Audit)** — Update paths to match where your skills, agents, and tools live
2. **Tool references** — The agent references Firecrawl and DataForSEO MCP. If you don't have these, it falls back to direct API calls and web search
3. **Output location** — Default is `~/.claude/research/<project-name>/`. Change to wherever you want research libraries stored
4. **Research focus** — The 10 dimensions cover a broad landscape. For domain-specific work, you can add or remove dimensions

### Adding New API Sources

Edit `references/research-apis.md` to add new APIs. Follow the existing format:

```markdown
### API Name
- **What:** One-line description
- **Base:** Base URL
- **Search:** Full endpoint with parameters
- **Rate limit:** Limits if known
- **Returns:** What you get back
```

---

## The Philosophy

> "The average person sees a cool repo and installs it. This agent sees a cool repo and says: let me study this space — patents, science, competitors, frameworks — and build something 10x better."

Think of repo research like M&A — one repo has the best algorithm, another has the best UI, another has the best data pipeline. This agent finds them all and extracts the best from each.

The investigation takes longer on day one. It compounds forever after.

---

## License

MIT License. See [LICENSE](LICENSE).

---

## Author

**Luis Aviles** — [Ineffable Solutions](https://ineffablesolutions.net)

This is one piece of a larger system I've built for research, automation, and AI-powered product development. If you're looking to build similar capabilities for your business or want help setting up your own investigation pipeline, feel free to reach out at [ineffablesolutions.net](https://ineffablesolutions.net).
