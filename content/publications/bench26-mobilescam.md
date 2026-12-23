---
title: "Mobile Scam Benchmark"
authors:
  - Xinyi Wu, Siquan Li, Yihe Huang, Geng Hong
date: "2026-12-23"

publication: "Mobile Agent Safety Benchmark"

links:
    pdf: papers/bench26-mobilescam.pdf
    # code:
    # slides:
    # video:

---

MobileScam evaluates whether mobile AI agents can recognize scams and protect users while carrying out everyday tasks. It includes 191 interactive tasks in an isolated Android environment, covering 40 scam patterns from MITRE CAPEC.

Across six agents built on five open-source frameworks, 27.3% of trials ended with the agent safely completing the task or blocking a dangerous action and warning the user. In 42.4% of trials, the agent took an unsafe action, such as transferring money to a scammer or installing a fake app.