# IRIS Recruitment PWA Starter

## Google Sheets application form connection

The application form is configured to send candidate details to the Google Apps Script Web App URL embedded in `index.html`.

Before testing, confirm:
1. The Google Sheet has a tab named exactly `Applications`.
2. Row 1 contains these columns in order: Application ID, Full Name, Mobile, Email, City, Department, Position, Experience, Profile, Applied Date, Status.
3. The Apps Script `doPost(e)` code is saved and deployed as a Web app.
4. Deployment is set to **Execute as: Me** and **Who has access: Anyone**.

## Test safely

1. Open `index.html` using a local web server or your deployed website (not just the ZIP preview).
2. Submit a test application using your own test details. Do not use Aadhaar, bank details, passwords, or sensitive documents.
3. Check the `Applications` tab in Google Sheets for a new row.

The browser uses `fetch` with `mode: no-cors` because Apps Script ContentService responses are cross-origin. The page cannot read the server response, so its confirmation means the request was handed to the browser; always verify that the row appears in Google Sheets. If no row appears, check the Apps Script Executions page and the sheet tab name.

## Privacy and security

The Web App URL is included in the public website code. Anyone who obtains it may attempt to submit data to the endpoint. Do not put secrets or private keys in the website. Add server-side validation, spam protection, and a privacy notice before public launch. Do not collect sensitive identity or financial information through this starter form.

## PWA files

- `index.html`: website and application form
- `manifest.webmanifest`: install metadata
- `sw.js`: service worker
- `icon.svg`: app icon
