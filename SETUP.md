# Polar Reef Baton Rouge — Setup Guide

This site has two integrations you need to wire up before going live:

1. **Twilio** — powers the phone number shown across the site.
2. **Google Sheets** (via Google Apps Script) — receives "Get A Quote" form
   submissions.

Both are configured in one place near the bottom of `index.html`:

```js
const POLAR_REEF_CONFIG = {
    PHONE_NUMBER: "+12255550100",          // Twilio number (E.164)
    PHONE_DISPLAY: "(225) 555-0100",       // Pretty display version
    GOOGLE_SHEETS_ENDPOINT: "https://script.google.com/macros/s/REPLACE_WITH_DEPLOYMENT_ID/exec"
};
```

---

## 1. Twilio — Phone Number

The website does not place calls itself. It just displays a number and uses
`tel:` links so mobile visitors can tap to call. Twilio handles the routing of
the actual call.

### Steps

1. Log in to the [Twilio Console](https://console.twilio.com).
2. **Buy a Baton Rouge number** (area code **225**):
   - Phone Numbers → Manage → Buy a Number.
   - Filter by Country = United States, Number = `225`, Capabilities = Voice
     (add SMS if you want texting).
3. **Configure call routing** on the number:
   - Phone Numbers → Active Numbers → click the new number.
   - Voice Configuration → "A call comes in":
     - **Simplest option — forward to your cell:**
       Choose *TwiML Bin* and paste:
       ```xml
       <?xml version="1.0" encoding="UTF-8"?>
       <Response>
         <Dial answerOnBridge="true" callerId="+12255550100">
           +1XXXXXXXXXX  <!-- your real dispatch cell -->
         </Dial>
       </Response>
       ```
     - **Advanced:** point it at a TwiML App, Studio Flow (IVR / business
       hours / voicemail), or your own server.
4. **Update the site config** in `index.html`:
   ```js
   PHONE_NUMBER:  "+12255551234",        // your Twilio number in E.164
   PHONE_DISPLAY: "(225) 555-1234",      // how it should look on the page
   ```
5. Deploy. All "Call" buttons, the header CTA, the hero CTA, the CTA band, and
   the footer phone link automatically pick up the new value via the
   `data-phone-link` / `data-phone-display` attributes.

### Optional: Texting / SMS auto-reply

If you also want inbound SMS auto-replies (e.g. "Thanks — dispatch will text
you back shortly"), set Messaging → "A message comes in" to a TwiML Bin with
`<Response><Message>...</Message></Response>`.

---

## 2. Google Sheets — Quote Form

The "Get A Quote" modal POSTs JSON to a Google Apps Script Web App, which
appends a new row to a Google Sheet you control.

### Steps

1. **Create the sheet.**
   - Go to [sheets.google.com](https://sheets.google.com) and create a new
     spreadsheet named something like `Polar Reef — Baton Rouge Quote Requests`.
   - In row 1, add these headers (order matters):
     ```
     Timestamp | Name | Phone | Email | City | Unit Type | Start Date | Duration | Details | Source
     ```

2. **Open Apps Script.**
   - From the sheet: Extensions → Apps Script.
   - Replace the default `Code.gs` with:

     ```js
     const SHEET_NAME = 'Sheet1'; // change if you renamed the tab

     function doPost(e) {
       try {
         const data = JSON.parse(e.postData.contents);
         const sheet = SpreadsheetApp.getActive().getSheetByName(SHEET_NAME);
         sheet.appendRow([
           data.timestamp || new Date().toISOString(),
           data.name      || '',
           data.phone     || '',
           data.email     || '',
           data.city      || '',
           data.unitType  || '',
           data.startDate || '',
           data.duration  || '',
           data.details   || '',
           data.source    || ''
         ]);
         return ContentService
           .createTextOutput(JSON.stringify({ ok: true }))
           .setMimeType(ContentService.MimeType.JSON);
       } catch (err) {
         return ContentService
           .createTextOutput(JSON.stringify({ ok: false, error: String(err) }))
           .setMimeType(ContentService.MimeType.JSON);
       }
     }
     ```

3. **Deploy as a Web App.**
   - In the Apps Script editor: Deploy → New deployment.
   - Type: **Web app**.
   - Execute as: **Me**.
   - Who has access: **Anyone** (this is required so the public site can POST).
   - Click Deploy, authorize the script, and copy the **Web app URL** — it
     looks like `https://script.google.com/macros/s/AKfy.../exec`.

4. **Update the site config** in `index.html`:
   ```js
   GOOGLE_SHEETS_ENDPOINT: "https://script.google.com/macros/s/AKfy.../exec"
   ```

5. Submit a test quote from the site and confirm a new row lands in the sheet.

### Optional: Email notifications on new quotes

Inside `doPost`, after `appendRow(...)`, add:

```js
MailApp.sendEmail({
  to: 'dispatch@polarreefbr.com',
  subject: 'New BR Quote Request — ' + data.name,
  body: JSON.stringify(data, null, 2)
});
```

### Note on CORS

The form posts with `mode: 'no-cors'` and `Content-Type: text/plain` so the
browser doesn't issue a CORS preflight that Apps Script can't satisfy. The
trade-off is that the JS can't read the response body — but the row still
lands in the sheet. The UI shows a success message optimistically; if you
need stricter confirmation, host the endpoint on a Cloud Function or your
own backend instead.

---

## File overview

- `index.html` — the full Baton Rouge landing page (single file, no build).
- `SETUP.md` — this guide.

To preview locally just open `index.html` in a browser. To host, drop it on
Netlify, Vercel, Cloudflare Pages, GitHub Pages, or any static host.
