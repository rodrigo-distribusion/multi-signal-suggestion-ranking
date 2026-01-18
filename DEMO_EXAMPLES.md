# Search Examples for Video Demo

## Setup Instructions
- **Default Settings**: Match: 0.5, Traffic: 0.2, Distance: 0.3
- **Locale**: English (en)
- **Carrier Code Flag**: OFF (unless specified)

---

## PART 1: THE PROBLEM EXAMPLES

### Example 1: "ha" - The Hauptbahnhof Problem
**Query**: `ha`
**User Location**: None
**Expected Top Results**:
1. Hagen Central Station (Level 1: first word prefix in EN)
2. Hamburg Central Station (Level 1: first word prefix in EN)
3. Hanover Central Station (Level 1: first word prefix in EN)

**What to highlight**:
- "Notice Hamburg, Hanover, Hagen all match on their ENGLISH names"
- "The German word 'Hauptbahnhof' would be Level 7 (substring in middle, other locale)"
- "Without the new ranking, all German Hauptbahnhof stations would flood the results"

---

### Example 2: "ba" - The Bandara Problem
**Query**: `ba`
**User Location**: None
**Expected Top Results**:
1. Barcelona Central Station (Level 1: first word prefix in EN)
2. Basel Central Station (Level 1: first word prefix in EN)
3. Bamberg Station (if exists)

**What to highlight**:
- "Barcelona appears first because it matches in English"
- "London Stansted (Bandara Stansted in Indonesian) is way down the list"
- "Scroll down to show Stansted is there, but ranked Level 7 (other locale)"

---

## PART 2: MATCH QUALITY LEVELS

### Example 3: "ber" - Exact vs Prefix Matching
**Query**: `ber`
**User Location**: None
**Expected Top Results**:
1. Berlin Central Station (Level 1: first word prefix, high traffic)
2. Berlin Airport (Level 1: first word prefix, highest traffic)
3. Bergen Station (if exists, Level 1)

**What to highlight**:
- "All match as first word prefix in English"
- "Berlin Airport beats Berlin Central due to higher traffic score"
- Click log to show: "Berlin Airport traffic: 0.67 vs Berlin Central: 0.52"

---

### Example 4: "berlin" - Exact Match Power
**Query**: `berlin`
**User Location**: None
**Expected Top Results**:
1. Berlin Central Station (Level 0: exact match)
2. Berlin Airport (Level 0: exact match)

**What to highlight**:
- "Both are Level 0: exact matches"
- "Airport still wins due to higher traffic"
- "No intermediate word matches appear because exact matches dominate"

---

### Example 5: "airport" - Intermediate Word Prefix
**Query**: `airport`
**User Location**: None
**Expected Top Results**:
1. Frankfurt Airport (Level 2: intermediate word, high traffic)
2. Munich Airport (Level 2: intermediate word, high traffic)
3. Berlin Airport (Level 2: intermediate word, highest traffic)

**What to highlight**:
- "All are Level 2: intermediate word prefix"
- "Traffic score becomes the tie-breaker"
- "Berlin Airport (3.7M pop) beats Munich (1.56M) beats Frankfurt (790K)"

---

## PART 3: TRAFFIC IMPACT

### Example 6: "m" - Small vs Large Cities
**Query**: `m`
**User Location**: None
**Expected Top Results**:
1. Munich Central Station (Level 1: first word, very high traffic)
2. Milan Central Station (Level 1: first word, high traffic)
3. Mannheim Central Station (Level 1: first word, medium traffic)

**What to highlight**:
- "All match as first word prefix"
- "Munich (1.56M pop, ~3,900 bookings) ranks above Mannheim (310K pop, ~775 bookings)"
- "Traffic score provides natural prioritization by city importance"

---

### Example 7: "fra" - IATA Code Match
**Query**: `fra`
**User Location**: None
**Expected Top Results**:
1. Frankfurt Airport (Level 0: exact code match)
2. Frankfurt Central Station (Level 1: first word prefix)

**What to highlight**:
- "Frankfurt Airport matches the IATA code 'FRA' (exact match)"
- "Level 0 beats Level 1, so airport appears first"
- "This is useful for travel agents and power users"

---

## PART 4: CARRIER CODE FEATURE FLAG

### Example 8: "b" - Carrier Code OFF
**Query**: `b`
**User Location**: None
**Carrier Code Flag**: OFF
**Expected Top Results**:
1. Barcelona Central Station (Level 1: first word prefix)
2. Berlin Central Station (Level 1: first word prefix)
3. Brussels Central Station (Level 1: first word prefix)

**What to highlight**:
- "With carrier codes OFF, we only match on names"
- "Results show cities that START with 'B'"

**Now turn Carrier Code Flag ON**

