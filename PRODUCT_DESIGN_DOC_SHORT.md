# Suggestion Service: Intelligent Ranking System

**Product Design Document - Concise Version**

---

## Introduction

Suggestion Service currently queries all translations and alternative identifiers to provide comprehensive multilingual search. The ranking system is coupled to the Data team and based solely on a pre-computed score from vacancies and bookings data.

---

## Problem Statement

The current traffic-only ranking can cause confusion when locations matched by translations in non-user locales have high traffic and appear at the top, even though they don't seem relevant to the user.

### Examples

**"The Paddington Case"**

Searching for **"Ca"** returns **"London Paddington"** as the top result because of its Portuguese translation "Estação **Ca**nnon Street de Londres" and Vietnamese translation "Ga **Ca**nnon Street", combined with high traffic.

**"The Hauptbahnhof Case"**

One of our White Label retailers trading Deutsche Bahn reports that when users type **"ha"**, they see several central stations but no location with "ha" in the English name. This happens because the German translation contains "Hauptbahnhof" for all of them, and they have high traffic as central stations of big cities.

See: `./assets/case1-en-ha.png`, `./assets/case1-de-ha.png`

### Geo-Based Suggestions

While tackling this ranking issue, we also took into account another feature we've always wanted to build: **location-based search**. This is also an NX requirement.

Whenever Suggestion Service receives geo-coordinates, the results prioritize nearby stations as more relevant. This provides a better experience for mobile users and meets competitive expectations.

---

## Proposed Solution

We propose a **weight-based ranking system** that considers three dimensions:

### 1. Match Score

How well the location name/code matches the search query. This considers:
- **Match type**: Exact match (best), first word prefix, intermediate word, or substring (worst)
- **Locale relevance**: User's locale (highest priority), no locale, or other locales (deprioritized)

The match score uses a 2D model: `Match Score = Match Type × Locale Multiplier`

### 2. Traffic Score

How frequently the location is searched and booked. We propose receiving **raw data** (bookings and vacancies) from the Data team instead of a pre-computed score. This gives Suggestion Service control over the weight formula and allows better integration with the multi-dimensional scoring system.

### 3. Distance Score

How close the location is to the user's location (when geo-coordinates are provided). Uses the Haversine formula with a configurable maximum search radius.

### Final Score

```
Final Score = (Match Score × 0.5) + (Traffic Score × 0.2) + (Distance Score × 0.3)
```

Weights are configurable and normalized when distance is unavailable.

---

## Display Enhancement: bestMatch Attribute

The `/locations` response includes a `bestMatch` attribute showing the actual text that matched the query. White Labels can use this to display the matched text instead of always showing the user's locale, helping users understand why a location appears in results.

Example: User searches "hauptbahnhof" → Display shows "Hamburg Hauptbahnhof" instead of "Hamburg Central Station"

---

## Control & Configuration

This solution can be set as the default behavior for all retailers, but ideally we give this control to individual retailers. This allows them to own their search experience and set parameters according to their expectations (e.g., weight adjustments, maximum radius, feature flags).

---

## Interactive Prototype

### How to Test

1. Download `index-v2.html`
2. Upload to Netlify Drop: https://app.netlify.com/drop
3. Open the generated URL in your browser

### Test Examples

#### Test 1: Empty Query
- **Query**: `""` (empty)
- **Locale**: `en`
- **Action**: Click on "from" field
- **Result**: ![Screenshot](./assets/Screenshot 2026-01-16 at 23.31.30.png)
- **Explanation**: Shows all locations sorted by traffic only, since there's no query to match against.

#### Test 2: "ha" Without Carrier Codes
- **Query**: `"ha"`
- **Locale**: `en`
- **Carrier codes**: `false`
- **Action**: Click "from" field
- **Result**: ![Screenshot](./assets/Screenshot 2026-01-16 at 23.31.45.png)
- **Explanation**: Hamburg and Hanover appear at top because "Ha" matches the beginning of their English names. German stations with "Hauptbahnhof" are deprioritized because matches in other locales have a lower multiplier (see settings: ![Settings](./assets/Screenshot 2026-01-16 at 23.30.26.png)).

#### Test 3: "ha" With Carrier Codes Enabled
- **Query**: `"ha"`
- **Locale**: `en`
- **Carrier codes**: `true`
- **Action**: Click "from" field
- **Result**: ![Screenshot](./assets/Screenshot 2026-01-16 at 23.33.34.png)
- **Explanation**: Hagen Central Station jumps to the top because of an exact match with the KFZ code "HA" used by Deutsche Bahn (carrier-specific).

#### Test 4: Empty Query with Location
- **Query**: `""`
- **Locale**: `en`
- **Location**: `Berlin`
- **Result**: ![Screenshot](./assets/Screenshot 2026-01-16 at 23.35.16.png)
- **Explanation**: The service prioritizes stations nearby Berlin based on geographic distance.

---

## Next Steps

1. Stakeholder review and feedback on this design
2. Validate data pipeline changes with Data team
3. Determine configuration model (universal default vs. retailer-specific)
4. Implementation planning and sprint breakdown
5. Beta deployment with selected retailers
6. Full rollout with monitoring and iteration

---

**Version:** 1.0
**Date:** January 16, 2026
