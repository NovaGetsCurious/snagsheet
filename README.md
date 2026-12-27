# SnagSheet

Turn property inspection photos into a branded, print-ready snagging report.

SnagSheet is a browser-based tool for independent property inspectors, letting agents, and small contractors. You add items with photos, a room, a status, and a note. Then you print the report or save it as a PDF from your browser.

Photos and reports are stored only in your browser. Nothing is uploaded to a server.

---

## Features

- **Report builder:** Project details, company logo, client, property address, inspection date, and report type.
- **Item cards:** Multiple photos per item, room selection, status (Pass / Minor Snag / Urgent Fix), and a note of up to 500 characters.
- **Photo handling:** Accepts JPEG, PNG, and WebP. Files over 15 MB are rejected. Images are resized to a maximum of 1600 px before storage.
- **Autosave:** Reports save to IndexedDB every few seconds.
- **Demo report:** One click loads a sample report so you can test the full flow.
- **Print view:** A4 and US Letter layouts with a cover page, summary table, two items per page, and signature boxes.
- **Free and Pro tiers:** The free tier allows up to 5 items per report and adds a watermark. Pro removes both limits.

---

## Privacy

- No backend, no login, no analytics, and no third-party trackers.
- Photos and reports stay in the browser's IndexedDB.
- The only network requests are for the app's own files.

If you change this behaviour, update this section.

---

## Important notes

- SnagSheet produces a **visual property condition record**. It is **not a structural survey** and **not legal or safety advice**. Every printed page carries this footer.
- The Pro code check is a **soft gate**. Anyone can read the code in the browser. Do not treat it as security.
- PDFs come from the browser's print dialog. Choose "Save as PDF" in the print window.

---

## Quick start

Requirements: Node.js 18 or newer, and npm.

```bash
npm install
npm run dev
