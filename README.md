# Site Ops – unofficial concept prototype

An unofficial concept prototype of a site operations tool for site logistics. It is **not** an official Reds10 or MOD system.

- **Dashboard** – today on site: who's signed in, deliveries and personnel due at the gate, what needs attention, the week ahead and the gate record.
- **Guardroom Bookings** – track that personnel and deliveries are booked with the guardroom 24 hours ahead.
- **Site register** – people scan a QR code at the gate to sign in and out (details are remembered on their phone after the first visit). Staff see who is on site now for the fire roll call, plus attendance history with filters and CSV export.
- **Delivery history** – outcomes at the gate and any charges since the project began.

- All data is fictional and simulated. No real MOD information, identification documents or programme data are used. The site register asks only for name, company, trade, arrival by car and safety briefing.
- Booking and chase emails are simulated. Accounts use a real emailed code (only @reds10.com addresses) and an optional password. Accounts and the site register run through the Google Apps Script in `email-service/`, which keeps register entries in a Google Sheet.
- It is designed to support, not replace, authorised MOD access approval procedures.

**View it:** https://htmlpreview.github.io/?https://github.com/aide001/logistics/blob/main/index.html
**Gate check-in page:** https://htmlpreview.github.io/?https://github.com/aide001/logistics/blob/main/index.html#checkin

The whole app is the single file `index.html` (plain HTML/CSS/JS).
