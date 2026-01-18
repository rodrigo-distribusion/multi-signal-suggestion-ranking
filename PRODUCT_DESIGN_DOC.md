# Suggestion Service: Intelligent Multi-Dimensional Ranking System

**Product Design Document**

---

## 1. Introduction

### Current State

The Suggestion Service currently provides location search functionality for all Distribusion retailers by querying across:
- **All location name translations** in multiple languages (English, German, French, Spanish, Italian, Portuguese, Dutch, Polish, Indonesian, etc.)
- **Alternative identifiers** including codes (IATA, carrier-specific) and aliases

The ranking system is tightly coupled to the Data team's infrastructure and relies solely on a pre-computed traffic score based on two metrics:
- **Bookings**: Number of `/reservations/create` API calls
- **Vacancies**: Number of `/connections/vacancy` API calls

The current formula is hardcoded as: `Traffic Score = (bookings × 0.9) + (vacancies × 0.1)`

This score is calculated by the Data team, stored in a Google Cloud Storage bucket, and ingested daily by the Suggestion Service. The results are then sorted purely by this traffic metric, with no consideration for match quality or geographic proximity.

---

## 2. Problem Statement

### The Core Issue

While comprehensive multilingual search is a valuable feature, the current approach creates significant usability problems when **matches in non-user locales** are combined with **high traffic scores**, resulting in seemingly irrelevant results appearing at the top.

### Real-World Examples

#### **Case 1: The "Paddington Case"**

A partner reported an issue where searching for **"Ca"** returns **"London Paddington"** as the top result for English-speaking users.

**Root cause:**
- "Paddington" has Portuguese translation: "Estação **Ca**nnon Street de Londres"
- "Paddington" has Vietnamese translation: "Ga **Ca**nnon Street"
- High traffic score (major London station)
- **Result**: Substring match in foreign language + high traffic = top ranking

**User expectation:** Locations starting with "Ca" in English (e.g., Cambridge, Cardiff)

---

#### **Case 2: The "Hauptbahnhof Case"**

One of our White Label retailers trading Deutsche Bahn receives complaints when users search for **"ha"**. The results show multiple central stations, but none have "ha" in their English names:

- Hamburg Central Station
- Hanover Central Station
- Halle Central Station
- Hamm Central Station

**Root cause:**
- German translation: "Hamburg **Ha**uptbahnhof"
- German translation: "Hannover **Ha**uptbahnhof"
- High traffic scores (major German city hubs)
- **Result**: Substring match in German + high traffic = dominates results

**User expectation:** Locations starting with "Ha" in English (e.g., Hagen, Hamburg, Hanover)

**Impact:** Users don't understand why these locations appear, as the displayed text (English names) doesn't contain their search query.

See screenshots: `./assets/case1-en-ha.png`, `./assets/case1-de-ha.png`

---

### Why This Matters

These issues are particularly problematic for:
1. **Retail customers** using White Label search interfaces
2. **Travel agents** searching quickly who need predictable results
3. **Mobile users** with small screens showing only top 3-5 results
4. **Accessibility** - screen readers announce names that don't match what was typed

The current system essentially penalizes **lower-traffic locations with better match quality** in favor of **high-traffic locations with poor match quality** (matches only in foreign languages).

---

## 3. Geographic-Based Suggestions

### Context

While tackling the ranking issue, we identified an opportunity to address another long-standing requirement: **location-based search**.

This feature has been:
- Requested by multiple retailers
- Required for the **NX mobile app** project
- Common in competitor products (Google Maps, Trainline, Omio)

### Proposed Enhancement

When the Suggestion Service receives **geographic coordinates** (latitude/longitude) from the client:
- Nearby stations become **more relevant** in the ranking
- Distance is calculated using the **Haversine formula**
- A **maximum search radius** can be configured (e.g., 500km for regional, 5000km for international)
- Stations beyond the maximum radius are **excluded entirely** from results

### Benefits

**For travelers:**
- Mobile apps can use device GPS to prioritize nearby stations
- "Find station near me" becomes a native feature
- More intuitive for users searching in unfamiliar cities

**For retailers:**
- Improved mobile user experience
- Competitive parity with other travel platforms
- Can be enabled/disabled per retailer

