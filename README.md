# 📰 News Headline Scraper

### Turn a live webpage into a clean list of headlines — with Python.

What if you could open a news website, pick out the useful information, clean it up, remove repetitions, and save it automatically?

That's exactly what this small project does.

**News Headline Scraper** uses Python to fetch the BBC News webpage, parse its HTML, identify headline-like content, clean the results, and save the top 10 unique headlines to a text file.

It is a simple project, but it covers one of the most useful ideas in working with web data:

> **The information you need is often buried inside a much larger webpage.**

---

## 🌐 From Webpage → Useful Data

A webpage contains much more than the information we're looking for.

The scraper turns this:

```text
HTML
├── Navigation
├── Images
├── Links
├── Menus
├── Headings
├── Articles
├── Footer
└── Other page elements
```

into this:

```text
Top News Headlines

1. Headline...
2. Headline...
3. Headline...
...
10. Headline...
```

The complete process is:

```text
        BBC News
            │
            ▼
     Fetch HTML with
        Requests
            │
            ▼
      Parse the page
      with BeautifulSoup
            │
            ▼
      Find <h2> & <h3>
            │
            ▼
       Extract text
            │
            ▼
    Remove short entries
            │
            ▼
       Remove duplicates
            │
            ▼
        Keep 10
            │
       ┌────┴────┐
       ▼         ▼
    Terminal   Text File
```

---

## 🔍 What the Script Actually Does

The project is intentionally kept in a single Python script so that each step of the scraping process is easy to understand.

### 1. Choose a source

The current source is BBC News:

```python
URL = "https://www.bbc.com/news"
```

The URL is kept as a variable, making it easy to experiment with another compatible webpage.

### 2. Request the webpage

Python's `requests` library retrieves the webpage:

```python
response = requests.get(URL)
```

The response contains the HTML that the scraper will work with.

### 3. Read the HTML

BeautifulSoup converts the raw HTML into something that can be searched and navigated:

```python
soup = BeautifulSoup(response.text, "html.parser")
```

### 4. Look for headlines

The script searches for:

```text
<h2>
<h3>
```

elements and extracts their visible text.

It also ignores very short pieces of text to reduce irrelevant results.

### 5. Clean the results

Before saving anything, the scraper:

* removes duplicate headlines
* keeps their original order
* limits the result to 10 headlines

```python
unique_headlines = list(dict.fromkeys(headlines))[:10]
```

### 6. Save the result

The final headlines are written to:

```text
news_headlines.txt
```

A timestamp is added so each generated output records **when the scraping run happened**.

---

## 🧱 A Tiny Scraping Pipeline

The project can be viewed as four simple layers:

```text
┌─────────────────────────────┐
│          SOURCE             │
│        BBC News              │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│        EXTRACTION           │
│ Requests + BeautifulSoup    │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│         CLEANING            │
│ Filter + Deduplicate + Top10│
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│           OUTPUT            │
│ Console + news_headlines.txt│
└─────────────────────────────┘
```

This is the core idea behind the project — **collect, clean, and preserve useful web data.**

---

## 📄 Example Output

After running the script, the terminal displays:

```text
✅ Scraping complete!
📂 Headlines saved in news_headlines.txt

Top Headlines:
1. ...
2. ...
3. ...
```

The same information is stored in `news_headlines.txt` along with the scraping timestamp.

Example structure:

```text
Top News Headlines - YYYY-MM-DD HH:MM:SS

1. First headline
2. Second headline
3. Third headline
...
10. Tenth headline

--- End of Headlines ---
```

---

## 🧰 Tools Behind It

| Technology           | Why it's here             |
| -------------------- | ------------------------- |
| 🐍 **Python**        | Main programming language |
| 🌐 **Requests**      | Retrieves the webpage     |
| 🍲 **BeautifulSoup** | Parses the HTML           |
| 🕒 **datetime**      | Records the scraping time |

No database, framework, or complicated architecture is needed for this project.

That's intentional.

The goal is to understand the **fundamentals of web scraping first**.

---

## 📁 Repository

```text
news-headline-scraper/
│
├── news_scraper.py
├── news_headlines.txt
└── README.md
```

### `news_scraper.py`

Contains the complete scraping and processing logic.

### `news_headlines.txt`

Stores the generated headline results.

### `README.md`

Project documentation.

---

## ▶️ Run Locally

### Requirements

* Python 3.x
* Internet connection

### Install the libraries

```bash
pip install requests beautifulsoup4
```

### Run the scraper

```bash
python news_scraper.py
```

That's it.

The script fetches the webpage, processes the headlines, prints the results, and creates/updates the output file.

---

## 🧪 Things Worth Experimenting With

Once the basic scraper works, there are several small changes that make it more interesting.

### Change the source

Try another news website:

```python
URL = "YOUR_URL_HERE"
```

The HTML structure may be different, so the tags or selectors used for extraction might need to change.

### Change the number of headlines

Currently:

```python
[:10]
```

Try:

```python
[:20]
```

or another limit.

### Change the filtering rule

The project currently uses the number of words as a simple filter:

```python
len(text.split()) > 3
```

This can be replaced with more specific rules depending on the website.

---

## ⚠️ One Important Web-Scraping Lesson

A scraper isn't automatically compatible with every website.

This project works around the current structure of its selected source. If the website changes its HTML, the scraper may need to be updated.

Real-world scraping can also involve:

* request failures
* timeouts
* changing HTML structures
* JavaScript-rendered content
* rate limits
* robots.txt and website terms
* pagination
* dynamically loaded data

So this project is best viewed as a **foundation for learning web-data extraction**, rather than a universal scraping tool.

---

## 🚀 If I Expanded It

The current version produces a simple text file.

A more advanced version could turn the same idea into a small news-data pipeline:

```text
                  Multiple Sources
                 /       |       \
                ▼        ▼        ▼
              BBC      NDTV     Other
                \        |        /
                 \       |       /
                  ▼      ▼      ▼
                   Scraper
                      │
                      ▼
                 Data Cleaning
                      │
                      ▼
                 Structured Data
                  /     |      \
                 ▼      ▼       ▼
              CSV    Database   API
                               │
                               ▼
                           Dashboard
```

Possible additions:

* multiple news sources
* CSV/JSON export
* keyword-based filtering
* category detection
* scheduled scraping
* historical headline storage
* error handling and logging
* database storage
* a Streamlit dashboard
* API access through FastAPI

---

## 💡 Why This Project Matters

This may be a small project, but the underlying workflow appears everywhere in software and data work:

**Web → Data → Cleaning → Storage → Analysis**

Learning how to move through those steps is more valuable than simply writing a scraper that works once.

This project was one of my hands-on explorations of **Python, HTML parsing, web scraping, and automated data collection**.

---

### `Fetch it. Parse it. Clean it. Keep the useful part.`

<p align="center">
  <sub>Built with Python • Requests • BeautifulSoup</sub>
</p>

