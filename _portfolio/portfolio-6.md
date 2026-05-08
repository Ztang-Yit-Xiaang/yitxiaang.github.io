---
title: "Weather-Aware Travel Itinerary Optimization"
collection: portfolio
permalink: /portfolio/weather-aware-travel-itinerary-optimization
redirect_from:
  - /portfolio/weather-aware-attraction-optimization/
date: 2026-04-17
---

This project develops a **weather-aware itinerary optimization framework** for tourist trip planning under real-world constraints. The work began as a **single-day route optimizer** for urban attractions and was later extended into a **multi-day Gurobi model** with hotel selection, traveler profiles, and overnight routing decisions.

Using Yelp business and review data, Open-Meteo weather signals, and geographic travel-time estimates, the system scores attractions by quality and popularity, predicts congestion-aware waiting time, and then solves for feasible routes that balance utility against travel and crowding costs.

The original attraction utility model is based on:

$$
U_i = \text{rating}_i \cdot \log(\text{review count}_i)
$$

and the waiting-time component is modeled as a weather- and calendar-dependent function \(W_i(t)\). In the **single-day formulation**, the itinerary is chosen with an orienteering-style objective:

$$
\max \sum_i U_i x_i
- \alpha \sum_i W_i(t_i)x_i
- \beta \sum_{i,j} d_{ij} y_{ij},
$$

subject to time-budget and route-feasibility constraints.

The later **multi-day extension** upgrades the problem into a TTDP/OPHS-style formulation. Attractions use normalized utility and waiting terms, while hotels become decision nodes across multiple outings:

$$
\tilde{u}_i = \frac{u_i - \min_j u_j}{\max_j u_j - \min_j u_j},
\qquad
\tilde{w}_i = \frac{w_i - \min_j w_j}{\max_j w_j - \min_j w_j}.
$$

For each traveler profile, the Gurobi model selects attractions, orders visits across days, chooses hotels, and penalizes overnight switching:

$$
\max \;
\sum_{d=1}^{K}\sum_{i \in A} \alpha_p \tilde{u}_i x_{id}
- \sum_{d=1}^{K}\sum_{i \in A} \beta_p \tilde{w}_i x_{id}
- \sum_{d=1}^{K}\sum_{h \in H} \eta_p r_h y_{hd}
- \sum_{d=1}^{K-1}\sum_{h,g \in H} \lambda_p \tau^{H}_{hg} z_{hgd}.
$$

This extension produces a richer itinerary system with **relaxed**, **balanced**, and **explorer** profiles, multi-day outing layers, and hotel-aware route visualization.

## Key Features

- Utility modeling using **Yelp business ratings and review counts**
- **Weather-aware congestion estimation**
- Construction of a **travel-time matrix** using geographic coordinates
- **Single-day route optimization** for feasible sightseeing plans
- **Multi-day Gurobi optimization** with hotel selection and switching penalties
- Integration of **machine learning predictions and operations research**
- Interactive visualization of optimized tourist routes for both versions
- Open-data enrichment for sparse-city and multi-city planning
- Hierarchical California trip planning across gateway cities and base cities
- Hybrid bandit + small Gurobi repair experiments for adaptive route search
- Production map validation and method-comparison dashboard outputs

## Original Single-Day Interactive Map

The original prototype solves a **single-day sightseeing problem** and renders the optimized route in the HTML map below.

<iframe
src="/images/tourist_routes_map.html"
width="100%"
height="600"
style="border:none;">
</iframe>

## Multi-Day Gurobi Extension

I later extended the original system into a **multi-day itinerary optimizer** that supports hotel selection, overnight routing, and traveler-profile comparisons. That extension is saved as `tourist_routes_map_gurobi.html` in the website `images` folder and is embedded below.

<iframe
src="/images/tourist_routes_map_gurobi.html"
width="100%"
height="720"
style="border:none;">
</iframe>

## Updated Research and Production Pipeline

After completing the original single-city and multi-day Gurobi versions, I reorganized the project into a more production-compatible pipeline. The updated system keeps the same core idea—weather-aware utility maximization—but adds a broader data layer, a hierarchical planner, adaptive route-search experiments, and stronger evaluation artifacts.

The current pipeline can be summarized as:

1. **Data enrichment layer**  
   Combines Yelp, OpenStreetMap, Open-Meteo, and curated social-must-go landmarks. This helps the system work better when a city has limited Yelp coverage.

