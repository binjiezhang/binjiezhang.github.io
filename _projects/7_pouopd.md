---
layout: page
title: POU-OPD — Update Utility for Coding Agents
description: Prospective operator utility for on-policy distillation of coding agents; AAAI 2027.
img: assets/img/publication_preview/pou_opd.png
importance: 1
category: research
related_publications: false
---

**Keep or Reset? Measuring Update Utility for On-Policy Distillation of Coding Agents (POU-OPD)**. **Accepted at AAAI 2027; first author.**

- Collect paired **Keep** and **Reset** batches from each student-reached executable state block.
- Apply matched temporary updates from one shared base training snapshot and evaluate their functional gains on shared executable checks.
- Restore the snapshot and either commit one utility-weighted update or skip the block when neither prospective utility is positive.

POU-OPD outperforms matched hard-selection controls by +5.36 TGC points on AppWorld Test-Normal and +5.04 on Test-Challenge while leaving the deployment policy unchanged.
