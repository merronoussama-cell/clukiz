# CLUKY'S — Restaurant ordering experience

A mobile-first storefront prototype for CLUKY'S, Casablanca.

## Implemented in the current frontend milestone
- Premium responsive landing page with branded visual system
- Menu catalogue with category filters and the nine supplied products
- Product customization UI and cart quantity controls
- Delivery or takeaway selection
- Table reservation request form
- WhatsApp handoff for order and reservation requests to the client number
- Direct landline phone and separate WhatsApp contact
- Basic SEO/social metadata, favicon, reduced-motion and keyboard-focus styling
- GitHub Actions JavaScript syntax check

## Important scope boundaries
This is still a frontend prototype, not the complete $1,500 restaurant operations platform.
- Orders and reservations are currently handed off to WhatsApp; they are not stored in a database.
- There is no authenticated admin dashboard, order management, reservation management, kitchen workflow, push notification service, or live order tracking yet.
- Delivery zones, delivery charges, reservation rules, and final service policies must be confirmed.
- The menu prices are the supplied base prices. Option-specific price differences have not been invented.
- Product photography is temporary stock imagery and must be replaced with client-approved photos.
- The WhatsApp destination remains separately configured in `app.js`; the public landline, address and opening hours are displayed in the footer.

## Local preview
Open `index.html` in a browser. No build step is needed for this frontend milestone.

## Next production milestones
1. Confirm menu variants and prices, location, opening hours, delivery zones and fees, and supported languages.
2. Build a secure backend and database for products, orders, customers, reservations, and delivery configuration.
3. Build a protected, mobile-friendly admin dashboard with role-based access and order/reservation status management.
4. Add reliable real-time notifications and operational fallbacks.
5. Replace temporary imagery, complete accessibility/SEO checks, and test the full ordering journey on mobile.
6. Deploy to staging, run client acceptance tests, then publish only after approval.
