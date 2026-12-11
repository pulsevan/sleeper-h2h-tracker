# Sleeper H2H Tracker

An interactive Streamlit dashboard that pulls data from the public [Sleeper API](https://docs.sleeper.com/) (no API keys required) across two tabs:

- **🏈 Head-to-Head Madness** – A 2-column grid of locked-width manager head-to-head record cards and same-record tiebreaker standings (ranked by H2H win % among tied teams, then by Total Points For).
- **📊 Points & Weekly Scoring** – Aligned weekly Points For (PF) and Points Against (PA) grids, Point Differential (`PF - PA`), PFR & Average (with League Average PPG), and a PFR Leaderboard.

## Features

- **Week Controls & Live-Week Handling:** Use **View Data Through Week** in the sidebar to inspect historical point-in-time standings. Sleeper's `/v1/state/nfl` endpoint automatically detects active NFL weeks (Thursday through Tuesday 6 AM ET), displaying live scores as `Week X (Live)` in Tab 2 while excluding unfinished matchups from H2H records and season totals by default (toggle **Count in-progress week in H2H records** to include them).
- **Light & Dark Mode:** Tables, cards, banners, and pastel status cells automatically adapt to Streamlit's **⋮ → Settings → Theme** switcher as well as OS color-scheme preferences.
- **Caching & Configuration:** Sleeper API responses are cached for 1 hour (`@st.cache_data(ttl=3600)`), with a **Refresh data** button in the sidebar. You can switch leagues in the sidebar or customize `DEFAULT_LEAGUE_ID` and `NAME_MAPPING` at the top of `app.py`.

## Run Locally

Requires **Python 3.11+**:

```bash
pip install -r requirements.txt
streamlit run app.py
```

## GitHub Codespaces / Dev Container

This repository includes `.devcontainer/devcontainer.json` (Python 3.11), which automatically installs `requirements.txt`, launches Streamlit, and forwards port `8501`.

## Deploy to Streamlit Community Cloud

1. Go to [share.streamlit.io](https://share.streamlit.io) and sign in with GitHub.
2. Click **Create app** → **Deploy a public app from GitHub**.
3. Pick this repository, branch `main`, and main file path `app.py`.
4. Click **Deploy**. Dependencies are installed automatically from `requirements.txt`, and subsequent pushes to `main` redeploy automatically.
