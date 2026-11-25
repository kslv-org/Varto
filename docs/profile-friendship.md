# Friendship on shared profile pages

Profile pages now show an explicit friendship action for the verified viewer. Guests sign in first; own profiles have no add action. A new relationship uses `send_contact_request_v1`, an incoming request uses `accept_contact_request_v1`, outgoing requests display Request sent and accepted relationships display Friends.

Every mutation starts with a fresh authenticated relationship read. The button is single-flight; errors reconcile server state before another action is offered. A shared profile or QR URL never automatically sends a request and does not grant access to private wishlists. Existing profile, wishlist and media projections remain unchanged.

Verification: `deno test tests/share_test.js` — 14 passed, including guest/self, repeated outgoing request, incoming acceptance and invalid relationship responses. `deno fmt --check share/app.js share/client.js tests/share_test.js` passes. No production site deployment or real-user friendship mutation was performed in this task.