**For performance:**
- ElasticSearch `geo_distance` filter reduces candidate set before scoring
- Improves response time for location-aware searches

---

## 4. Proposed Solution: Multi-Dimensional Ranking

### Overview

We propose a **weight-based ranking system** that evaluates locations across three independent dimensions, then combines them using configurable weights.

### The Three Dimensions

#### **Dimension 1: Match Quality Score (0-1)**

*"How well does the location name/code match the search query?"*

This dimension is calculated using a **2D model**:

**Match Type (4 levels):**
- **Exact Match** (1.0): Query exactly matches name/code
  - Example: "Berlin" → "Berlin"
- **First Word Prefix** (0.5): Query matches start of first word
  - Example: "Ber" → "Berlin"
- **Intermediate Word Prefix** (0.4): Query matches start of middle word
  - Example: "Central" → "Berlin Central Station"
- **Substring** (0.1): Query appears inside a word
  - Example: "lin" → "Berlin"

**Locale Relevance (3 multipliers):**
- **User's Locale** (1.0): Match in the user's language
- **No Locale** (1.0): Codes and aliases without specific locale
- **Other Locales** (0.25): Match in a different language

**Formula:** `Match Score = Match Type Score × Locale Multiplier`

**Example:**
- Query "Ber" matches "Berlin" as **first word prefix** (0.5) in **German** when user locale is English (other locale = 0.25)
- **Match Score = 0.5 × 0.25 = 0.125**

This approach **solves the Paddington and Hauptbahnhof problems** by:
- Giving highest priority to matches in the user's language
- Deprioritizing substring matches (0.1 base score)
- Applying a 4× penalty to matches in other locales (0.25 multiplier)

---

#### **Dimension 2: Traffic Score (0-1)**

*"How frequently is this location searched and booked?"*

Unlike the current system, we propose that the **Suggestion Service calculates this score** using raw data from the Data team.

**Why this change?**
1. **Flexibility**: Suggestion Service can adjust the bookings/vacancies weights without Data team involvement
2. **Consistency**: Traffic score calculation uses the same normalization logic as other dimensions
3. **Configurability**: Retailers can tune the formula if needed

**Data Required from Data Team:**
- Raw **bookings count** per location (monthly)
- Raw **vacancies count** per location (monthly)
- Delivered via existing Google Cloud Storage bucket (daily refresh)

**Calculation:**
```
Raw Traffic = (bookings × 0.9) + (vacancies × 0.1)
Traffic Score = Raw Traffic / Max Raw Traffic across all locations
Result: 0 to 1
```

**Why 0.9/0.1 ratio?**
Based on production data analysis, we see approximately **66 vacancy checks per booking**. Bookings represent actual conversions, so we weight them higher.

**Example:**
- Berlin Central Station: 9,250 bookings, 611,000 vacancies → Traffic Score = 0.87
- Small rural station: 15 bookings, 1,000 vacancies → Traffic Score = 0.02

---

#### **Dimension 3: Distance Score (0-1)**

*"How close is the location to the user's current position?"*

When geographic coordinates are provided by the client, we calculate distance and apply a decay function.

**Calculation:**
```
Distance Score = 1 - (distance_km / max_radius_km)
Result: 0 to 1
```

**Configuration:**
- **Maximum search radius**: Configurable per retailer (default: 1000km)
- Locations beyond max radius are **excluded entirely** (not just scored low)

**Example with max_radius = 1000km:**
- Station 50km away: Distance Score = 1 - (50/1000) = 0.95
- Station 500km away: Distance Score = 1 - (500/1000) = 0.50
- Station 1200km away: Excluded from results

**When no location provided:** Distance weight is redistributed to other dimensions automatically.

---

### Final Score Calculation

**Formula:**
```
Final Score = (Match Score × 0.5) + (Traffic Score × 0.2) + (Distance Score × 0.3)
```

**Default weights:**
- **Match**: 50% - Prioritizes relevance to query
- **Traffic**: 20% - Considers popularity
- **Distance**: 30% - Considers proximity (when available)

**Normalization:** If distance is not available, weights are normalized so Match + Traffic = 100%.

