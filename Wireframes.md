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

_This is an example wireframe._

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

Three tabs, one panel visible at a time. (Vertical tabs)

### Bookings tab

<img width="1197" height="672" alt="image" src="https://github.com/user-attachments/assets/b3344e30-0448-4a17-aa37-c937e518b483" />

_currently working on this one ^ -D_

### Rooms tab

<img width="599" height="422" alt="image" src="https://github.com/user-attachments/assets/a4154a89-509e-42c3-a1df-baf16a69b834" />

_This is a placeholder image_

### Seats tab

<img width="1194" height="838" alt="image" src="https://github.com/user-attachments/assets/32e05138-24bb-43ef-ba66-46a2ff6472a3" />
<img width="574" height="395" alt="image" src="https://github.com/user-attachments/assets/ef0e61c8-c0c4-4026-ae3b-eb32945b1fd4" />

_Admin can edit seats_

### Users tab

<img width="452" height="431" alt="image" src="https://github.com/user-attachments/assets/3a87bb65-ae3c-4efa-b584-8e64b5c9483b" />

_PROTOTYPE (NOT FINISHED!) This is a placeholder image_

Non-admins hitting this route are redirected away.

## Profile - `/profile`

<img width="671" height="476" alt="image" src="https://github.com/user-attachments/assets/2748fe69-a80f-4900-9e58-ca65563e32fc" />

_This is a placeholder image_
