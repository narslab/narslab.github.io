---
layout: paper
title: "Discovery of Electric Bus Driving Maneuver Regimes from Vehicle Trajectory Data Using Deep Autoencoder and Gaussian Mixture Model"
image: /images/papers/2026-09-11-azhdari-discovery-electric-bus.png
authors: Mahdi Azhdari, Jimi Oke, Eric J. Gonzales
year: 2026
ref: Azhdari et al. 2026. Data Science for Transportation
journal: "Data Science for Transportation 8(3):33."
volume: 8
pdf: /pdfs/papers/2026-azhdari-discovery-electric-bus.pdf
supplement:
doi: 10.1007/s42421-026-00176-2
github:
---

# Abstract

Driving behavior in transit operations evolves through short-duration maneuver states shaped by roadway geometry, traffic conditions, and operational constraints. High-frequency telematics data provide detailed observations of vehicle motion, creating opportunities to characterize these patterns in a systematic and data-driven way. This paper develops a framework to identify and interpret electric bus driving maneuver regimes from vehicle trajectory data while simultaneously detecting anomalous behavior. Using 1 Hz telematics observations of speed, longitudinal acceleration, and directional change collected from electric buses in real-world operation, we construct window-based motion representations and learn compact latent features using a deep autoencoder. A Gaussian mixture model is then applied in the latent space to uncover distinct maneuver regimes, which are interpreted using one-vs-rest XGBoost classifiers with SHAP explanations and examined in their spatial context along observed trajectories. The framework identifies four maneuver regimes—acceleration, braking, high-angle maneuvering, and cruising—characterized by distinct patterns in speed dynamics, acceleration behavior, and directional variability, with clear spatial alignment to roadway features, such as intersections, turning points, and terminal areas. Anomalous observations, identified through reconstruction error, occur across all regimes but are more frequent in transitional states. The results show how telematics data can be translated into interpretable behavioral indicators that reflect both temporal dynamics and roadway context, providing a transferable approach to support operational monitoring, anomaly detection, driver training, and infrastructure assessment in transit systems.
