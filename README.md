# AIRINTEL - AI DRIVEN QUALITY FORECASTING FOR BUSINESS
**Accenture Challenge - LUISS GUIDO CARLI**

## The problem 
A lot of environmental data already exists, but most companies don't use it to make decisions. We wanted to close the gap between *having* the data and *using* it

## What we built
A forecasting model that predicts pollution levels (PM10, PM2.5, NO₂) and classifies them into three simple risk levels: **Healthy**, **Warning** and **Critical**

These predictions feed a **"Traffic Light" decision system** for logistics teams:
❤️  **Red line (41.9 µg/m³):** critical limit. The system sends a "Divert" order to keep heavy trucks out of the city centre
🧡  **Orange line (30 µg/m³):** early warning. Pollution starts to accelerate here, so teams can reorganise ahead of time
💚 **Green window:** low-pollution hours for heavy-duty operations

## Data
- **Historical:** about 10 years of air quality data from [OpenAQ](https://openaq.org) (over 3.4 million records)
- **Real-time:** [Open-Meteo](https://open-meteo.com) air quality API (Copernicus model, 11 km resolution, hourly updates)
- **Weather:** temperature, humidity, wind speed, precipitation

Raw data not included cause of its size

## Method
1. **Data preparation:** removed missing values, fixed date and time formats, merged pollution and weather data.
2. **Feature engineering:**
   - Time: hour of day, day of week, month, season
   - Weather: temperature, humidity, wind speed, precipitation
   - Location: latitude, longitude, city
   - Lag variables: pollution 1 hour and 24 hours earlier
3. **Models:** Random Forest and XGBoost. Both performed well. **XGBoost** was chosen because it gave a slightly better overall fit
4. **Hybrid real-time system:** live data from Open-Meteo, with XGBoost filling the gaps when the live stream is interrupted

   ## Importance outcome/results
- **97.19% Trust Score** on data reliability
- The forecast stays close to actual values as conditions change. In Bari, it tracked a peak of 43.9 µg/m³ on a Friday morning and a drop to 19.0 µg/m³ on a Saturday evening
- Wind matters as much as traffic: Bari crossed the red line while Rome stayed orange, even though Rome has more traffic
- **Target:** 15% improvement in operational efficiency through fewer fines, less fuel and less time in traffic

## Business Application 
1. Sustainability: smarter routes and delivery timing
2. Quick decisions: switching to low-emission vehicles on high-risk days
3. Warehouse and data centre location planning
4. ESG and sustainability reporting

## Files
- `Accentureproject.ipynb`= full code, from data cleaning to models and charts
- `Accenture Presentation`=presentation slides

## Tools
Python · pandas · scikit-learn · XGBoost · OpenAQ API · Open-Meteo API · matplotlib


- `Accenture_group_13_project.ipynb`: full code, from data cleaning to models and charts
- `Accenture_-_Group_13.pdf`: presentation slides

## Tools
Python · pandas · scikit-learn · XGBoost · OpenAQ API · Open-Meteo API · matplotlib

