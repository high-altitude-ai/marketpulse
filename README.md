# MarketPulse 📡

> **Real-time data aggregator for prediction markets — news, sentiment & LLM briefs**
> 🚧 **Concept / design document** — the code for this project is not published yet. This README describes the target design.

[![Python](https://img.shields.io/badge/Python-3.12-3572A5?style=flat-square)](https://python.org)
[![Status](https://img.shields.io/badge/Status-In%20Progress-orange?style=flat-square)]()
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

MarketPulse aggregates 15+ real-time data sources (Polymarket, Kalshi, news RSS, Twitter/X, Reddit) and generates automated situation briefs via LLM pipeline. Entity extraction, relation graph, configurable alerts.

---

## ✨ Features

- **15+ sources** — prediction markets, news feeds, social signals
- **LLM briefs** — auto-generated situation summaries per topic
- **Entity graph** — extract people, orgs, events and relationships
- **Configurable alerts** — webhook (Discord/Slack) on signal threshold
- **REST API** — query briefs, entities and signal scores
- **Async pipeline** — concurrent ingestion, non-blocking

---

## 🚀 Quickstart

```bash
git clone https://github.com/high-altitude-ai/marketpulse
cd marketpulse
pip install -r requirements.txt
cp .env.example .env
python -m marketpulse.main
```

---

## 📡 API

```bash
# Get brief for a topic
GET /brief?topic=us-election-2026

# Get latest signals
GET /signals?min_score=60&limit=20

# Get entity graph
GET /entities?topic=us-election-2026
```

---

## 📁 Structure

```
marketpulse/
├── marketpulse/
│   ├── ingestion/
│   │   ├── polymarket.py
│   │   ├── kalshi.py
│   │   ├── rss.py
│   │   └── social.py
│   ├── pipeline/
│   │   ├── entity_extractor.py
│   │   ├── brief_generator.py
│   │   └── scorer.py
│   ├── graph.py
│   ├── alerts.py
│   └── api.py
└── requirements.txt
```

---

## 📄 License

MIT — Guillaume Marty · [high-altitude-ai](https://github.com/high-altitude-ai)