### Example 8b: "b" - Carrier Code ON
**Query**: `b` (same query)
**User Location**: None
**Carrier Code Flag**: ON
**Expected Top Results**:
1. Berlin Central Station (Level 0: exact carrier code 'B' + high traffic)
2. Barcelona Central Station (Level 1: first word prefix)
3. Brussels Central Station (Level 1: first word prefix)

**What to highlight**:
- "Now Berlin jumps to the top!"
- "It matches the carrier-specific code 'B' (exact match, Level 0)"
- "This is useful for carrier agents who use internal codes"
- "Click log to see: Berlin matched on alternativeIds: {type: 'code', source: 'Carrier', value: 'B'}"

---

### Example 9: "ha" - Carrier Code Impact
**Query**: `ha`
**User Location**: None
**Carrier Code Flag**: ON
**Expected Top Results**:
1. Hagen Central Station (Level 0: exact carrier code 'HA')
2. Hamburg Central Station (Level 1: first word prefix)
3. Hanover Central Station (Level 1: first word prefix)

**What to highlight**:
- "Hagen now has TWO matches: name (Level 1) AND carrier code (Level 0)"
- "System takes the highest score, so Level 0 wins"
- "Hagen moves to the absolute top despite being a small city"

---

## PART 5: DISTANCE IMPACT

### Example 10: "ber" from Munich
**Query**: `ber`
**User Location**: Select "Munich" from dropdown
**Expected Top Results**:
1. Berchtesgaden Station (if exists - close to Munich)
2. Berlin Central Station (504km away, but high traffic)
3. Berlin Airport (504km away, highest traffic)

**What to highlight**:
- "Berchtesgaden is ~100km from Munich"
- "Berlin is ~500km away"
- "Despite Berlin's much higher traffic, proximity matters with 30% distance weight"
- Click log: "Berchtesgaden distance score: 0.90, Berlin distance score: 0.50"

---

### Example 11: Empty Query from Berlin
**Query**: `` (empty)
**User Location**: Select "Berlin" from dropdown
**Expected Top Results**:
1. Berlin Airport (closest + highest traffic)
2. Berlin Central Station (closest + high traffic)
3. Potsdam Central Station (nearby Berlin)

**What to highlight**:
- "Empty query returns top 10 by **traffic and distance only**"
- "Notice match score is **0** - no query matching is performed"
- "Match weight is excluded, only traffic (20%) and distance (30%) weights apply"
- "With location set, nearby stations get boosted"
- "Without location, it becomes 'most popular stations' list"
- "This is useful for 'show me nearby stations' or 'top stations' features"

---

### Example 12: "m" from Hamburg
**Query**: `m`
**User Location**: Select "Hamburg" from dropdown
**Expected Top Results**:
1. Münster Central Station (~120km from Hamburg)
2. Munich Central Station (~500km, but much higher traffic)
3. Mönchengladbach Central Station (~300km away)

**What to highlight**:
- "Münster is close AND matches on 'M'"
- "Munich has 5x higher traffic than Münster but is 4x farther"
- "Distance weight (30%) balances traffic weight (20%)"
- "This creates natural 'nearby results first' behavior"

---

## PART 6: LEVEL SCORE ADJUSTMENT DEMOS

### Example 13: Block Matches in Other Locales
**Setup**: Change Level Scores in Settings:
- Level 4: 0.20 → 0 (first word prefix, other locales)
- Level 7: 0.05 → 0 (substring, other locales)

**Query**: `ba`
**User Locale**: English (en)
**Expected Change**:
- **Before**: London Stansted Airport appears (Level 4 match on "Bandara" in Indonesian)
- **After**: London Stansted completely disappears from results
- Barcelona remains at top (Level 1 match on "Barcelona" in English)

**What to highlight**:
- "Setting a level score to 0 completely EXCLUDES those matches"
- "Even though London has high traffic, it doesn't appear at all"
- "This is useful when you want to block matches in other languages entirely"
- "Good for monolingual markets or strict locale enforcement"

**Alternative Demo:**
Set Levels 3-7 all to 0, then search "hauptbahnhof" - no German stations appear even though they exist!

---

### Example 14: Prioritize Exact Matches Only
**Setup**: Change Level Scores in Settings:
- Level 0: 1.0 (keep)
- Level 1: 0.5 → 0.1 (reduce prefix matches)
- Level 2: 0.4 → 0.05 (reduce intermediate word)
- Level 6: 0.1 → 0.01 (reduce substring)

**Query**: `berlin`
**User Location**: None
**Expected Change**:
- Exact matches dominate completely
- "Berlin Central Station" and "Berlin Airport" appear at top
- Stations with "berlin" in the middle of the name drop significantly

**What to highlight**:
- "With this configuration, only exact matches matter"
- "Useful for precise search scenarios or code-based lookups"
- "Reduces 'fuzzy' matches that might not be what users want"