**Why these defaults?**
- Match quality should be the **primary factor** (users expect results to match their query)
- Traffic is a **tiebreaker** for similar match quality
- Distance is **significant but secondary** to match relevance

---

### Solving the Original Problems

#### **Paddington Case - Before vs After**

**Search: "Ca"** (English locale)

| Station | Match Score | Traffic Score | Final Score (before) | Final Score (after) |
|---------|-------------|---------------|---------------------|---------------------|
| Cambridge Station | 1.0 × 1.0 = **1.0** | 0.15 | 0.15 (traffic only) | **0.53** (0.5+0.03) |
| Cardiff Central | 0.5 × 1.0 = **0.5** | 0.20 | 0.20 (traffic only) | **0.29** (0.25+0.04) |
| London Paddington | 0.1 × 0.25 = **0.025** | 0.85 | **0.85** ❌ | 0.18 (0.0125+0.17) |

**Result:** Cambridge and Cardiff now rank above Paddington ✅

---

#### **Hauptbahnhof Case - Before vs After**

**Search: "ha"** (English locale, no carrier codes)

| Station | Match Score | Traffic Score | Final Score (before) | Final Score (after) |
|---------|-------------|---------------|---------------------|---------------------|
| Hagen Central Station | 0.5 × 1.0 = **0.5** | 0.03 | 0.03 (traffic only) | **0.256** (0.25+0.006) |
| Hamburg Central Station | 0.5 × 1.0 = **0.5** | 0.50 | **0.50** ❌ | **0.35** (0.25+0.10) |
| Hamburg Hauptbahnhof (DE) | 0.1 × 0.25 = **0.025** | 0.50 | **0.50** ❌ | 0.11 (0.0125+0.10) |

**Result:** Hagen ranks higher, and when Hamburg appears, it's because of "Ham" prefix match in English, not the German substring ✅

---

## 5. Display: bestMatch Attribute

### The Problem

Even with improved ranking, users may still see results in other languages (when they have good match quality + high traffic). The current approach of always showing the **user's locale name** can cause confusion:

**Example:** User searches "Hauptbahnhof" → sees "Central Station"
- User thinks: *"Why is this appearing? I searched for 'Hauptbahnhof'!"*

### The Solution

The Suggestion Service `/locations` API response includes a new `bestMatch` attribute for each result, containing the **actual text that matched the query**.

**Response structure:**
```json
{
  "locations": [
    {
      "code": "DEHAM",
      "type": "station",
      "countryCode": "DE",
      "names": [
        { "languageCode": "en", "name": "Hamburg Central Station" },
        { "languageCode": "de", "name": "Hamburg Hauptbahnhof" }
      ],
      "score": 0.523,
      "bestMatch": "Hamburg Hauptbahnhof"
    }
  ]
}
```

### White Label Implementation

Retailers can choose their display strategy:

**Option 1: Always user's locale** (current behavior)
```
Hamburg Central Station
```
- Simple, predictable
- May cause confusion for foreign language matches

**Option 2: Show bestMatch** (new option)
```
Hamburg Hauptbahnhof
```
- Clear why the result appears
- User sees exactly what matched

**Option 3: Hybrid approach** (recommended)
```
Hamburg Hauptbahnhof
(Hamburg Central Station)
```
- Shows matched text prominently
- Provides translation for clarity

### Feature Flag

The prototype includes a toggle: **"Display Matched Text Instead of User's Locale"**

When enabled:
- ✅ Shows matched **names** in other locales
- ✅ Shows matched **aliases** (e.g., "São Paulo Airport (GRU)")
- ❌ Does NOT show matched **codes** (keeps readable names)

This gives retailers flexibility to test different UX approaches.

---

## 6. Configuration & Control

### Deployment Models

#### **Model A: Universal Default**
Apply the new ranking system as the default behavior for all retailers.

**Pros:**
- Immediate improvement for all customers
- Consistent experience across White Labels
- No configuration burden

**Cons:**
- One-size-fits-all approach
- May not suit all retailer preferences
- Difficult to rollback for specific customers

---

#### **Model B: Retailer-Configurable** ⭐ **(Recommended)**

Expose ranking parameters as **retailer settings** in our admin system.

