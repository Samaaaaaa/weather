# weather

A three day weather forecast for any city, using the WeatherAPI service.

![Screenshot](docs/screenshot.jpg)

## What it does

- Search any city by name
- Today plus the next two days, with condition icons
- Humidity, wind speed and wind direction

## Stack

HTML5, CSS3, Bootstrap 5, JavaScript, WeatherAPI

## Live demo

https://samaaaaaa.github.io/weather/

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

The WeatherAPI key lives in one constant at the top of `js/main.js`.

## Status

The WeatherAPI key is a single constant at the top of `js/main.js`:

```js
const WEATHER_API_KEY = "...";
```

It is her own key, restricted to the `samaaaaaaa.github.io` host. If it is revoked, the page still renders but the forecast stays empty and the console shows 401 responses from `api.weatherapi.com`. A fresh key from https://www.weatherapi.com/my/ replaces it.

The app needs no backend; it calls WeatherAPI directly from the browser.
