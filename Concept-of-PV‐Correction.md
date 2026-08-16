# Correcting forecast data by own produced data

This shows the open-meteo forecast and my produced data at home.

Especially at evening the neighbors house produces some shadow that reduces my power compared to the forecast.

<img width="1239" height="530" alt="grafik" src="https://github.com/user-attachments/assets/52cd890e-9608-46f4-9dbe-6270e121baea" />



# Correction factor

A correction factor can be calculated and clamped between 0 and 1:

c = clamp(P_real / P_forecast, 0, 1)

If we transfer the datetime into the sun angles we can view the correction factor as function of the sun-angles.

<img width="887" height="845" alt="grafik" src="https://github.com/user-attachments/assets/efbd222c-c9f7-4d6d-9e0b-e46e6dbd7c8b" />

This learned parameters can be used to correct future forecasts for your individual situation at home.

## Outlook

- Learning the whole year will give also more datapoints for the elevation.
- Learning a statistical correction map is also robust for outliers and provide a good forecast correction.
