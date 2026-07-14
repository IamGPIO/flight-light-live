# flight-light-live

A real-time, browser-only live view for the [Flight Light](https://github.com/IamGPIO/flight-light) project.

Enter any aircraft registration and it shows that aircraft's live status (airborne / on the ground / not seen), position on a dark map, and instruments (heading, altitude, ground speed, vertical speed) — updating every few seconds.

- Pure static page — no server. Live ADS-B is fetched directly in the browser from [airplanes.live](https://airplanes.live) (CORS-enabled); the map is Leaflet + CARTO dark tiles.
- Honest states: landed shows landed, flying shows live data. No simulation.

**Live:** https://iamgpio.github.io/flight-light-live/

Public ADS-B data. Not affiliated with any operator.
