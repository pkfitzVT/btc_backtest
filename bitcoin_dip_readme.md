# Bitcoin Dip Frequency Analyzer

**Purpose:** Count how many 5%, 10%, 15%, 20%, and 30% drawdowns occurred in Bitcoin over the past 5 years.

## Steps to Run
1. Create a virtual environment and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open and run `Bitcoin_Dip_Frequency_Analyzer.ipynb` in Jupyter or PyCharm.
3. The notebook downloads BTC-USD daily prices via Yahoo Finance and computes:
   - Drawdowns from local highs
   - Number of unique dips per magnitude
   - Optional visualization

*Built on 2025-10-19.*
