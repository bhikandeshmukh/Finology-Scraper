<p align="center"><img src="assets/header.svg" width="100%" alt="Finology Scraper — A Python scraper that extracts financial data from web pages and saves it as a structured CSV." /></p>

<div align="center">

**A Python scraper that extracts financial data from web pages and saves it as a structured CSV.**

<br/>

<img src="https://img.shields.io/badge/Python-ea580c?style=for-the-badge&logo=python&logoColor=fff7ed" alt="Python" />
<img src="https://img.shields.io/badge/License-MIT-ea580c?style=for-the-badge&logoColor=fff7ed" alt="MIT" />

</div>

<img src="assets/divider.svg" width="100%" alt="" />

## ✨ Features

- Fetches pages using random user agents for improved anonymity
- Extracts key metrics: company name, sector, market cap, P/E ratio and more
- Handles errors gracefully and skips problematic URLs
- Terminal progress bar via `tqdm`
- Saves structured results to CSV

---

<img src="assets/divider.svg" width="100%" alt="" />

## 🚀 Usage

```bash
pip install requests beautifulsoup4 tqdm
python main.py
```

**Files**
- `urls.txt` — one URL to scrape per line
- `scraped_results.csv` — the structured output
- `OnlyForCompanyName.py` — helper to extract company names

---

<img src="assets/divider.svg" width="100%" alt="" />

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python&theme=light" alt="Stack" />
</p>

---

<img src="assets/divider.svg" width="100%" alt="" />

## 📄 License

Released under the [MIT License](LICENSE).

<p align="center"><img src="assets/footer.svg" width="100%" alt="" /></p>
