# Video Script: Suggestion Service Ranking Mechanism Design

## Duration: ~8-10 minutes

---

## 1. INTRODUCTION (30 seconds)

**[Screen: Title slide with "Suggestion Service: Intelligent Ranking Mechanism"]**

Hi everyone! Today I'm going to walk you through the design of our new intelligent ranking mechanism for the Suggestion Service. This design solves a critical problem we've been facing: irrelevant search results due to multi-language matching.

Let's dive in.

---

## 2. THE PROBLEM (1 minute)

**[Screen: Show White Label search interface]**

First, let me show you the problem we're trying to solve.

**[Type "ha" in the search box]**

When a user types "ha" in English, our current system returns all these German Hauptbahnhof stations at the top:
- Hamburg Hauptbahnhof
- Hanover Hauptbahnhof
- Halle Hauptbahnhof

Why? Because "Hauptbahnhof" contains "ha" in German.

**[Type "ba" in the search box]**

Another example: when typing "ba", London Stansted Airport appears at the top. Why? Because its Indonesian translation is "Bandara Stansted" which starts with "ba".

**[Screen: Highlight the problem]**

The issue is clear: **we're matching against ALL translations, regardless of the user's locale**. This creates a terrible user experience.

---

## 3. THE SOLUTION APPROACH (1 minute)

**[Screen: Navigate to Suggestion > Doc tab]**

Our solution has three key components:

**1. Match Quality Scoring**
We rank matches based on HOW they match:
- Exact match (best)
- First word prefix
- Intermediate word prefix
- Substring in the middle (worst)

**2. Locale Relevance**
We prioritize matches in the user's locale over other languages.

**3. Combined Scoring**
We combine match quality with two other factors:
- **Traffic Score**: How popular is this location?
- **Distance Score**: How close is it to the user?

Let me show you each component.

---

## 4. MATCH QUALITY - THE 8 LEVELS (2 minutes)

**[Screen: Show the level breakdown]**

We've designed an 8-level scoring system that combines match type and locale relevance:

**Top Priority - User's Locale:**
- **Level 0**: Exact match → Score 1.0
- **Level 1**: First word prefix → Score 0.5
- **Level 2**: Intermediate word prefix → Score 0.4
- **Level 6**: Substring in middle → Score 0.1

**Lower Priority - Other Locales:**
- **Level 3**: Exact match → Score 0.25
- **Level 4**: First word prefix → Score 0.2
- **Level 5**: Intermediate word prefix → Score 0.15
- **Level 7**: Substring in middle → Score 0.05

**[Screen: Show example with "ha"]**

Let's see this in action with our "ha" example:

**For an English user:**
- **Hagen** (Level 1: first word prefix in EN) → Score 0.5
- **Hamburg Hauptbahnhof** (Level 7: substring in DE) → Score 0.05

**Hagen now ranks 10x higher!** This is exactly what we want.

**[Type "ba" and show results]**

With "ba":
- **Barcelona** (Level 1: first word prefix in EN) → Score 0.5
- **Bandara Stansted** (Level 7: substring in ID) → Score 0.05

Barcelona wins!

---

## 5. IDENTIFIERS - WHAT WE SEARCH (1 minute)

**[Screen: Navigate to Content tab, show a station]**

Each location has multiple identifiers:

**Names** (with locale):
- English: "Berlin Central Station"
- German: "Berlin Hauptbahnhof"

**Codes** (no locale):
- IATA codes: "BER", "FRA", "MUC"
- Carrier codes: "B" for Berlin, "HA" for Hagen

**Aliases** (no locale):
- Alternative names: "Berlin Hbf"

**[Screen: Highlight carrier code flag in Settings]**

Important: **Carrier-specific codes** are only queried when a feature flag is enabled. Why? Because codes like "B" for Berlin only make sense to carrier agents, not regular users.

---

## 6. TRAFFIC SCORE (1 minute)

**[Screen: Show traffic data in Content tab]**

The second factor is **location popularity** based on actual usage data.

**[Point to Bookings and Vacancies columns]**

We collect two metrics:
- **Bookings**: /reservations/confirm calls
- **Vacancies**: /connections/vacancy calls

**Formula:**
```
Traffic Score = (bookings × 0.9 + vacancies × 0.1) / max_traffic
Result: 0 to 1
```

**[Show comparison]**

Notice how Berlin has:
- ~9,250 bookings/month
- ~611,000 vacancies/month

While Hagen has:
- ~475 bookings/month
- ~31,000 vacancies/month

**Berlin's traffic score is much higher**, which helps it rank above smaller cities when match quality is similar.

**[Screen: Show realistic ratio]**

The data follows real-world patterns: for every booking, there are approximately **66 vacancy checks**. This is based on actual production data.

---

## 7. DISTANCE SCORE (1 minute)

**[Screen: Show White Label search with location dropdown]**

The third factor is **geographic proximity**.

**[Select "Munich" from the location dropdown]**

When users provide their location, we calculate the distance to each station using the Haversine formula.

**[Type "ber" in search]**

Results now show:
- **Berchtesgaden** (60km from Munich) ranks high
- **Berlin** (500km away) ranks lower

Even though Berlin has much higher traffic, Berchtesgaden wins because it's closer.

**Formula:**
```
Distance Score = 1 - (distance / 1000km)
Result: 0 to 1
```

**Note:** When no location is provided, distance is excluded from scoring.

---

## 8. FINAL SCORE - WEIGHTED COMBINATION (2 minutes)

**[Screen: Navigate to Suggestion > Settings]**

Now we combine all three factors using configurable weights:

**Default weights:**
- **Match Score**: 0.5 (50%)
- **Traffic Score**: 0.2 (20%)
- **Distance Score**: 0.3 (30%)

**[Show the sliders]**

