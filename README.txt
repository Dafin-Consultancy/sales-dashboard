Sales Performance Dashboard Website

Files:
- index.html: website entry point
- css/styles.css: dashboard styling
- js/app.js: dashboard logic, Excel upload parser, charts, filters, save/export

How to run:
1. Open the folder in VS Code.
2. Use Live Server, or run: python -m http.server 8000
3. Open http://localhost:8000

Features retained:
- Excel upload from Sales Vs Target, Coverage & Productivity, Stock Balances sheets
- Principal filter/navigation
- Overview, YTD, Coverage, Profitability, Stock, H1 pages
- Chart.js charts
- KPI cards and insights
- Browser restore using localStorage
- Save button exports a standalone HTML snapshot when served from a local/web server

Note:
Opening index.html directly with file:// may still allow upload, but full HTML export can be blocked by browser security. Use Live Server or python -m http.server for full functionality.
