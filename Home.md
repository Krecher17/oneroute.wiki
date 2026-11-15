# Oneroute

Oneroute helps drivers coordinate a convoy on a shared map. Drivers join with a four-character trip code, share their location, and follow turn-by-turn directions.

[Open Oneroute](https://oneroute.dpdns.org/) · [Source repository](https://github.com/Krecher17/oneroute)

## Start or join a trip

1. Sign in or create an account. New users can take or skip the tutorial.
2. Enable location sharing and allow location access in your browser.
3. To lead a convoy, search for a destination and select **Create trip**. Choose a starting point or use your current location. Add stops in the planner, then select **Confirm stops & start trip**.
4. Share your trip code or invite link. To join, enter the code and select **Join trip**.

## Use the convoy map

| Control | What it does |
| --- | --- |
| **Navigation** | Opens turn-by-turn guidance. The yellow line and chevrons show the route ahead. The traveled segment turns gray. |
| **Map tools** | Opens controls such as Recenter, Satellite, Drop pin, and Quick stop. |
| **Save route** | Saves the route and its stops to your account. |
| **Edit route & stops** | Opens the controls for changing the active route and stops. |
| **Stop sharing & leave** | Ends your participation and stops sharing your location from that device. |

## When signal drops

Drivers stay visible at their last known position. The **Last seen** label shows how old the position is. Oneroute keeps the latest unsent GPS fix and sends it after reconnecting and rejoining the trip.

The route and any directions already loaded can remain visible while the app stays open. GPS can still update progress when the device has a fix. Map imagery depends on cached tiles, and live positions and new directions require connectivity. After a reload, sign in before using **Resume last route** in the same tab.

## Tech stack

- **Web app** uses React, TypeScript, Vite, i18next, and Workbox for the installable PWA.
- **Server** uses Node.js, Express, and Socket.IO.
- **Accounts** use Supabase Postgres in production. Active convoy trips are held in server memory and reset on server restart.
- **Maps and directions** use MapLibre GL JS, OpenFreeMap, Esri satellite imagery, and OSRM. TomTom provides the optional traffic overlay.
- **Hosting and mobile** use Render for production and Capacitor for the Android wrapper.

## Run locally

From the repository root:

```sh
npm --prefix server/client ci
npm --prefix server/client run build
npm --prefix server ci
npm --prefix server start
```

Open `http://localhost:3001`. Run `npm --prefix server/client test` for the frontend tests. See the [repository README](https://github.com/Krecher17/oneroute/blob/main/README.md) for production configuration.