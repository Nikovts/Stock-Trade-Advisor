# Stock Trade Advisor

Stock Trade Advisor is a notebook-based assistant that combines recent market data and web search results to produce a stock or cryptocurrency market signal. A human approval step lets you decide whether to generate a more detailed trade plan.

> **Disclaimer:** This project is for educational purposes only. Its output is generated from third-party data and an AI model; it is not financial advice or a recommendation to buy or sell any asset. Verify all information independently.

## How it works

The notebook builds a LangGraph workflow that:

1. Retrieves up to 90 days of closing-price history for a ticker with `yfinance`.
2. Searches for recent ticker-related news with Tavily.
3. Uses OpenAI `gpt-4o-mini` to generate a Buy/Sell/Hold signal with an explanation.
4. Pauses for your approval. If approved, it calculates indicators and asks the model for a trade plan with entry, stop-loss, and take-profit levels. Otherwise, it finishes without generating the plan.

The optional plan calculates 10- and 30-period simple moving averages and RSI(14). ATR is estimated from closing-price changes because the workflow only stores closing prices.

## Getting started

The notebook uses Google Colab's Secrets feature for API keys.

1. Open [`Stock_Trade_Advisor.ipynb`](Stock_Trade_Advisor.ipynb) in Google Colab.
2. In Colab, add `OPENAI_API_KEY` and `TAVILY_API_KEY` under **Secrets**, and allow the notebook to access them.
3. Run the notebook cells from the top. The first cell installs the required packages:

   ```bash
   pip install -U langgraph langchain langchain_openai tavily-python yfinance langchain-tavily langchain_community
   ```

4. Run the workflow cell and provide a ticker when calling `execute_workflow`, for example:

   ```python
   execute_workflow("AAPL", thread_id="trade_1")
   ```

5. When prompted, enter `approved` to generate a detailed strategy, or another response (such as `rejected`) to stop after the signal.

Use a unique `thread_id` for each separate analysis. The notebook's `MemorySaver` checkpoint is in memory and does not persist between notebook sessions.

## Requirements

- A Google Colab notebook environment (the notebook reads API keys using `google.colab.userdata`)
- An OpenAI API key with access to `gpt-4o-mini`
- A Tavily API key
- Internet access for package installation, market data, and news search

The notebook includes example calls for AAPL, TSLA, GOOG, PFE, and BTC-USD. Replace these with a ticker supported by Yahoo Finance.
