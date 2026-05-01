# Agent Orchestrator Usage Guide

## Overview

The `AgentCall.py` is a master orchestrator that calls all analysis agents with a **configurable input CSV file**. It now supports:

✅ **Exited Trades** (intialData.csv)  
✅ **Held Trades** (holdData.csv)  
✅ **Future Data Sources** (any input file)

---

## How It Works

### Flow Chart
```
AgentCall.py (Main Orchestrator)
    ↓
    ├─→ TechnicalDataFetchAgent → intialData_technical_raw.csv
    │   ↓
    ├─→ TechnicalAnalysisAgent → intialData_technical_analysis.csv
    │
    ├─→ FundamentalDataAgent → intialData_fundamental_raw.csv
    │   ↓
    ├─→ FundamentalAnalysisAgent → intialData_fundamental_analysis.csv
    │
    └─→ RiskAnalysisAgent → intialData_risk_analysis.csv
```

---

## Usage

### 1. Run with Default (Exited Trades)
```bash
python AgentCall.py
```
Or explicitly:
```bash
python AgentCall.py --input csvData/intialData.csv --type exited
```

### 2. Run with Held Trades
```bash
python AgentCall.py --input csvData/holdData.csv --type hold
```

### 3. Run with Custom File
```bash
python AgentCall.py --input csvData/myCustomData.csv --type exited
```

---

## Output Files

### For intialData.csv (Exited Trades):
- `csvData/intialData_technical_raw.csv` - Simulated technical indicators
- `csvData/intialData_technical_analysis.csv` - Trend classification
- `csvData/intialData_fundamental_raw.csv` - Fetched fundamentals from yfinance
- `csvData/intialData_fundamental_analysis.csv` - Fundamental score & trend
- `csvData/intialData_risk_analysis.csv` - Risk metrics & scores

### For holdData.csv (Held Trades):
- `csvData/holdData_technical_raw.csv` 
- `csvData/holdData_technical_analysis.csv`
- `csvData/holdData_fundamental_raw.csv`
- `csvData/holdData_fundamental_analysis.csv`
- `csvData/holdData_risk_analysis.csv`

---

## Each Agent Now Accepts:

```python
Agent(input_file="csvData/intialData.csv", data_type="exited")
```

### Agents Modified:
1. ✅ **TechnicalDataFetchAgent** - Accepts input_file parameter
2. ✅ **TechnicalAnalysisAgent** - Accepts input_file parameter
3. ✅ **FundamentalDataAgent** - Accepts input_file parameter
4. ✅ **FundamentalAnalysisAgent** - Accepts input_file parameter
5. ✅ **RiskAnalysisAgent** - Accepts input_file and data_type parameters

---

## Example: Run All Agents on Held Data

```bash
python AgentCall.py --input csvData/holdData.csv --type hold
```

Output:
```
============================================================
🚀 AGENT ORCHESTRATOR INITIALIZED
============================================================
📁 Input File: c:\Users\archi\OneDrive\Desktop\MarketMind\csvData\holdData.csv
📊 Data Type: hold
⏰ Timestamp: 2026-03-29 12:45:30
============================================================

✅ holdData.csv found (Hold Trades)

🔹 Running TechnicalDataFetchAgent...
✅ Technical raw data saved to: csvData/holdData_technical_raw.csv

🔹 Running TechnicalAnalysisAgent...
✅ Technical analysis saved to: holdData_technical_analysis.csv

🔹 Running FundamentalDataAgent...
📊 Fetching annual fundamentals for TCS.NS
...

🔹 Running FundamentalAnalysisAgent...
✅ Fundamental analysis saved to: holdData_fundamental_analysis.csv

🔹 Running RiskAnalysisAgent...
✅ Trade-based risk analysis completed
📄 Saved to: csvData/holdData_risk_analysis.csv

============================================================
📊 EXECUTION SUMMARY
============================================================
  • Technical Data Fetch: ✅
  • Technical Analysis: ✅
  • Fundamental Data Fetch: ✅
  • Fundamental Analysis: ✅
  • Risk Analysis: ✅
============================================================
```

---

## Key Features

### Dynamic Output Naming
- Based on input filename and data type
- No more hardcoded filenames
- Easy to distinguish between exited vs held trades

### Parameter Passing
- Input file is passed through entire pipeline
- Each agent uses the same input source
- Future agents can use holdData.csv or any other source

### Flexible Architecture
- Add new agents easily
- Each agent is independent
- Can run agents standalone: `python TechnicalDataFetchAgent.py`

---

## Testing the Setup

```bash
# Test with exited trades
python AgentCall.py --input csvData/intialData.csv --type exited

# Test with held trades  
python AgentCall.py --input csvData/holdData.csv --type hold
```
