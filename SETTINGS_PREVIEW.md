# Settings Section Preview - Expandable Design

This shows the new structure for the Suggestion > Settings tab based on Prompt 16.

---

## Settings Page Structure

### **1. Match Score Section** (Expandable Box)

**Collapsed:**
```
┌─────────────────────────────────────────────────────┐
│ Match Score Weight                                ▼ │
└─────────────────────────────────────────────────────┘
```

**Expanded:**
```
┌─────────────────────────────────────────────────────┐
│ Match Score Weight                                ▲ │
├─────────────────────────────────────────────────────┤
│                                                      │
│ How well the location name/code matches the search  │
│ query                                                │
│                                                      │
│ ━━━━━━━━━━━━━━━━━━●━━━━━━━━━━━━━━━━━━━ 0.50         │
│                                                      │
│ ──────────────────────────────────────────────────  │
│                                                      │
│ 🔢 Level Scores (Match Quality)                     │
│                                                      │
│ Level 0 (Exact match, user's locale)                │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━●━━ 1.00       │
│ e.g., "Berlin" matches "Berlin"                     │
│                                                      │
│ Level 1 (First word prefix, user's locale)          │
│ ━━━━━━━━━━━━━━━━━●━━━━━━━━━━━━━━━━━━━━━ 0.50        │
│ e.g., "Ber" matches "Berlin"                        │
│                                                      │
│ Level 2 (Intermediate word, user's locale)          │
│ ━━━━━━━━━━━━━━━●━━━━━━━━━━━━━━━━━━━━━━ 0.40         │
│ e.g., "Central" matches "Berlin Central Station"    │
│                                                      │
│ Level 3 (Exact match, other locales)                │
│ ━━━━━━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━━ 0.25          │
│                                                      │
│ Level 4 (First word prefix, other locales)          │
│ ━━━━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 0.20          │
│                                                      │
│ Level 5 (Intermediate word, other locales)          │
│ ━━━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 0.15          │
│                                                      │
│ Level 6 (Substring, user's locale)                  │
│ ━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 0.10          │
│ e.g., "lin" matches "Berlin"                        │
│                                                      │
│ Level 7 (Substring, other locales)                  │
│ ━━●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 0.05          │
│ e.g., "ha" in "Hauptbaanhof" (German)               │
│                                                      │
│ ⚠️ Note: Setting a level to 0 excludes those        │
│    matches completely from results.                 │
└─────────────────────────────────────────────────────┘
```

---

### **2. Traffic Score Section** (Expandable Box)

**Collapsed:**
```
┌─────────────────────────────────────────────────────┐
│ Traffic Score Weight                              ▼ │
└─────────────────────────────────────────────────────┘
```

**Expanded:**
```
┌─────────────────────────────────────────────────────┐
│ Traffic Score Weight                              ▲ │
├─────────────────────────────────────────────────────┤
│                                                      │
│ How frequently the location is searched and booked  │
│                                                      │
│ ━━━━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 0.20         │
│                                                      │
│ ──────────────────────────────────────────────────  │
│                                                      │
│ 📊 Traffic Formula Components                       │
│                                                      │
│ Bookings Weight                                      │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━●━━━ 0.90         │
│ Weight for /reservations/create calls               │
│                                                      │
│ Vacancies Weight                                     │
│ ━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 0.10          │
│ Weight for /connections/vacancy calls               │
│                                                      │
│ Formula: (bookings × 0.90) + (vacancies × 0.10)     │
│ Then normalized to 0-1 scale                        │
│                                                      │
│ 💡 Tip: Bookings are weighted higher because they   │
│    represent actual conversions (ratio 66:1)        │
└─────────────────────────────────────────────────────┘
```

---

### **3. Distance Score Section** (Expandable Box)

**Collapsed:**
```
┌─────────────────────────────────────────────────────┐
│ Distance Score Weight                             ▼ │
└─────────────────────────────────────────────────────┘
```

**Expanded:**
```
┌─────────────────────────────────────────────────────┐
│ Distance Score Weight                             ▲ │
├─────────────────────────────────────────────────────┤
│                                                      │
│ How close the location is to the user's location    │
│                                                      │
│ ━━━━━━━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━ 0.30          │
│                                                      │
│ ──────────────────────────────────────────────────  │
│                                                      │
│ 🌍 Distance Settings                                │
│                                                      │
│ Maximum Search Radius (km)                          │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━●━━━ 1000 km      │
│ Locations beyond this distance are excluded         │
│                                                      │
│ Formula: distance_score = 1 - (distance / max)      │
│ (using Haversine formula)                           │
│                                                      │
│ 💡 Tip: Set to 500km for regional searches,         │
│    5000km for international searches                │
└─────────────────────────────────────────────────────┘
```

---

### **4. Total Weight Display** (Always visible after score sections)

```
Total Weight: 1.00 ✓ (green if ≈1.0, red if ≠1.0)
```

---

### **5. Feature Flags** (Always visible at bottom)

