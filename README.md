<p align="center">
  <img src="assets/logo.jpg" alt="Chair" width="180">
</p>

<h1 align="center">Chair</h1>

<p align="center"><b>A barbershop platform that lives inside Telegram</b><br>
Clients book in a couple of taps. Barbers and owners run the whole shop from their phone.</p>

---

## What it is

Chair is a two-sided system for barbershops:

- **For clients** — the shop's own Telegram bot with a booking app. Pick a barber, a service and a free slot. The bot confirms the booking and lets the client know when their barber is ready.
- **For staff** — the **Chair** workspace inside Telegram: bookings, team, services and a few more sections for running the shop. Everyone sees exactly what their role allows.

Nothing to install: it all opens right inside Telegram, on phone and desktop.

One platform serves many barbershops, and each shop sees only its own data.

## How it fits together

```mermaid
flowchart LR
    C([Client]) --> CB[Shop bot<br/>& booking app]
    CB --> P[(Chair platform)]
    S([Barbers & owner]) --> CH[Chair workspace<br/>in Telegram]
    CH --> P
    P -- "Booking confirmed,<br/>Your barber is ready" --> C
    P -- "New booking,<br/>Did the client arrive?" --> S
```

More: [how it works](docs/how-it-works.md)

## Inside the Chair workspace

<table>
  <tr>
    <td align="center"><img src="screenshots/01-bookings.png" width="220"><br><sub>Today's bookings</sub></td>
    <td align="center"><img src="screenshots/02-month-calendar.png" width="220"><br><sub>Jump to any day</sub></td>
    <td align="center"><img src="screenshots/03-booking-card.png" width="220"><br><sub>Booking details</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/04-team.png" width="220"><br><sub>Team</sub></td>
    <td align="center"><img src="screenshots/05-services.png" width="220"><br><sub>Services & prices</sub></td>
    <td align="center"><img src="assets/icons/more.svg" width="28"><br><sub>The remaining sections<br>are available<br>in the live product only</sub></td>
  </tr>
</table>

<sub>Screenshots show demo data.</sub>

## Highlights

| | |
|---|---|
| <img src="assets/icons/bookings.svg" width="18" align="top">&nbsp;**Bookings** | Day-by-day calendar per barber, walk-in bookings, reschedule, cancel |
| <img src="assets/icons/team.svg" width="18" align="top">&nbsp;**Team** | Hire and dismiss staff, roles: owner, admin, barber |
| <img src="assets/icons/services.svg" width="18" align="top">&nbsp;**Services** | Catalogue with photos, prices and duration |
| <img src="assets/icons/notifications.svg" width="18" align="top">&nbsp;**Notifications** | For clients and barbers, straight in Telegram |
| <img src="assets/icons/more.svg" width="18" align="top">&nbsp;**And more** | Several more sections for running the shop — in the live product |
| <img src="assets/icons/languages.svg" width="18" align="top">&nbsp;**Languages** | Uzbek (Latin and Cyrillic) and Russian |

## Tech

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Mini_App-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

## Status

Chair is live in a real barbershop and under active development.

> [!NOTE]
> **The source code is closed.** The production project is kept in a private repository: it is a commercial product, and its code is a trade secret.
> This repository contains only a description, a diagram and screenshots — not a single line of code.
