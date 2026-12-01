---
title: "Deep Learning on the Edge: Partitioning and Pipeline Parallelism"
collection: portfolio
order: 6
thumb: "/images/research/federated.svg"
tag: "Edge AI"
summary: "Splitting DNN training and inference across small devices, edge nodes and the cloud, from SVM partitioning to pipeline model parallelism."
excerpt: "Model partitioning, pipeline model parallelism and task offloading for embedded and edge platforms."
---

<figure class='project-media'><img src='/images/research/federated.svg' alt='Vehicles, drones and IoT gateways training locally and sharing model updates'><figcaption>Learning across device, edge and cloud while raw data stays local</figcaption></figure>

## Overview

Deep models rarely fit on one embedded device. This line of work decides which part of a model runs where, and how to keep training and inference fast and safe when resources and links change.

- **Pipeline model parallelism** for training DNNs across several embedded processors (JPDC 2024).
- **Model partitioning** between device and edge for faster inference (Canadian AI 2023; SVM partitioning at SMARTCOMP 2021).
- **Safe online training and inference** on edge networks (ICMLA 2023).
- **Data-driven task offloading** across the edge-cloud continuum (IEEE TNSM 2025) and for hierarchical intrusion detection in IoT (SPE 2024).

[Code: MLModelParallelism](https://github.com/mdalmaruf/MLModelParallelism)
