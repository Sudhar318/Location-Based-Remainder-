# Location-Based-Remainder

A lightweight, single-page reminder management prototype with a location-aware concept. The current app demonstrates account screens and reminder CRUD in the browser; it does not yet monitor device location or issue geofence notifications.

## Live Demo

[Live Demo](https://sudhar318.github.io/Location-Based-Remainder-/)

If the project is deployed at another URL, update the link above.

## Features

- **Reminder management:** Create, view, and delete reminders with a title, description, and place label.
- **Browser persistence:** Demo users and their reminders are saved in `localStorage` and remain available in the same browser profile.
- **Account flow prototype:** Registration, login, logout, and basic client-side form validation.
- **Location-aware concept:** The interface is designed around reminders associated with places. At present, the location is entered as text only; automatic geolocation tracking, configurable radius/geofences, and arrival/departure notification triggers are not implemented.
- **Responsive interface:** Single-page layout with home, overview, account, and dashboard views.

## Tech Stack

- HTML5 for the page structure
- CSS3 for styling and responsive layout
- Vanilla JavaScript for page navigation, validation, and reminder operations
- Web Storage API (`localStorage`) for browser-side demo data

There is no backend, package manager, external runtime dependency, or build step.

## Local Installation and Setup

1. Clone the repository:

   ```sh
   git clone https://github.com/Sudhar318/Location-Based-Remainder-.git
   cd Location-Based-Remainder-
   ```

2. Open `index.html` directly in a modern browser, or serve the project with any static file server. For example, with Python installed:

   ```sh
   python -m http.server 8000
   ```

3. If using the static server, visit <http://localhost:8000>.

The app stores demo account and reminder data in that browser's `localStorage`. Clearing site data removes it. This client-side account flow is for demonstration only: it does not provide secure authentication or server-side data storage. Real browser geolocation features also require user permission and a secure context (HTTPS, or localhost during development); those features are not part of the current implementation.