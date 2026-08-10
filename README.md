# 📊 Log Analyzer & Anomaly Detection System

An automated log analytics pipeline designed to process large-scale logs, detect anomalies, and generate actionable insights using a combination of machine learning and rule-based techniques.

---

## 🚀 Overview

This system processes application and system logs end-to-end, transforming raw log data into structured insights. It is designed as a centralized pipeline that handles ingestion, preprocessing, anomaly detection, and result visualization within a single service.

The goal is to enable efficient identification of abnormal patterns and assist in diagnosing potential system issues.

---

## ⚙️ Key Features (Implemented)

- Processes ~8000 log records per run with batch ingestion (~1500 logs per batch)
- Supports multiple anomaly detection techniques:
  - DBSCAN (density-based clustering) (primary)
  - K-Means (clustering) (Fallback)
  - Random Forest (classification)
- Hybrid detection approach combining:
  - Machine learning models (Hugging Face Model)
  - Rule-based filtering
- Automated severity classification and impact analysis
- End-to-end pipeline from ingestion → analysis → visualization
- Filtering of critical logs for focused investigation

---

## 🧠 System Design

The system follows a centralized pipeline architecture and covers ML algorithms With monolithic architecture as reference.
