# Supply Chain Optimization Dashboard

An interactive dashboard for supply chain analytics featuring demand forecasting with confidence intervals, route optimization visualization, carrier performance tracking, and cost modeling. Built from real-world experience optimizing delivery networks at Wayfair.

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Analytics](https://img.shields.io/badge/Analytics-Supply%20Chain-6366f1)
![License](https://img.shields.io/badge/License-MIT-green)

## Demo

**[Live Interactive Demo →](https://vgaikwad2910.github.io/portfolio-website/projects/supply-chain-dashboard/)**

## Background

During my time at Wayfair, I:
- Reactivated supply chains post-Brexit to unlock **$105M in revenue**
- Built optimization tools that improved delivery reliability by **30%**
- Reduced average time-to-deliver by **1.8 days**
- Created capacity models saving **~300 hours** in planning

This dashboard recreates the kind of analytics tooling I built, using realistic (but non-proprietary) data.

## Dashboard Sections

### 1. KPI Summary
Five cards with sparkline trends: total orders, on-time delivery rate, average delivery time, cost per order, and revenue impact. Each shows period-over-period change.

### 2. Demand Forecasting
Canvas-rendered time series with:
- 12 months of historical data across product categories
- 3-month forecast with 80% confidence intervals
- Toggle individual categories on/off
- Aggregate trend line

### 3. Route Optimization Map
SVG-based US map showing:
- 10 warehouse/fulfillment center locations
- Customer cluster destinations
- Animated route visualization
- **Before/After toggle** showing optimized vs. original routes
- Distance and cost reduction metrics

### 4. Delivery Performance
16-week stacked bar chart showing on-time vs. late deliveries with an overlaid trend line demonstrating improvement over time.

### 5. Carrier Performance Table
Sortable table with 9 carriers showing:
- On-time percentage
- Average transit days
- Cost per order
- Volume
- Color-coded reliability scores

### 6. Cost Optimization Model
Interactive slider: "What if we shift X% of volume to top carriers?"
- Real-time cost savings and reliability projections
- Before/after comparison

## Project Structure

```
├── index.html          # Self-contained dashboard (inline CSS + JS)
├── README.md
└── screenshots/
    └── ...
```

## Run Locally

```bash
git clone https://github.com/vgaikwad2910/supply-chain-dashboard.git
cd supply-chain-dashboard
open index.html
```

## What I Learned

1. Supply chain optimization is fundamentally a data science problem — constraints, objectives, and trade-offs
2. The biggest wins often come from simple models applied consistently, not complex algorithms applied once
3. Stakeholder-facing dashboards need to tell a story, not just display numbers

## License

MIT
