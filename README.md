# 毛孩日誌 · Cat Health Tracker

iPhone-first cat health tracking PWA.

## Features
- 🍽 Meal logging — multi-food per meal, auto-calc kcal / protein / water from food
- 💧 Water intake — pure drinking + water from wet food, separate logging
- 💩 Waste log — poop (color, consistency, photos) + pee (clumps, diameter, color)
- 📊 Stats — nutrition / water / waste tabs with charts
- 🌐 Bilingual — 繁體中文 / English toggle
- 📱 PWA — add to iPhone home screen for full-screen app experience

## Storage
The app keeps the records in `localStorage`, so it works offline. If you sign in with Google, it also syncs them to a private folder in your own Google Drive. `storage.js` does all reads and writes.

---

## Deploy
A push to `main` runs the tests in GitHub Actions. If they pass, GitHub Pages publishes the app at `cat.joannetca.com`. The domain is in `public/CNAME`.

### Add to iPhone Home Screen
Open `https://cat.joannetca.com` in Safari →
Share button → "Add to Home Screen" → Done
The app opens full-screen, no browser UI.

---

## Local development
```bash
npm install
npm run dev      # open http://localhost:5173
scripts/check    # unit tests and build
```

## File structure
```
cat-tracker/
├── App.jsx                          # Top-level state & routing
├── i18n.js                          # All UI strings (zh + en)
├── storage.js                       # All reads and writes: localStorage and sync
├── drive.js                         # Google Drive requests
├── auth.js                          # Google sign-in
├── utils.js                         # Pure helper functions
├── constants.js                     # Colors, type definitions, sample data
├── styles/main.css                  # All styles
├── components/
│   ├── ui/index.jsx                 # PhotoPicker, PieChart, WeeklyBarChart, Lightbox
│   ├── pages/
│   │   ├── LogHistoryPages.jsx      # LogPage, HistoryPage, LogCard
│   │   └── StatsAndFoodPages.jsx    # StatsPage, FoodDbPage
│   └── modals/
│       ├── AddMealModal.jsx
│       ├── WaterWasteModals.jsx     # AddWaterModal, AddWasteModal
│       └── FoodProfileModals.jsx    # AddFoodModal, ProfileModal
├── index.html
├── manifest.json                    # PWA manifest
├── vite.config.js
└── package.json
```
