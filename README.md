# Networks_CS
## Installation

1.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv .venv
    # Windows
    .venv\Scripts\activate
    # Linux/Mac
    source .venv/bin/activate
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## Usage

The main analysis and data processing are located in the `jupyter/` directory.

1.  **Data Download**: Run `jupyter/download data bluesky.ipynb`

2.  **Analysis**: Run `jupyter/resume_of_datset.ipynb`



## FAQ

### Why some keywords exceed 1000 posts?

Some keywords exceed 1000 posts because the limit applies to the download phase per keyword. In the analysis notebook, we count how many times each keyword appears across the entire collected dataset.

Example:

You download 1000 posts for "climate".
You download 1000 posts for "energy".
If 500 of the "energy" posts also contain the word "climate", the total count for "climate" becomes 1000 (original) + 500 (from "energy" posts) = 1500.
This is expected behavior.

## Data

Raw Bluesky posts are **not included** in this repository: they are third-party content
(user handles and post text). To reproduce the datasets:

1. Create a Bluesky *App Password*: <https://bsky.app/settings/app-passwords>.
2. Copy `.env.example` to `.env` and fill in `BLUESKY_HANDLE` and `BLUESKY_PASSWORD`.
3. Optionally, adjust the keyword groups in `keyword_groups.json`.
4. Run `jupyter/download data bluesky.ipynb`. It uses the AT Protocol post search API
   (via the [`atproto`](https://atproto.blue) library) and writes `jupyter/downloaded_data/<Group>_bluesky_posts.csv`
   (Global, Spain, Portugal, Germany, Italy) for the date range configured in the notebook.

The repository does include the aggregated results (`jupyter/analysis_results/`), the LLM-generated synthetic
corpus (`jupyter/downloaded_data/LLM_posts.csv`, `jupyter/synthetic_data/`) and the notebook plots.
