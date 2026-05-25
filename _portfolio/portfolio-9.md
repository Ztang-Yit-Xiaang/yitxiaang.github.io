---
title: "OSQP Method Translation into Torch"
collection: portfolio
permalink: /portfolio/osqp-method-in-torch
date: 2026-05-24
mathjax: true
---

This active Summer 2026 research assistant project studies how **OSQP-style optimization machinery** can be translated into **Torch/PyTorch tensor code** for nonconvex optimization research.

The goal is not simply to wrap an existing solver. The project focuses on expressing the method's update structure in a machine-learning-native implementation style, so optimization routines can be inspected, modified, and connected to differentiable computational pipelines.

This work is supervised by **Ju Sun** and is framed as an implementation and research translation effort: taking ideas from numerical optimization and rebuilding them in a form that can support experiments with nonconvex objectives, tensor operations, and modern ML tooling.

Main directions include:

- Translating OSQP-style operator-splitting updates into Torch/PyTorch code
- Studying how solver state, projections, and linear-algebra operations map onto tensor workflows
- Building experiments for nonconvex optimization settings without overclaiming solver completeness
- Documenting implementation choices so the numerical method remains readable and testable

The project sits at the intersection of **optimization**, **scientific computing**, and **machine learning systems**. It complements my randomized algorithms work by focusing on a different side of scalable computation: how mathematical optimization routines can be made more transparent inside ML-oriented software environments.
