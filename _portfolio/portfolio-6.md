---
title: "Weather-Aware Travel Itinerary Optimization"
collection: portfolio
permalink: /portfolio/weather-aware-travel-itinerary-optimization
redirect_from:
  - /portfolio/weather-aware-attraction-optimization/
date: 2026-04-17
---

<div class="case-study" markdown="1">

<section class="case-hero">
  <p class="case-eyebrow">Flagship portfolio system · optimization dashboard</p>
  <h2>Weather-aware travel planning with utility modeling, hotel decisions, nature preferences, and route artifacts.</h2>
  <p class="case-lede">
    This project combines machine learning, operations research, and interactive visualization to generate feasible multi-day itineraries under weather, congestion, hotel, budget, and traveler-preference constraints.
  </p>
  <div class="chip-row">
    <span class="dash-chip">Gurobi MIP</span>
    <span class="dash-chip dash-chip--ink">Weather-aware utility</span>
    <span class="dash-chip dash-chip--amber">Nature interest profile</span>
    <span class="dash-chip dash-chip--rose">Folium / Leaflet maps</span>
  </div>
</section>

<section class="metric-grid">
  <div class="metric-card">
    <span class="metric-label">Planning horizon</span>
    <span class="metric-value">Multi-day</span>
    <p>Routes are optimized across days, hotels, attractions, and overnight movement.</p>
  </div>
  <div class="metric-card">
    <span class="metric-label">Decision layer</span>
    <span class="metric-value">MIP + bandit</span>
    <p>Gurobi solves core routes while bandit experiments test adaptive candidate search.</p>
  </div>
  <div class="metric-card">
    <span class="metric-label">Preference model</span>
    <span class="metric-value">4-way bar</span>
    <p>Nature, city, culture, and history weights adjust POI scoring and route mix.</p>
  </div>
  <div class="metric-card">
    <span class="metric-label">Artifacts</span>
    <span class="metric-value">Maps + audits</span>
    <p>Outputs include lightweight maps, production maps, route tables, and validation reports.</p>
  </div>
</section>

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

## System Capabilities

<div class="system-grid">
  <article class="system-card">
    <h3>Utility and congestion</h3>
    <p>Scores attractions from review, rating, weather, duration, cost, and waiting-time features.</p>
  </article>
  <article class="system-card">
    <h3>Multi-day optimization</h3>
    <p>Selects attractions, assigns days, chooses hotels, orders visits, and penalizes overnight switching.</p>
  </article>
  <article class="system-card">
    <h3>Nature-aware planning</h3>
    <p>Models gateway cities, base cities, nature regions, scenic stops, and interest-profile fit.</p>
  </article>
  <article class="system-card">
    <h3>Evaluation outputs</h3>
    <p>Exports method comparisons, route validation, budget estimates, map artifacts, and route-stop tables.</p>
  </article>
</div>

## Original Single-Day Interactive Map

The original prototype solves a **single-day sightseeing problem** and renders the optimized route in the HTML map below.

<div class="artifact-card">
  <div class="artifact-card__body">
    <p class="artifact-card__meta">Prototype artifact</p>
    <h3>Single-day attraction route</h3>
    <p>The first version demonstrates the original utility and travel-cost formulation on a compact sightseeing route.</p>
  </div>
  <div class="artifact-frame">
    <iframe src="/images/tourist_routes_map.html" title="Single-day tourist route map"></iframe>
  </div>
</div>

## Multi-Day Gurobi Extension

I later extended the original system into a **multi-day itinerary optimizer** that supports hotel selection, overnight routing, and traveler-profile comparisons. That extension is saved as `tourist_routes_map_gurobi.html` in the website `images` folder and is embedded below.

<div class="artifact-card">
  <div class="artifact-card__body">
    <p class="artifact-card__meta">Optimization artifact</p>
    <h3>Multi-day Gurobi itinerary map</h3>
    <p>This version shows the hotel-aware route structure and traveler-profile behavior across multiple outings.</p>
  </div>
  <div class="artifact-frame artifact-frame--large">
    <iframe src="/images/tourist_routes_map_gurobi.html" title="Multi-day Gurobi itinerary map"></iframe>
  </div>
</div>

## Current Research and Production Pipeline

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
   Exports route-stop tables, method-comparison tables, lightweight share maps, production Folium maps, and validation reports to check whether each map contains the expected routes and layers.

## Latest Extension: Nature-Aware Hierarchical Planner

The newest extension moves beyond a single-city itinerary and treats travel planning as a **hierarchical, nature-aware, multi-region optimization problem**. Instead of directly solving one very large route model, the system first decides the high-level trip structure and then solves smaller local routing problems.

At a high level:

<div class="case-flow" aria-label="Nature-aware planning pipeline">
  <span>Gateway cities</span>
  <span>Base-city allocation</span>
  <span>Nature regions</span>
  <span>Daily POI bundles</span>
  <span>Local route optimization</span>
  <span>Interactive map</span>
</div>

