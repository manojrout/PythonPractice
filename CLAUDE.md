# CLAUDE.md — AI Assistant Guide for PythonPractice

This file provides context for AI assistants (Claude and others) working in this repository.

## Repository Overview

**PythonPractice** is a personal learning repository containing Python practice programs. The repository is maintained by [manojrout](https://github.com/manojrout) and focuses on hands-on Python scripting exercises.

- **Language:** Python 3
- **License:** See `LICENSE` (root)
- **Primary topic:** Web scraping and automation

---

## Repository Structure

```
PythonPractice/
├── .gitignore              # Ignores .DS_Store, .idea/, *.iml (macOS/JetBrains artifacts)
├── LICENSE                 # Project license
├── README.md               # Brief project description
└── webscrapping/           # Web scraping practice scripts
    ├── mapIt.py            # Placeholder (empty file, reserved for future map-related script)
    ├── nifty_500_comp.csv  # Output: scraped Nifty 500 companies data
    ├── scrap_simple_html.py # Parses a local HTML file using BeautifulSoup
    ├── scrap_web.py        # Scrapes coreyms.com and writes results to CSV
    ├── scrape_web.csv      # Output: scraped articles data (headline, summary, video link)
    ├── send_email.py       # Sends email via Gmail SMTP (SSL, port 465)
    ├── simple.html         # Local HTML test fixture for scrap_simple_html.py
    └── stock_track.py      # Scrapes Nifty 500 company list from Moneycontrol
```

---

## Module Descriptions

### `webscrapping/scrap_simple_html.py`
Parses the local `simple.html` file using **BeautifulSoup** with the `lxml` parser. Demonstrates:
- Loading a local HTML file
- Finding elements by CSS class (`find`, `find_all`)
- Navigating the DOM tree (`article.h2.a.text`, `article.p.text`)
- Commented-out examples showing alternative BeautifulSoup selectors

### `webscrapping/scrap_web.py`
Fetches and parses `https://coreyms.com/` and writes article data to `scrape_web.csv`. Demonstrates:
- Making HTTP GET requests with `requests`
- Parsing live web pages with BeautifulSoup (`lxml` parser)
- Writing structured output to CSV using the `csv` module
- Extracting YouTube video IDs from embedded iframes
- Basic exception handling for missing elements

### `webscrapping/stock_track.py`
Scrapes the Nifty 500 companies table from Moneycontrol and saves it to `nifty_500_comp.csv`. Demonstrates:
- Scraping tabular data from a financial website
- Handling HTML `<table>` and `<tr>` elements
- Writing header and data rows to CSV

### `webscrapping/send_email.py`
Sends a plain-text email via Gmail SMTP over SSL. Demonstrates:
- Using `smtplib` and `ssl` from the Python standard library
- Secure connection using `SMTP_SSL` on port 465
- Reading credentials interactively via `input()` (no hardcoded passwords)

### `webscrapping/simple.html`
A minimal HTML fixture with two `.article` divs and a `.footer` div. Used as a local test input for `scrap_simple_html.py`.

### `webscrapping/mapIt.py`
Currently empty — reserved for a future map/geolocation-related script.

---

## Dependencies

No `requirements.txt` or `pyproject.toml` is present. The following third-party packages are used:

| Package       | Used in                          | Install command          |
|---------------|----------------------------------|--------------------------|
| `requests`    | `scrap_web.py`, `stock_track.py` | `pip install requests`   |
| `beautifulsoup4` | All scraping scripts          | `pip install beautifulsoup4` |
| `lxml`        | All scraping scripts (parser)    | `pip install lxml`       |

Standard library modules used: `csv`, `smtplib`, `ssl`

To install all dependencies at once:
```bash
pip install requests beautifulsoup4 lxml
```

---

## Running the Scripts

All scripts should be run from within the `webscrapping/` directory so that relative file paths resolve correctly.

```bash
cd webscrapping/

# Parse local HTML
python scrap_simple_html.py

# Scrape coreyms.com and generate scrape_web.csv
python scrap_web.py

# Scrape Moneycontrol Nifty 500 and generate nifty_500_comp.csv
python stock_track.py

# Send a test email (requires Gmail credentials)
python send_email.py
```

> **Note:** `send_email.py` prompts for a Gmail password at runtime. Gmail may require an [App Password](https://support.google.com/accounts/answer/185833) if 2FA is enabled.

---

## Key Conventions

- **No package structure:** Scripts are standalone files; there are no `__init__.py` files or importable modules.
- **No tests:** The repository contains no test suite. Scripts are validated by running them manually and checking output files.
- **No linting/formatting config:** No `.flake8`, `.pylintrc`, or `pyproject.toml` present. Standard PEP 8 style is expected.
- **Output files committed:** CSV output files (`scrape_web.csv`, `nifty_500_comp.csv`) are committed to the repository alongside scripts.
- **No virtualenv files tracked:** `.idea/`, `.DS_Store`, and `*.iml` are gitignored (macOS/JetBrains IDE artifacts).

---

## Development Workflow

### Branch naming
Feature branches follow the pattern: `claude/<description>-<session-id>`

### Making changes
1. Work on the designated feature branch (never push directly to `master` without review).
2. Keep scripts self-contained and runnable from the `webscrapping/` directory.
3. If adding new scripts, update this `CLAUDE.md` and the `README.md`.
4. Commit with descriptive messages (e.g., `Add mapIt.py to geocode addresses using geopy`).

### Git push
```bash
git push -u origin <branch-name>
```

---

## Notes for AI Assistants

- **No build system:** There is no `Makefile`, `tox`, or CI configuration. Do not assume tests can be run automatically.
- **Relative paths:** Scripts open local files (e.g., `simple.html`, `nifty_500_comp.csv`) using relative paths — always run from `webscrapping/`.
- **Live HTTP requests:** `scrap_web.py` and `stock_track.py` make real network requests. Target sites may change their HTML structure over time, which can break scrapers.
- **Credentials:** `send_email.py` uses `input()` for the password — never hardcode credentials or store them in files.
- **mapIt.py is empty:** Do not assume it contains logic; it is a placeholder.
- **CSV outputs are data artifacts:** `scrape_web.csv` and `nifty_500_comp.csv` are generated outputs, not source files.
