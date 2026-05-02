# Amity Research Intelligence

Amity Research Intelligence is a Streamlit-based academic analytics dashboard for exploring faculty research profiles across platforms such as Google Scholar, ResearchGate, IEEE Xplore, and Scopus.

It provides a modern UI, faculty search, live profile analysis, metrics visualization, and comparison charts for research impact exploration.

## Features

- Faculty directory with 87 embedded faculty records
- Search and analyze faculty profiles
- Platform detection for Google Scholar, ResearchGate, IEEE Xplore, Scopus, ORCID, and others
- Interactive Plotly charts for citations, papers, interests, and comparisons
- IEEE fallback flow with optional API key support
- Streamlit-based dashboard with dark professional UI
- CSV export for comparison results

## Project Structure

```text
amity-research-intelligence/
├── app.py
├── requirements.txt
├── packages.txt
└── README.md
```

## Installation

Clone the repository and install the dependencies:

```bash
pip install -r requirements.txt
```

Run the app locally:

```bash
streamlit run app.py
```

## Deployment on Streamlit Community Cloud

Streamlit Community Cloud deploys apps directly from GitHub by selecting the repository, branch, and main app file. After deployment, future GitHub pushes update the published app automatically. [web:9][web:12]

### Steps

1. Create a GitHub repository.
2. Upload these files:
   - `app.py`
   - `requirements.txt`
   - `packages.txt`
   - `README.md`
3. Go to [Streamlit Community Cloud](https://streamlit.io/cloud).
4. Sign in with GitHub.
5. Click **New app**.
6. Select your repository, branch, and main file (`app.py`).
7. Click **Deploy**.

## Dependencies

This project uses Python libraries declared in `requirements.txt`. Streamlit Community Cloud expects Python dependencies in `requirements.txt`, while extra system packages should go in `packages.txt`. [web:9]

### requirements.txt

```txt
streamlit
pandas
requests
beautifulsoup4
plotly
numpy
scholarly
playwright
selenium
webdriver-manager
lxml
```

### packages.txt

```txt
chromium
chromium-driver
```

## Important Notes

- Do not install packages dynamically inside `app.py`.
- Keep all Python dependencies in `requirements.txt`.
- Keep any required Linux packages in `packages.txt`.
- If browser-based scraping is blocked by a platform, some live metrics may not load consistently.
- IEEE Xplore may require manual entry or an API key in some cases.

## Usage

- Open the app.
- Browse the faculty directory.
- Search a faculty member by name.
- Click the fetch button to retrieve live profile data.
- View charts and comparison analytics.
- Export comparison data as CSV when needed.

## Tech Stack

- Streamlit
- Pandas
- Plotly
- Requests
- BeautifulSoup
- Playwright
- Selenium
- NumPy

## License

This project can be released under the MIT License if you want open-source sharing.

## Author

Mayank Gupta
BTech CSE, Amity University, Greater Noida