The project now separates **pace** from **interest**. The `traveler_profile` still controls how aggressively the system plans the trip through relaxed, balanced, and explorer profiles. A separate `interest_profile` controls the preference mix across nature, city, culture, and history. This makes it possible to model a relaxed nature-heavy traveler, an explorer with city-heavy preferences, or a balanced traveler who wants a mix of parks, cultural landmarks, and urban attractions.

The nature-aware layer treats large outdoor destinations as first-class planning units instead of forcing every park to behave like a single point of interest. For example, Yosemite can be represented as a nature region with gateway bases such as Mariposa, Oakhurst, Fresno, and Yosemite Valley. The optimizer can allocate days to the region, choose practical bases, and then evaluate visitable stops inside the selected region.

Supported scenario families now include:

- **California Coast**
- **California Statewide Nature**
- **Las Vegas + National Parks**
- **New York City + Nature**

The updated planner also adds:

- **Sparse-city robustness:** cities with less Yelp data are not automatically discarded; the system uses open-data signals, category priors, and data-confidence scores.
- **Nature-region reasoning:** national parks, state parks, protected areas, scenic viewpoints, gateway bases, and pass-through scenic stops can be modeled separately.
- **Why-not-selected explanations:** skipped regions receive compact reason codes such as scenario restriction, excessive inland detour, insufficient trip days, weather risk, or budget and time conflicts.
- **Social must-go landmarks:** curated landmarks such as Golden Gate Bridge, Stanford Main Quad, Hollywood Walk of Fame, Griffith Observatory, Bixby Creek Bridge, and Stearns Wharf can be treated as high-social-value candidates.
- **Budget estimation:** hotels, attractions, food, fuel, parking, and local transportation are summarized into low, expected, and high budget ranges.
- **Method comparison:** the project compares a hierarchical Gurobi pipeline, a hierarchical greedy baseline, and a hybrid bandit + Gurobi repair pipeline.

## Interest-Aware Utility

The interest model represents traveler preference as a bar:

$$
p = [p_\text{nature}, p_\text{city}, p_\text{culture}, p_\text{history}],
\qquad
\sum_k p_k = 1.
$$

Each candidate stop has a matching attribute vector, and the preference fit is computed as \(p^\top a_i\). When interest mode is enabled, the system adjusts the base POI value with interest fit, park bonuses, weather sensitivity, seasonality risk, and detour penalties. When interest mode is disabled, the original California coast workflow remains backward compatible.

The browser preview can update interest scores instantly for exploration, while full optimized routes are generated by rerunning the Python pipeline with the selected configuration.

## Adaptive Bandit + Gurobi Route Search

To make the project more research-oriented, I added an adaptive decision-making extension inspired by contextual bandits. The motivation is that itinerary quality depends on uncertain context, such as weather, congestion, city coverage, nature preference, scenic value, and social attraction value.

Instead of using only one fixed route-search rule, the bandit layer tests different route-construction strategies, learns which strategies perform well, and then sends promising candidate bundles to a smaller Gurobi route solver. This does not replace the main Gurobi optimizer. Instead, it acts as an adaptive search layer that can help generate better candidate routes under uncertainty.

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

## Map Artifacts

The newest export includes a compact standalone map for sharing. It keeps the selected route, essential markers, and summary dashboard while avoiding the heavier comparison and debug layers used by the full production map.

<div class="artifact-grid">
  <article class="artifact-card">
    <div class="artifact-card__body">
      <p class="artifact-card__meta">Preferred share view</p>
      <h3>Lightweight route map</h3>
      <p>Standalone selected-route view with essential markers and a compact dashboard.</p>
    </div>
    <div class="artifact-frame artifact-frame--large">
      <iframe src="/images/lightweight_share_map.html" title="Lightweight weather-aware route map"></iframe>
    </div>
  </article>
</div>

The production extension also exports a larger hierarchical trip map with richer route layers and validation metadata. This map is useful for deeper inspection of the optimized route structure.

<div class="artifact-card">
  <div class="artifact-card__body">
    <p class="artifact-card__meta">Deep inspection view</p>
    <h3>Production-scale interactive map</h3>
    <p>This larger artifact exposes richer route layers and validation metadata for detailed review.</p>
  </div>
  <div class="artifact-frame artifact-frame--large">
    <iframe src="/images/production_hierarchical_trip_map.html" title="Production hierarchical trip map"></iframe>
  </div>
</div>

## Technologies Used
- Python
- Optimization: Integer Programming, mixed-integer optimization, hierarchical decomposition, Gurobi
- Machine Learning: XGBoost waiting-time prediction and contextual bandit experiments
- Data Sources: Yelp Open Dataset, Open-Meteo Weather API, OpenStreetMap, optional NPS data, curated social-must-go landmarks
- Evaluation: greedy baseline, hierarchical Gurobi comparison, hybrid bandit + Gurobi repair benchmark, sensitivity analysis
- Visualization: Folium / Leaflet interactive maps, lightweight share maps, and production map validation

## GitHub Repository

<i class="fab fa-github"></i> [View on GitHub](https://github.com/Ztang-Yit-Xiaang/weather-aware-travel-itinerary-optimization)

</div>
