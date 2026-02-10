# 🌦️ Weather App

A modern, responsive weather application that allows users to search for any city and view real-time weather information. Built using HTML, CSS, and JavaScript, and powered by the OpenWeatherMap API.

---

## ✨ Features

- 🔍 Search weather by city name
- 🌡️ Displays temperature in Celsius
- 💧 Shows humidity levels
- ☁️ Weather description with dynamic emojis
- ⚠️ Error handling for invalid city names
- 🎨 Clean gradient UI with glass-morphism effects
- 📱 Fully responsive design

---

## 🛠️ Tech Stack

### 🚀 Technologies Used

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="40" title="HTML5"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" width="40" title="CSS3"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="40" title="JavaScript"/>
 
 - **OpenWeatherMap API** – Real-time weather data
</p>

---

## 🚀 How It Works

1. User enters a city name
2. App fetches weather data from the OpenWeatherMap API
3. Weather details such as temperature, humidity, and condition are displayed
4. A weather-specific emoji is shown based on current conditions
5. Errors are handled gracefully for invalid or empty inputs

---

## 📂 Project Structure

```
weather-app/
├── index.html
├── style.css
├── script.js
└── README.md
```

---

## 🔑 API Setup

1. Create an account on OpenWeatherMap
2. Generate your API key
3. Replace the API key in script.js

```javascript
const apiKey = "YOUR_API_KEY_HERE";
