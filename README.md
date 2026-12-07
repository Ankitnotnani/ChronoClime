<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=ChronoClime&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=32&desc=Weather%20intelligence%20with%20ACIS%20activity%20scoring%20%7C%20NASA%20Space%20Apps%202025%20Grand%20Finalist&descAlignY=55&descSize=16"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=800&lines=ChronoClime;Plan%2Bactivities%2Baround%2Bweather;ACIS%2Bactivity%2Brisk%2Bscore%2B1-10;NASA%2BSpace%2BApps%2B2025%2BGrand%2BFinalist" alt="Typing SVG" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ankit-notnani-24b11823a)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ankitnotnani6497@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ankitnotnani/ChronoClime)

</div>

---

## 1. Live URLs

| What | URL | Notes |
|---|---|---|
| Source code | https://github.com/Ankitnotnani/ChronoClime | This repo |
| ESP8266 setup guide | https://github.com/Ankitnotnani/ChronoClime/blob/main/ESP8266_SETUP_GUIDE.md | Hardware gateway steps |
| Google Sheets setup | https://github.com/Ankitnotnani/ChronoClime/blob/main/GOOGLE_SHEETS_SETUP.md | Optional logging |

There is no hosted deployment of this app right now. Run it locally with the steps below (needs a free OpenWeatherMap key).

---

## About the Project

> **NASA Space Apps Challenge 2025, Grand Finalist**

A hyper-local, personalised weather app that goes beyond standard forecasts. ChronoClime uses the **ACIS** (Activity Climate Index Score), a custom 1 to 10 score, to help you plan activities around weather instead of raw numbers.

Built with React + TypeScript + Vite, with an optional **ESP8266 IoT gateway** for hardware-based location input.

---

## What Makes It Different

Standard weather apps tell you it's 28°C and partly cloudy. ChronoClime tells you whether that day is a 9/10 for cycling or a 3/10 for a picnic — and why. It combines temperature, wind, precipitation, humidity, UV, and AQI into a single, activity-specific score, then finds your **Optimal Day** across the forecast window automatically.

---

---

## Features

- **ACIS Scoring** — personalised 1–10 weather suitability score per activity
- **Optimal Day Finder** — automatically identifies the best day for your planned activity
- **Activity Planner** — supports trekking, cycling, photography, beach days, camping, picnics, and more
- **AI Weather Chatbot** — context-aware assistant for weather queries
- **Living Forecast** — animated, real-time forecast with dynamic weather backgrounds
- **ESP8266 IoT Gateway** — optional hardware integration for GPS-based location input
- **Satellite Connection Animation** — visual feedback for IoT data sync
- **Favourites & Notifications** — save locations and receive weather alerts
- **Share** — share forecasts and activity plans

---

---

## Tech Stack

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)

| Layer | Tech |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS |
| Animation | Framer Motion |
| Maps | Leaflet, React-Leaflet |
| Weather data | OpenWeatherMap API |
| AI chatbot | Google Gemini API (`src/services/aiService.ts`) with a built-in rule-based fallback (`src/utils/chatbot.ts`) |
| IoT hardware | ESP8266 (NodeMCU), Arduino sketch |
| Logging | Google Apps Script + Google Sheets (optional) |
| HTTP | Axios |

---

## Project Structure

```
ChronoClime/
├── src/
│   ├── components/         # UI components
│   │   ├── ACISResults     # ACIS score display
│   │   ├── ActivityPlanner # Activity selection & planning
│   │   ├── ChatBot         # AI weather assistant
│   │   ├── DayDetail       # Detailed day view
│   │   ├── ESP8266Status   # IoT connection status
│   │   ├── LivingForecast  # Animated forecast view
│   │   ├── LocationInput   # Location search
│   │   └── ...
│   ├── services/           # API & data services
│   │   ├── weatherService  # OpenWeatherMap integration
│   │   ├── aiService       # AI chatbot service
│   │   ├── esp8266Service  # IoT gateway service
│   │   └── ...
│   └── utils/
│       ├── weatherData     # Data models & ACIS logic
│       └── chatbot         # Chatbot context utilities
├── public/videos/          # Weather background videos
├── esp8266_weather_gateway.ino  # Arduino firmware
├── google-apps-script.js   # Google Sheets sync script
└── ESP8266_SETUP_GUIDE.md  # IoT hardware setup
```

---

---

## Getting Started

### Prerequisites

- Node.js v18+
- npm
- OpenWeatherMap API key (free at [openweathermap.org](https://openweathermap.org/api))
- (Optional) ESP8266 NodeMCU board for IoT mode

### 1. Clone the repo

```bash
git clone https://github.com/Ankitnotnani/ChronoClime.git
cd ChronoClime
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Create a `.env` file in the root directory:

```env
VITE_OPENWEATHER_API_KEY=your_openweathermap_api_key_here
```

> Never commit your `.env` file — it's already in `.gitignore`.

### 4. Run the app

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

---

## ESP8266 IoT Setup (Optional)

ChronoClime supports an ESP8266 NodeMCU as a hardware weather gateway for GPS-based location input.

See **[ESP8266_SETUP_GUIDE.md](./ESP8266_SETUP_GUIDE.md)** for full setup instructions.

Quick overview:
1. Open `esp8266_weather_gateway.ino` in Arduino IDE
2. Update WiFi credentials in the sketch before uploading
3. Upload to your NodeMCU board
4. Update the ESP8266 IP address in `src/services/esp8266Service.ts`
5. Start the webapp — the satellite connection animation will appear

---

---

## Google Sheets Integration (Optional)

ChronoClime can sync weather data to Google Sheets for logging and analysis.

See **[GOOGLE_SHEETS_SETUP.md](./GOOGLE_SHEETS_SETUP.md)** for setup instructions.

---

---

## Build for Production

```bash
npm run build
```

Output goes to the `dist/` folder. Deploy to Vercel, Netlify, or any static host.

---

---

## My Contribution

Built as part of the **NASA Space Apps Challenge 2025** team entry (Grand Finalist). My specific contributions:

- Designed and implemented the **ACIS scoring algorithm** — the core differentiator of the app
- Built the **Activity Planner** component and activity preference system
- Integrated the **OpenWeatherMap API** and weather data pipeline
- Developed the **ESP8266 IoT gateway** integration and satellite animation
- Built the **AI chatbot** service and context-aware weather assistant

---

---

## Team

Built for NASA Space Apps Challenge 2025 by the ChronoClime team, UPES Dehradun.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer"/>

</div>
