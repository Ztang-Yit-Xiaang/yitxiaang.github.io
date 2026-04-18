---
title: "Weather-Aware Travel Itinerary Optimization"
collection: portfolio
permalink: /portfolio/weather-aware-travel-itinerary-optimization
date: 2026-04-17
---

This project develops a **weather-aware tourist itinerary optimizer** for California coastal destinations using data-driven travel modeling and mixed-integer optimization.

The pipeline starts from **Yelp attraction data** and enriches it with **OpenStreetMap hotel candidates**, **Open-Meteo weather signals**, and estimated travel-time matrices. Attraction utility combines ratings and review popularity, while lodging options are treated as overnight decision nodes in a multi-day trip design setting.

To model congestion, the system aggregates Yelp review timestamps, engineers calendar and rain features, and trains an **XGBoost regressor** to predict review density and approximate waiting times. Visit durations are estimated from attraction categories using **PERT-style activity models**, allowing the optimizer to balance value, time, crowding, and travel effort.

The optimization stage frames itinerary planning as a practical **tourist trip design problem** with hotel selection, budget limits, and multi-day routing. A **Gurobi-based solver** decides:

- which attractions to visit
- the order of visits across days
- which hotel to stay at each night
- whether to remain at the same hotel or switch hotels between days

## Optimization Model

Before solving the itinerary problem, the notebook min-max normalizes attraction utility and predicted waiting time:

$$
\tilde{u}_i = \frac{u_i - \min_j u_j}{\max_j u_j - \min_j u_j},
\qquad
\tilde{w}_i = \frac{w_i - \min_j w_j}{\max_j w_j - \min_j w_j},
$$

where \(u_i\) is the raw utility of attraction \(i\) and \(w_i\) is its predicted waiting time. This is exactly the normalized information stored in `utility_norm` and `waiting_time_norm` for the later optimization and visualization steps.

For each traveler profile \(p\), the Gurobi model then chooses attractions, route edges, and nightly hotel assignments over \(K\) outings. A compact objective is

$$
\max \;
\sum_{d=1}^{K}\sum_{i \in A} \alpha_p \tilde{u}_i x_{id}
- \sum_{d=1}^{K}\sum_{i \in A} \beta_p \tilde{w}_i x_{id}
- \sum_{d=1}^{K}\sum_{i \in A} \gamma_p c_i x_{id}
- \sum_{d=1}^{K}\sum_{h \in H} \eta_p r_h y_{hd}
- \sum_{d=1}^{K-1}\sum_{h,g \in H} \lambda_p \tau^{H}_{hg} z_{hgd},
$$

where \(x_{id}\) indicates whether attraction \(i\) is visited on outing \(d\), \(y_{hd}\) selects the hotel used for outing \(d\), and \(z_{hgd}\) captures an overnight switch from hotel \(h\) to hotel \(g\). The objective rewards high-utility attractions while penalizing waiting time, attraction spending, hotel cost, and hotel-switch effort.

The daily feasibility constraint is driven by visit duration, predicted waiting time, and travel time:

$$
\sum_{i \in A} (s_i + \hat{w}_i)x_{id}
+ \sum_{(i,j)\in A^2} \tau_{ij} a_{ijd}
+ \sum_{h\in H}\sum_{i\in A}\tau^{HA}_{hi} b_{hid}
+ \sum_{i\in A}\sum_{h\in H}\tau^{AH}_{ih} c_{ihd}
\le T_d,
\qquad d = 1,\dots,K,
$$

where \(s_i\) is the simulated visit duration, \(\hat{w}_i\) is the predicted waiting time, and the \(\tau\) terms represent attraction-to-attraction and hotel-to-attraction travel times.

The model also enforces a trip-level budget:

$$
\sum_{d=1}^{K}\sum_{i\in A} c_i x_{id}
+ \sum_{d=1}^{K}\sum_{h\in H} r_h y_{hd}
\le B.
$$

Flow conservation constraints ensure that each outing starts from the chosen hotel, visits a feasible ordered sequence of attractions, and returns to a hotel at the end of the day.

In the Santa Barbara case study, the notebook generates distinct itineraries for **relaxed**, **balanced**, and **explorer** traveler profiles, visiting **12**, **15**, and **19** attractions respectively. The final output includes an **interactive route map** with daily outing layers, hotel markers, and walking or driving paths.

## Static Route Map

<figure>
  <img src="/images/tourist_routes_static_gurobi.png" alt="Static visualization of Gurobi-optimized tourist routes in Santa Barbara" style="width:100%; height:auto; border-radius:8px;">
  <figcaption>Static overview of the Gurobi-generated Santa Barbara itineraries for relaxed, balanced, and explorer traveler profiles.</figcaption>
</figure>

Main components include:

- attraction filtering and utility scoring from Yelp business data
- hotel collection and accommodation enrichment from OpenStreetMap
- weather-aware waiting-time prediction with XGBoost
- category-based attraction duration estimation
- Gurobi optimization for multi-day route and hotel selection
- interactive visualization with Folium and OpenRouteService

Tech stack:

- Python, Pandas, and NumPy
- XGBoost
- Gurobi
- Folium and OpenRouteService
- Yelp, OpenStreetMap, and Open-Meteo data sources
