# Swell Watch

A single-page surf forecast for Washington spots (Crescent Beach, Twin Rivers, Fort Ebey, Westport) that scores each daylight hour from four independent sources and checks the models against the buoys.

Everything runs in the browser. There is no server. Data comes live from Open-Meteo (NOAA GFS Wave and Météo-France MFWAM), NOAA CO-OPS tides, the NWS coastal waters forecast via api.weather.gov, and NDBC buoys via the IOOS ERDDAP mirror and Scripps (CDIP) buoys direct from Scripps.

The map of the Strait shows the selected day's biggest swell as 12 arrows at the entrance; how many turn in comes from the same direction credit the score uses. Its coastline is © OpenStreetMap contributors (ODbL), simplified and stored in `index.html`.

## Session log

By default the log is kept in the browser. To share it between phone and laptop, set up the Google Sheet in `apps-script.gs` and paste the deployed URL into `SHEET_URL` at the top of `index.html`.

Each session is graded against the forecast from the evening before. Nothing is saved ahead of time: the app rebuilds that forecast from Open-Meteo's archive of past model runs and the bulletins the NWS keeps for a week, then stores it with the session.
