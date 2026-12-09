# How it works

[← back](../README.md)

## The life of a booking

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant B as Shop bot
    participant P as Chair platform
    actor M as Barber
    C->>B: Opens the booking app
    B->>P: Barber, service, time
    P-->>C: "Booking confirmed"
    P-->>M: "New booking"
    Note over P: Appointment time arrives
    P-->>C: "Your barber is ready for you"
    Note over P: 15 minutes later
    P-->>M: "Did the client arrive?"
    M->>P: Arrived / No-show
```

## Two sides of one system

**The client side.** Every shop has its own bot with its own name and logo. Clients only ever talk to their shop's bot and never see the platform behind it.

**The Chair workspace.** One bot for the staff of every shop. A staff member picks their barbershop, signs in once, and from then on the workspace opens straight away.

## Roles and access

| Role | Sees |
|---|---|
| Barber | Their own bookings |
| Admin | The whole shop, without changing the team or prices |
| Owner | Everything, including hiring and prices |
