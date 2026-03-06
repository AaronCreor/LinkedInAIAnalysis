# LinkedIn Feed AI Analysis

Python utility for collecting posts from your LinkedIn feed, estimating likely AI-assisted writing patterns, and generating shareable charts.

## Features

- Logs into LinkedIn once and saves a reusable local session.
- Scrapes up to a configurable number of feed posts.
- Scores each post with an intentionally aggressive heuristic AI-likelihood score.
- Exports raw analysis to JSON.
- Generates interactive HTML charts and a LinkedIn-friendly summary PNG.

## Requirements

- Python 3.11+
- A LinkedIn account
- Chromium installed through Playwright

## Setup

```powershell
python -m pip install -r requirements.txt
python -m playwright install chromium
```

## Usage

### 1. Save a local LinkedIn session

```powershell
python linkedin_ai_analysis.py login
```

This opens a Playwright-managed Chromium window on LinkedIn. Log in, wait for the feed to load, and the script will save your local session to `.auth/linkedin_state.json`.

### 2. Run analysis

```powershell
python linkedin_ai_analysis.py run --count 100
```

Optional flags:

- `--count 50` to analyze fewer posts
- `--headless` to run without showing the browser

## Output

Generated files are written to `output/`:

- `linkedin_ai_analysis_*.json`
- `charts/ai_score_distribution.html`
- `charts/ai_band_counts.html`
- `charts/ai_score_vs_engagement.html`
- `charts/suggested_flag_share.html`
- `charts/linkedin_share_summary.html`
- `charts/linkedin_share_summary.png`

## Notes

- The scoring is heuristic, not a ground-truth classifier.
- The current scoring is intentionally aggressive, so medium/high buckets will include more borderline posts.
- LinkedIn changes its DOM frequently, so selectors and scroll handling may require maintenance.
- Do not commit `.auth/` or `output/`; they are ignored by `.gitignore`.