**Configurable parameters:**
```json
{
  "suggestion_ranking": {
    "weights": {
      "match": 0.5,
      "traffic": 0.2,
      "distance": 0.3
    },
    "match_config": {
      "match_types": {
        "exact": 1.0,
        "prefix": 0.5,
        "intermediate": 0.4,
        "substring": 0.1
      },
      "locale_multipliers": {
        "user": 1.0,
        "none": 1.0,
        "other": 0.25
      }
    },
    "distance_config": {
      "max_radius_km": 1000
    },
    "feature_flags": {
      "enable_carrier_codes": false,
      "enable_distance_ranking": true
    }
  }
}
```

**Benefits:**
- Retailers can **tune their search experience** to match their brand
- A/B testing at retailer level
- Premium retailers can have custom configurations
- Gradual rollout possible (start with a few retailers, gather feedback)

**Use Cases:**
- **DB White Label**: Lower `locale_multipliers.other` to 0.1 (strongly prefer German matches)
- **FlixBus**: Increase `weights.traffic` to 0.4 (emphasize popular routes)
- **NX Mobile App**: Set `max_radius_km` to 200 (hyper-local search)

---

### Rollout Strategy

**Phase 1: Prototype Validation** (Current)
- Stakeholder demos with interactive prototype
- Gather feedback on default weights
- Validate with real station data

**Phase 2: Beta Retailers** (2 weeks)
- Deploy to 2-3 retailers in staging
- Monitor search analytics (click-through rates, position of selected results)
- Iterate on default settings

**Phase 3: General Availability** (1 week per retailer)
- Gradual rollout to all retailers
- Use Model B (configurable) with sensible defaults
- Retailers inherit default settings but can customize

**Phase 4: Optimization** (Ongoing)
- Analyze search performance metrics per retailer
- Provide recommendations for tuning
- Iterate on algorithm based on real-world data

---

## 7. Interactive Prototype

### How to Test

We've built a **fully functional prototype** that simulates the new ranking system with ~100 German stations.

**Setup Instructions:**

1. **Download** the file: `index-v2.html`
2. **Upload** to Netlify Drop: https://app.netlify.com/drop
3. **Get instant URL** - no installation required!
4. Open in browser and explore

**What you can do:**
- Search for stations with different queries
- Toggle feature flags (carrier codes, display matched text)
- Adjust weight sliders to see ranking changes in real-time
- Change locale (English, German, French, etc.)
- Set user location to see distance-based ranking
- Expand/collapse score sections to see configuration details
- View detailed logs of each search request

---

### Test Scenarios

#### **Scenario 1: Empty Query (Traffic-Based)**

**Setup:**
- Query: `""` (empty)
- Locale: `en`
- Location: Not set
- Click on "From" field

**Expected Result:**

![Empty Query Results](./assets/Screenshot 2026-01-16 at 23.31.30.png)

**What you're seeing:**
- Results sorted **purely by traffic score** (no match score since no query)
- Top results: London Stansted Airport, London Central Station, Berlin Airport
- This is the expected behavior for "show me popular stations"

**Use Case:** User opens dropdown without typing → should see major hubs

---

#### **Scenario 2: "ha" Without Carrier Codes**

**Setup:**
- Query: `"ha"`
- Locale: `en`
- Feature Flag: `search_by_carrier_code = false`
- Click on "From" field

**Expected Result:**

![HA Query Results](./assets/Screenshot 2026-01-16 at 23.31.45.png)

**What you're seeing:**
- **Hamburg Central Station** and **Hanover Central Station** at the top
- English prefix match "Ham", "Han" + high traffic → high ranking
- German stations with "Hauptbahnhof" are deprioritized (other locale multiplier = 0.25)

**Why this works:**

![Settings Screenshot](./assets/Screenshot 2026-01-16 at 23.30.26.png)

The settings show:
- **Other Locales** multiplier = 0.25
- This means German "Hauptbahnhof" matches get 4× penalty
- English prefix matches win despite lower traffic

**Key Insight:** Match quality in user's locale now outweighs traffic score for high-traffic foreign language matches

---

#### **Scenario 3: "ha" With Carrier Codes Enabled**

