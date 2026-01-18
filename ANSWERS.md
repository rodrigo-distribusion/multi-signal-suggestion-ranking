# Answers to Prompt 15 Questions

## Question 1: If the total weight set by the user doesn't sum to 1.0, what do you do?

**Answer:** The prototype now **normalizes the weights proportionally** during score calculation.

### How it works:
```javascript
// Example: User sets weights that sum to 0.8
// Match: 0.4, Traffic: 0.2, Distance: 0.2 → Total: 0.8

// During calculation, we normalize:
weightLevel = 0.4 / 0.8 = 0.5    (50%)
weightTraffic = 0.2 / 0.8 = 0.25  (25%)
weightDistance = 0.2 / 0.8 = 0.25 (25%)
// Now they sum to 1.0

finalScore = (matchScore × 0.5) + (trafficScore × 0.25) + (distanceScore × 0.25)
```

### Why this approach?
- **User-friendly**: Users don't need to manually adjust to exactly 1.0
- **Preserves intent**: Maintains the relative importance users assign to each factor
- **Prevents confusion**: A sum of 0.8 vs 1.2 still respects the proportions

### Visual feedback:
- Total weight turns **green** when ≈ 1.0
- Total weight turns **red** when ≠ 1.0
- This helps users know they should adjust, but doesn't break functionality

---

## Question 2: When user location is not set, are the remaining two weights adjusted to represent 100%?

**Answer:** Yes! When distance is not available, the prototype **automatically redistributes** the weights.

### How it works:
```javascript
// User sets: Match: 0.5, Traffic: 0.2, Distance: 0.3
// User doesn't provide location (lat/lng)

// We exclude distance weight and normalize the rest:
weightLevel = 0.5 / (0.5 + 0.2) = 0.714   (71.4%)
weightTraffic = 0.2 / (0.5 + 0.2) = 0.286  (28.6%)
weightDistance = 0                         (0%)
// Total: 1.0

finalScore = (matchScore × 0.714) + (trafficScore × 0.286)
```

### Why this approach?
- **Makes sense mathematically**: Can't score based on distance if we don't know user location
- **Fair comparison**: All results scored on the same basis (match + traffic only)
- **Preserves relative importance**: Match is still more important than traffic (0.5 vs 0.2 → 71.4% vs 28.6%)

### Real-world example:
If you search without location:
- Berlin scores: `(match: 0.5 × 0.714) + (traffic: 0.9 × 0.286) = 0.614`
- Hamburg scores: `(match: 0.5 × 0.714) + (traffic: 0.7 × 0.286) = 0.557`
- Berlin wins due to higher traffic

---

## Question 3: Performance-wise, is it better to always query everything and filter afterward, or not query carrier codes from the start?

