# Weather App (React + Vite + MUI)

A clean, beginner‑friendly **weather lookup app** built with **React 19**, **Vite**, and **Material UI**. Enter a city name to fetch real‑time weather and see a responsive info card with temperature, humidity, min/max, and a dynamic hero image that shifts with conditions.

<p align="left">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=000" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=fff" alt="Vite 7" />
  <img src="https://img.shields.io/badge/MUI-7-007FFF?logo=mui&logoColor=fff" alt="MUI 7" />
  <img src="https://img.shields.io/badge/License-MIT-informational" alt="License MIT" />
</p>

---

## ✨ Features

- **City search** with error handling (e.g., invalid city shows a clear message).
- **Live weather** via OpenWeatherMap (metric units).
- **Info card** with: current temperature, feels like, humidity, min/max, and a brief description.
- **Contextual visuals** — background image swaps for hot/cold/rainy/neutral conditions.
- **Responsive UI** using **Material UI** (`TextField`, `Button`, `Card`, `Typography`).
- **Simple state management** with React hooks (`useState`).

---

## 🧱 Tech Stack

- **React** / **React‑DOM**
- **Vite** (development server & build)
- **Material UI** with **@emotion** styling
- **@fontsource/roboto** (recommended for MUI typography)

---


```

**Key components**
- `WeatherApp.jsx`: wraps search and weather info, maintains `WeatherInfo` state (default city: *WonderLand*).
- `SearchBox.jsx`: MUI `TextField` + `Button`; calls OpenWeatherMap with `fetch`; validates input & sets error state.
- `InfoBox.jsx`: MUI `Card` that displays metrics and switches background image by temperature/condition.

---

## ⚙️ Setup

### 1) Prerequisites
- **Node.js 18+** and **npm** (or **pnpm**/**yarn**).

### 2) Install
```bash
npm install
```

### 3) Environment variables (recommended)
Do **not** hardcode API keys. Create a `.env` file in the project root and add:
```bash
VITE_OPENWEATHER_API_KEY=YOUR_KEY_HERE
VITE_OPENWEATHER_BASE_URL=https://api.openweathermap.org/data/2.5
```
Then in `SearchBox.jsx`, read values like:
```js
const API_URL = import.meta.env.VITE_OPENWEATHER_BASE_URL;
const API_KEY = import.meta.env.VITE_OPENWEATHER_API_KEY;
```
> Tip: On Vite, only variables prefixed with `VITE_` are exposed to client code.

### 4) Run (development)
```bash
npm run dev
```
Open the printed local URL (e.g., `http://localhost:5173`).

### 5) Build (production)
```bash
npm run build
npm run preview   # optional: preview the production build locally
```

---

## 🔌 API Endpoint

OpenWeatherMap – Current Weather Data:
```
GET {BASE_URL}/weather?q={CITY}&appid={API_KEY}&units=metric
```
**Response fields used**: `main.temp`, `main.feels_like`, `main.humidity`, `main.temp_min`, `main.temp_max`, `weather[0].main`.

---

## 🧠 How it works

- `SearchBox` triggers `getWeatherInfo()` → `fetch(...)` → parses JSON → maps to an object:
  ```js
  { city, temp, feelslike, tempMin, tempMax, humidity, weather }
  ```
- Parent `WeatherApp` stores that object in state and passes it to `InfoBox`.
- `InfoBox` renders a MUI `Card` and chooses a background image for **hot/cold/rain** ranges.
- Basic error handling: unknown city → error message below the form.

---

## 🧪 Improvements (Roadmap)

- Loading & error states with MUI alert/snackbar.
- Use **@fontsource/roboto** globally (e.g., `import "@fontsource/roboto/400.css"` in `main.jsx`).
- Extract API logic to a utility and add input debouncing.
- Add **GeoLocation** (“Use my location”) and **unit toggle** (°C/°F).
- Persist last searched city in `localStorage`.
- Replace demo Unsplash URLs with your own assets.

---

## 🖼️ Screenshots (optional)

```
[ Add screenshots here: /docs/screenshots/... ]
```

---

## 📝 Scripts

```json
{
  "dev": "vite",
  "build": "vite build",
  "lint": "eslint .",
  "preview": "vite preview"
}
```

Common:
- `npm run dev` → start Vite dev server
- `npm run build` → build for production
- `npm run preview` → preview build
- `npm run lint` → run ESLint

---

## 🔐 Security note

Never commit your real API key. Use `.env` (listed above) and add `.env` to `.gitignore`.

---

## 📄 License

**MIT** for your modifications. Respect any third‑party asset licenses (e.g., images).

---

## 🙋 Support

Open an issue or discussion with your feature ideas or bug reports.

