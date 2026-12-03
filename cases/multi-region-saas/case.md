---
title: Multi-region SaaS resilience
summary: A B2B records platform for regulated tenants chooses its recovery strategy per capability, keeps each tenant's data in its home region, and proves its recovery times by drills.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
  section: "A.2"
---

# Multi-region SaaS resilience

A B2B SaaS platform keeps records for regulated tenants in the European Union and the United Kingdom. Each
tenant has defined recovery time and recovery point objectives, its data must stay in its home
region, and auditors ask for evidence of isolation and recovery.

The design separates the control plane, which onboards and configures tenants, from the
application plane that serves them, so a control-plane failure does not stop running tenants.
Each capability gets its own recovery strategy: the EU records service runs a warm standby in a
second EU region, while lower tiers restore from isolated, immutable backups.

## Documents

| Document | What it answers |
| --- | --- |
| Reference architecture | Which building blocks every regional deployment uses, at three levels of detail |
| BCDR plan | What each capability may lose, how it recovers, and what the drills measured |
| Risk register | What could defeat the recovery design, and who treats it |
| Total cost of ownership | What warm standby costs against active-active for the EU records service |
| Stakeholder deck | The case in ten slides, full and condensed |

## Source

Derived from Appendix A.2 of the *Solutions Architecture Handbook* by Franz César Castro Cuba,
release v6.0.3, with sections 11.7.4 and 12.4.2 that it cites, under CC BY-SA 4.0. Every figure
that the handbook does not give is listed in `assumptions.yaml` and marked illustrative.
