# Weather-Dashborad-
weather-dashboard/
│
├── index.html
├── style.css
└── script.js
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Weather Dashboard</title>

<link rel="stylesheet" href="style.css">
</head>

<body>

<div class="container">

<h1>🌦 Weather Dashboard</h1>

<div class="search-box">

<input
id="city"
type="text"
placeholder="Enter city name..."
>

<button id="searchBtn">
Search
</button>

</div>

<div id="weather" class="weather-card">

<p>Search for a city.</p>

</div>

</div>

<script src="script.js"></script>

</body>
</html>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{

background:linear-gradient(135deg,#4facfe,#00f2fe);

display:flex;

justify-content:center;

align-items:center;

min-height:100vh;

padding:20px;

}

.container{

background:white;

padding:30px;

border-radius:15px;

box-shadow:0 10px 25px rgba(0,0,0,.2);

width:400px;

max-width:100%;

text-align:center;

}

.search-box{

display:flex;

margin:20px 0;

gap:10px;

}

input{

flex:1;

padding:12px;

font-size:16px;

}

button{

padding:12px 18px;

cursor:pointer;

background:#2196f3;

color:white;

border:none;

border-radius:6px;

}

.weather-card{

margin-top:20px;

padding:20px;

border-radius:10px;

background:#f5f5f5;

}

.weather-card img{

width:90px;

}

.metric{

margin:10px 0;

font-size:18px;

}

.error{

color:red;

font-weight:bold;

}

.loading{

color:#555;

}

@media(max-width:500px){

.search-box{

flex-direction:column;

}

button{

width:100%;

}

}
const API_KEY = "YOUR_API_KEY";

const input = document.getElementById("city");
const searchBtn = document.getElementById("searchBtn");
const weatherDiv = document.getElementById("weather");

async function getWeather(city){

weatherDiv.innerHTML =
"<p class='loading'>Loading...</p>";

try{

const response = await fetch(

`https://api.openweathermap.org/data/2.5/weather?q=${encodeURIComponent(city)}&appid=${API_KEY}&units=metric`

);

if(!response.ok){

throw new Error("City not found");

}

const data = await response.json();

displayWeather(data);

}
catch(error){

weatherDiv.innerHTML =

`<p class="error">${error.message}</p>`;

}

}

function displayWeather(data){

const {

name,

main,

wind,

weather,

sys

} = data;

weatherDiv.innerHTML = `

<h2>${name}, ${sys.country}</h2>

<img
src="https://openweathermap.org/img/wn/${weather[0].icon}@2x.png"
alt="${weather[0].description}"
>

<h3>${weather[0].main}</h3>

<p>${weather[0].description}</p>

<div class="metric">
🌡 Temperature: <strong>${main.temp} °C</strong>
</div>

<div class="metric">
💧 Humidity: <strong>${main.humidity}%</strong>
</div>

<div class="metric">
🌬 Wind Speed: <strong>${wind.speed} m/s</strong>
</div>

<div class="metric">
🤒 Feels Like: <strong>${main.feels_like} °C</strong>
</div>

<div class="metric">
📈 Pressure: <strong>${main.pressure} hPa</strong>
</div>

`;

}

searchBtn.addEventListener("click",()=>{

const city = input.value.trim();

if(city){

getWeather(city);

}

});

input.addEventListener("keypress",(e)=>{

if(e.key==="Enter"){

searchBtn.click();

}

});