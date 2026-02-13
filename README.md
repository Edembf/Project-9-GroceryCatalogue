cat > README.md <<'EOF'
# GroceryCatalogue (FreshMart)

A small Expo React Native demo app showcasing a grocery catalogue with three tabs: `Fruits`, `Vegetables`, and `Dairy`. Items are rendered from in-file arrays and use remote images. Built with Expo + React Navigation for Android / iOS / Web.

## 🚀 Features
- Bottom tab navigation: `Fruits`, `Vegetables`, `Dairy`  
- Item list with image, price and **Add To Cart** button (alert)  
- Shared styling via `navigation/TabNavigator.js` (`brandName` shows **FreshMart**)  
- Works on Android, iOS and Web via Expo

## 🧰 Tech stack
- Expo (~51.0.28) · React 18.2.0 · React Native 0.74.5  
- @react-navigation/bottom-tabs · @react-navigation/native  
- react-native-reanimated, react-native-gesture-handler, safe-area-context

## ▶️ Run locally
1. Install:
   - `npm install` or `yarn`
2. Start Expo:
   - `npm start`
3. Open:
   - Android: `npm run android`
   - iOS: `npm run ios`
   - Web: `npm run web`

## 🔧 Project structure (key files)
- `App.js` — app entry (renders `TabNavigator`)  
- `navigation/TabNavigator.js` — bottom tabs + shared styles (`FreshMart`)  
- `screens/FruitsScreen.js`, `screens/VegetablesScreen.js`, `screens/DairyScreen.js` — item lists & UI  
- `package.json` — scripts & dependencies

## 💡 How it works
- Item data is hard-coded in each screen (`screens/*.js`).  
- `Add To Cart` uses `alert()` (no persistent cart).  
- Images come from remote Unsplash/Pixabay URLs (internet required).

> ⚠️ Note: This is a demo — no backend, no persistence, and no cart state.

## ✅ Suggested improvements
1. Add persistent cart state (Context / Redux / AsyncStorage)  
2. Replace alerts with a real cart screen & checkout flow  
3. Load items from an API or local JSON instead of hard-coded arrays

## 🤝 Contributing
- Edit `screens/*.js` to change catalogue items.  
- Update styles in `navigation/TabNavigator.js`.  
- Open a PR with improvements or bug fixes.

## 📜 License
Repository is currently private (`package.json`). Add a license file if publishing.
EOF