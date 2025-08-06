# Crypto Whale Activity and Price Correlation Analysis

## Project Overview

This project analyzes the correlation between large cryptocurrency transactions ("whale activity") and the price movement of Ethereum (ETH). It fetches historical price data from the CoinGecko API and whale transaction data from the Dune Analytics API. The processed data is then visualized in multiple plots to identify potential relationships, including leading indicators.

## Features

-   **Data Fetching:** Retrieves historical ETH price and a list of whale transactions.
-   **Data Caching:** Caches API responses to local CSV files. The script fetches fresh data only when necessary, saving time and API calls.
-   **Data Wrangling:** Cleans and analyzes the fetched data using the `pandas` library, handling timestamps, and preparing the data for analysis.
-   **Advanced Visualization:** Generates three different plots to visualize the data: a dual-axis time series plot, a correlation scatter plot, and a lagged correlation bar chart to explore predictive relationships.

***

## Prerequisites

To run this project, you will need:

-   [Python 3.8+](https://www.python.org/downloads/) installed.
-   A command-line interface (e.g., PowerShell, Git Bash, or Terminal).

***

## Installation

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    cd <your-project-directory>
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    # On Windows
    python -m venv venv
    .\venv\Scripts\activate

    # On macOS/Linux
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install the required packages:**
    Create a `requirements.txt` file with the following content:
    ```
    requests
    pandas
    matplotlib
    python-dotenv
    dune-client
    ```
    Then, install them using `pip`:
    ```bash
    pip install -r requirements.txt
    ```

***

## API Key Setup

This project requires API keys for CoinGecko and Dune Analytics.

1.  **CoinGecko API Key:**
    -   Sign up for a [CoinGecko API account](https://www.coingecko.com/en/api).
    -   Get your API key and copy it.

2.  **Dune Analytics API Key:**
    -   Sign up for a [Dune Analytics account](https://dune.com/).
    -   Go to **Settings** > **API**.
    -   Generate and copy your API key.

3.  **Create a `.env` file:**
    In your project's root directory, create a file named `.env` and add your API keys to it:
    ```ini
    GECKO_API="<your_coingecko_api_key>"
    DUNE_API_KEY="<your_dune_analytics_api_key>"
    ```

***

## Dune Query Setup

The project uses a hardcoded Dune query. You need to create this query in your Dune account and use its ID in the script.

1.  **Create a new query on Dune:**
    Copy and paste the following SQL query into a new query editor on the Dune website. This version uses `DISTINCT` to ensure each transaction is counted only once.
    ```sql
    SELECT DISTINCT
      tx_hash,
      block_time AS time,
      amount_usd AS usd_value
    FROM tokens_ethereum.transfers
    WHERE
      block_time >= NOW() - INTERVAL '30' day
      AND contract_address = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2 -- WETH Contract Address (from)
      AND to != 0x0000000000000000000000000000000000000000 -- Excludes null addresses
      AND amount_usd >= 100000
    ORDER BY block_time DESC
    ```

2.  **Get the Query ID:**
    Save the query. The Query ID is the number in the URL (e.g., `https://dune.com/queries/123456`).

3.  **Update `main.py`:**
    Open `main.py` and replace `5588521` with your new Query ID:
    ```python
    DUNE_QUERY_ID = 5588521 # <--- Replace with your Query ID!
    ```

***

## Data Caching Strategy

To ensure efficient performance and to avoid hitting API rate limits, the script uses a caching mechanism for both the CoinGecko and Dune data.

**CoinGecko Price Data:**
- The script checks if an `ethereum_price_data.csv` file exists in the `data/` directory.
- If the file exists and the data is from today, it loads the data from the CSV.
- Otherwise, it fetches new data from the CoinGecko API and saves it to the CSV file.

**Dune Whale Data:**
- The script uses a similar strategy for the Dune data.
- It checks if a `dune_whale_data.csv` file exists.
- If the file exists, it loads the data and checks the latest date.
- If the latest date in the cached data is today's date, it uses the cached data and avoids a new API call.
- If the file does not exist, or if the latest data is not from today, it runs the full Dune API query to fetch fresh data.

This approach ensures that your data is always up-to-date at the start of each day, while minimizing unnecessary API requests.

***

## Usage

After completing the setup, simply run the script from your terminal:

```bash
python main.py