**Setup:**
- Query: `"ha"`
- Locale: `en`
- Feature Flag: `search_by_carrier_code = true` ✅
- Click on "From" field

**Expected Result:**

![HA with Codes Results](./assets/Screenshot 2026-01-16 at 23.33.34.png)

**What you're seeing:**
- **Hagen Central Station** jumps to the top!
- Match type: `exact` (code "HA")
- Match score: 1.0 × 1.0 (no locale) = 1.0

**Why this works:**
- Deutsche Bahn uses KFZ code "HA" for Hagen
- When carrier codes are enabled, exact code matches get maximum score
- Even though Hagen has low traffic, the exact match dominates

**Use Case:** Travel agents using carrier-specific codes need fast, predictable results

---

#### **Scenario 4: Geographic Search (Empty Query + Location)**

**Setup:**
- Query: `""` (empty)
- Locale: `en`
- Location: `Berlin` (52.52°N, 13.40°E)
- Click on "From" field

**Expected Result:**

![Location-Based Results](./assets/Screenshot 2026-01-16 at 23.35.16.png)

**What you're seeing:**
- **Berlin Airport** and **Berlin Central Station** at the top
- Other nearby stations follow
- Distant high-traffic stations (London, Paris) appear lower or not at all

**Why this works:**
- Distance score weight = 0.3 (30%)
- Traffic score weight = 0.2 (20%) when distance is available
- Weight redistribution: Distance + Traffic = 50% total
- Nearby stations get significant boost

**Use Case:** Mobile app user with GPS enabled → "stations near me"

---

### Exploration Tips

**Try these experiments:**

1. **Adjust Match Weight:**
   - Settings → Match Score Weight → Change from 0.5 to 0.8
   - Notice: Match quality becomes even more important, high-traffic poor matches drop further

2. **Disable Other Locales:**
   - Settings → Match Score (expand) → Locale Relevance → Set "Other Locales" to 0.05
   - Notice: Foreign language matches almost disappear

3. **Change Max Radius:**
   - Settings → Distance Score (expand) → Maximum Search Radius → Set to 200km
   - Notice: With location set to Berlin, Hamburg stations disappear (too far)

4. **Toggle Display Mode:**
   - Settings → Feature Flags → Enable "Display Matched Text"
   - Search "hauptbahnhof" → Notice stations now show "Hamburg Hauptbahnhof" instead of "Hamburg Central Station"

