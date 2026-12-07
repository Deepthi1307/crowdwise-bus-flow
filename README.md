# Crowdwise Bus Flow

Build a complete responsive web application called SmartBus Flow – TransitX.

PROJECT PURPOSE:

Help passengers identify less crowded buses and help bus staff monitor passenger occupancy.

DESIGN:

Create a professional modern public transport dashboard. Use blue and white colours, clear cards, simple icons and easy navigation.

PASSENGER DASHBOARD:

1. Show available buses.

2. Show bus number.

3. Show source and destination.

4. Show estimated arrival time using sample timetable data.

5. Show passenger count and bus capacity.

6. Show occupancy percentage.

7. Show Low, Medium and High crowd levels.

8. Help passengers compare buses.

STAFF DASHBOARD:

1. Show all buses.

2. Show passenger entry and exit counts.

3. Show current passenger count.

4. Show bus capacity.

5. Show occupancy percentage.

6. Show crowd status.

CROWD CALCULATION:

Occupancy percentage = passenger count / capacity × 100.

Low = 0–40%.

Medium = above 40–75%.

High = above 75%.

TECHNICAL REQUIREMENTS:

1. Use React and TypeScript.

2. Make all navigation buttons functional.

3. Initially use clearly labelled sample data.

4. Prepare the application to connect to a Flask REST API.

5. Prepare for ESP32 passenger count updates from Wokwi.

6. Add an online/offline demo indicator.

7. Clearly distinguish sample data from live sensor data.

8. Do not claim real GPS tracking or actual bus operator integration.

Create a working frontend with passenger and staff dashboards, responsive for laptops and mobile phones.

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://crowdwise-bus-flow.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/84b8041b-bd5f-4b1d-b16f-2b692928ad63).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
