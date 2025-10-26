<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <title>Hava Durumu</title>
  <style>
    body { font-family: sans-serif; text-align: center; margin-top: 50px; }
    input, button { padding: 10px; font-size: 1.1em; }
    .weather { margin-top: 30px; font-size: 1.5em; }
  </style>
</head>
<body>
  <h1>Hava Durumu</h>  
  <input type="text" id="city" placeholder="Şehir gir (örn: Istanbul)" />
  <button onclick="getWeather()">Ara</button>
  <div class="weather" id="result"></div>

  <script>
    async function getWeather() {
      const city = document.getElementById('city').value;
      const apiKey = 'YOUR_API_KEY'; // Ücretsiz: https://openweathermap.org/api
      const url = `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric&lang=tr`;
      
      try {
        const res = await fetch(url);
        const data = await res.json();
        if (data.cod === 200) {
          document.getElementById('result').innerHTML = `
            <h2>${data.name}</h2>
            <p>${Math.round(data.main.temp)}°C</p>
            <p>${data.weather[0].description}</p>
          `;
        } else {
          document.getElementById('result').innerHTML = '<p>Şehir bulunamadı!</p>';
        }
      } catch {
        document.getElementById('result').innerHTML = '<p>Bağlantı hatası.</p>';
      }
    }
  </script>
</body>
</html>
