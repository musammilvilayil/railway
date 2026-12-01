# Crossing — Smart Railway Crossing Intelligence

A mobile-first railway level-crossing awareness and route recommendation prototype.

## Included in this build
- Distinctive responsive web interface with a map-led dashboard.
- OpenStreetMap / Leaflet map with six illustrative Kollam-area sample markers.
- Crossing directory, status indicators and summary counts.
- Operator console to simulate crossing status changes.
- Route lookup using OpenStreetMap Nominatim and OSRM, with up to three route options.
- Approximate sample-crossing proximity checks and route comparison.
- Activity feed, geolocation start-point helper and installable PWA shell.
- Static deployment configuration for Vercel.

## Run locally
Serve the repository root using any static web server, for example:

\`\`\`bash
npx serve .
\`\`\`

## Important data and safety notice
This prototype is **not connected to Indian Railways, CRIS, railway signalling, or an official train-location feed**. The six crossing records are illustrative sample coordinates; their names and states are not verified operational information. Operator updates are local in-browser demo state and are not persisted to a shared database. Route calculations use public OpenStreetMap / OSRM services and crossing proximity is an approximation, not a safety-validated intersection analysis.

Never use this prototype to make real travel or railway-safety decisions. Follow railway signals, barriers, and official instructions.

## Next engineering milestones
1. Replace sample locations with field-verified crossing records.
2. Add an authenticated API and persistent database for shared crossing reports.
3. Add report provenance, timestamps, expiry and confidence scoring.
4. Integrate authorized railway information only after access approval.
5. Add a native Capacitor shell and test device permissions and push notifications.
