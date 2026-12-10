# Google Flu Trends — SCST1133

- **Course:** SCST1133 Data Engineering Ecosystem (Section 02, UTM)
- **Student:** Nur Hazirah Fatini Binti Rashid (A26CS0297)
- **Group / Mode:** S02-G7
- **Aligned CLOs:** CLO1, CLO2

## Overview
Group case study analysing the Google Flu Trends data engineering lifecycle, with individual focus on the **Transformation** and **Serving** stages—covering large-scale query filtering, regression-based signal estimation, serving outputs, and the 2013 data drift lesson, supported by visual slides, script explanations, and progress tracking.

## Deliverables & Links
- **Slides & Presentation Materials:** (https://canva.link/tqvl1a8o2cvtxe1)
- **YouTube Video:** *(https://youtu.be/HJHXenDgu6o)
- **Activity Log:** [`ACTIVITY_LOG.md`](./ACTIVITY_LOG.md)
- **E-Portfolio:** [https://hazirahfatini.github.io](https://hazirahfatini.github.io)


# Google Flu Trends — Data Lifecycle & Model Drift Case Study

## Overview
This case study examines the end-to-end data pipeline of **Google Flu Trends (GFT)**—from high-volume search query ingestion and filtering to regression-based signal estimation and public serving—with a focus on why the system experienced major **model drift** in 2013.

## Key Engineering Takeaways
- **Signal Filtering & Assumptions:** GFT relied on search query correlations as a proxy for influenza-like illness rates, making outputs sensitive to shifts in user search behavior and algorithm changes.
- **2013 Model Drift Failure:** Overfitting to historical patterns and media-driven search spikes caused significant overestimation of flu prevalence.
- **Data Quality Guardrails:** Demonstrates the importance of continuous drift monitoring, schema/input validation, and recalibrating pipelines against ground-truth clinical data.

## My Contributions
- Broke down the end-to-end data lifecycle stages (ingestion, transformation, validation, and serving).
- Analyzed the root causes of the 2013 model drift failure and formulated practical data quality guardrails.
- Structured and documented the technical case study findings.