5. **Compare Locales:**
   - Search "hauptbahnhof" with locale = `en` → Low results
   - Change locale to `de` → Notice same query now gets many high-ranking results (user's locale!)

---

## 8. Technical Implementation Notes

### ElasticSearch Compatibility

The proposed ranking system is fully compatible with ElasticSearch:

**Index Structure:**
- Dynamic templates for multilingual names
- `geo_point` field for coordinates
- Pre-computed `traffic_score` field (updated daily)
- Separate fields for `codes.dt` and `codes.carrier`

**Query Construction:**
- Multiple `should` clauses with **boost values** = match type scores
- Conditional inclusion of carrier codes based on feature flag
- `geo_distance` filter for pre-filtering by radius
- `function_score` query with `field_value_factor` for traffic and `gauss` for distance

**Performance:**
- Max radius filtering happens **before scoring** (not after)
- Carrier code filtering happens at **query build time** (not post-processing)
- Traffic scores are **pre-computed** (no runtime calculation)

### Data Pipeline Changes

**Current:**
```
Data Team → Compute traffic score → GCS Bucket → Suggestion Service reads score
```

**Proposed:**
```
Data Team → Export raw bookings/vacancies → GCS Bucket → Suggestion Service computes normalized score
```

**Benefits:**
- Suggestion Service has full control over normalization
- Can adjust bookings/vacancies weights without Data team involvement
- Same bucket location and refresh cadence (daily)

---

## 9. Success Metrics

### Key Performance Indicators

**Search Relevance:**
- **Click position**: Average position of selected result (target: < 3)
- **First click rate**: % of searches where user selects top result (target: > 40%)
- **Abandonment rate**: % of searches with no selection (target: < 5%)

**User Satisfaction:**
- **Support tickets** related to "wrong search results" (target: -80%)
- **Retailer feedback** on search quality (qualitative)
- **A/B test conversion** if deployed gradually

**Performance:**
- **p95 response time**: Should remain < 200ms
- **Cache hit rate**: Monitor ES query cache efficiency
- **Error rate**: < 0.1% for searches

### Before/After Comparison

We'll compare metrics from:
- **1 week before** deployment (baseline)
- **1 week after** deployment (immediate impact)
- **4 weeks after** deployment (sustained improvement)

**Expected improvements:**
- Click position: 4.2 → 2.5
- First click rate: 28% → 45%
- Abandonment rate: 12% → 4%

---

## 10. Risks & Mitigations

### Risk 1: Retailers Prefer Current Behavior

**Mitigation:**
- Use Model B (configurable) to allow rollback per retailer
- Provide "legacy mode" toggle that reverts to traffic-only ranking
- Gather feedback in beta phase before wide rollout

### Risk 2: Performance Degradation

**Mitigation:**
- Load testing with 10,000+ stations and 1000 req/s
- Monitor p95 latency closely during rollout
- ES query optimization (filters before scoring)
- Consider caching for common queries

### Risk 3: Data Team Dependency

**Mitigation:**
- Maintain backward compatibility with current traffic score format
- Implement gradual transition (accept both raw and computed scores)
- Clear documentation and SLA for data delivery

### Risk 4: Unexpected Edge Cases

**Mitigation:**
- Comprehensive testing with real station data
- Beta deployment with 2-3 retailers first
- Feature flags to disable specific components if issues arise
- Detailed logging of scoring breakdown for debugging

---

## 11. Open Questions

1. **Should we apply different defaults for different retailer types?**
   - B2C retailers (FlixBus): Higher match weight?
   - B2B platforms (agents): Higher traffic weight?

2. **How granular should retailer configuration be?**
   - Just weights, or also match type scores?
   - Allow per-country settings within a retailer?

3. **Should we add a "popularity boost" for capital cities or major hubs?**
   - Ensures Berlin, London, Paris always rank well
   - But might override user intent

4. **How do we handle ambiguous queries like "BA"?**
   - Code "BA" or word prefix "Ba..."?
   - Currently: treat as both, highest score wins

5. **Should distance scoring have a decay curve instead of linear?**
   - Current: 500km away = 0.5 score
   - Alternative: Exponential decay (closer stations get bigger advantage)

---

## 12. Next Steps

### Immediate Actions

- [ ] **Stakeholder review** of this design document
- [ ] **Demo prototype** to Product and Engineering leadership
- [ ] **Validate assumptions** with Data team on raw data delivery
- [ ] **Get retailer feedback** on configurable parameters
- [ ] **Finalize default weights** based on prototype testing

### Development Plan

**Sprint 1: Core Algorithm**
- Implement match scoring logic in Suggestion Service
- Update ES query builder with boost values
- Add raw traffic score calculation

**Sprint 2: Geographic Features**
- Implement distance calculation and scoring
- Add max radius filtering
- Test geo_point queries in ES

**Sprint 3: API Changes**
- Add `bestMatch` attribute to response
- Implement feature flags (carrier codes, display mode)
- Update API documentation

**Sprint 4: Configuration**
- Build retailer settings schema
- Create admin UI for configuration
- Implement configuration loading and caching

**Sprint 5: Testing & Rollout**
- Load testing and performance optimization
- Beta deployment to 2-3 retailers
- Full production rollout

---

## 13. Conclusion

The proposed multi-dimensional ranking system addresses critical usability issues in the Suggestion Service while adding powerful new capabilities (geographic search). By combining **match quality**, **popularity**, and **proximity** with configurable weights, we give retailers control over their search experience while maintaining sensible defaults.

The interactive prototype demonstrates that this approach solves the "Paddington" and "Hauptbahnhof" problems while preserving the benefits of high-traffic location discovery. The `bestMatch` attribute provides a path forward for clearer user communication about why results appear.

We recommend **Model B (Retailer-Configurable)** for maximum flexibility and risk mitigation, with a gradual rollout starting with beta retailers.

---

**Document Version:** 1.0
**Last Updated:** January 16, 2026
**Author:** Suggestion Service Team
**Reviewers:** TBD
