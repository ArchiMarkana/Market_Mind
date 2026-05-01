# 🚀 MarketMind Dashboard - Quick Start

## Setup Instructions

### 1. Install Flask & Dependencies
```bash
pip install Flask pandas
```

### 2. Run the Server
```bash
python app.py
```

### 3. Open in Browser
```
http://localhost:5000
```

## Login Credentials (Demo)
- **Username:** `demo`
- **Password:** `demo123`

## Features
✅ Simple Login/Signup (no cookies needed)  
✅ Data loaded from CSV files automatically  
✅ Real-time charts and reports  
✅ Dashboard with key metrics  
✅ SessionStorage for user session management  

## Files Overview

### Backend
- `app.py` - Flask server that serves HTML and provides API endpoints

### Frontend (UI folder)
- `index.html` - Dashboard with charts and reports
- `login.html` - Login/Signup page
- `styles.css` - Styling
- Other pages - Position analysis pages

### Data (csvData folder)
- `intialData.csv` - Main trade data
- `technical_raw_data.csv` - Technical analysis data
- `fundamental_master.csv` - Fundamental metrics
- Other CSV files - Specific analyses

## API Endpoints

### GET /api/dashboard-data
Returns all dashboard data including trade data, technical data, and fundamental data.

**Response:**
```json
{
  "success": true,
  "trade_data": [...],
  "technical_data": [...],
  "fundamental_data": [...]
}
```

### GET /api/hold-data
Returns hold positions data.

### GET /api/exited-data
Returns exited trades data.

## How It Works

1. **User logs in** with demo/demo123
2. **Session is stored** in sessionStorage (not cookies)
3. **Dashboard loads** via `/api/dashboard-data` endpoint
4. **CSV files are read** by Flask backend
5. **Charts render** using Chart.js library
6. **Data displays** in tables and statistics

## Troubleshooting

### Port Already in Use
```bash
# Change port in app.py
app.run(debug=True, port=5001)  # Use different port
```

### CSV Files Not Found
The app will still work with sample data. Make sure CSV files are in the `csvData/` folder.

### Module Not Found
```bash
pip install -r requirements.txt
```

## File Structure
```
MarketMind/
├── app.py                    # Flask backend
├── requirements.txt          # Python dependencies
├── UI/
│   ├── index.html           # Main dashboard
│   ├── login.html           # Login page
│   ├── styles.css           # Global styles
│   └── [other pages]        # Analysis pages
├── csvData/
│   ├── intialData.csv
│   ├── technical_raw_data.csv
│   ├── fundamental_master.csv
│   └── [other CSV files]
└── [Python agents]          # Data generation scripts
```
