# European Pharmacy Sales and Profitability Analysis

## Turning European Pharmacy Sales Data into Profitable Decisions

This project uses Power BI to examine sales and profitability across European pharmacy markets during 2024 and 2025. It explores financial performance, pharmacy types, geographic markets, product categories and brands, promotional activity, and store-size bands.

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Project Overview](#project-overview)
- [Data Source](#data-source)
- [Problem Statement](#problem-statement)
- [Tools and Methodology](#tools-and-methodology)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Key Insights](#key-insights)
- [Dashboard Structure](#dashboard-structure)
- [Recommendations](#recommendations)
- [Limitations](#limitations)
- [Conclusion](#conclusion)

---

## Executive Summary

This project analyzes two years of European pharmacy sales data covering 2024 and 2025. The analysis was developed in Power BI to understand where revenue is generated, how much margin is retained, which products and markets contribute most to performance, and how pharmacy characteristics and promotions relate to commercial outcomes.

The report records **€8.63 million in total revenue**, **€6.21 million in total cost**, and **€2.42 million in total margin**, representing an overall **margin rate of 28.04%**. Total units sold reached **62,139**.

The analysis highlights differences in performance across pharmacy types, regions, cities, product categories, brands, and store-size bands. Urban pharmacies contribute the largest revenue by pharmacy type. Prescription products lead category revenue and margin. At the regional level, Lombardia leads the listed regions by revenue and margin, while Milan leads the listed cities by revenue. The product analysis also shows why revenue should not be considered in isolation: products and store-size groups with similar or lower revenue can have different margin contributions.

The central business message is that sales growth alone does not provide a complete picture of performance. Management needs to assess revenue alongside cost and margin when making decisions about markets, pharmacy segments, products, and promotions.

**Explore the analysis:** [Project Overview](#project-overview) · [Key Insights](#key-insights) · [Recommendations](#recommendations) · [Dashboard Structure](#dashboard-structure)

## Project Overview

Pharmacy businesses operate in a market where product demand, pricing, operating costs, pharmacy location, and promotional activity all influence financial performance. A product or market may generate substantial revenue without delivering the strongest margin contribution.

This project uses Power BI to examine pharmacy sales performance across European countries and regions over the 2024–2025 period. It brings together financial, product, pharmacy, geographic, and promotion-related information to provide a consolidated view of commercial performance.

The analysis was designed to answer questions such as:

- Which countries and regions generate the highest revenue and margin?
- How does performance differ across pharmacy types and locations?
- Which product categories, brands, and individual products contribute most to revenue and margin?
- Which products combine strong sales volume with strong margin contribution?
- How do promotional and non-promotional sales compare?
- How does performance vary across different store-size bands?
- Where should the business focus to improve profitability and commercial performance?

## Data Source

The project uses a pharmacy sales dataset containing daily transactional records across European countries and regions for 2024 and 2025.

The fields represented in the Power BI report cover:

- **Date:** year, month, and year-month attributes.
- **Location:** country, region, city, latitude, and longitude.
- **Pharmacy:** pharmacy name, pharmacy type, and store-size band.
- **Product:** product name, category, brand, generic status, and discontinued status.
- **Promotion:** promotion status.
- **Sales and financial measures:** revenue, cost, margin, and quantity or units sold.

The raw dataset is provided for download in the repository’s data/ folder so readers can access and explore the source records used for the analysis. Place the dataset file in this folder when publishing the project repository. The dataset is provided alongside the Power BI report to make the project more transparent and allow readers to work with the underlying data.

## Problem Statement

Pharmacy management needs more than a view of total sales to make informed commercial decisions. Without examining margin alongside revenue, it can be difficult to distinguish high-volume activity from genuinely profitable performance. Differences between markets, pharmacy types, product categories, and promotional activity may also require different business responses.
The analysis addresses the following questions:
- Which countries and regions contribute the most revenue and margin, and which markets are underperforming?
- How does revenue and profitability vary across pharmacy types and locations?
- Which product categories, brands, and products are the strongest contributors to revenue, margin, and units sold?
- Are high-revenue products also the products with the strongest margin rates?
- How does promotional activity relate to revenue, quantity sold, and margin?
- What actions can management take to improve product mix, market performance, and margin efficiency?

`Business Implication: Focusing on revenue or sales volume alone can hide margin pressure and lead to decisions that grow activity without improving the value retained by the business.`

## Tools and Methodology

### Tools Used

- **Power Query** — data preparation and transformation.
- **Power BI Desktop** — report development, data modeling, visualization, and interactive analysis.
- **DAX (Data Analysis Expressions)** — measures and calculations used to analyze revenue, cost, margin, margin rate, quantity sold, and month-over-month performance.
- **ZoomCharts custom visuals** — interactive visual analysis, including drill-down and geographic exploration.

### Data Preparation and Transformation

Data preparation was carried out in **Power Query** before the data was used in the Power BI report. The steps performed included:

1. **Changed data types:** Updated column data types so that values were interpreted correctly and could be used appropriately in calculations, filtering, and visuals.
2. **Removed unnecessary columns:** Removed columns that were not required for the analysis, keeping the working data focused on the project questions.
3. **Added conditional columns:** Created additional columns using conditional logic to classify or derive information needed for the analysis.
4. **Merged queries:** Combined related queries to bring required information together for reporting and analysis.
5. **Replaced values:** Replaced selected values to improve consistency in the data.

These steps formed part of the data preparation workflow before the report pages and calculations were developed.

### Data Modeling and Analysis

The data model uses a star schema with FactSales as the central fact table, connected to four dimension tables: DimPharmacy, DimLocation, DimProduct, and DimDate. This structure separates transactional sales data from descriptive attributes and supports analysis across pharmacy, geographic, product, and time dimensions.

The model supports analysis by country, region, city, pharmacy, pharmacy type, product category, brand, product name, promotion status, and store-size band. Financial performance is evaluated using revenue, cost, margin, and margin rate, alongside quantity sold. This makes it possible to distinguish sales contribution from profitability and examine how performance changes across different business dimensions.

### DAX Measures and Calculations

The Power BI report uses measures and calculations including:

- **Total Revenue** — total sales revenue.
- **Total Cost** — total cost associated with sales.
- **Total Margin** — total margin generated.
- **Margin %** — margin expressed as a percentage.
- **Total Qty Sold / Total Units Sold** — quantity or units sold.
- **MoM Revenue** — month-over-month revenue movement.
- **MoM Cost** — month-over-month cost movement.
- **MoM Margin** — month-over-month margin movement.
- **MoM Margin %** — month-over-month margin-rate movement.
- **MoM Quantity Sold** — month-over-month quantity movement.
- **Dynamic Month Text** — dynamic month-related report text.

The report also includes a selected-metric parameter for switching the metric displayed in relevant visuals.

### Report Structure

The Power BI report contains three analytical pages:
Page 1 — Overview: headline financial KPIs, revenue by product category, performance by pharmacy type, geographic revenue analysis, and a pharmacy insights table.
Page 2 — Region: regional and country comparisons, top regions by revenue and margin, city-level revenue and cost, geographic performance, and quantity sold by country.
Page 3 — Product: product-level performance, revenue by promotion, revenue by store-size band, and product comparisons across revenue, margin, and quantity sold. Product attributes also include generic and discontinued status.

## Exploratory Data Analysis

### Overall Financial Performance

The report records **€8.63M in total revenue**, **€6.21M in total cost**, **€2.42M in total margin**, and a **28.04% margin rate**. Total quantity sold reached **62,139 units**.

The report examines these headline results through pharmacy type, product category, geography, product and brand, promotion status, and store-size band.

### Pharmacy Type and Category Performance

Revenue by pharmacy type is led by Urban pharmacies at **€4.13M**, followed by Suburban pharmacies at **€3.11M** and Rural pharmacies at **€1.40M**.

By product category, Prescription products generate the highest revenue at **€2.80M**, followed by OTC at **€1.80M**, Wellness at **€1.71M**, Personal Care at **€1.45M**, and Medical Devices at **€872.57K**.

### Geographic Performance

The regional analysis compares revenue and margin across regions and revenue and cost across cities. Lombardia leads the listed regions, while Milan leads the listed cities. The country-level visual shows a positive relationship between quantity sold and revenue across the locations displayed. The highest quantity values specifically highlighted in the report are **3,512** for Lombardia and **3,066** for Hamburg.

### Product, Promotion, and Store-Size Performance

The Product page compares category and brand revenue with margin contribution. It also examines promotional versus non-promotional sales and compares revenue and margin across Medium, Large, and Small store-size bands.

These comparisons help distinguish high sales contribution from the amount of margin retained.

### Product Quantity and Margin Relationship

A product scatter plot compares **Total Qty Sold** on the X-axis with **Total Margin** on the Y-axis. The visual can be interpreted in four relative groups:

- High quantity and high margin.
- High quantity and low margin.
- Low quantity and high margin.
- Low quantity and low margin.

This comparison helps identify products that combine demand with margin contribution, products that sell in volume but contribute relatively less margin, and lower-volume products that may still be valuable because of their margin. The product names for the four groups can be read from the interactive report and added to the corresponding groups.

## Key Insights
The findings below are grouped by the three report pages: Overall Financial Performance, Regional Performance, and Product Performance. The figures are reported as displayed in the analysis and are rounded where shown in abbreviated form.
1. Overall Financial Performance
1.1 Overall financial position

The business generated €8.63M in revenue and €2.42M in total margin, with a 28.04% margin rate. Total cost was €6.21M, while total units sold reached 62,139. These figures provide the overall performance baseline for the analysis.

1.2 Performance breakdown by pharmacy type

Urban pharmacies generated the highest revenue at €4.13M, followed by Suburban pharmacies at €3.11M and Rural pharmacies at €1.40M. Urban pharmacies are therefore the largest revenue contributor among the three pharmacy types, while Suburban pharmacies also account for a substantial share of sales.

1.3 Revenue by product category

Prescription products generated the highest revenue at €2.80M. OTC followed at €1.80M, Wellness at €1.71M, Personal Care at €1.45M, and Medical Devices at €872.57K. Prescription products are the leading category by revenue, with the other categories contributing to a diversified sales mix.
2. Regional Performance
2.1 Top five regions by revenue and margin

Lombardia leads the top-five regional comparison with €507.43K in revenue and €142.61K in margin. Hamburg follows with €478.51K in revenue and €134.18K in margin, while Utrecht records €447.64K in revenue and €124.71K in margin. Wallonia contributes €428.84K in revenue and €120.03K in margin, followed by Bavaria with €422.87K in revenue and €118.35K in margin. Lombardia leads the group in both measures, and the ranking remains consistent across revenue and margin.

2.2 Top five cities by revenue and cost

Milan leads the city comparison with €507.43K in revenue and €364.82K in cost. Hamburg follows with €478.51K in revenue and €344.33K in cost, while Utrecht records €447.64K in revenue and €322.93K in cost. Liege contributes €428.84K in revenue and €308.81K in cost, followed by Munich with €422.87K in revenue and €304.52K in cost. Milan leads the listed cities in both revenue and associated cost. Since higher-revenue cities also carry higher costs in this comparison, revenue should be considered alongside cost and margin when evaluating city-level performance.

2.3 Quantity sold and revenue by country

The country-level analysis shows a positive relationship between quantity sold and revenue: locations with higher quantities sold generally generate higher revenue in the visual. Lombardia records the highest quantity sold at 3,512 units, followed by Hamburg at 3,066 units. This indicates that sales volume is an important contributor to revenue across the locations shown, although volume alone does not explain differences in margin.
3. Product Performance
3.1 Revenue and margin by product category

Prescription products lead category revenue at €2.80M, followed by OTC at €1.80M, Wellness at €1.71M, Personal Care at €1.45M, and Medical Devices at €872.57K. In terms of margin contribution, Prescription leads with €613.16K, followed by Wellness at €575.12K, OTC at €528.17K, Personal Care at €486.88K, and Medical Devices at €217.82K. Prescription products lead both category revenue and margin. Wellness contributes the second-highest margin, ahead of OTC, despite generating less revenue. This shows why category performance should be assessed using both revenue and margin.

3.2 Revenue and margin by brand

AntiBioX leads the listed brands with €726.41K in revenue and €169.92K in margin. GlucoSafe follows with €482.89K in revenue and €105.70K in margin, while NeuroMed records €474.94K in revenue and €101.47K in margin. DermRx contributes €403.34K in revenue and €86.14K in margin, and PainLess records €392.99K in revenue with €109.22K in margin. AntiBioX leads in both measures. PainLess is notable because its margin contribution is relatively strong compared with its revenue position in this group. This reinforces the importance of evaluating brands using both measures rather than ranking them by revenue alone.

3.3 Revenue and margin by promotion

Non-promotional sales account for €7.72M in revenue and €2.24M in margin, compared with promotional sales, which generate €911.37K in revenue and €181.57K in margin. Non-promotional sales therefore contribute the larger share of both revenue and margin in the report. The comparison describes the contribution of each group; the totals alone do not establish the incremental or causal effect of promotions. Promotional decisions should therefore be assessed using sales volume, revenue, and margin together.

3.4 Revenue and margin by store-size band

Medium stores lead with €3.38M in revenue and €1.08M in margin. Large stores generate €3.17M in revenue but contribute €390.22K in margin, while Small stores record €1.63M in revenue and €456.88K in margin. Medium stores lead in both measures. Large stores generate revenue close to Medium stores but contribute a substantially lower total margin. Small stores generate lower revenue than Large stores but a higher total margin contribution. This makes store-size analysis useful for investigating margin efficiency rather than relying on revenue alone.

3.5 Product-level revenue and margin rate

At individual product level, AntiBioX ACE Inhibitor 400 mg records the highest revenue at €182,232.59, with a margin rate of 24.87%. DermaSoft Shampoo Repair generates €31,711.86 in revenue and records the highest margin rate at 36.53%.

The comparison illustrates that the highest-revenue product is not necessarily the product with the highest margin rate. Product decisions should consider revenue, margin contribution, and margin rate together.

3.6 Product quantity sold and margin relationship

The product scatter plot uses Total Qty Sold on the X-axis and Total Margin on the Y-axis. It can be interpreted through four relative performance groups:
- High quantity, high margin: Products in this group combine strong sales volume with strong margin contribution. They are important products to monitor for continued availability and performance, products such as: AntiBioX ACE inhibitor 400 mg, Neuromed Antidepressant 100 mg 
- High quantity, low margin: These products sell in relatively high volumes but contribute comparatively less margin. Review pricing, cost, discounts, and promotional exposure to understand the lower margin contribution, products such as: ColdAway Paracetamol 200 mg, CardioPro Corticisteroid cream 20 mg.
- Low quantity, high margin: These products sell fewer units but generate relatively strong margin. Assess whether demand can be developed without eroding their margin contribution, products such as: ZenHealth Herbal Tea Active, HerbaLife Probiotic Plus.
- Low quantity, low margin: These products contribute less in both volume and margin. Review demand, assortment relevance, pricing, and inventory commitment to determine whether changes are needed, products such as: HairEssencwe Mouthwash Classic, DermaSoft Sunscreen Sensitive, and HomeCheck Blood Pressure Monitor Home.


## Dashboard Structure

The Power BI report contains three analytical pages. Each page focuses on a different level of business performance and supports further exploration through interactive visuals and filters.

### Page 1 — Overview

The Overview page presents the headline financial KPIs, including total revenue, total cost, total margin, margin percentage, and quantity sold. It also includes:

- Revenue by Category.
- Performance Breakdown by Pharmacy Type.
- Revenue by Location.
- Pharmacy Insights Table.
- Interactive filters and supporting time-based analysis.

![Page 1](/Images/Page%201.webp)

This page provides the starting point for understanding the overall financial position and how performance differs by pharmacy type and product category.

### Page 2 — Region

The Region page focuses on geographic performance and includes:

- Top 5 Regions by Revenue and Margin.
- Top 5 Revenue and Total Cost by City.
- Profitability performance across Country, Region, and Pharmacy Name.
- Revenue by Location.
- Quantity Sold and Revenue by Country.

![Page 2](/Images/Page%202.webp)

This page supports comparisons across regions and cities and helps identify where sales and margin contributions are concentrated.

### Page 3 — Product

The Product page examines product-level performance and includes:

- Products Table Insight.
- Revenue by Promotion.
- Revenue by Store Size Band.
- Revenue, Profitability, and Quantity Sold by Product Name and Category.
- Product attributes such as brand, generic status, and discontinued status.
- A product quantity-versus-margin comparison.

![Page 3](/Images/Page%203.webp)

This page helps distinguish products and categories that generate high revenue from those that contribute stronger margin.

## Recommendations

The following recommendations are based on the findings reported in this project:

1. **Prioritize strong markets while investigating differences across locations.** Lombardia leads the listed regions by revenue and margin, while Milan leads the listed cities. Maintain visibility over these leading locations while examining the commercial factors behind lower-performing markets. Use revenue, cost, and margin together when setting priorities.

2. **Manage product mix using both revenue and margin.** Prescription products lead category revenue and margin, while Wellness contributes more margin than OTC despite lower revenue. Review category and product performance together when making assortment, pricing, and inventory decisions.

3. **Protect margin when planning promotions.** Non-promotional sales contribute the larger share of revenue and margin in the report. Evaluate promotional activity using revenue, quantity sold, and margin together, and assess whether the additional sales justify the margin contribution.

4. **Investigate differences across pharmacy types.** Urban pharmacies contribute the largest revenue, followed by Suburban and Rural pharmacies. Compare profitability as well as revenue before setting commercial targets and allocating resources across pharmacy types.

5. **Review store-size performance beyond revenue.** Medium stores lead in both revenue and margin. Large stores generate revenue close to Medium stores but a much lower margin contribution, so their cost and product mix deserve further investigation. Small stores also warrant attention because their margin contribution exceeds that of Large stores despite lower revenue.

6. **Use product-level margin analysis to guide decisions.** AntiBioX ACE Inhibitor 400 mg leads in revenue, while DermaSoft Shampoo Repair has the highest margin rate among the products highlighted. Consider revenue, total margin, and margin rate together when reviewing product priorities.

7. **Monitor performance over time.** Use the month-over-month measures in the report to track changes in revenue, cost, margin, margin rate, and quantity sold. This can help identify whether growth is accompanied by stronger profitability or increasing cost pressure.

## Limitations

The following limitations should be considered when interpreting the analysis:

- **Reproduction environment**: The raw dataset is included in the repository, but readers will still need Power BI Desktop and the appropriate file paths or source settings to refresh the report successfully.
- **Descriptive analysis:** The comparisons show patterns and associations in the dataset. They do not, by themselves, establish causation—for example, the promotional comparison does not prove that promotions caused a change in revenue, sales volume, or margin.
- **Scope of reported results:** The findings summarize the figures displayed in the Power BI analysis. They should be interpreted within the context of the dataset and report filters used.
- **Product quadrant classification:** The four scatter-plot groups are relative visual groupings, not fixed thresholds. Product names should be assigned by inspecting the plotted positions in the report.
- **Time period:** The findings describe the 2024–2025 dataset and should not automatically be treated as a description of current market conditions.

## Conclusion

This project uses Power BI to examine pharmacy sales and profitability across European markets over the 2024–2025 period. By bringing together revenue, cost, margin, product, pharmacy, promotion, store-size, and geographic analysis, the report moves beyond headline sales figures to show where commercial value is being generated.

The analysis highlights differences across pharmacy types and locations, identifies the leading regions and cities in the reported comparisons, and shows that revenue and margin do not always rank products or store-size groups in the same way. It also demonstrates why promotional and product decisions should be evaluated using profitability measures alongside sales.

The key takeaway is that sustainable commercial performance depends not only on how much the business sells, but also on where revenue is generated, what margin is retained, and how product, pharmacy, and market decisions affect profitability.

---

**Project Report:** [Turning European Pharmacy Sales Data into Profitable Decisions — Medium](https://medium.com/@abubakrioyekunleoyelude/turning-european-pharmacy-sales-data-into-profitable-decisions-e777dd670668)