**Answer:** **Filter from the start** (don't query carrier codes when flag is disabled).

### Performance Comparison:

| Approach | Pros | Cons |
|----------|------|------|
| **Query all, filter after** | Simpler code | More CPU work, more memory, slower |
| **Filter before search** ✅ | Faster, less memory | Slightly more complex logic |

### Why filter from the start is better:

**1. Fewer iterations**
```javascript
// BAD: Query all, filter after
stations.forEach(station => {
    // Check 10 identifiers per station
    // Later: filter out carrier codes
    // Wasted work on 100s of stations
})

// GOOD: Filter before search
stations.forEach(station => {
    // Only check 7 identifiers per station
    // Skip carrier codes entirely
    // Less work upfront
})
```

**2. Better for large datasets**
- If you have 10,000 stations × 10 alternative IDs = 100,000 checks
- Filtering before search reduces to 70,000 checks (30% faster)
- Scales better as dataset grows

**3. Memory efficiency**
- Don't create temporary result objects that get discarded
- Important for client-side JavaScript (browser memory limits)

### Current implementation:
The prototype **already uses the optimal approach** (lines 1457-1465):
```javascript
station.alternativeIds.forEach(aid => {
    if (aid.type === 'code') {
        if (aid.source === 'DT') {
            allCodes.push({ value: aid.value, source: 'DT' });
        } else if (aid.source === 'Carrier' && settings.carrierCodeFlag) {
            // ✅ Only adds carrier codes when flag is enabled
            allCodes.push({ value: aid.value, source: 'Carrier' });
        }
    }
});
```

### In ElasticSearch:
Same principle applies - use query filtering:
```json
{
  "bool": {
    "should": [
      { "terms": { "codes.dt": ["HA", "BER"] } },
      // Only add carrier codes conditionally:
      // If flag enabled: { "terms": { "codes.carrier": ["HA"] } }
    ]
  }
}
```

**Recommendation:** Keep the current approach. It's optimal for performance.

---

## Question 4: How can I put this prototype live to share with stakeholders?

Here are **5 options**, from easiest to most robust:

### Option 1: GitHub Pages (Easiest, Free) ⭐

**Steps:**
1. Create a GitHub repository
2. Push `suggestion-ranking-prototype.html`
3. Rename it to `index.html`
4. Enable GitHub Pages in repository settings
5. Share the URL: `https://yourusername.github.io/repository-name/`

**Pros:**
- ✅ Free
- ✅ Automatic HTTPS
- ✅ Fast (CDN)
- ✅ No account required for viewers

**Cons:**
- ❌ Public by default (can use private repo with GitHub Pro)

**Commands:**
```bash
git init
git add suggestion-ranking-prototype.html
mv suggestion-ranking-prototype.html index.html
git add index.html
git commit -m "Add suggestion ranking prototype"
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main

# Then: Go to Settings > Pages > Select main branch
```

---

### Option 2: Netlify Drop (Super Easy, Free)

**Steps:**
1. Go to https://app.netlify.com/drop
2. Drag and drop your HTML file
3. Get instant URL: `https://random-name.netlify.app/`
4. Optional: Customize domain

**Pros:**
- ✅ Instant deployment (30 seconds)
- ✅ No Git required
- ✅ Free
- ✅ Can password-protect (paid plan)

**Cons:**
- ❌ Random URL unless you customize

---

### Option 3: Vercel (Easy, Free)

**Steps:**
1. Install Vercel CLI: `npm install -g vercel`
2. Run: `vercel`
3. Follow prompts
4. Get URL: `https://your-project.vercel.app/`

**Pros:**
- ✅ Fast deployment
- ✅ Free
- ✅ Automatic HTTPS
- ✅ Can connect to Git

---

### Option 4: Google Cloud Storage (More Control)

**Steps:**
1. Create GCS bucket: `gsutil mb gs://suggestion-ranking-demo`
2. Upload file: `gsutil cp suggestion-ranking-prototype.html gs://suggestion-ranking-demo/index.html`
3. Make public: `gsutil iam ch allUsers:objectViewer gs://suggestion-ranking-demo`
4. Enable website hosting
5. URL: `https://storage.googleapis.com/suggestion-ranking-demo/index.html`

**Pros:**
- ✅ You already use Google Cloud
- ✅ Fine-grained access control
- ✅ Can use custom domain

**Cons:**
- ❌ More setup
- ❌ Costs (minimal for static HTML)

---

### Option 5: Internal Hosting (Most Secure)

If you want to keep it private within Distribusion:

**Steps:**
1. Check if you have an internal static hosting solution
2. Upload the HTML file there
3. Share internal URL with stakeholders

**Pros:**
- ✅ Fully private
- ✅ No external services

**Cons:**
- ❌ Depends on your infrastructure

---

### My Recommendation: **GitHub Pages** or **Netlify Drop**

**For quick demo:**
→ Use **Netlify Drop** (instant, no Git needed)

**For long-term sharing:**
→ Use **GitHub Pages** (version control, easy updates)

Both are free and provide professional URLs you can share immediately.

---

## Summary of Changes Made

1. ✅ **Reverted proportional weight adjustment** - weights don't auto-adjust anymore
2. ✅ **Red/green total weight indicator** - visual feedback for users
3. ✅ **Automatic weight normalization** - proportional adjustment during calculation
4. ✅ **Distance weight handling** - excluded and redistributed when location unavailable
5. ✅ **Optimal carrier code filtering** - already implemented efficiently
6. ✅ **Configurable level scores** - added 8 sliders to adjust scores for each match level
7. ✅ **Population-based traffic** - bookings/vacancies now proportional to city size
8. ✅ **IATA code cleanup** - removed BER from Berlin Central Station, added KFZ code 'B'
9. ✅ **Level score = 0 excludes matches** - setting level to 0 completely removes those matches
10. ✅ **Empty query handling** - returns top stations by traffic/distance only (match score = 0)
11. ✅ **City location dropdown** - replaced lat/lng inputs with easy-to-use city selector

## New Feature: Configurable Level Scores

The prototype now includes a "Level Scores" section in Suggestion Settings where users can adjust the score for each of the 8 match levels independently.

**Important Behavior:**
- Setting a level score to **0** (or < 0.01) will **completely exclude** matches at that level from results
- This works regardless of traffic or distance scores
- Useful for filtering out unwanted match types entirely

**Use Cases:**
- **Block other locales**: Set Levels 3-7 to 0 to completely exclude matches in other languages
- **Exact matches only**: Set Levels 1-7 to 0, keep only Level 0
- **Custom matching behavior**: Fine-tune for specific business requirements

**Example 1: Block "other locale" matches entirely**
```
Level 4: 0.20 → 0  (first word prefix in other locales)
Level 7: 0.05 → 0  (substring in other locales)
```
Result: "ba" query will NOT show "Bandara Stansted" at all (matches in Indonesian)

**Example 2: Exact matches only**
```
Level 0: 1.0  (keep)
Levels 1-7: 0  (exclude all partial matches)
```
Result: Only stations with exact name/code matches appear

This gives you granular control over how different match types affect the final ranking.

The prototype is now ready to share with stakeholders!
