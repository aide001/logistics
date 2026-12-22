# Site Ops – unofficial concept prototype

An unofficial concept prototype of a site operations tool for site logistics. It is **not** an official Reds10 or MOD system.

- **Overview** – a project stage bar (generic stages with made-up dates), then today on site: who's signed in, deliveries and personnel due at the gate, what needs attention, how many automation actions are waiting, the week ahead and the gate record.
- **Workforce** – people scan a QR code at the gate to sign in and out (details are remembered on their phone after the first visit). Live headcount, fire roll call, attendance, directory, inductions, competency records, forecasting and trends. To give it something to show, it includes made-up people and sign-in history since the project began – clearly labelled as simulated, generated in the browser (never written to the Google Sheet) and can be hidden.
- **Deliveries & access** – track that personnel and deliveries are booked with the guardroom 24 hours ahead.
- **Delivery log** – outcomes at the gate and any charges since the project began.
- **Automation** – reads the logistics mailbox in the background so the logistics manager can keep using email as normal (see below).

## Automation

Site Ops watches the logistics mailbox (Inbox and Sent Items) and does the admin around guardroom bookings:

- recognises guardroom confirmations, CC'd booking emails, supplier order confirmations, rescheduled deliveries and emails you send yourself
- extracts the company, date, time, personnel and vehicle (type and registration) from each email
- matches confirmations to bookings on the list, spots duplicates, and flags missing or uncertain details
- suggests new bookings from supplier emails, and drafts chase emails for bookings still not confirmed as arrival gets close
- ignores emails that aren't about logistics – they stay in the inbox as normal

Three sections:

- **Review queue** – only the items that need a decision. Nothing is sent and no booking is created or changed until someone approves it. High-confidence matches can be approved together after a check of the list.
- **Activity log** – timestamped record of every email read, booking updated, email sent and automatic action, with who approved it.
- **Settings** – email integration, each automation rule on or off, chase intervals, notifications and approval requirements.

**Simulated, not live.** In this prototype the mailbox holds realistic fictional emails, and approved emails are not really sent. "Simulate a new email" and "Test with your own email" show the matching working on new emails.

**Microsoft Outlook later.** The planned connection uses Microsoft Graph: an app registered in Microsoft Entra ID with `Mail.Read` and `Mail.Send` limited to the shared logistics mailbox, a small server that holds the app secret and receives change notifications for new mail in the Inbox and Sent Items, and `sendMail` for emails a person has approved. None of this is connected in the prototype.

## Data and limits

- All data is fictional and simulated. No real MOD information, identification documents or programme data are used. The site register asks only for name, company, trade, arrival by car and safety briefing.
- Booking, chase and automation emails are simulated. Accounts use a real emailed code (only @reds10.com addresses) and an optional password. Accounts and the site register run through the Google Apps Script in `email-service/`, which keeps register entries in a Google Sheet.
- It is designed to support, not replace, authorised MOD access approval procedures.

**View it:** https://htmlpreview.github.io/?https://github.com/aide001/logistics/blob/main/index.html
**Gate check-in page:** https://htmlpreview.github.io/?https://github.com/aide001/logistics/blob/main/index.html#checkin

The whole app is the single file `index.html` (plain HTML/CSS/JS).
