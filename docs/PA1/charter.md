# Project Charter (PA1, Week 1)

**Project:** Development of an Intelligent Navigation System for Public Services of the Republic of Kazakhstan (GovNav KZ)
**Student:** Aldiyar Amangaliyev, SE-2403 (individual project)
**Supervisor:** Shynar Akhmetzhanova
**Repository:** https://github.com/Aldiyar-Amangaliyev/gov-services-intelligent-navigator
**Task board:** https://govnav-kz.youtrack.cloud/projects/DIP
**Supervisor approval of the topic:** [date to be confirmed]

## Problem
People describe life events in everyday Kazakh or Russian, while catalogues use formal service names.
The official assistant eGov GPT already selects services from free text, but covers only part of them.
We found no open, reproducible KZ/RU/mixed-language evaluation of this task for Kazakhstan.

## Aim
Build and evaluate a discovery layer that maps everyday queries to verified service records and
sends the user to the official service page.

## Users and stakeholders
Citizens, individual entrepreneurs, public service centre consultants, catalogue maintainer,
supervisor and committee. Owners of official data are an external source.

## MVP
Search in RU, KZ and mixed queries; top 3 results with documents, fee, time and official link;
"no suitable service found"; filters; three life-situation bundles; minimal web UI; evaluation script.

**Out of scope:** applications and EDS signing, accounts, personal data, generative legal answers,
voice, native apps, production scaling, English (optional later).

## Constraints
One developer; fixed timeline; CPU inference; no assumed official API; terms of reuse must be
checked before data collection; no personal data; changing fees and rules.

## Success criteria (targets)
1. At least 100 services, each with source URL and verification date.
2. Recall@3 >= 0.85 overall and >= 0.80 for RU and KZ separately (frozen test set).
3. MRR >= 0.75.
4. At least 80% of out-of-scope queries rejected; at most 10% false rejections.
5. p95 search latency <= 500 ms on CPU.
6. At least 5 volunteers complete at least 80% of 5 scenario tasks.

## Initial state
Commit `6acd2c0`, tag `pre-defense-1` (22 October 2026): skeleton with a FastAPI app, keyword
matching over 8 hard-coded records, 6 tests and draft documents. No database, ML models or UI.
