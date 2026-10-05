# Wireframes

Low-fidelity layouts for the v1 booking system. Plan only, subject to change.

| Route | Page | Auth |
|---|---|---|
| `/` | [Landing](https://github.com/FunkWeb/funkyseats4/wiki/Wireframes#landing---) | public |
| `/login` | [Login](https://github.com/FunkWeb/funkyseats4/wiki/Wireframes#login---login) | public |
| `/rooms` | [Rooms](https://github.com/FunkWeb/funkyseats4/wiki/Wireframes#rooms---rooms) | logged-in user |
| `/rooms/[slug]` | [Room view](https://github.com/FunkWeb/funkyseats4/wiki/Wireframes#room-view---roomsslug) | logged-in user |
| `/admin` | [Admin](https://github.com/FunkWeb/funkyseats4/wiki/Wireframes#admin---admin) | admin only |
| `/profile` | [Profile](https://github.com/FunkWeb/funkyseats4/wiki/Wireframes#profile---profile) | logged-in user (self only) |

## Landing - `/`

No UI. Session check and redirect only.

```mermaid
flowchart LR
    A["GET /"] --> B{"GET /api/session"}
    B -- no session --> C["/login"]
    B -- active session --> D{"rooms in system"}
    D -- one --> E["/rooms/[slug]"]
    D -- several --> F["/rooms"]
```

## Login - `/login`

<img width="516" height="361" alt="image" src="https://github.com/user-attachments/assets/491dc0d1-383a-4f32-8459-75c06d8f4ee6" />

Already logged in: redirect to `/rooms`.

## Rooms - `/rooms`

<img width="628" height="441" alt="Screenshot 2026-10-05 110525" src="https://github.com/user-attachments/assets/41f3aa6b-45a7-4340-9a9b-cd2d2fa9f570" />

No active booking: the banner is replaced by `You have no active booking`.

## Room view - `/rooms/[slug]`

<img width="581" height="436" alt="Screenshot 2026-10-05 111426" src="https://github.com/user-attachments/assets/956e47a8-b237-4a71-b141-4634ca802f2e" />

Slot states: `free`, `taken`, `yours`. The button on a card is `Book` or `Cancel` depending on whether the current user's booking sits on that seat.

## Admin - `/admin`

Three tabs, one panel visible at a time. (Vertical tabs)

### Bookings tab

<img width="633" height="446" alt="image" src="https://github.com/user-attachments/assets/d5863b38-d69e-4144-8130-8bfe6fa303ea" />

### Rooms tab

<img width="599" height="422" alt="image" src="https://github.com/user-attachments/assets/a4154a89-509e-42c3-a1df-baf16a69b834" />

### Seats tab

<img width="574" height="395" alt="image" src="https://github.com/user-attachments/assets/32e05138-24bb-43ef-ba66-46a2ff6472a3" />
<img width="574" height="395" alt="image" src="https://github.com/user-attachments/assets/ef0e61c8-c0c4-4026-ae3b-eb32945b1fd4" />

_Admin can edit seats_

### Users tab

<img width="830" height="288" alt="image" src="https://github.com/user-attachments/assets/a42014db-9065-42ea-9129-cb8969923e4c" />

(Non-admins hitting this route are redirected away.)

## Profile - `/profile`

<img width="671" height="476" alt="image" src="https://github.com/user-attachments/assets/2748fe69-a80f-4900-9e58-ca65563e32fc" />

_This is a placeholder image_
