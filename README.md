# Weather App

Search for a city and see its current weather.

**[Live demo](https://whitherappmtma.netlify.app)**

![Live weather for Gaza](screenshots/preview-1.jpg)

## Features

- Current temperature in °C, humidity and wind speed
- Icon that changes with the weather
- Shows Gaza by default

## How to use

1. Type a city name in the search box
2. Click the search button

## Run it locally

```bash
git clone https://github.com/Mtma2004/wither-app.git
cd wither-app
npx serve .
```

Then open the address printed in the terminal. A local server is needed here (opening `index.html` directly will not work), because the files are loaded from absolute paths.

> This repository holds the production build of the app. An internet connection is needed to load the weather.

## Built with

React, OpenWeatherMap API, Font Awesome
