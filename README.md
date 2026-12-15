# 🚖 Uber Trip Analysis & Operations Dashboard (Power BI)

An interactive **Microsoft Power BI** business intelligence solution designed to analyze Uber ride-hailing operations, booking trends, vehicle category performance, revenue metrics, and cancellation insights.
<img width="599" height="334" alt="9" src="https://github.com/user-attachments/assets/5608c264-3d0e-4a78-a17e-965ea01ed701" />

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)  
- [Repository Structure](#-repository-structure)  
- [Dataset & Vehicle Categories](#-dataset--vehicle-categories)  
- [Key Features & Insights](#-key-features--insights)  
- [Prerequisites & Setup](#-prerequisites--setup)  
- [Troubleshooting Data Connections](#-troubleshooting-data-connections)

---

## 📖 Project Overview

This project transforms raw ride-hailing transactional data (`Uder Dataset.xlsx`) into an executive-ready, interactive dashboard (`UberDashboardZTHC.pbix`). Using custom UI assets, dynamic slicers, and vehicle-specific visuals, stakeholders can monitor operational KPIs and uncover actionable insights across different ride tiers.

---

## 📂 Repository Structure

```
UberDashboardZTHC-main/
├── Image/                                  # Vehicle category icons & graphics
│   ├── HCV-v1.png                          # High Capacity Vehicle / XL icon
│   ├── Hatchback.png                       # Uber Go / Hatchback icon
│   ├── Tuk-Tuk-Green-v1.png                # Uber Auto / Tuk-Tuk icon
│   ├── Uber-Moto-India1.png                # Uber Moto / Bike icon
│   ├── UberX-v1.png                        # UberX / Sedan icon
│   └── package-Uber-Comfort-new-2022.png   # Uber Comfort / Package icon
├── Logo/                                   # Dashboard UI, navigation & branding assets
│   ├── Box Image.png                       # KPI card background/container asset
│   ├── Uber_Front_Logo.png                 # Main cover/header branding
│   ├── Uber_Logo-removebg-preview.png      # Transparent Uber logo
│   ├── Wallpaper.png                       # Dashboard background theme
│   ├── cancel.png                          # Cancellation metric/action icon
│   ├── close.png                           # Navigation panel close button
│   └── navigation-bar.png                  # Interactive navigation menu icon
├── UberDashboardZTHC.pbix                  # Main Power BI report file (~5.66 MB)
└── Uder Dataset.xlsx                       # Source Excel dataset (~12.65 MB)
```

---

## 🚗 Dataset & Vehicle Categories

The source dataset (`Uder Dataset.xlsx`) contains comprehensive ride records categorized across multiple fleet tiers represented in the `Image/` directory:

* **UberX (`UberX-v1.png`):** Standard sedan rides.  
* **Hatchback (`Hatchback.png`):** Economy/compact rides.  
* **Uber Comfort / Package (`package-Uber-Comfort-new-2022.png`):** Premium comfort rides and package deliveries.  
* **Uber Moto (`Uber-Moto-India1.png`):** Two-wheeler motorcycle rides.  
* **Tuk-Tuk / Auto (`Tuk-Tuk-Green-v1.png`):** Three-wheeler auto-rickshaw rides.  
* **HCV (`HCV-v1.png`):** High-capacity vehicles for group travel.

---

## ✨ Key Features & Insights

* **Custom App-Like Navigation:** Built with interactive bookmarks and UI icons (`navigation-bar.png`, `close.png`) for seamless page switching.  
* **Booking & Revenue KPIs:** Track total bookings, gross booking value, completed trips, and average fare per ride.  
* **Vehicle Tier Breakdown:** Compare demand, revenue contribution, and distance traveled across all 6 vehicle categories.  
* **Cancellation Analysis:** Identify booking drop-offs, driver vs. customer cancellation rates, and incomplete trip trends.
<img width="562" height="328" alt="10" src="https://github.com/user-attachments/assets/72e9ef8f-ee1b-449f-9342-9fb31c13b186" />

---

## 🚀 Prerequisites & Setup

### Prerequisites

* **Microsoft Power BI Desktop** (Latest version recommended — [Download here](https://powerbi.microsoft.com/desktop/)).  
* **Microsoft Excel** (Optional, for inspecting the raw dataset).

### Installation & Usage

1. **Extract the Archive:** Unzip `UberDashboardZTHC-main.zip` to a local folder on your machine.  
2. **Launch Power BI:** Double-click `UberDashboardZTHC.pbix` to open the report in Power BI Desktop.  
3. **Explore:** Use the interactive navigation bar and filters on the canvas to slice data by vehicle type, time period, and booking status.

---

## 🔧 Troubleshooting Data Connections

If you refresh the data in Power BI and encounter a file path error pointing to the original author's local directory:

1. In Power BI Desktop, go to the **Home** tab on the ribbon and click **Transform data** \> **Data source settings**.  
2. Select the `Uder Dataset.xlsx` source and click **Change Source...**.  
3. Browse to the location where you extracted `Uder Dataset.xlsx` on your computer and click **OK**.  
4. Click **Close** and then **Refresh** on the Home ribbon to load the data cleanly.
