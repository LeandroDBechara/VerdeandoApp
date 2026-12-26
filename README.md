# Verdeando App

Mobile app that rewards people for recycling. Users find nearby recycling points, register what they recycle, earn points and redeem them for rewards. It runs on the [Verdeando API](https://github.com/LeandroDBechara/VerdeandoBack), shared with an [educational game](https://github.com/LeandroDBechara/VerdeandoTheGame).

**Stack:** React Native 0.81 · Expo 54 · TypeScript · Expo Router · React Hook Form · Zod · Google Maps · Mapbox

<p align="center">
  <img src="https://raw.githubusercontent.com/LeandroDBechara/LeandroDBechara/main/public/projects/VerdeandoApp/login.jpg" width="200" alt="Login screen">
  <img src="https://raw.githubusercontent.com/LeandroDBechara/LeandroDBechara/main/public/projects/VerdeandoApp/mapa.jpg" width="200" alt="Map of recycling points">
  <img src="https://raw.githubusercontent.com/LeandroDBechara/LeandroDBechara/main/public/projects/VerdeandoApp/puntoverde.jpg" width="200" alt="New recycling point form">
  <img src="https://raw.githubusercontent.com/LeandroDBechara/LeandroDBechara/main/public/projects/VerdeandoApp/intercambio.jpg" width="200" alt="Exchange history with QR code">
</p>

*The interface is in Spanish. Some screens have been restyled since these captures.*

## Features

- **Recycling map:** search recycling points and filter them by accepted material.
- **QR exchanges:** the user registers materials and weights and gets a QR code. A collaborator scans it at the recycling point to confirm the exchange and credit the points.
- **Rewards:** redeem points in the coupon section.
- **Events:** campaigns whose codes multiply the points earned.
- **Rankings and statistics:** leaderboards by points, recycled weight and event participation, plus a monthly chart of the user's own exchanges.
- **Community news:** environmental articles that can be saved as favorites.
- **Collaborator tools:** create and manage recycling points, picking the address on the map.

## Technical highlights

- **File-based navigation** with Expo Router: an authentication flow and six tabs.
- **State by domain:** one React Context per area (user, exchanges, recycling points, rewards, events, rankings, news).
- **Validated forms** with React Hook Form and Zod.
- **Geocoding both ways** with Mapbox: address to coordinates, and map tap to address.
- **EAS build profiles** for development, preview and production, including an APK.

## Project structure

```
app/          # Screens and navigation (Expo Router)
components/   # Map, QR scanner, coupons, charts, modals
contexts/     # State and API calls, one context per domain
constants/    # Colors and shared styles
hooks/        # Theme and onboarding hooks
```

## Getting started

You need Node.js, Yarn, and an Android or iOS device or emulator.

```bash
git clone https://github.com/LeandroDBechara/VerdeandoApp.git
cd VerdeandoApp
yarn install
```

Create a `.env` file:

| Variable | Purpose |
|---|---|
| `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` | Map display |
| `EXPO_PUBLIC_MAPBOX_TOKEN` | Address search when creating a recycling point |
| `EXPO_PUBLIC_WEB_CLIENT`, `EXPO_PUBLIC_GOOGLE_ANDROID_CLIENT`, `EXPO_PUBLIC_GOOGLE_IOS_CLIENT` | Google sign-in |
| `EXPO_PUBLIC_FACEBOOK_ANDROID_CLIENT`, `EXPO_PUBLIC_FACEBOOK_IOS_CLIENT` | Facebook sign-in |

Then build and run the app:

```bash
yarn android   # or: yarn ios
```

[BUILD_DEV.md](BUILD_DEV.md) (in Spanish) covers development builds with EAS. The app calls the hosted API, so you don't need to run the backend locally.

## Status

In development. Email and password login is complete. Google and Facebook sign-in are still being integrated with the API.

## Contributors

Leandro David Bechara and Alvaro Avellino.

## Author

**Leandro David Bechara** · Information Systems Engineer
[Portfolio](https://leandro-d-bechara.vercel.app) · [LinkedIn](https://www.linkedin.com/in/leandrodavidbechara) · [GitHub](https://github.com/LeandroDBechara)
