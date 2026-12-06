# Restaurant Booking Site

One-page website for a restaurant booking assistant. The chat is n8n's official chat widget, connected to the **Restaurant Order Booking** workflow on n8n Cloud.

- Customers book a dine-in or pickup arrival time, optionally pre-order from the menu, and get a Booking ID.
- Bookings and the menu live in Google Sheets; the n8n workflow reads and writes them.
- The n8n chat trigger only accepts requests from `https://eli-xir.github.io`.

The restaurant name ("Tandoor House") and menu are samples. To change the chat endpoint, edit `WEBHOOK_URL` in `index.html`.
