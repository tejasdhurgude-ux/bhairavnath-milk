# Bhairavnath Dudh Sankalan Kendra Portal

Flask + SQLite milk collection and billing portal.

## Run locally (Windows PowerShell)

```powershell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000. Change the admin username, password and `SECRET_KEY` in `config.py` before using this on a public server.

## Cattle feed workflow

1. Open **Cattle Feed** and add each feed/sack variety with a name, unit (for example `sack` or `bag`) and price per unit.
2. Record the member, date, feed type and quantity. The application saves the unit-price snapshot and calculates the deduction immediately.
3. When generating a milk bill, all feed entries in the selected date range are itemized and deducted automatically from the milk amount. Updating a feed type's price later does not change older entries.

## Bills and WhatsApp

- Open a generated bill and choose **Download PDF** to save a PDF copy.
- Add the member's phone number (preferably a 10-digit Indian mobile number) to their member record.
- On a mobile browser that supports file sharing, **Share PDF on WhatsApp** opens the native share sheet so WhatsApp can receive the PDF attachment.
- On browsers that do not support sharing files, WhatsApp opens with a prefilled message; download the PDF and attach it manually in that chat. A normal WhatsApp web link cannot silently attach a file. Fully automatic sending requires the WhatsApp Business Platform/API and its setup/permissions.

## Database

SQLite database file: `dudh_kendra.db`, created in this project folder. Keep this file on persistent storage when hosting the app and back it up regularly. The application includes additive migrations for older database files.

**Upgrade note:** Existing member and milk records, old feed entries and old bills are preserved. Old feed entries did not store a feed type or price, so they remain labelled as legacy entries with a zero itemized amount; previously generated bills retain their already-saved totals. New feed entries use the new feed catalogue and automatic price calculation.

## PDF font

The `static/fonts/NotoSansDevanagari-Regular.ttf` font is bundled to support Devanagari text in generated PDFs.
