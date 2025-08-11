
# 🌦 Weather App

A simple and interactive **Weather App** built with **HTML**, **CSS**, and **JavaScript** that fetches real-time weather data from the [OpenWeatherMap API](https://openweathermap.org/).  
You can search for any city in the world to view its current weather, temperature, humidity, and wind speed.


## 🚀 Features
- Search for weather by **city name**.
- Displays:
  - Current temperature (°C)
  - Humidity (%)
  - Wind speed (km/h)
  - City name
- Dynamic weather icons based on real conditions:
  - ☀️ Clear
  - ☁️ Clouds
  - 🌧 Rain
  - 🌦 Drizzle
  - 🌫 Mist
- Error handling for invalid city names.


## 🛠️ Technologies Used
- **HTML5** – Structure of the app.
- **CSS3** – Styling and responsive design.
- **JavaScript (ES6)** – Logic and API calls.
- **OpenWeatherMap API** – Real-time weather data.


## 📂 Project Structure
```

weather-app/
│
├── index.html        # Main HTML file
├── style.css         # Styling
├── script.js         # JavaScript logic
├── img/              # Weather icons & assets
│   ├── clear.png
│   ├── clouds.png
│   ├── drizzle.png
│   ├── humidity.png
│   ├── mist.png
│   ├── rain.png
│   ├── search.png
│   └── wind.png
└── README.md         # Project documentation

````


## ⚙️ Setup and Installation

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/weather-app.git
cd weather-app
````

### 2. Get an OpenWeatherMap API Key

* Sign up at [OpenWeatherMap](https://openweathermap.org/) (free plan available).
* Go to your dashboard → **API Keys** → copy your key.

### 3. Add Your API Key

Open `script.js` and replace the placeholder with your key:

```javascript
const apiKey = "7d5e74e7b112e34001dc87b79a2fc7c3";
```

### 4. Run the App

You can:

* **Option A:** Open `index.html` directly in your browser.
* **Option B (Recommended):** Use VS Code **Live Server** for auto-reload.

  * Install the Live Server extension.
  * Right-click `index.html` → **Open with Live Server**.


## 📜 API Reference

**Endpoint used:**

```
https://api.openweathermap.org/data/2.5/weather
```

**Query parameters:**

* `q` → City name
* `units=metric` → Temperature in Celsius
* `appid` → Your API key

**Example request:**

```
https://api.openweathermap.org/data/2.5/weather?units=metric&q=London&appid=7d5e74e7b112e34001dc87b79a2fc7c3
```


## 📌 How It Works

1. User enters a city name and clicks the search button.
2. `script.js` sends a `fetch` request to the OpenWeatherMap API.
3. If the city exists:

   * The app updates DOM elements with weather data.
   * Displays the correct icon for the weather type.
4. If the city does **not** exist:

   * An error message is displayed.

## 🖼 Weather Icons

Icons are stored locally inside the `img/` folder and are selected dynamically based on `data.weather[0].main` from the API response.



## 🚧 Future Improvements

* Add temperature conversion between °C and °F.
* Show 5-day forecast.
* Display sunrise and sunset times.
* Add geolocation to detect weather for current location.


## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you’d like to change.


## 📜 License

This project is licensed under the **MIT License** — you’re free to use, modify, and distribute it.
