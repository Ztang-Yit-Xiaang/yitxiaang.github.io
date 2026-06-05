---
title: "Weather-Aware Travel Itinerary Optimization"
collection: portfolio
permalink: /portfolio/weather-aware-travel-itinerary-optimization
redirect_from:
  - /portfolio/weather-aware-attraction-optimization/
date: 2026-06-04
---

<div class="case-study">

  <section class="case-hero route-hero">
    <p class="case-eyebrow">Flagship project / route optimization dashboard</p>
    <h2>Weather-aware itinerary planning for trips that need to be feasible, inspectable, and preference-aware.</h2>
    <p class="case-lede">
      This project turns travel planning into a research-grade decision system: collect places and hotels, score them with weather and interest context, optimize or repair route choices, then export customer, research, and evaluation dashboards.
    </p>
    <div class="chip-row">
      <span class="dash-chip">Python 3.12</span>
      <span class="dash-chip dash-chip--ink">Gurobi</span>
      <span class="dash-chip dash-chip--amber">Folium / Leaflet</span>
      <span class="dash-chip dash-chip--rose">Nature-aware utility</span>
    </div>
    <div class="profile-actions route-actions">
      <a class="ui-button" href="/images/weather_dashboard/customer.html">Open Customer Dashboard</a>
      <a class="ui-button ui-button--secondary" href="/images/weather_dashboard/research.html">Research View</a>
      <a class="ui-button ui-button--secondary" href="https://github.com/Ztang-Yit-Xiaang/weather-aware-travel-itinerary-optimization">GitHub</a>
    </div>
  </section>

  <section class="route-preview-panel">
    <div class="route-preview-copy">
      <p class="ui-kicker">Current generated demo</p>
      <h3>California Statewide Nature route dashboard</h3>
      <p>
        The latest local export focuses on a 7-day California statewide nature scenario with a nature-heavy interest profile. The saved route uses a hierarchical + bandit + small Gurobi repair workflow and exposes both customer-facing and research-facing dashboard modes.
      </p>
    </div>
    <figure class="route-preview-image">
      <img src="/images/weather_dashboard_preview.png" alt="Preview of the weather-aware travel dashboard">
    </figure>
  </section>

  <section class="metric-grid">
    <div class="metric-card">
      <span class="metric-label">Scenario</span>
      <span class="metric-value">7 days</span>
      <p>California Statewide Nature demo with a saved optimized route.</p>
    </div>
    <div class="metric-card">
      <span class="metric-label">Visible stops</span>
      <span class="metric-value">7</span>
      <p>Customer-facing route stops, with deeper research layers kept available.</p>
    </div>
    <div class="metric-card">
      <span class="metric-label">Route records</span>
      <span class="metric-value">32</span>
      <p>Saved route variants across methods, trip lengths, contexts, hotels, and overlays.</p>
    </div>
    <div class="metric-card">
      <span class="metric-label">Audit status</span>
      <span class="metric-value">Ready</span>
      <p>The current dashboard metadata reports no missing audit anchors.</p>
    </div>
  </section>

  <section class="ui-section">
    <div class="ui-section__header">
      <p class="ui-kicker">What changed from a route map to a planning system</p>
      <h2>Four dashboard surfaces, one optimization pipeline</h2>
    </div>
    <div class="project-preview-grid">
      <article class="project-preview">
        <p class="ui-card__label">Customer view</p>
        <h3><a href="/images/weather_dashboard/customer.html">Trip planner dashboard</a></h3>
        <p>Cleaner route inspection surface for the saved 7-day route, active stops, hotels, and playback.</p>
      </article>
      <article class="project-preview">
        <p class="ui-card__label">Research view</p>
        <h3><a href="/images/weather_dashboard/research.html">Layer and debug workspace</a></h3>
        <p>Route variants, city details, nature exploration, candidate layers, and debug summaries stay visible.</p>
      </article>
      <article class="project-preview">
        <p class="ui-card__label">Evaluation view</p>
        <h3><a href="/images/weather_dashboard/evaluation.html">Method comparison</a></h3>
        <p>Compares hierarchical Gurobi, greedy baseline, and bandit + repair outputs across tradeoff metrics.</p>
      </article>
      <article class="project-preview">
        <p class="ui-card__label">Share view</p>
        <h3><a href="/images/lightweight_share_map.html">Lightweight route map</a></h3>
        <p>Small standalone map for sharing the selected route without loading research/debug layers.</p>
      </article>
    </div>
  </section>

  <section class="system-grid">
    <article class="system-card">
      <h3>Data and context layer</h3>
      <p>Candidate places, hotels, weather context, nature regions, social must-go stops, route geometry, and enrichment audits.</p>
    </article>
    <article class="system-card">
      <h3>Interest-aware scoring</h3>
      <p>Traveler pace stays separate from interest weights across nature, city, culture, and history, so preference changes remain explainable.</p>
    </article>
    <article class="system-card">
      <h3>Route optimization</h3>
      <p>Hierarchical Gurobi, greedy baselines, and bandit + small Gurobi repair produce comparable route artifacts.</p>
    </article>
    <article class="system-card">
      <h3>Static dashboard export</h3>
      <p>Dashboards load saved JSON, GeoJSON, and JavaScript fallback assets; browser controls preview or switch artifacts but do not rerun Gurobi.</p>
    </article>
  </section>

  <section class="ui-section">
    <div class="ui-section__header">
      <p class="ui-kicker">Model idea</p>
      <h2>Route utility with weather, interest fit, and detour cost</h2>
    </div>
    <p>
      The early version starts from an attraction utility such as rating times log review count, then subtracts waiting and travel penalties. The current nature-aware system keeps that spirit but adds interest fit, park bonuses, weather sensitivity, seasonality risk, and detour penalties before route optimization.
    </p>
    <div class="formula-panel">
      <p><strong>Preference vector</strong></p>
      <p>p = [p_nature, p_city, p_culture, p_history], with weights summing to 1.</p>
      <p><strong>Interest-adjusted value</strong></p>
      <p>base POI value + interest fit + park bonus - weather risk - seasonality risk - detour penalty.</p>
    </div>
  </section>

  <section class="ui-section">
    <div class="ui-section__header">
      <p class="ui-kicker">Current artifact set</p>
      <h2>Published website demos</h2>
    </div>
    <div class="artifact-grid">
      <article class="artifact-card">
        <div class="artifact-card__body">
          <p class="artifact-card__meta">Recommended first look</p>
          <h3>Customer dashboard</h3>
          <p>Open the polished trip-planner view with route playback and selected route details.</p>
          <p><a class="project-link" href="/images/weather_dashboard/customer.html">Open customer dashboard</a></p>
        </div>
        <img class="artifact-image" src="/images/weather_dashboard_preview.png" alt="Full dashboard preview">
      </article>
      <article class="artifact-card">
        <div class="artifact-card__body">
          <p class="artifact-card__meta">Small share artifact</p>
          <h3>Lightweight route map</h3>
          <p>A compact map with the selected/default route only and essential markers.</p>
          <p><a class="project-link" href="/images/lightweight_share_map.html">Open lightweight map</a></p>
        </div>
        <img class="artifact-image" src="/images/weather_lightweight_map_preview.png" alt="Lightweight share map preview">
      </article>
    </div>
  </section>

  <section class="artifact-card">
    <div class="artifact-card__body">
      <p class="artifact-card__meta">Embedded share map</p>
      <h3>Selected route preview</h3>
      <p>This embedded map is the lightweight website-safe artifact. Use the dashboard links above for the richer customer, research, and evaluation modes.</p>
    </div>
    <div class="artifact-frame artifact-frame--large">
      <iframe src="/images/lightweight_share_map.html" title="Lightweight weather-aware route map"></iframe>
    </div>
  </section>

  <section class="ui-section">
    <div class="ui-section__header">
      <p class="ui-kicker">Research positioning</p>
      <h2>Why this project matters</h2>
    </div>
    <div class="timeline-list">
      <div><strong>Feasibility</strong><span>It checks time, travel, hotels, and route structure instead of only ranking attractions.</span></div>
      <div><strong>Preference</strong><span>It separates pace from interest, so a relaxed traveler can still prefer national parks.</span></div>
      <div><strong>Inspectability</strong><span>It exports customer, research, and evaluation views so users can see the route evidence.</span></div>
      <div><strong>Reproducibility</strong><span>It keeps generated artifacts, validation status, and fallback behavior visible instead of hiding uncertainty.</span></div>
    </div>
  </section>

  <section class="ui-section ui-section--compact">
    <div class="profile-actions">
      <a class="ui-button" href="https://github.com/Ztang-Yit-Xiaang/weather-aware-travel-itinerary-optimization">View GitHub Repository</a>
      <a class="ui-button ui-button--secondary" href="/images/weather_dashboard/index.html">Open Full Dashboard</a>
      <a class="ui-button ui-button--secondary" href="/images/weather_dashboard/evaluation.html">Open Evaluation Dashboard</a>
    </div>
  </section>

</div>
