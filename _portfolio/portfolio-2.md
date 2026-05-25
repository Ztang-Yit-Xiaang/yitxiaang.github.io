---
title: "Randomized Matrix Sketching Algorithms"
collection: portfolio
permalink: /portfolio/randomized-sketching
date: 2025-12-29
---

This project implements and studies **randomized numerical linear algebra algorithms** for scalable machine learning and large-scale data analysis.

The work is connected to my Summer 2026 research assistant work with **Swati Padmanabhan**, where I am studying sketching, sampling, trace estimation, and the theory behind scalable matrix computation.

The goal is to reduce computational cost while preserving important matrix properties such as subspace structure, regression accuracy, and trace information.

Algorithms implemented include:

- Leverage score sampling
- CountSketch
- Subspace embeddings
- Hutch++ trace estimation

Experiments evaluate the **accuracy–efficiency trade-offs** of randomized algorithms for:

- linear regression
- low-rank approximation
- matrix trace estimation

The implementations are written in **Python** and are designed for high-dimensional synthetic and real datasets where exact matrix operations can become expensive.
