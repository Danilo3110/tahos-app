# Tahos LAT

Deployed demo build of **Tahos LAT**, a web application for transport companies that tracks compliance
deadlines for vehicles, trailers and drivers and raises alarms before documents and inspections expire.

**Live demo:** https://danilo3110.github.io/tahos-app/

The demo runs fully in the browser on fictional data, no backend is needed. Sign in from the sign-in page with
one click, or use one of these accounts:

| Role | Email | Password |
|---|---|---|
| Admin | admin@tahos.test | demo1234 |
| Client user (carrier) | klijent@tahos.test | demo1234 |

Changes made in the demo are kept only in your browser and are reset on the next demo sign-in.

This repository contains only the compiled front end (a Vite production build). The application source code is
maintained in a private repository.

## What the app does

- **Sign-in and roles** — access to modules depends on the user's role.
- **Clients and users** — clients, client types and application users.
- **Vehicles and trailers** — expiry dates for regular and 6th technical checks, fire extinguisher, first aid kit,
  tachograph calibration and reading, service, comprehensive insurance and registration.
- **Drivers** — ID card, passport, driver's licence, CPC, hazardous materials certificate, medical exam and
  driver card data download dates.
- **Alarms** — configurable first, second and final warnings (days before the deadline, priority colours) and an
  alarm overview with filters.
- **Reports** — upload and download of PDF report documents.
- **Home overview** — counters for active alarms, deadlines due within 7 days, clients, vehicles and drivers,
  plus the most urgent deadlines and quick links.
- **Messages and notifications** — chat between the service provider and clients, counters for new messages and
  alarms, with browser notifications.
- **UI** — Serbian (Latin script) and English, light and dark theme, responsive layout for desktop, tablet and
  phone.

## Repository contents

| Path | Purpose |
|---|---|
| `index.html` | App entry point |
| `404.html` | Copy of `index.html`, so deep links to client-side routes work on GitHub Pages |
| `assets/` | Hashed JavaScript, CSS, fonts and images |
| `manifest.json`, `logo/` | Web app manifest and icons |
| `demo/` | Demo vehicle photos and PDF reports |
| `sw.js` | Service worker that focuses or opens the app when a notification is clicked |
| `.htaccess` | Rewrite rule for serving the same build from an Apache server |

## License

No license has been specified; all rights reserved by the author.
