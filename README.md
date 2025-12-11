🌦️ Weather Analytics Dashboard — Power BI (API-Based)

This repository contains an end-to-end Weather Analytics Dashboard built entirely in Power BI, using live real-time data fetched from the OpenWeather API.
The project demonstrates how to connect APIs directly to Power BI, clean and transform data using Power Query, and build interactive visuals without using SQL or external databases.

⭐ Project Overview

This project was created to analyze real-time weather conditions across multiple cities.
It showcases a complete automated workflow:

Extract weather data directly from the API

Clean and transform the data using Power Query (M Language)

Build a dynamic data model

Visualize insights using Power BI

Automate dashboard refresh with live data

The .pbix file included in this repository contains the full dashboard.

🧩 Features

✔ Real-time weather monitoring
✔ API integration directly inside Power BI
✔ City-wise weather comparison
✔ AQI & pollution indicators (PM2.5, PM10)
✔ Temperature, humidity & wind analysis
✔ Color-coded AQI indicators using DAX
✔ Auto-refresh capability
✔ Interactive and user-friendly UI

🛠️ Technologies Used
Component	Technology
Data Source	OpenWeather API
Processing	Power Query (M Language)
Modeling	Power BI
Visualization	Power BI
Languages	DAX, M Language
📡 API Integration

Power BI pulls data directly from the OpenWeather API using:

https://api.openweathermap.org/data/2.5/weather?q=<city>&appid=<YOUR_API_KEY>


You can replace <city> and <YOUR_API_KEY> in Power Query to customize your own dataset.

📁 Project Structure
📦 Weather-Analytics-Dashboard
 ┣ 📜 README.md
 ┣ 📊 Weather.pbix           # Power BI dashboard file
 ┗ 📁 assets/                # screenshots (optional)

📊 Dashboard Insights

The dashboard highlights:

Temperature Trends

Humidity Levels

Wind Speed & Direction

Air Quality Index

Pollutant Levels (PM2.5, PM10)

City Rankings

Weather Conditions Summary

AQI colors used:

🟢 Good

🟡 Moderate

🟠 Poor

🔴 Unhealthy