2. **Prediction and feature layer**  
   Builds utility, waiting-time, visit-duration, cost, hotel-quality, social-score, and data-confidence features.

3. **Optimization layer**  
   Uses Gurobi for multi-day attraction selection, hotel selection, day allocation, and route ordering under time, budget, travel, and overnight-switching constraints.

4. **Adaptive decision layer**  
   Tests contextual bandit ideas by letting the system choose promising route-search strategies before using small Gurobi repairs.

5. **Visualization and validation layer**  
   Exports route-stop tables, method-comparison tables, interactive Folium maps, and validation reports to check whether the final map contains the expected routes and layers.

## Latest Extension: Hierarchical California Trip Planner

The newest extension moves beyond a single-city itinerary and treats the trip as a **hierarchical multi-city planning problem**. Instead of directly solving one very large route problem, the system first decides the high-level trip structure and then solves smaller local routing problems.

At a high level:

$$
\text{Gateway cities}
\rightarrow
\text{base-city day allocation}
\rightarrow
\text{daily POI bundles}
\rightarrow
\text{local route optimization}
\rightarrow
\text{interactive map}
$$

This structure makes the model more practical because the planner can compare routes such as San Francisco to Los Angeles, allocate days across cities like Monterey, Santa Barbara, and San Luis Obispo, and then optimize daily attraction visits within each base city.

The updated planner also adds:

- **Sparse-city robustness:** cities with less Yelp data are not automatically discarded; the system uses open-data signals, category priors, and data-confidence scores.
- **Social must-go landmarks:** curated landmarks such as Golden Gate Bridge, Stanford Main Quad, Hollywood Walk of Fame, Griffith Observatory, Bixby Creek Bridge, and Stearns Wharf can be treated as high-social-value candidates.
- **Budget estimation:** hotels, attractions, food, fuel, parking, and local transportation are summarized into low, expected, and high budget ranges.
- **Method comparison:** the project compares a hierarchical Gurobi pipeline, a hierarchical greedy baseline, and a hybrid bandit + Gurobi repair pipeline.

## Adaptive Bandit + Gurobi Route Search

To make the project more research-oriented, I added an adaptive decision-making extension inspired by contextual bandits. The motivation is that itinerary quality depends on uncertain context, such as weather, congestion, city coverage, and social attraction value.

Instead of using only one fixed route-search rule, the bandit layer tests different route-construction strategies, learns which strategies perform well, and then sends promising candidate bundles to a smaller Gurobi route solver.

Conceptually:

$$
\text{Context}
\rightarrow
\text{bandit strategy selection}
\rightarrow
\text{candidate POI bundle}
\rightarrow
\text{small Gurobi route repair}
\rightarrow
\text{realized route score}
$$

This does not replace the main Gurobi optimizer. Instead, it acts as an adaptive search layer that can help generate better candidate routes under uncertainty.

## Evaluation and Validation

The updated project includes a more complete evaluation layer. In addition to showing the optimized route, the pipeline now writes comparison and validation artifacts such as:

- total utility
- selected attraction count
- travel time and route distance
- estimated budget use
- diversity score
- must-go coverage ratio
- runtime and optimality gap when available
- route feasibility
- map-layer validation status

This makes the project easier to present as a publishable or resume-level system because it is no longer only a visualization demo; it has measurable comparisons between decision methods.

## Production-Scale Interactive Map

The production extension exports a hierarchical California trip map. After saving the generated HTML file into the website `images` folder, it can be embedded as:

<iframe
src="/images/production_hierarchical_trip_map.html"
width="100%"
height="760"
style="border:none;">
</iframe>

## Technologies Used
- Python
- Optimization: Integer Programming, mixed-integer optimization, hierarchical decomposition, Gurobi
- Machine Learning: XGBoost waiting-time prediction and contextual bandit experiments
- Data Sources: Yelp Open Dataset, Open-Meteo Weather API, OpenStreetMap, curated social-must-go landmarks
- Evaluation: greedy baseline, hierarchical Gurobi comparison, hybrid bandit + Gurobi repair benchmark, sensitivity analysis
- Visualization: Folium / Leaflet interactive maps and production map validation

## GitHub Repository

<i class="fab fa-github"></i> [View on GitHub](https://github.com/Ztang-Yit-Xiaang/weather-aware-travel-itinerary-optimization)
