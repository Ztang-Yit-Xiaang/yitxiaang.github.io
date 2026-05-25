---
title: "Translating OSQP-Style Optimization into Torch"
date: 2026-05-24
permalink: /posts/2026/05/translating-osqp-method-into-torch/
tags:
  - research note
  - optimization
  - torch
  - nonconvex optimization
---

This summer, I am also working as a **research assistant with Ju Sun** on translating OSQP-style optimization machinery into **Torch/PyTorch**. The goal is to rebuild the method in a tensor-native form that is easier to inspect, modify, and connect with machine-learning experiments.

I think this is an interesting kind of translation. It is not just translating code from one language to another. It is translating a numerical optimization routine into the computational style of modern ML systems: tensor operations, batched linear algebra, differentiable components, and experiments that can live close to model code.

The project is especially relevant for nonconvex optimization research because many ML problems are already written in PyTorch, while many mature optimization methods come from a different software ecosystem. A Torch implementation can make it easier to test algorithmic ideas, compare update rules, and study how solver-like routines behave inside nonconvex experimental pipelines.

At this stage, I am treating the work as an implementation and research translation effort rather than a claim of a finished general-purpose solver. The immediate value is in making the method readable in Torch, understanding which pieces map naturally onto tensor code, and identifying where numerical optimization and ML software design push against each other.

