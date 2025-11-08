I made mimi project in our college using HTML CSS and JS for checking current and past weather information it might help for check humidity of that area 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Live Weather Dashboard</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: "Poppins", sans-serif;
      background: radial-gradient(circle at top left, #0b1a2b, #09131e 60%);
      color: #fff;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    .wrapper {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      width: 100%;
      max-width: 1100px;
    }

    .card {
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(255, 255, 255, 0.15);
      border-radius: 16px;
      backdrop-filter: blur(12px);
      box-shadow: 0 4px 30px rgba(0, 0, 0, 0.4);
      padding: 20px;
    }

    .left { flex: 1 1 350px; }
    .right { flex: 1 1 400px; }

    h2 {
      font-size: 1.3rem;
      margin-bottom: 10px;
      color: #aad4ff;
    }

    .search-box {
      position: relative;
      display: flex;
      margin-bottom: 20px;
    }

    .search-box input {
      flex: 1;
      padding: 10px 12px;
      border: none;
      border-radius: 8px 0 0 8px;
      outline: none;
      font-size: 14px;
      color: #333;
    }

    .search-box button {
      background: #2196f3;
      color: #fff;
      border: none;
      padding: 0 15px;
      border-radius: 0 8px 8px 0;
      cursor: pointer;
    }

    /* Suggestions dropdown */
    .suggestions {
      position: absolute;
      top: 100%;
      left: 0;
      right: 0;
      background: #fff;
      color: #000;
      border-radius: 0 0 8px 8px;
      max-height: 180px;
      overflow-y: auto;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
      z-index: 10;
    }

    .suggestions li {
      list-style: none;
      padding: 10px 12px;
      cursor: pointer;
      border-bottom: 1px solid #eee;
      font-size: 14px;
    }

    .suggestions li:hover {
      background: #f5f5f5;
    }

    .current-weather { text-align: left; }

    .temp {
      font-size: 3rem;
      font-weight: bold;
      color: #ffd95a;
      margin: 10px 0;
    }

    .small-details {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 15px;
    }

    .detail-box {
      background: rgba(255, 255, 255, 0.08);
      border-radius: 8px;
      padding: 10px;
      flex: 1 1 45%;
      text-align: center;
      font-size: 0.9rem;
    }

    .forecast {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(70px, 1fr));
      gap: 12px;
      margin-top: 10px;
    }

    .day {
      background: rgba(255, 255, 255, 0.08);
      border-radius: 10px;
      padding: 10px;
      text-align: center;
    }

    .day img {
      width: 40px;
      height: 40px;
    }

    .day h4 {
      font-size: 0.9rem;
      margin-bottom: 5px;
      color: #a6d4ff;
    }

    .detail-grid {
      margin-top: 20px;
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }

    .detail-item {
      background: rgba(255, 255, 255, 0.08);
      border-radius: 10px;
      padding: 10px;
      text-align: center;
    }

    .detail-item span {
      display: block;
      font-size: 0.9rem;
      color: #a6d4ff;
      margin-bottom: 4px;
    }

    @media (max-width: 768px) {
      .wrapper { flex-direction: column; }
    }
  </style>
</head>
<body>
  <div class="wrapper">
    <!-- Left Section -->
    <div class="card left">
      <h2>🌤️ Weather Checker</h2>
      <div class="search-box">
        <input type="text" id="cityInput" placeholder="Enter city or ZIP (e.g., Mumbai)" autocomplete="off" />
        <button onclick="getWeather()">Check</button>
        <ul id="suggestions" class="suggestions"></ul>
      </div>
      <div id="weatherData" class="current-weather">
        <p>Enter a city to view weather details...</p>
      </div>
    </div>

    <!-- Right Section -->
    <div class="card right">
      <h2>5-day Forecast</h2>
      <div id="forecast" class="forecast"></div>
      <div id="details" class="detail-grid"></div>
    </div>
  </div>

  <script>
    const apiKey = "f6d5ae7185014bb59bb131843250711";
    const cityInput = document.getElementById("cityInput");
    const suggestionsList = document.getElementById("suggestions");

    // Fetch city suggestions
    cityInput.addEventListener("input", async () => {
      const query = cityInput.value.trim();
      if (query.length < 2) {
        suggestionsList.innerHTML = "";
        return;
      }

      try {
        const res = await fetch(`https://api.weatherapi.com/v1/search.json?key=${apiKey}&q=${query}`);
        const data = await res.json();

        suggestionsList.innerHTML = data
          .map(city => `<li onclick="selectCity('${city.name}, ${city.country}')">${city.name}, ${city.country}</li>`)
          .join("");
      } catch {
        suggestionsList.innerHTML = "";
      }
    });

    // Select suggestion
    function selectCity(name) {
      cityInput.value = name;
      suggestionsList.innerHTML = "";
      getWeather();
    }

    // Fetch weather and forecast
    async function getWeather() {
      const city = cityInput.value.trim();
      if (!city) return alert("Please enter a city!");

      try {
        const res = await fetch(`https://api.weatherapi.com/v1/forecast.json?key=${apiKey}&q=${city}&days=5`);
        const data = await res.json();
        displayWeather(data);
        displayForecast(data);
      } catch (error) {
        document.getElementById("weatherData").innerHTML = `<p>❌ Unable to fetch weather data.</p>`;
      }
    }

    // Display current weather
    function displayWeather(data) {
      const weatherHTML = `
        <h3>${data.location.name}, ${data.location.country}</h3>
        <p>${new Date(data.location.localtime).toLocaleString()}</p>
        <div class="temp">${data.current.temp_c}°C</div>
        <p>${data.current.condition.text}</p>
        <div class="small-details">
          <div class="detail-box">Humidity<br>${data.current.humidity}%</div>
          <div class="detail-box">Wind<br>${data.current.wind_kph} km/h</div>
          <div class="detail-box">Pressure<br>${data.current.pressure_mb} hPa</div>
          <div class="detail-box">Visibility<br>${data.current.vis_km} km</div>
        </div>
      `;
      document.getElementById("weatherData").innerHTML = weatherHTML;

      // Extra details
      const detailsHTML = `
        <div class="detail-item"><span>Sunrise</span>${data.forecast.forecastday[0].astro.sunrise}</div>
        <div class="detail-item"><span>Sunset</span>${data.forecast.forecastday[0].astro.sunset}</div>
        <div class="detail-item"><span>Feels Like</span>${data.current.feelslike_c}°C</div>
        <div class="detail-item"><span>UV Index</span>${data.current.uv}</div>
        <div class="detail-item"><span>Precipitation</span>${data.current.precip_mm} mm</div>
        <div class="detail-item"><span>Cloud</span>${data.current.cloud}%</div>
      `;
      document.getElementById("details").innerHTML = detailsHTML;
    }

    // Display 5-day forecast
    function displayForecast(data) {
      const forecastHTML = data.forecast.forecastday.map(day => `
        <div class="day">
          <h4>${new Date(day.date).toLocaleDateString('en-US', { weekday: 'short' })}</h4>
          <img src="${day.day.condition.icon}" alt="">
          <p>${day.day.maxtemp_c}°C / ${day.day.mintemp_c}°C</p>
        </div>
      `).join('');
      document.getElementById("forecast").innerHTML = forecastHTML;
    }
  </script>
</body>

</html>
