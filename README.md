<div align="center">

# Research Harness (prev. Virtual Intern)

**The system around a model, built in 2018 before there was a model to plug in**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-7%20tables-4479A1?logo=mysql&logoColor=white)
![Google Custom Search](https://img.shields.io/badge/Google-Custom%20Search%20API-4285F4?logo=google&logoColor=white)
![Context](https://img.shields.io/badge/built-2018-555555)

</div>

Give it a research keyword and up to three sites you trust, and it searches those sites, pulls the matching pages and stores everything in MySQL behind user accounts, ready to review, update or delete. I built it in fall 2018 for Hunter College's database course, and it was called Virtual Intern. In today's terms it's a harness: scoped retrieval, storage, accounts and an interface around one analysis step, which was still a placeholder waiting for a model.

## At a glance
| | |
|---|---|
| **Problem** | Researching a topic across trusted sites means searching each one, opening every page and keeping notes somewhere. |
| **Approach** | A command-line app runs `keyword site:domain` queries through the Google Custom Search API for 1 to 3 reference sites, checks each result page, and stores the query, sites, pages and analysis fields in a 7-table MySQL schema tied to the user's account. |
| **Result** | The retrieval, storage, account and review commands are all built. The analysis step (summary, sentiment and who, what, where) is a placeholder that returns stub values. TextBlob was going to go there in 2018. Today it would be an LLM. |
| **Stack** | Python, MySQL (mysql-connector), Google Custom Search API (google-api-python-client), requests, BeautifulSoup |
| **Context** | Built in fall 2018 for Hunter College's database course; the last major update was December 2018. Republished in 2026 as a clean copy: the Google API key, search engine ID, local database login and a test email are replaced with placeholders, and the old git history isn't included. Not re-run in 2026. |

## How this repo was made
This is a 2026 clean copy of my 2018 project from Hunter College's database course. The original contained a hard-coded API key, so I used Claude to make a clean single-commit copy with placeholders, and I updated this README from the original, which is available below, with Claude. The design and the original code are mine, and I reviewed every change.

## How it works
```mermaid
flowchart LR
    A["Log in or<br/>create an account"] --> B["CreateAnalysis<br/>keyword + 1-3 sites<br/>+ 1-25 pages"]
    B --> C["Google Custom Search<br/>keyword site:domain"]
    C --> D["Check each page<br/>requests, 5 s timeout"]
    D --> E["Analysis step<br/>placeholder: summary,<br/>sentiment, who/what/where"]
    E --> F[("MySQL<br/>users, queries,<br/>sites, pages")]
    F --> G["Review, update<br/>or delete analyses"]
```
1. **Log in.** Enter an email or username and password, or create an account. Three wrong passwords end the session.
2. **Ask.** `CreateAnalysis` takes a search string, 1 to 3 reference sites and how many pages to return (1 to 25).
3. **Retrieve.** For each reference site the app runs a site-restricted Google Custom Search query and collects the matching pages, checking that each one loads.
4. **Analyze.** Each page goes through the analysis step. In this version it's a placeholder that returns stub values for the summary, sentiment and who, what and where fields. The placeholder is where TextBlob was going to go, and where an LLM would plug in today.
5. **Store.** The query, its reference sites, each page's URL and raw content, and its analysis fields are written to MySQL and linked to the user.
6. **Review.** Other commands list every saved analysis, open one, update it, delete one or all of them, or delete the account.

## Why it still matters
Looking back, this was a harness before the model existed. The parts that took the work are the same ones that matter in LLM systems today:
- **Scoped retrieval:** searches are limited to sites the user trusts.
- **Traceability:** every result keeps its source URL and raw content next to the derived analysis.
- **Human control:** users can review, update and delete what the system produced.

The analysis step was the only placeholder. TextBlob was going to fill it in 2018. Today an LLM would, and the next thing I'd add is evaluation: checking each summary against the stored raw content before it's saved.

## Data model
| Table | What it holds |
|---|---|
| `User` | Email (primary key), password and an auth key |
| `Query` | Each search string |
| `ReferenceLink` | The trusted sites for a query |
| `HitLink` | Each result page: URL, raw content, and the summary, sentiment and who/what/where fields |
| `QueryTable` | Links users to their queries (cascading delete) |
| `ReferenceLinkTable` | Links queries to their reference sites |
| `HitLinkTable` | Links result pages to the reference site that found them |

## Quick start
Not re-run in 2026, and it needs your own Google Custom Search key. These are the steps the code expects:
```bash
git clone https://github.com/Shane-Lester100/virtual-intern-research-harness.git
cd virtual-intern-research-harness
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# MySQL: create the database, then the tables
mysql -u <user> -p -e "CREATE DATABASE CollectiveConscience"
mysql -u <user> -p CollectiveConscience < database.sql

# Credentials (placeholders in this copy)
#   query.py:  set YOUR_DB_USER and YOUR_DB_PASSWORD
#   keys.txt:  line 1 = Google API key, line 2 = Custom Search Engine ID (read by data_collector.getKeys)

python main.py
```

## Project structure
```text
main.py              # command-line interface: login, account creation and the analysis commands
data_collector.py    # site-restricted Google Custom Search, page checks and the analysis step
query.py             # Query class: all the MySQL reads and writes
database.sql         # the 7-table schema
database_admin.py    # drops the tables to reset the database
api_call.py          # an earlier standalone version of the search and collection code
Interface.txt        # design notes for the planned API and login flow
requirements.txt     # pinned 2018 dependencies
```

## What I'd do differently
- **Hash the passwords.** The `User` table stores them in plain text. Today I'd use bcrypt and never compare raw passwords in SQL.
- **Keep secrets out of code.** Keys and the database login belong in environment variables, never in a source file. That's why this copy has placeholders.
- **Fill the analysis slot and test it.** Plug in a model, then check every output against the stored raw content, with unit tests on each query.
- **Ship the planned API.** The original issues list mapped it out: a REST API, a frontend, Docker and CI.

<details>
<summary><b>Original README (2018)</b></summary>

#  Virtual Intern

Virtual intern automates the process of research and gives a storage interface to summarized documents. The ideal user is anyone who wants quick summaries of a large amount of documents from web links for personal or commercial use.

Using backend Python code, a SQL relational database, the google custom search API, and a simple Natural Language Processing library TextBlob, a large amount of links can be examined and summarized, automating the process of research. The experience is similar to having a personal research intern bot that can perform summaries of research for the user. 

The process goes like this: the user inputs a list of websites with a research keyword. Each link is automatically examined for the keyword. If the word is found the document is broken down by various natural language processing methods and stored as summary statistics for the user. This interface can then be cleared, saved, or added too depending on the users needs. 

Currently the interface is a command line application and the NLP layer is extremely simple. It can be easily extended using the TextBlob library to create a more sophisticated summary statistic interface. A frontend is also needed but would be extremely simple to implement. All the core logic is implemented.

The last major update was in December 2018.

</details>

---
<sub>Built by <b>Shane Lester</b>, data analytics director building AI products for pricing, billing and data quality. <a href="https://www.linkedin.com/in/shane-l">LinkedIn</a> · <a href="https://github.com/Shane-Lester100">GitHub</a></sub>
