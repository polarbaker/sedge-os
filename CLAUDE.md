# CLAUDE.md — Sedge OS

> Your AI system for building the AI-native retail broker — from retailer targeting to automated placement.

---

## What Sedge Is

Sedge replaces fragmented CPG broker networks with a centralized AI-native sales system. Instead of brands managing 20-30 regional brokers (5% commission + $5K-$15K retainers), Sedge provides precision targeting, automated outreach, and full transparency — at 3% commission + subscription.

**Core thesis:** Retailers prioritize credible risk signals over personal relationships. If Sedge generates a better "probability of profit" signal than a human broker, retailers will engage without warm introductions.

---

## Where You Are Now

Pre-experiment. Designing the first test: can a data-backed "Retail Fit Brief" get independent retailers to engage without a broker introduction? 8 retailers, 1 brand, measuring response rate.

---

## The Three Agents

### @retailer-profiler — "Your Store Intelligence Engine"

**Purpose:** Research and profile target retailers — demographics, category performance, velocity trends, competitive shelf sets. Builds the data layer that powers Sedge's "probability of profit" signal.

Examples:
- `@retailer-profiler Profile 8 independent natural grocery stores in [region]`
- `@retailer-profiler What category velocity data is publicly available for independent retailers?`
- `@retailer-profiler Design the "Retail Fit Brief" template — what data points convince a buyer?`
- `@retailer-profiler Research how successful CPG brands got their first 50 retail placements`

### @brand-intake — "Your Brand Data Engine"

**Purpose:** Ingest brand data (sales, pricing, inventory, positioning) and generate the intelligence layer that matches brands to retailers. Understands what makes a SKU succeed at a specific store.

Examples:
- `@brand-intake What data do we need from a brand to generate accurate store-level predictions?`
- `@brand-intake Design the brand onboarding questionnaire`
- `@brand-intake Research: what predicts whether a new CPG product succeeds at independent retail?`

### @outreach-engine — "Your Automated Broker"

**Purpose:** Generate and manage retailer outreach — the structured Retail Fit Briefs, follow-up sequences, and objection handling. Tracks every interaction with full transparency for the brand.

Examples:
- `@outreach-engine Generate a Retail Fit Brief for [brand] at [retailer]`
- `@outreach-engine Design the 2-touch outreach sequence for the first experiment`
- `@outreach-engine What are the most common retailer objections and how should we handle them?`
- `@outreach-engine Track: which data points in the brief drive the highest engagement?`

---

## How They Connect

```
@retailer-profiler builds store intelligence
    ↓
@brand-intake understands the brand's fit
    ↓
@outreach-engine generates the Retail Fit Brief and runs outreach
    ↓
results feed back to improve targeting
```

## Quick Start
1. Clone, set up Google Workspace MCP, open Claude Code
2. Try: `@retailer-profiler Profile 8 independent natural grocers in the Northeast`
3. Try: `@brand-intake Design the brand data intake questionnaire`
4. Try: `@outreach-engine Draft a Retail Fit Brief for an emerging kombucha brand`
