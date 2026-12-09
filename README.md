<div align="center">

<img src="./logo/logo192.png" alt="Tahos LAT logo" width="96" height="96">

# Tahos LAT

**Fleet compliance deadlines under control.**

A web application for transport companies that tracks deadlines for vehicles, trailers and drivers
and raises alarms before documents, inspections and tachograph data expire.

[**Open the live demo →**](https://danilo3110.github.io/tahos-app/)

![React](https://img.shields.io/badge/React_18-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![MUI](https://img.shields.io/badge/Material_UI-007FFF?logo=mui&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_Saga-764ABC?logo=redux&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router_7-CA4245?logo=reactrouter&logoColor=white)
![PWA notifications](https://img.shields.io/badge/Service_worker-5A0FC8?logo=pwa&logoColor=white)

</div>

![Tahos LAT home dashboard](./.github/screenshots/dashboard.png)

## Try it

The demo runs fully in the browser on fictional data, no backend or sign-up is needed. On the sign-in page pick
one of the demo accounts with a single click, or type it in:

| Role | Email | Password | What you see |
|---|---|---|---|
| Administrator | `admin@tahos.test` | `demo1234` | Clients, client types, app users, alarm settings, alarms, reports and chat with clients |
| Carrier (client user) | `klijent@tahos.test` | `demo1234` | Own vehicles and trailers, drivers, users, alarms, reports and chat with the administrator |

Everything you add or change stays only in your browser and is reset on the next demo sign-in.

## What it does

A transport company has to keep dozens of dates in check: technical inspections, fire extinguishers, first aid
kits, tachograph calibration and data downloads, insurance and registration for every vehicle, and ID cards,
licences, CPC, ADR certificates and medical exams for every driver. Tahos LAT keeps all of them in one place and
warns three times before each one expires.

- **Home overview** — active alarms, deadlines due within 7 days, the most urgent items and quick links.
- **Vehicles and trailers** — all inspection and document dates, photos, assigned drivers and an alarm badge per
  vehicle.
- **Drivers** — personal documents, licences, certificates, medical exams and driver card downloads.
- **Alarms** — first, second and final warning, each with its own number of days and priority colour; shown as
  cards or as a table, with filters by client, driver, vehicle, alarm type and deadline.
- **Reports** — upload, list and download of PDF reports per client, driver or vehicle.
- **Clients and users** — clients with their own vehicles, drivers, users, alarms and reports in one details window.
- **Messages** — chat between the administrator and each client, with unread counters and browser notifications.
- **Roles** — menus, routes and actions depend on the signed-in user's role.
- **Interface** — Serbian (Latin script) and English, light and dark theme.

| Vehicles and trailers | Alarms in the dark theme |
|---|---|
| ![Vehicles and trailers table](./.github/screenshots/vehicles.png) | ![Alarm cards in the dark theme](./.github/screenshots/alarms-dark.png) |
| **Client details with tabs** | **Chat with a client** |
| ![Client details window with tabs](./.github/screenshots/client-details.png) | ![Chat conversation](./.github/screenshots/chat.png) |

### On a phone

Every page is built for desktop, tablet and phone. On phones the menu becomes a drawer, tables turn into cards,
forms and dialogs open full screen with the actions at the bottom, and the chat fills the screen.

![Tahos LAT on a phone: home, vehicle cards and chat](./.github/screenshots/mobile.png)

### Sign-in

![Sign-in page with demo accounts](./.github/screenshots/sign-in.png)

## Built with

- **React 18** with **Vite**, **React Router 7** and lazy-loaded pages
- **Redux Toolkit** and **Redux-Saga** for state and side effects
- **Material UI** and **MUI X Data Grid** with a custom theme on top of one set of CSS variables (light and dark)
- **react-intl** for Serbian and English, **Formik** and **Yup** for forms and validation
- A service worker for browser notifications about new messages and alarms
- **Vitest** for unit tests

In this demo an axios adapter answers every API request from bundled sample data, so the whole app works on
GitHub Pages without a server.

## About this repository

This repository holds only the compiled production build that GitHub Pages serves. The source code is kept in a
private repository.

| Path | Purpose |
|---|---|
| `index.html` | App entry point |
| `404.html` | Copy of `index.html`, so deep links to client-side routes work on GitHub Pages |
| `assets/` | Hashed JavaScript, CSS, fonts and images |
| `manifest.json`, `logo/` | Web app manifest and icons |
| `demo/` | Demo vehicle photos and PDF reports |
| `sw.js` | Service worker that focuses or opens the app when a notification is clicked |
| `.htaccess` | Rewrite rule for serving the same build from an Apache server |
| `.github/screenshots/` | Images used in this README |

## License

No license has been specified; all rights reserved by the author.