```
┌─────────────────────────────────────────────────────┐
│ ⚙️ Feature Flags                                    │
├─────────────────────────────────────────────────────┤
│                                                      │
│ ☐ Search by Carrier-Specific Codes                  │
│    When enabled, carrier codes (e.g., KFZ codes)    │
│    will be included in search results               │
│                                                      │
└─────────────────────────────────────────────────────┘
```

---

## Interaction Flow

### Initial State
- All three score boxes are **collapsed**
- Shows only: Title + Expand arrow (▼)
- No sliders or descriptions visible until expanded
- Total weight displayed after the three boxes
- Feature flags at bottom

### Click to Expand
- Click on "Match Score Weight" header → expands to show:
  - Description
  - Main weight slider (0.50)
  - Divider
  - 8 level sliders with explanations
- Click on "Traffic Score Weight" header → expands to show:
  - Description
  - Main weight slider (0.20)
  - Divider
  - Bookings/vacancies weight sliders
- Click on "Distance Score Weight" header → expands to show:
  - Description
  - Main weight slider (0.30)
  - Divider
  - Maximum radius slider
- Click header again → collapses back (▼)

### Multiple Sections Open
- User can have multiple sections expanded simultaneously
- Example: Expand Match + Traffic at the same time to compare settings

---

## Key Changes from Current Design

### ✅ **Better Organization**
- **Before**: All sliders in one long page (hard to navigate)
- **After**: Organized into collapsible sections (clean, scannable)

### ✅ **Configurability Added**
1. **Traffic Score**:
   - **Before**: Hardcoded `0.9 × bookings + 0.1 × vacancies`
   - **After**: User can adjust bookings/vacancies weights dynamically

2. **Distance Score**:
   - **Before**: No radius limit, all stations included
   - **After**: User can set max radius (e.g., 500km) to exclude distant stations

### ✅ **Visual Hierarchy**
- Main weight sliders separated from detail sliders
- Clear dividers between sections
- Icons for quick identification

### ✅ **Discoverability**
- Collapsed state shows current weight value
- Users see "what's configurable" without clutter
- Can drill down into details when needed

---

## Tab Order (Changed)

**Old Order**: Schema → Data → Settings → Doc
**New Order**: **Settings** → Doc → Schema → Data

Settings is now the first tab since it's the primary configuration interface.

---

## Technical Implementation

### Settings Object Updates
```javascript
const settings = {
    weights: {
        level: 0.5,      // Match score weight
        traffic: 0.2,    // Traffic score weight
        distance: 0.3    // Distance score weight
    },
    levelScores: {
        0: 1.0,          // Exact match, user's locale
        1: 0.5,          // First word prefix, user's locale
        // ... (8 levels total)
    },
    trafficWeights: {
        bookings: 0.9,   // NEW: Configurable bookings weight
        vacancies: 0.1   // NEW: Configurable vacancies weight
    },
    maxRadius: 1000,     // NEW: Maximum search radius in km
    carrierCodeFlag: false
};
```

### Calculation Changes

**Traffic Score (Updated)**:
```javascript
function calculateTrafficScore(station) {
    const raw = (station.bookings × settings.trafficWeights.bookings) +
                (station.vacancies × settings.trafficWeights.vacancies);
    const maxRaw = Math.max(...stations.map(s =>
        (s.bookings × settings.trafficWeights.bookings) +
        (s.vacancies × settings.trafficWeights.vacancies)
    ));
    return raw / maxRaw;
}
```

**Distance Filtering (New)**:
```javascript
// In searchLocations function
if (userLat && userLng) {
    distance = calculateDistance(userLat, userLng, station.lat, station.lng);

    // Exclude stations beyond max radius
    if (distance > settings.maxRadius) {
        return; // Skip this station
    }

    distanceScore = Math.max(0, 1 - (distance / settings.maxRadius));
}
```

---

## Benefits

### For Users
- ✅ Cleaner, less overwhelming interface
- ✅ Only see details when needed
- ✅ Understand what each section controls at a glance
- ✅ More powerful configuration options

### For Demos
- ✅ Can focus on one aspect at a time (e.g., "Let me show you match scoring...")
- ✅ Easier to explain: "These three boxes control the three factors"
- ✅ Professional, polished appearance

### For Stakeholders
- ✅ See that the system is flexible and configurable
- ✅ Understand the formula components clearly
- ✅ Can experiment with different scenarios easily

---

## Example Use Cases

### Use Case 1: "Exact Matches Only" Configuration
1. Expand **Match Score** section
2. Keep Level 0 at 1.0
3. Set Levels 1-7 to 0
4. Result: Only exact matches appear

### Use Case 2: "Block Other Locales"
1. Expand **Match Score** section
2. Set Levels 3-7 (other locales) to 0
3. Result: No matches in foreign languages

### Use Case 3: "Prioritize Bookings Over Searches"
1. Expand **Traffic Score** section
2. Increase Bookings weight to 0.95
3. Decrease Vacancies weight to 0.05
4. Result: Actual conversions matter more

### Use Case 4: "Regional Search Only"
1. Expand **Distance Score** section
2. Set Max Radius to 200km
3. Result: Only nearby stations appear (perfect for local apps)

---

Would you like me to proceed with implementing this design?