---

## PART 7: WEIGHT ADJUSTMENT DEMOS

### Example 15: Adjust Weights - Distance Priority
**Setup**: Change weights to Match: 0.4, Traffic: 0.1, Distance: 0.5
**Query**: `b`
**User Location**: Select "Berlin" from dropdown
**Expected Change**:
- Berlin stations dominate (very close)
- Brussels drops in ranking (far away)

**What to highlight**:
- "With 50% distance weight, proximity becomes dominant"
- "Useful for mobile apps where 'near me' is most important"

---

### Example 16: Adjust Weights - Traffic Priority
**Setup**: Change weights to Match: 0.3, Traffic: 0.6, Distance: 0.1
**Query**: `m`
**User Location**: Select "Hamburg" from dropdown
**Expected Change**:
- Munich rises to top (highest traffic)
- Münster drops (lower traffic)

**What to highlight**:
- "With 60% traffic weight, popular stations win"
- "Useful for booking platforms where conversion matters"
- "Distance becomes less important"

---

### Example 17: Adjust Weights - Match Quality Priority
**Setup**: Change weights to Match: 0.7, Traffic: 0.15, Distance: 0.15
**Query**: `berlin hauptbahnhof`
**User Location**: None
**Expected Change**:
- Exact matches dominate completely
- Traffic differences matter less

**What to highlight**:
- "With 70% match weight, relevance is paramount"
- "Useful for precise search scenarios"
- "Smaller stations can compete with major hubs if they match better"

---

## PART 8: EDGE CASES & ADVANCED

### Example 18: Multi-word Query
**Query**: `london stansted`
**User Location**: None
**Expected Top Results**:
1. London Stansted Airport (Level 0: exact match on full name)

**What to highlight**:
- "Multi-word queries work naturally"
- "System finds best match across all identifiers"

---

### Example 19: Code + Name Match
**Query**: `FRA`
**User Location**: None
**Expected Top Results**:
1. Frankfurt Airport (Level 0: exact IATA code match)
2. Freiburg stations might appear (Level 1: first word contains 'Fra')

**What to highlight**:
- "IATA codes take priority (Level 0)"
- "Name matches appear as fallback"
- "Shows multi-identifier search working together"

---

### Example 20: Locale Comparison
**Setup**: Change locale to German (de)
**Query**: `hauptbahnhof`
**Expected Top Results**:
1. Berlin Hauptbahnhof (Level 2: intermediate word in DE + high traffic)
2. Munich Hauptbahnhof (Level 2: intermediate word in DE + high traffic)
3. Hamburg Hauptbahnhof (Level 2: intermediate word in DE + high traffic)

**What to highlight**:
- "In German locale, 'Hauptbahnhof' is now Level 2 (intermediate word, user's locale)"
- "Previously was Level 7 (other locale) in English"
- "Major cities appear first due to traffic tie-breaking"

**Then switch back to English and search again**
- "Same query in English → Level 7 (other locale)"
- "Results are same stations but with lower scores overall"

---

## RECOMMENDED DEMO FLOW

### For 8-minute video:
1. **Example 1** (ha) - Show the problem
2. **Example 2** (ba) - Show the problem
3. **Example 4** (berlin) - Exact match
4. **Example 3** (ber) - Prefix match + traffic
5. **Example 8 & 8b** (b with flag toggle) - Carrier codes
6. **Example 10** (ber from Munich) - Distance impact
7. **Example 13** (level scores adjustment) - Deprioritize other locales
8. **Example 16** (m with weight adjustment) - Traffic weight demo

### For detailed 15-minute video:
Include all examples in order, spending 30-45 seconds on each.

### For 20-minute comprehensive video:
Include all 20 examples with deep dives into:
- Level score adjustments (Examples 13-14)
- Weight adjustments (Examples 15-17)
- Edge cases and locale comparison (Examples 18-20)

### Pro Tips:
- **Keep log panel open** - Click each search to show JSON response
- **Point to scores** - Highlight match_score, traffic_score, distance_score in logs
- **Use annotations** - Add text overlays showing "Level 0", "Level 1", etc.
- **Compare side-by-side** - Use video editing to show before/after with flag toggles
- **Highlight in Content tab** - Show the actual station data for transparency

---

## QUICK REFERENCE: Available Cities in Location Dropdown

The user location dropdown includes:
- **German Cities**: Berlin, Munich, Hamburg, Frankfurt, Cologne, Stuttgart, Düsseldorf, Dortmund, Essen, Leipzig
- **European Cities**: London, Paris, Amsterdam, Brussels, Vienna, Zurich, Prague, Copenhagen, Milan, Barcelona

Simply select a city from the dropdown to test distance-based ranking.
