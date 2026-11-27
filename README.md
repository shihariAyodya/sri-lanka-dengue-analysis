# Sri Lanka Dengue Dashboard 2026

An interactive Power BI dashboard that tracks dengue cases across Sri Lanka's districts in 2026 and compares them with 2025, to help decision-makers see **where** and **when** to focus prevention efforts.

**Built for:** Director, National Dengue Control Unit (scenario)
**Data:** National Dengue Control Unit (NDCU) weekly updates, 2025–2026 · Department of Census and Statistics (DCS) mid-year population 2025
**Tools:** Power BI, DAX

![Overview](overview.png)

---

## Key findings (January – October 2026)

- **Cases more than tripled:** 59,874 cases in 2026 compared with about 17,600 in the same period of 2025, a **+239% increase**.
- **A sharp mid-year outbreak:** cases peaked in **June–July 2026**. July alone recorded **28,938 cases**, almost half of the year's total, compared with about 4,400 in July 2025.
- **The Western Province is the hotspot:** **Colombo (13,854)** and **Gampaha (13,037)** account for **almost 45%** of all cases in the country.
- **Highest risk per person:** Colombo (**584 per 100k**), Gampaha (**536**) and Matara (**483**) are well above the national rate of **275 per 100k** (Colombo is more than double).
- **Fastest growing:** Puttalam (**+481%**), Kalutara (**+481%**) and Matara (**+473%**) grew the most compared with 2025.
- **Five priority districts** (Colombo, Gampaha, Matara, Kalutara and Kandy) account for **over two-thirds** of all 2026 cases.

## Recommendations

1. **Prioritize the Western Province.** Colombo and Gampaha carry the largest share of cases and the highest rates, so they should receive the most vector-control resources.
2. **Start prevention before the monsoon peak.** Cases rise sharply from around week 20, so clean-up and awareness campaigns should begin in **April–May**, before the June–July surge.
3. **Watch fast-growing districts.** Puttalam, Kalutara and Matara have smaller totals but the fastest growth, which makes them early-warning areas.

## Dashboard pages

| Page | What it shows |
|---|---|
| **Overview** | KPI cards (cases 2026 vs 2025, YoY change, cases per 100k), weekly cases by year, monthly comparison with a month filter, cases per 100k by district, and the top 5 priority districts |
| **District detail** | Drill-through page for any district: its cases, YoY change, share of national cases, a gauge comparing its rate with the national rate, and a monthly heatmap of all districts |
| **Compare districts** | Select two or more districts to compare weekly trends, rates per 100k, share of national cases and YoY change side by side |

![District detail](district_details.png)

![Compare districts](compare_districts.png)

## How the numbers are calculated

- **Cases per 100k** = district cases ÷ district mid-year population (2025) × 100,000, so that districts of different sizes can be compared fairly.
- **YoY Change %** = (cases 2026 − cases 2025) ÷ cases 2025, for the same weeks of each year.
- **Share of National %** = district cases ÷ total cases in Sri Lanka.

## How to open

1. Download `dengue-analysis.pbix`.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Use the month filter, click a district to drill through, or open the **Compare districts** page.

---

**Author:** Shihari Ayodya · [Portfolio](https://shihari.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/shihari-ayodya-33406a34b/)
