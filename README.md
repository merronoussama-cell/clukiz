# Clukiz — Restaurant website

Mobile-first restaurant storefront prototype for Clukiz, Casablanca.

## Current prototype
- Responsive landing page and menu catalogue
- Category filtering
- Product customization modal
- Cart with quantity controls
- Checkout and table reservation request handoff to WhatsApp
- Cash on delivery / pickup flow (no online payment gateway)

## Run locally
Open `index.html` in a browser. No build step is required.

## Important project notes
- Product photos are temporary stock images and must be replaced with the restaurant's approved photography.
- WhatsApp contact is currently a placeholder and must be confirmed by the client before launch.
- Order and reservation requests currently open WhatsApp; there is no database, admin dashboard, live order tracking, or server-side notification system yet.
- Delivery zones, fees, business address, opening hours, final menu variants and price differences must be confirmed before production.
- The listed menu prices are entered as supplied; option-specific price changes have not been assumed.

## Deployment
Static hosting compatible with Vercel. Do not consider this prototype production-ready until the backend, admin dashboard, validation, privacy and operational workflows are implemented and tested.