These are adjustable! Different use cases might need different weights:
- **For general users**: Higher match weight, lower traffic
- **For booking agents**: Higher traffic weight
- **For mobile apps**: Higher distance weight

**[Adjust sliders and show total weight indicator]**

The system automatically normalizes weights during calculation, so they don't need to sum exactly to 1.0. But we show a visual indicator:
- **Green**: Weights sum to ~1.0 ✓
- **Red**: Weights need adjustment ⚠

**[Scroll down to Level Scores section]**

But that's not all! You can also adjust the individual level scores:

**[Show level score sliders]**

Each of the 8 match levels has a configurable score from 0.0 to 1.0:
- **Level 0**: Exact match (default 1.0)
- **Level 1**: First word prefix (default 0.5)
- Down to **Level 7**: Substring in other locale (default 0.05)

**[Adjust Level 3-7 to lower values]**

For example, if you want to strongly deprioritize matches in other locales, just lower Levels 3-7:
- Level 3: 0.25 → 0.05
- Level 4: 0.20 → 0.03
- Level 7: 0.05 → 0.01

**Final Formula:**
```
Match Score = Level Score (from settings)
Final Score = (Match Score × 0.5) +
              (Traffic Score × 0.2) +
              (Distance Score × 0.3)
```

---

## 9. DEMO - SEE IT IN ACTION (1.5 minutes)

**[Screen: White Label search]**

Let me demonstrate the complete flow:

**Example 1: "ha" without location**

**[Type "ha", show results and log]**

1. **Hagen** appears first:
   - Match: 0.5 (first word prefix, EN)
   - Traffic: 0.03 (small city)
   - Distance: 0 (no location)
   - **Final: 0.256**

2. **Hamburg** appears second:
   - Match: 0.5 (first word prefix, EN)
   - Traffic: 0.11 (larger city)
   - Distance: 0
   - **Final: 0.272**

**[Click log entry to show JSON response]**

You can see the complete breakdown in the response structure.

**Example 2: "berl" with Munich location**

**[Select "Munich" from location dropdown, type "berl"]**

Results:
1. **Berlin Central Station**:
   - Match: 0.5 (prefix in EN)
   - Traffic: 0.52 (very high)
   - Distance: 0.46 (500km away)
   - **Final: 0.491**

2. **Berlin Airport**:
   - Match: 0.5 (prefix in EN)
   - Traffic: 0.67 (highest)
   - Distance: 0.46
   - **Final: 0.521**

**Berlin Airport wins due to higher traffic!**

---

## 10. ELASTICSEARCH IMPLEMENTATION (45 seconds)

**[Screen: Navigate to Suggestion > Schema]**

This design is fully compatible with ElasticSearch.

**[Scroll through schema]**

Key features:
- **Dynamic templates** for names and aliases
- **Autocomplete analyzer** for prefix matching
- **geo_point** field for distance calculations
- **Pre-computed traffic scores** stored in the index

**[Navigate to Data tab]**

Each document follows this structure. Click any station to see the full JSON that would be indexed.

---

## 11. DATA FLOW (30 seconds)

**[Screen: Show diagram or describe]**

Here's how data flows through the system:

1. **Daily job** reads raw bookings/vacancies from Google Bucket
2. **Score calculation** computes normalized traffic scores
3. **Index update** pushes to ElasticSearch
4. **Search time**:
   - Match score calculated by ES query
   - Distance calculated in real-time (if location provided)
   - Final score combines all three factors

---

## 12. BENEFITS & IMPACT (45 seconds)

**[Screen: Summary slide]**

Let's recap the benefits:

**✓ Solves locale mismatch problem**
- English users no longer see irrelevant German matches at the top

**✓ Intelligent, multi-factor ranking**
- Match quality + Popularity + Proximity

**✓ Configurable weights**
- Adaptable to different use cases

**✓ Performance optimized**
- Carrier codes filtered before search (not after)
- Pre-computed traffic scores
- Efficient ES queries

**✓ Scalable**
- Works with 100+ stations, ready for 10,000+

---

## 13. NEXT STEPS (30 seconds)

**[Screen: Next steps slide]**

To move forward:

1. **Review & feedback** on the ranking logic
2. **Approve weight defaults** (currently 0.5 / 0.2 / 0.3)
3. **Test with production data** using this prototype
4. **Implementation planning**:
   - Update ES schema
   - Modify search query logic
   - Implement traffic score calculation
   - Deploy feature flag for carrier codes

---

## 14. CLOSING (15 seconds)

**[Screen: Thank you slide]**

That's the complete design! This prototype is interactive, so feel free to explore and test with different queries, locations, and weight configurations.

The prototype is available at [URL] and the full documentation is in the repository.

Thank you! Questions?

---

## APPENDIX: OPTIONAL SECTIONS

### If asked about edge cases:

**Empty query handling:**
- When q="", returns top 10 by **traffic and distance only**
- Match score is set to 0 (no text matching performed)
- Match weight is excluded from final score calculation
- If location provided: ranks by traffic + distance
- If no location: ranks by traffic only (most popular stations)

**Multiple matches per location:**
- System takes the HIGHEST score
- Example: If "Berlin" matches both as exact (1.0) and prefix (0.5), we use 1.0

**Weight redistribution:**
- If no location provided, distance weight is excluded
- Remaining weights normalized: Match and Traffic split the 100%

### If asked about alternatives considered:

**Why not boost/penalty approach?**
- Harder to balance, less predictable
- Weighted combination is more transparent

**Why normalize 0-1 instead of different scales?**
- Makes weights intuitive (percentages)
- Easier to explain to stakeholders
- Prevents one factor from dominating

**Why 8 levels vs. continuous scoring?**
- Simpler to implement in ES
- Easier to debug and explain
- Clear priority hierarchy
