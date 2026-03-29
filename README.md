# Ahmed Fitness App

Personal training, nutrition, fasting & weight tracking PWA.

## Features
- **Training Plans**: 3 phases (Adaptation → Build → Peak), all exercises with per-set weights, Technogym machine names, YouTube tutorial links
- **Nutrition**: Training day / Rest day meal plans with Spanish supermarket prices (Mercadona, Lidl, DIA)
- **Meal Prep**: Sunday shopping list with exact costs
- **Weight Tracker**: Chart + history with localStorage persistence
- **Fasting Schedule**: 16:8 protocol with daily timeline
- **Supplements**: Dosage, timing, and notes
- **Notifications**: Browser reminders for meals, training, supplements
- **Offline**: Service worker caches the app for offline use

## Setup

### GitHub Pages (recommended)
1. Push this repo to GitHub
2. Go to Settings → Pages → Source: `main` branch, `/ (root)`
3. Your app will be live at `https://yourusername.github.io/ahmed-fitness-app/`

### Hermit (Android)
1. Install [Hermit](https://play.google.com/store/apps/details?id=com.nicefact.nicefact) from Play Store
2. Create new Lite App → paste your GitHub Pages URL
3. Enable notifications when prompted

### Local
Just open `index.html` in any browser.

## Tech
- Single HTML file, no build tools, no dependencies
- Vanilla JS, CSS variables, localStorage
- PWA with service worker for offline support
- ~500 lines total
