# space-weather-iss-shadow-log

Automated [n8n](https://n8n.io/) workflow that polls NOAA SWPC Kp index data and live ISS telemetry every 6 hours, logs each snapshot to Google Sheets, and sends a deterministic plain-text Gmail alert when the computed risk score reaches `watch` or `elevated` (`>= 4`).

## Architecture
- **Schedule Trigger:** Runs every 6 hours
- **Fetch SWPC Kp:** `GET https://services.swpc.noaa.gov/json/planetary_k_index_1m.json`
- **Fetch ISS Position:** `GET https://api.wheretheiss.at/v1/satellites/25544`
- **Merge & Code (JavaScript):** Computes `kp_latest`, `kp_max_24h`, `risk_score`, `bucket` (`quiet` / `watch` / `elevated`), and a `fingerprint`
- **Google Sheets (`Append row`):** Logs every run (including quiet runs) to build a continuous shadow-log dataset
- **IF Gate (`risk_score >= 4`):** Routes `watch`/`elevated` events to a plain-text **Gmail** alert (no LLM in the alert path, keeping it deterministic and prompt-injection-safe)

## Setup
1. Import `space-weather-iss-shadow-log.json` into n8n.
2. Create a Google Sheet with Row 1 headers:
   `timestamp_utc`, `kp_latest`, `kp_max_24h`, `iss_altitude_km`, `iss_velocity_kmh`, `iss_lat`, `iss_lon`, `risk_score`, `bucket`, `fingerprint`
3. Reconnect your **Google Sheets** and **Gmail** credentials and replace the placeholder recipient email in the **Send a message** node.
4. Activate/Publish the workflow.
