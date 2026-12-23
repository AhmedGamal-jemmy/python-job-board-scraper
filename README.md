# Python Job Board Scraper (dynamic)

A Python scraper that pulls every open job from **[python.org/jobs](https://www.python.org/jobs/)** and turns it into a clean, structured dataset ready for analysis.

The data is **(dynamic)** — every run re-reads the live site, so the CSV always reflects the postings that are open at that moment.

**Tools:** `requests` · `BeautifulSoup` · `lxml` · `csv` · `pandas`

---

## What it does

1. Requests the job board listing page and parses it with BeautifulSoup.
2. Pulls the title, company, location, required skills, posted date, category and link for every job card.
3. Follows each job link and scrapes the full job description from the detail page.
4. Exports everything to `jobs.csv` — one row per job, eight columns.
5. Loads the file back with pandas to check the shape before using it.

## Output

| Column | Meaning |
| --- | --- |
| `Job_Title` | Job title |
| `Company` | Hiring company |
| `Location` | City / country, or Remote |
| `Skills` | Skill tags listed on the card |
| `Posted` | Posting date |
| `Category` | Job category (Developer / Engineer, …) |
| `Job_URL` | Direct link to the posting |
| `Job_Description` | Full description text from the job page |

## Data cleaning

The raw scrape came out with a few issues that were fixed before the file was published:

- Column names corrected (`Job_Titels` → `Job_Title`, `Job_Catigories` → `Category`).
- Byte-order mark removed from the first header.
- `Posted:` prefix stripped so the column holds a clean date.
- Relative links converted to full `https://` URLs.
- Multi-line descriptions collapsed into a single clean line per job.

## How to run

```bash
pip install requests beautifulsoup4 lxml pandas
jupyter notebook python_job_board_scraper.ipynb
```

The notebook writes `jobs.csv` into the same folder.

## Sample output

![Python job board](images/01-job-board-page.jpg)
![Scraping the listing](images/02-scraping-listing.jpg)
![Scraping each job description](images/03-scraping-descriptions.jpg)
![The exported CSV](images/04-output-csv-excel.jpg)

---

**Ahmed Gamal** — Data analysis & dashboard portfolio
[GitHub](https://github.com/AhmedGamal-jemmy) · [Behance](https://www.behance.net/ahmedgamal596) · [LinkedIn](https://www.linkedin.com/in/ahmed-gamal-83926224a)
