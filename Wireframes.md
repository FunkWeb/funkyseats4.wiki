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

<img width="460" height="242" alt="image" src="https://github.com/user-attachments/assets/61c23599-e6af-46cf-b921-00e2b77c4179" />

_This is a placeholder image_

Already logged in: redirect to `/rooms`.

## Rooms - `/rooms`

<img width="1205" height="675" alt="image" src="https://github.com/user-attachments/assets/f1d78754-80c9-4267-94df-9a6cad137595" />

_This is a placeholder image_

No active booking: the banner is replaced by `You have no active booking`.

## Room view - `/rooms/[slug]`

<img width="1196" height="670" alt="image" src="https://github.com/user-attachments/assets/319a1a85-244f-4f35-9974-2dbd39eaa86d" />

_This is a placeholder image_

Slot states: `free`, `taken`, `yours`. The button on a card is `Book` or `Cancel` depending on whether the current user's booking sits on that seat.

## Admin - `/admin`

Three tabs, one panel visible at a time.

### Bookings tab

<img width="1197" height="672" alt="image" src="https://github.com/user-attachments/assets/b3344e30-0448-4a17-aa37-c937e518b483" />

_This is a placeholder image_

### Rooms tab

<img width="1197" height="671" alt="image" src="https://github.com/user-attachments/assets/647805fe-5813-4f2e-babd-9dc601db2281" />

_This is a placeholder image_

### Users tab

<img width="1198" height="672" alt="image" src="https://github.com/user-attachments/assets/32ac06dd-a29e-498c-aa0f-f8a0ca4fe44f" />

_This is a placeholder image_

Non-admins hitting this route are redirected away.

## Profile - `/profile`

<img width="1197" height="666" alt="image" src="https://github.com/user-attachments/assets/dbab7c18-1420-42ec-ba29-9c52506a5f24" />

_This is a placeholder image_
