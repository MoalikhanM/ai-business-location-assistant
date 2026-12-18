<div align="center">

# 🗺️ AI Business Location Assistant

**An LLM-powered geo-analytics service that recommends where to open a business — and explains why.**

[English](README.md) · [Русский](README.ru.md)

![Status](https://img.shields.io/badge/status-in%20production-brightgreen)
![Users](https://img.shields.io/badge/users-20%2C000%2B-blue)
![Award](https://img.shields.io/badge/AI%20Governance%20Cup-2nd%20place-orange)
![Python](https://img.shields.io/badge/Python-FastAPI-3776AB)
![LLM](https://img.shields.io/badge/LLM-agent-8A2BE2)

</div>

> **Note.** This is a showcase repository. The source code is proprietary (a government project of Kazakhstan) and is not published. Screenshots show the working product. Code walkthrough available on request.

![Recommended location](screenshots/01_recommended_location.png)

---

## 📌 Overview

The **AI Business Assistant** is part of the **Unified Personal Account**, the Ministry of Finance of Kazakhstan's government portal that simplifies how businesses interact with the state.

It helps entrepreneurs answer two questions:

1. **Where should I open a new business?** For example, a coffee shop in Astana.
2. **Is my current location worth keeping?** For an existing business.

The user selects a business type and an area. The system analyses geolocation, demographic and economic data, calculates a location score from 0 to 1, and an LLM agent explains the result in plain language with a clear recommendation.

## 🏆 Results

| Metric | Result |
| --- | --- |
| Users | **20,000+** across Kazakhstan in the first six months, and growing |
| Status | Deployed to production in the Unified Personal Account |
| Recognition | **2nd place**, "AI Economy" nomination, national **AI Governance Cup** |
| Presented to | Minister and Vice Minister of Finance of the Republic of Kazakhstan |
| Data coverage (Astana) | **76,253** active businesses analysed |

## ✨ Key features

### 1. Location scoring
Three ways to pick a location:
- **Draw a region manually** on the map
- **Auto-select the best point**: the system searches for it
- **Choose a region from a list**

The result is a final score with a class:

| Score | Class |
| --- | --- |
| ≥ 0.75 | 🟢 Excellent location |
| 0.55–0.74 | 🟡 Good location |
| 0.35–0.54 | 🟠 Average location |
| 0–0.34 | 🔴 Poor location |

<p>
  <img src="screenshots/02_location_score.png" width="49%" alt="Location score">
  <img src="screenshots/03_score_metrics.png" width="49%" alt="Score metrics">
</p>

### 2. Explainable scoring metrics
The score is built from transparent factors, each shown with its own value:

| Group | Metrics |
| --- | --- |
| Competition | Number of competitors in the zone, their working hours, how long they have been on the market |
| People | Population density, demographics (adults, children, youth, pensioners) |
| Footfall | Vehicle traffic, pedestrian flow |
| Economy | Zone income and transaction volume, competitors' income and transactions |
| Costs | Average rent in the district, compared with the zone's income |

When data for a specific business type is missing, the system says so explicitly instead of guessing (see "Competitors' income" in the screenshot).

### 3. AI explanation and recommendation
An LLM agent turns the metrics into a structured analysis: competition, demand, footfall, costs and risks. It ends with a management recommendation such as **"open the business"**. All numbers come from the scoring services; the LLM only interprets and explains them, so it does not invent figures.

![AI recommendation](screenshots/04_ai_recommendation.png)

### 4. Analytical map layers

| Layer | What it shows |
| --- | --- |
| Population density | Heatmap of where people live |
| Street traffic | Streets by traffic level: high, medium, low |
| Economic activity of buildings | Buildings by income and transaction level |
| Restricted zones | Areas where opening a business is not possible |
| Rent by district | Average rent per m² for each district |
| Rent by street | Average rent per m² by street inside each district |

<p>
  <img src="screenshots/07_population_density.png" width="49%" alt="Population density">
  <img src="screenshots/08_street_traffic.png" width="49%" alt="Street traffic">
</p>
<p>
  <img src="screenshots/09_economic_activity.png" width="49%" alt="Economic activity">
  <img src="screenshots/12_restricted_zones.png" width="49%" alt="Restricted zones">
</p>
<p>
  <img src="screenshots/10_rent_by_district.png" width="49%" alt="Rent by district">
  <img src="screenshots/11_rent_by_street.png" width="49%" alt="Rent by street">
</p>

### 5. Zone analysis
For any selected zone: the number of competitors and the mix of business types around the point.

![Zone business mix](screenshots/05_zone_business_mix.png)

### 6. City market statistics
Market overview for the whole city (Astana: 76,253 active businesses):
- **Popular**: the most common business types
- **Rare niches**: potentially free markets
- **Profitable**: types with the highest total turnover
- **Low-profit**: types with the lowest turnover, which may be growth zones

<p>
  <img src="screenshots/14_stats_popular.png" width="49%" alt="Popular">
  <img src="screenshots/15_stats_rare_niches.png" width="49%" alt="Rare niches">
</p>
<p>
  <img src="screenshots/16_stats_profitable.png" width="49%" alt="Profitable">
  <img src="screenshots/17_stats_low_profit.png" width="49%" alt="Low-profit">
</p>

### 7. AI assistant chat
Users can ask questions in natural language, such as "statistics on restaurants in Astana". The assistant answers and shows the result on the map.

![AI assistant chat](screenshots/13_ai_assistant_chat.png)

## 🏗️ How it works

```mermaid
flowchart LR
    U[User] --> UI[Web map interface]
    UI -->|business type + area| API[FastAPI backend]
    API --> S[Scoring engine]
    S --> DB[(PostgreSQL:<br/>geo, demographic,<br/>economic & rent data)]
    S -->|metrics + score| A[LLM agent]
    A -->|explanation + recommendation| API
    API --> UI
```

1. The user chooses a business type and an area on the map, or lets the system pick one.
2. The **scoring engine** collects geolocation, demographic, traffic, economic and rent data for the zone and calculates each metric.
3. Metrics are combined into a **final score** from 0 to 1 and a location class.
4. The **LLM agent** receives the metrics and writes the explanation and the recommendation, grounded only in the calculated data.
5. The result is shown on the map, with layers and statistics for further exploration.

## 🛠️ Tech stack

| Area | Technologies |
| --- | --- |
| Backend | Python, FastAPI, REST APIs |
| AI | LLM agent, prompt and context design, vLLM serving on GPU servers |
| Data | PostgreSQL, geolocation data pipelines, geocoding, text embeddings for address matching |
| Frontend | JavaScript, HTML, CSS, Leaflet maps, charts |
| Deployment | Docker, integration into the government portal |

## 👤 My role

Data Scientist / AI Engineer at **E-Finance Center**, the state IT integrator. I was responsible for:
- designing and building the **LLM agent** and its integration with the scoring services;
- building the **FastAPI backend** and the **geolocation and economic data pipelines**;
- developing the **map interface** with JavaScript, HTML and CSS;
- **integrating** the solution into the Unified Personal Account and deploying it to production;
- **presenting** the project to the Minister and Vice Minister of Finance.

## 📬 Contact

**Alikhan Oral** · Data Scientist / AI Engineer
[LinkedIn](https://www.linkedin.com/in/alikhan-oral-5923481b9/) · [GitHub](https://github.com/MoalikhanM) · oralalikhan@gmail.com

---

<sub>Source code is proprietary and belongs to the project owner. Screenshots are shown for portfolio purposes. Business names visible on the map are public map data.</sub>
