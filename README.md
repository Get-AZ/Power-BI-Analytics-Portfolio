![Power BI Analytics Portfolio](https://github.com/Get-AZ/Power-BI-Analytics-Portfolio/blob/main/PowerBI.png?raw=true)

# Power BI Analytics Portfolio

Power BI projects by **Getamesay Zegeye**, demonstrating interactive dashboard development, data modeling, business measures, filtering, bookmarks, and analytical reporting.

## System Architecture

```mermaid
flowchart TD
  N1["Mobile usage data"]
  N2["Mobile data analysis"]
  N3["Power BI report views"]
  N4["Sales transactions and dimensions"]
  N5["Sales semantic model"]
  N6["Revenue and profit measures"]
  N7["Purchase orders and supplier dimensions"]
  N8["Procurement semantic model"]
  N9["Spend and order measures"]
  N1 --> N2
  N2 --> N3
  N4 --> N5
  N5 --> N6
  N6 --> N3
  N7 --> N8
  N8 --> N9
  N9 --> N3
```

The three report packages support separate analyses and share Power BI as the presentation layer.

## Projects

### 1. Mobile Data Analysis

An eleven-page mobile-market analysis covering product specifications, manufacturers, launch years, RAM, cameras, screen size, battery capacity, weight, and comparative prices across several currencies.

- Report: [`projects/mobile-data-analysis/mobile-data-analysis.pbix`](projects/mobile-data-analysis/mobile-data-analysis.pbix)
- Documentation: [`projects/mobile-data-analysis/README.md`](projects/mobile-data-analysis/README.md)

### 2. Revenue and Profit Analysis

A two-page analytical report using revenue, profit, time filters, state, product, and quantity measures.

- Report: [`projects/revenue-profit-analysis/revenue-profit-analysis.pbix`](projects/revenue-profit-analysis/revenue-profit-analysis.pbix)
- Documentation: [`projects/revenue-profit-analysis/README.md`](projects/revenue-profit-analysis/README.md)

### 3. Purchase Order Analysis

A two-page procurement report covering total purchases, final and non-final purchase orders, quantities, suppliers, buying and selling packages, dates, and refresh information.

- Report: [`purchase-order-analysis.pbix` release asset](https://github.com/Get-AZ/Power-BI-Analytics-Portfolio/releases/download/v1.0.0/purchase-order-analysis.pbix)
- Documentation: [`projects/purchase-order-analysis/README.md`](projects/purchase-order-analysis/README.md)

## Opening the reports

1. Install Microsoft Power BI Desktop.
2. Download the required `.pbix` file from its project directory.
3. Open the file in Power BI Desktop.

GitHub does not render `.pbix` reports in the browser. The larger Purchase Order report is distributed as a versioned GitHub Release asset because it exceeds GitHub's 25 MB browser-upload limit. Screenshots can be added to each project's `screenshots` directory without changing the original report files.

## Integrity and privacy

- Original report binaries were preserved; only publication filenames were standardized.
- No passwords, access tokens, or secret values were identified in the publication audit.
- Embedded Power BI/Fabric report and dataset identifiers may remain as normal report metadata; they do not provide account access.
- SHA-256 fingerprints are recorded in [`SHA256SUMS.txt`](SHA256SUMS.txt).

## Author

**Getamesay Zegeye**  
[GitHub profile](https://github.com/Get-AZ) · [Professional portfolio](https://getamesay-ml-cloud-ai.astute-cove-1824.chatgpt.site)
