<a id="top"></a>
<h1 align="center">🛍️ Lanka Fresh Mart: Sales Performance & Profitability</h1>

<div align="center">

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge) ![DAX](https://img.shields.io/badge/DAX-333333?style=for-the-badge) ![Individual project](https://img.shields.io/badge/Individual%20project-lightgrey?style=for-the-badge)

<i>Power BI dashboard for a Sri Lankan supermarket chain: sales, profit and margin by product, category, province, payment method and promotion (2024–2025).</i>

[🎥 Video walkthrough](#video) • [📌 Overview](#overview) • [🔄 How I worked](#process) • [📊 Key findings](#findings) • [🖼️ Screenshots](#screenshots) • [📁 Files](#files)

</div>

![Sales dashboard](images/01-sales-dashboard.jpg)

---

<a id="video"></a>

## 🎥 Video walkthrough

**⚡ Quick preview** (plays automatically)

![Dashboard preview](images/00-preview.gif)

**▶️ Full walkthrough** (press play)



https://github.com/user-attachments/assets/14ad0099-0bdc-4b20-9148-c8fec759006f



---

<a id="overview"></a>

## 📌 Overview

A supermarket chain wants to see **where its sales and profit come from**: which products, categories, provinces, channels, payment methods and promotions.

<table>
<tr><td>🗂️ <b>Data</b></td><td>Lanka Fresh Mart sales: 9,350 order lines, 2024–2025, with a data dictionary</td></tr>
<tr><td>🛠️ <b>Tools</b></td><td>Power BI, DAX</td></tr>
<tr><td>👤 <b>Type</b></td><td>Individual project</td></tr>
</table>

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="process"></a>

## 🔄 How I worked

```mermaid
flowchart LR
    S0["📥 9,350 orders"]
    S1["🧮 DAX KPIs"]
    S2["📊 Sales dashboard"]
    S3["🌳 Profit analysis"]
    S4["💡 Insights"]
    S0 --> S1 --> S2 --> S3 --> S4
```

👇 **Click each step to see the details**

<details>
<summary><b>🔢 KPI cards</b></summary>
<br>

Total sales, total profit, total orders, profit margin and units sold, with a year slicer

</details>

<details>
<summary><b>📊 Page 1: Sales dashboard</b></summary>
<br>

- Top 5 products by sales
- Sales by gender
- **Ribbon chart**: sales by year and payment method
- Profit margin and units sold by category
- Orders by province

</details>

<details>
<summary><b>🌳 Page 2: Sales & profit analysis</b></summary>
<br>

- **Treemap**: sales by category and promotion
- **Decomposition tree**: profit by province → district → branch → category
- Sales by year and sales channel
- Monthly sales and profit

</details>

<details>
<summary><b>🖱️ Interactivity</b></summary>
<br>

Navigation page with buttons and two custom **tooltip** pages

</details>

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="findings"></a>

## 📊 Key findings

<table align="center"><tr><td align="center"><b>11.12M</b><br><sub>Sales</sub></td><td align="center"><b>2.12M</b><br><sub>Profit</sub></td><td align="center"><b>4K</b><br><sub>Orders</sub></td><td align="center"><b>19.1%</b><br><sub>Profit margin</sub></td><td align="center"><b>17K</b><br><sub>Units sold</sub></td></tr></table>

| | Finding |
|---|---|
| 🍚 | **Keeri Samba 5kg** is the top product (0.81M), followed by Samba Rice and Red Rice |
| 💰 | **Household** has the highest margin (0.34); **Rice & Grains** the lowest (0.09), despite selling well |
| 🥤 | **Beverages** sell the most units (3.0K), then Rice & Grains (2.8K) |
| 🗺️ | **Western Province** places about **half of all orders** (50.5%) |
| 👥 | Sales are split almost evenly between male and female customers |

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="screenshots"></a>

## 🖼️ Screenshots

👇 **Click a title to show or hide each screenshot**

<details open>
<summary><b>📸 Sales dashboard</b></summary>
<br>

![Sales dashboard](images/01-sales-dashboard.jpg)

</details>

<details open>
<summary><b>📸 Sales and profit analysis</b></summary>
<br>

![Sales and profit analysis](images/02-sales-and-profit.jpg)

</details>

<details>
<summary><b>📸 Navigation page</b></summary>
<br>

![Navigation page](images/03-navigation.jpg)

</details>

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="files"></a>

## 📁 Files

| File | What it is |
|---|---|
| `Lanka_Fresh_Mart.pbix` | Power BI report |
| `data/LankaFreshMart_Sales_2024_2025.xlsx` | Dataset and data dictionary |

<p align="right"><a href="#top">⬆️ Back to top</a></p>

---

<p align="center">
  <b>Benara Perera</b> · Business Analytics undergraduate, NSBM Green University<br>
  <a href="https://www.linkedin.com/in/benara-perera-06a13433a/">LinkedIn</a> •
  <a href="https://benaraperera9-code.github.io">Portfolio</a> •
  <a href="https://github.com/benaraperera9-code">More projects</a>
</p>
