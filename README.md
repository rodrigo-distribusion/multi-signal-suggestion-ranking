# Suggestion Service - Intelligent Ranking Prototype

Interactive prototype demonstrating a multi-dimensional ranking system for location search.

## 🚀 Live Demo

**Try it now:** [View Prototype](https://rodrigo.github.io/dp656-suggest-translations/)

*(Update this URL after deploying to GitHub Pages)*

## 📖 Overview

This prototype demonstrates a new ranking mechanism for the Suggestion Service that addresses the problem of irrelevant search results caused by multilingual matching combined with traffic-based ranking.

### Key Features

- **Multi-dimensional ranking**: Combines match quality, traffic popularity, and geographic proximity
- **2D match scoring**: Separates match type from locale relevance
- **Configurable weights**: Adjust scoring parameters in real-time
- **Feature flags**: Toggle carrier-specific codes and display modes
- **Interactive settings**: Expandable sections for match, traffic, and distance configuration
- **Real-time search**: Test with ~100 German stations

## 🎯 Problem Being Solved

### The "Paddington Case"
Searching "Ca" returns "London Paddington" at the top due to matches in Portuguese ("Estação **Ca**nnon Street") and Vietnamese ("Ga **Ca**nnon Street"), not English.

### The "Hauptbahnhof Case"
Searching "ha" shows multiple German central stations because "Hauptbahnhof" contains "ha", even though English names don't match the query.

## 🧮 How It Works

The ranking system evaluates three dimensions:

1. **Match Score** (50% default weight)
   - Match type: Exact > First word prefix > Intermediate word > Substring
   - Locale relevance: User's locale (1.0x) > Other locales (0.25x)
   - Formula: `Match Score = Match Type × Locale Multiplier`

2. **Traffic Score** (20% default weight)
   - Based on bookings and vacancy searches
   - Normalized 0-1 scale

3. **Distance Score** (30% default weight)
   - Haversine distance calculation
   - Configurable maximum radius

**Final Score**: `(Match × 0.5) + (Traffic × 0.2) + (Distance × 0.3)`

## 🧪 Test Scenarios

### 1. Empty Query (Traffic-based)
- Clear the search box
- Click "from" field
- See results sorted by traffic only

### 2. Search "ha" (English locale)
- Without carrier codes: Hamburg/Hanover appear (English prefix match)
- With carrier codes: Hagen jumps to top (exact code match "HA")

### 3. Location-based Search
- Select a user location (e.g., "Berlin")
- Empty query prioritizes nearby stations

### 4. Display Matched Text
- Enable "Display Matched Text" flag
- Search in other languages to see actual matched text

## 📂 File Structure

- `index.html` - Current production version (8-level system)
- `index-v2.html` - New 2D model prototype ⭐
- `index-backup-8levels.html` - Backup of 8-level system
- `PRODUCT_DESIGN_DOC.md` - Comprehensive design document
- `PRODUCT_DESIGN_DOC_SHORT.md` - Concise version
- `SETTINGS_PREVIEW.md` - Expandable settings design
- `VIDEO_SCRIPT.md` - Demo script
- `assets/` - Screenshots and reference images

## 🎨 Features

### Expandable Settings Panels
- **Match Score**: Configure match types and locale multipliers independently
- **Traffic Score**: Adjust bookings/vacancies weight ratio
- **Distance Score**: Set maximum search radius

### Feature Flags
- **Search by Carrier-Specific Codes**: Include/exclude carrier codes (e.g., KFZ codes)
- **Display Matched Text**: Show actual matched text vs. user's locale

### Search Logging
- View request/response JSON for each search
- Debug scoring breakdown
- Inspect match types and locale classifications

## 🛠️ Local Development

Simply open `index-v2.html` in a web browser. No build process or dependencies required - it's a self-contained HTML file with embedded CSS and JavaScript.

## 📚 Documentation

- [Comprehensive Design Doc](./PRODUCT_DESIGN_DOC.md)
- [Short Design Doc](./PRODUCT_DESIGN_DOC_SHORT.md)
- [Settings Preview](./SETTINGS_PREVIEW.md)
- [Video Script](./VIDEO_SCRIPT.md)

## 🎯 Next Steps

1. Stakeholder review and feedback
2. Beta deployment with selected retailers
3. ElasticSearch implementation
4. Configuration system for retailer-specific tuning
5. Production rollout with monitoring

## 📄 License

Internal prototype for Distribusion stakeholder review.

---

**Version:** 2.0 (2D Model)
**Last Updated:** January 16, 2026
