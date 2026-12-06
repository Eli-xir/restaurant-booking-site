# Restaurant Booking Site

One-page website for a restaurant booking assistant. The site is a custom ordering page that talks to the **Restaurant Order Booking** workflow on n8n Cloud.

- Live menu loaded from the workflow's Menu API (`/webhook/restaurant-menu`), with categories, search and a cart.
- One assistant for typing and talking: the cart's "Send order" hands the order to it, and voice mode uses the browser's speech recognition and speech output (Chrome, Edge, Safari).
- Customers order for pickup or dine-in and get a Booking ID.
- Bookings and the menu live in Google Sheets; the n8n workflow reads and writes them.
- The n8n chat trigger and Menu API only accept browser requests from `https://eli-xir.github.io`.
- GitHub Pages serves the `gh-pages` branch.

The restaurant name ("Tandoor House") and menu are samples. To change the endpoints, edit `CHAT_URL` and `MENU_URL` at the top of the script in `index.html`.
