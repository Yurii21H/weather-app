# 🌤️ WeatherNow — React Weather App

A real-time weather dashboard built with React and the OpenWeatherMap API. Search any city in the world and get instant weather data with a dynamic UI that changes based on weather conditions.

## ✨ Features

- 🔍 Search weather by city name
- 🌡️ Current temperature, feels like, humidity, wind, pressure
- 🎨 Dynamic gradient background that changes with weather conditions
- ⚠️ Error handling for invalid cities or API issues
- ⚡ Demo mode — works without an API key (shows mock data)
- 📱 Responsive design

## 🛠️ Tech Stack

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat&logo=javascript&logoColor=black)
![API](https://img.shields.io/badge/OpenWeatherMap-API-orange?style=flat)

- **React 18** (via CDN)
- **React Hooks** — `useState`, `useCallback`
- **Fetch API** — async data fetching
- **OpenWeatherMap API** — weather data

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/yourusername/weather-app.git
cd weather-app
```

### 2. Get a free API key
1. Go to [openweathermap.org](https://openweathermap.org/api)
2. Sign up for a free account
3. Copy your API key from the dashboard

### 3. Add your API key
Open `index.html` and replace line:
```javascript
const API_KEY = "YOUR_API_KEY_HERE";
```
with your actual key:
```javascript
const API_KEY = "abc123yourkeyhere";
```

### 4. Open in browser
```bash
open index.html
```

> **Note:** Without an API key the app runs in Demo Mode, showing mock weather data.

## 🌈 Weather Themes

| Condition | Background |
|-----------|-----------|
| ☀️ Clear | Gold/Yellow gradient |
| ☁️ Cloudy | Gray/Dark gradient |
| 🌧️ Rain | Blue gradient |
| ⛈️ Thunderstorm | Dark/Charcoal gradient |
| ❄️ Snow | Light Blue/White gradient |

## 📁 Project Structure

```
weather-app/
└── index.html    # Full React app (CDN + inline JSX)
```

## 📄 License

MIT — free to use and modify.

---

Built with ❤️ by **Yurii Hohol** · Belgium 🇧🇪
