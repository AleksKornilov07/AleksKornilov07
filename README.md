# Aleksandr Kornilov

I work on team software projects and am interested in machine learning, mathematical optimization, and cooperative learning under resource constraints.

## Selected work

### StreamDesk — primary project

[Team repository — private](https://github.com/swp-team-34/streamdesk)

A shared workspace for a streaming studio: tasks, calendar, equipment, projects, and a dashboard. This is my main team software project. My documented contributions include development-process and architecture documentation, customer-feedback tracking, roadmap and sprint coordination, and documentation publishing workflows.

### LoadCheck — Pochtatech computer vision hackathon

[Team project — private GitLab](https://git.codenrock.com/codenrock/khakaton-postcode-challenge-ot-pochtatekha/gruppa-zdorovya/zagruzka-transporta-po-foto) · [Integrated release — private GitHub](https://github.com/AleksKornilov07/loadcheck)

A team prototype estimating truck cargo load from a photograph. My contributions include the XML/multipart API, SQLAlchemy persistence and migrations, photo storage, deduplication, shipment history, error handling, API tests, and release integration with the web interface and ONNX runtime.

The team's ML experiments include DINOv2 fine-tuning, grouped cross-validation and a negative result for segmentation-based features. The fine-tuned DINOv2-L recorded a five-fold MAE of 5.743 percentage points; the published v0.1 quick-start model uses DINOv2 embeddings and Ridge. The integrated release passed Linux tests, container startup checks and a smoke test with real published weights.

### Business news analytics — Alfa-Bank hackathon case

[Team repository — private](https://github.com/kkonstantin08/hackathon-alfa)

A team prototype for the Alfa Future hackathon case on news analytics for business decisions. I contributed company-profile handling and worked on explainable personalization, deterministic news ranking, and evaluation tooling. The repository includes work at different review stages; these contributions should not be read as a claim that every proposed change is merged.

[Offline demo and run instructions](https://github.com/kkonstantin08/hackathon-alfa/blob/test/portfolio-integration/docs/DEMO.md) · [Integration PR #68](https://github.com/kkonstantin08/hackathon-alfa/pull/68)

The integrated demo runs without API keys and explicitly labels synthetic inputs and mock-generated analysis. Its Linux CI and browser flow are verified; merging into the team's main branch awaits independent review.

### Shared-scooter rebalancing and routing

[Team repository](https://github.com/velvetlayering/itaihackathon) · [My merged contribution](https://github.com/velvetlayering/itaihackathon/pull/8)

I extended the optimization module for benchmark v2 with parallel simulated annealing restarts, whole-job exchanges between vans, and an equal-time comparison of simulated annealing and Tabu Search. Project benchmark results describe the complete team system.

## Machine learning experiments

[Kaggle](https://www.kaggle.com/akph07): weather image classification with PyTorch, ConvNeXt Tiny, three-fold cross-validation, EMA, and test-time augmentation. The notebooks are currently drafts.

## Background

- Finalist, MTS True Tech Cup, algorithmic track — final pending as of December 2026.

## Research interests

When does extra computation or communication improve learning enough to justify its cost? I am interested in reproducible experiments with explicit budgets, strong baselines, multiple random seeds, and an honest account of negative results.
