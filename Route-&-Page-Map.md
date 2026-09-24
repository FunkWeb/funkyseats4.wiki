<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Route &amp; Page Map</h1>
<p>This doc inventories every planned page for the booking system, one section per page covering its route, purpose, the API endpoints it calls, and who's allowed to see it. Five pages for v1: landing, login, rooms, admin, profile.</p>
<blockquote>
<p>This is just a plan and it can change.</p>
</blockquote>
<hr>
<h2>Landing - <code>/</code></h2>
<p>Entry point for every visit. No landing/marketing content to show since this is in-house, it's just a session check and redirect: no session goes to <code>/login</code>; active session goes to <code>/rooms</code>. If there is only one room in the system then redirect straight into that room.</p>
<p><strong>Calls:</strong></p>
<ul>
<li><code>GET /api/session</code> - is there a valid session, and what role does it belong to</li>
</ul>
<p><strong>Auth:</strong> public</p>
<hr>
<h2>Login - <code>/login</code></h2>
<p>Google OAuth entry and callback. Kicks off the OAuth redirect, then on return exchanges the code, creates the user row on first sign-in (keyed on Google ID) or loads the existing one, and issues a session. Already-logged-in users hitting this route redirect to <code>/rooms</code>.</p>
<p><strong>Calls:</strong></p>
<ul>
<li><code>GET /api/auth/google</code> - starts the OAuth redirect</li>
<li><code>GET /api/auth/google/callback</code> - handles the OAuth code exchange, upserts the user</li>
<li><code>POST /api/auth/session</code> - issues the session/cookie after a successful callback</li>
</ul>
<p><strong>Auth:</strong> public</p>
<hr>
<h2>Rooms - <code>/rooms</code></h2>
<p>Lists rooms (click into a room to see its seat cards). Shows the current user's active booking status at a glance.</p>
<p><strong>Calls:</strong></p>
<ul>
<li><code>GET /api/rooms</code> - rooms list</li>
<li><code>GET /api/bookings/me</code> - the current user's active booking, if any</li>
</ul>
<p><strong>Auth:</strong> logged-in user</p>
<hr>
<h2>Room view - <code>/rooms/[slug]</code></h2>
<p>One room's seats, shown as cards, each with its own availability. Book/cancel a seat from here. This is where <code>/</code> redirects straight in when there's only one room in the system.</p>
<p><strong>Calls:</strong></p>
<ul>
<li><code>GET /api/rooms/:slug</code> - room info</li>
<li><code>GET /api/rooms/:slug/seats</code> - that room's seats + features</li>
<li><code>GET /api/rooms/:slug/seats/:seatId/availability?date=</code> - slot availability for a seat</li>
<li><code>GET /api/bookings/me</code> - current user's active booking</li>
<li><code>POST /api/bookings</code> - book a seat</li>
<li><code>DELETE /api/bookings/:id</code> - cancel</li>
</ul>
<p><strong>Auth:</strong> logged-in user</p>
<hr>
<h2>Admin - <code>/admin</code></h2>
<p>Back-office panel. Covers room/seat/feature CRUD, a view over every booking (not just the current user's), and user role management under the RBAC model.</p>
<p><strong>Calls:</strong></p>
<ul>
<li><code>GET /api/admin/bookings</code> - all bookings, filterable by date/room/user</li>
<li><code>GET /api/admin/rooms</code>, <code>POST /api/admin/rooms</code>, <code>PATCH /api/admin/rooms/:id</code>, <code>DELETE /api/admin/rooms/:id</code> - room/seat/feature CRUD</li>
<li><code>GET /api/admin/users</code> - user list</li>
<li><code>PATCH /api/admin/users/:id/role</code> - change a user's role</li>
</ul>
<p><strong>Auth:</strong> admin only</p>
<hr>
<h2>Profile - <code>/profile</code></h2>
<p>Shows the logged-in user's own profile and booking history. Self-only, no other user's data is reachable through this route, so there's no id in the path.</p>
<p><strong>Calls:</strong></p>
<ul>
<li><code>GET /api/profile</code> - current user's profile fields</li>
<li><code>GET /api/profile/bookings</code> - current user's booking history</li>
<li><code>PATCH /api/profile</code> - edit own profile</li>
</ul>
<p><strong>Auth:</strong> logged-in user (self only)</p>
<hr>
<h2>Summary</h2>

Route | Page | Purpose | Auth
-- | -- | -- | --
/ | Main | Session check + redirect | Public
/login | Login | Google OAuth flow | Public
/rooms | Rooms | Browse rooms | Logged-in user
/rooms/[slug] | Room detail | Seat cards for a room, book/cancel | Logged-in user
/admin | Admin | Manage rooms, bookings, roles | Admin only
/profile | Profile | View own profile + booking history | Logged-in user (self only)

</body></html><!--EndFragment-->
</body>
</html>