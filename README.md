![Power BI Analytics Portfolio](https://github.com/Get-AZ/Power-BI-Analytics-Portfolio/blob/main/PowerBI.png?raw=true)

# Power BI Analytics Portfolio

Power BI projects by **Getamesay Zegeye**, demonstrating interactive dashboard development, data modeling, business measures, filtering, bookmarks, and analytical reporting.

## System Architecture

```mermaid
flowchart TD
  N1["Mobile product specifications and prices"]
  N2["Compare brands, launch years, hardware, and prices"]
  N3["Explore the mobile market report"]
  N4["Sales transactions and reporting dimensions"]
  N5["Model sales and calculate revenue, profit, and quantity measures"]
  N6["Explore the sales report by time, state, and product"]
  N7["Purchase orders and supplier information"]
  N8["Calculate purchase totals, order status, and quantities"]
  N9["Explore the procurement report by supplier, package, and date"]
  N1 --> N2
  N2 --> N3
  N4 --> N5
  N5 --> N6
  N7 --> N8
  N8 --> N9
```

Each Power BI workbook serves a separate analysis. The mobile report compares product characteristics and prices across currencies. The sales report presents revenue and profit measures, while the procurement report tracks orders, quantities, and supplier activity.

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
